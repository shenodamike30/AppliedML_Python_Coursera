# MyRadAgent independent audit — production trace and review of the 2026-12-30 release batch

**Date of audit:** 2026-12-31 (UTC) · **Scope:** production traffic on 2026-12-31, the ten pull requests merged on 2026-12-30 (#1185–#1194), and the code paths behind the three reported symptoms · **Author:** independent review session (read-only; no code or Railway configuration was changed)

---

## 1. Bottom line

The platform is up and nothing crashed today: every API call returned 200, every deploy succeeded, and CI was green on every merge. The problems you are seeing are not outages. They are **design and classification problems introduced or sharpened by yesterday's batch**, plus two older issues that the batch did not fix. Ranked by how much they hurt a radiologist signing reports:

| # | Severity | Finding | Where |
|---|----------|---------|-------|
| 1 | **High** | A fully prefilled normal template is classified as an *unfilled* template when its sentences match your saved template library. Every normal line then becomes a "placeholder the model may replace", TECHNIQUE and any non-standard header line are dropped from the clinical context, and prefilled content can vanish from the draft. | `input_provenance.py` (PR #1186, #1189), `_user_stock_sentences`, `_format_open_ps_template_block`, `_template_defaults_block` |
| 2 | **High** | Worksheet merges are dropping most technologist values. Two merges today kept only 22% of 60 values (cardiac MRI) and 12% of 8 values (renal US). The one corrective retry ran on the in-house 27B model, did not improve, and the first draft was shipped with only a warning. | `/api/merge` integration guard, `_maybe_inhouse_simple_worksheet_mode` (PR #1191) |
| 3 | **High** | In-house X-ray reads (`sam_inhouse`, `inhouse_only`) return 580–600 character unstructured text because the LoRA vision adapter is treated as "the same model as the writer", so the structuring rewrite is skipped. This is the main cause of "reports are not always structured". | `inhouse_llm.same_model_read` (PR #1180, kept in #1186/#1191) |
| 4 | **Medium** | Database migrations for the new draft-id columns and hot-path indexes fail on every deploy with lock timeouts, one deadlock between the two web replicas, and an aborted-transaction cascade. The app works because the columns already exist, but the migration code is not idempotent under load and will bite the first time a new column is actually needed. | `database.py` migrations (PR #1191, #1193), startup in `main.py` |
| 5 | **Medium** | "Auto" mode is effectively "GPT only": nearly every text run logs `inhouse_only → gpt_only (cold_wake_backup)`. The in-house GPU is almost never warm when a case arrives, so model-accuracy comparisons you make against Auto are really comparisons against Sol Healthcare with low effort. | `router_auto.py`, in-house shield (PR #1185, #1193) |
| 6 | **Medium** | Exam-mismatch guard silently **deletes** an unfilled template when the DICOM modality disagrees with the template header. Correct in spirit, but it fires on label noise (e.g. "XR" template with a CR/DX study whose description is blank) and the user only sees a one-line note. Did not fire today, but it is a live trap. | `/api/smart` Phase 4 (PR #1190) |
| 7 | **Low** | Cost ledger for consensus reads splits one model's token count evenly across both vendors, so the Gemini and GPT rows show identical tokens. Cost reporting, not clinical. | `ai_engine.record_result_usage` |
| 8 | **Low** | Worker boots with persisted `CURRENT_MODELS inhouse='myradagent-rad-qwen-14b'` while runtime uses `myradagent-qwen35-27b`; one desktop parity test reaches out to production at import time; ad-hoc SQL against pgvector today used columns that do not exist (`final`, `plan_tier`, `usage_logs`, `audit_logs`). | config / tests / ops hygiene |

Nothing in yesterday's batch is unsafe in the "wrong-patient" sense. PHI redaction, BAA fail-closed, and the Tier-1 dictation protections all held in code review and in the 116 new tests I ran (all pass). The damage is to **completeness and structure**, which is exactly what you noticed.

---

## 2. What I looked at and how

- **Production logs** for both web replicas and the worker, 2026-12-31 00:00–20:00 UTC, through Railway's log query. 360 API POSTs, all HTTP 200; 10 deploys (03:16–14:45 UTC) all `SUCCESS`; no Python tracebacks on the web service.
- **Yesterday's ten merged PRs** (#1185–#1194), diff by diff, against the repository rules in `CLAUDE.md`, `GEMINI.md`, `AGENTS.md` and the engineering playbook.
- **Code tracing** of the three lanes a template + images request can take (`/api/smart` → `xray` / `multiview` / `volume_with_text` / `perfect_with_images`), the finalize pipeline, the Second Look, and the merge integration guard.
- **Live probes** of the new input classifier (`cloud/app/input_provenance.py`) with realistic prefilled chest, renal and head templates, with and without your saved template sentences as "stock".
- **Tests:** built a clean Python 3.11 environment from `requirements_cloud.lock` and ran all six test files added yesterday: **116 passed**.

**Limits.** I could not read Railway environment variables (the request was refused), so flags such as `PROMPT_SHORT_SYSTEM`, `RAPID_EXAM_STRUCTURE` and the in-house thresholds are inferred from code and logs. I did not query the database directly; the column/index state is inferred from migration errors and the fact that `/api/confirm` returned 200 forty-seven times. I did not run a model call, so findings about model behaviour are from prompts, routing and today's logged outputs, not from re-generating reports. Most of today's traffic looks like your own admin testing (the same inputs re-run under several AI modes), so the sample is small and not representative of a clinical day.

---

## 3. Production trace, 2026-12-31

**Deploys.** Ten deploys to `radagent` and `radagent-worker` between 03:16 and 14:45 UTC, one per merged PR. All succeeded; `/readyz` healthy; 2 replicas in us-west2.

**Traffic.** 47 `/api/confirm`, 60 `/api/smart/stream`, 135 attachment uploads, 64 prewarm-context, 44 prewarm-attachment, 9 ambient calls. All 200. Three slow requests: 47.6 s (`sam_inhouse` X-ray, 15:50), 39.1 s (cardiac MRI worksheet merge with retry, 16:41), 41.5 s (prewarm-attachment).

**Errors.** No application tracebacks. The "error" lines on the web service are uvicorn stderr noise and one pydicom latin-1 encoding warning. The real errors are on the database (Section 4, finding 4).

**Routing observed.** Intent `unfilled_template` → `xray` ("Verified unfilled template + 1 radiograph — reading image into template", 16:43–18:39), `multiview` ("using open PowerScribe template (1179ch)", 18:00), `merge` (18:07, 18:10). Intent `partial_template` → `perfect_with_images` (hand/wrist six views, 19:02–19:09), `perfect_with_all` (scrotal US), `volume_with_text` (26 MR images; one 11 MB image dropped for exceeding the 10 MB limit). The new mismatch and noise guards did **not** fire today.

**In-house model.** Every Auto text run logged `[router/inhouse-shield] text_report: inhouse_only → gpt_only (cold_wake_backup)`. In-house reads that did run were `sam_inhouse`/`inhouse_only` X-rays at 15:50, 16:45 and 19:10 (×2), each logging `rewrite skipped: the same model wrote the read` and returning 579–594 characters.

**Worksheet merges.** 16:41 cardiac MRI: "Integration guard: only 22% of 60 worksheet values in draft — corrective retry … Retry did not improve (22%)". 18:10 renal US: "only 12% of 8 worksheet values … Retry did not improve (12%)". Both retries ledgered as `merge_retry:discarded_retry model=myradagent-qwen35-27b`.

---

## 4. Findings in detail

### Finding 1 — Prefilled template fields are removed because a filled template is classified as unfilled (High)

**What the user sees.** You upload a template that already has HISTORY, TECHNIQUE, COMPARISON and normal findings filled in, plus images. The draft comes back missing TECHNIQUE, sometimes missing COMPARISON, with some normal lines rewritten or dropped.

**Why it happens (three mechanisms, all confirmed in code and by probe).**

1. *Your own template library is used as the "stock" list.* `_user_stock_sentences` (main.py ≈19233) feeds every sentence from your active `ReportTemplate` library and from your recurring prior dictations into `classify_input_provenance` as stock sentences. In my probe, a **fully prefilled normal chest template** whose lines match the library is classified `intent=unfilled_template`, `verified_template=True`, `untouched_defaults` = all seven normal lines, `dictated_findings` = none. With a two-line radiologist edit it becomes `partial_template` with five lines still marked untouched. The classifier cannot tell "I typed this because it is true for this patient" from "this is the template default", because the text is identical.

2. *The clinical header keeps only EXAMINATION / HISTORY / INDICATION / COMPARISON / PRIOR.* `_extract_sections` in `input_provenance.py` discards TECHNIQUE and any header it does not recognise (e.g. "CONTRAST:", "PROCEDURE:", "RADIATION DOSE:"). In `/api/smart` that header is what reaches the vision lanes as clinical history. Probe: `TECHNIQUE: PA and lateral views of the chest.` is gone from `clinical_header` in every case.

3. *Once marked unfilled, the template is handed to the vision lane as "layout and defaults only".* `safe_for_vision_template_route` is true, so `xray`/`multiview` receive `report_template=text`. `_format_open_ps_template_block` (main.py 27987) PHI-redacts, truncates to 3,500 characters, and instructs the model: "Its normal FINDINGS/IMPRESSION sentences are stock placeholders — NOT observations of this patient … REPLACE any affected normal default line." For 2–15 images with a partial template, `perfect_with_images` appends `_template_defaults_block`, which says the same thing. The model is therefore told, by design, that your prefilled normals are negotiable. Low-effort models ("effort=low" on every call today) tend to over-apply this and also drop header lines they were not told to preserve.

   A fourth path, re-run self-poisoning: if the open PowerScribe text matches a recent Ctrl+E draft for this user, the block is stripped to **headings only** (`ctrle_template_guard.is_recent_ctrle_draft`). On a re-run after a paste, every prefilled value including HISTORY and COMPARISON is removed from the prompt.

**Affected PRs.** #1186 (introduced the classifier and `_user_stock_sentences`), #1189 (partial-template thresholds), #1190 (mismatch guard), #1191 (template cache feeding the stock list).

**Recommended fix (not applied).**
- Treat library sentences as stock **only when the template arrived with the role hint `template`** or with `[ ]` blanks. A pasted report with no blanks and no hint should default to `complete_draft`, and its sentences to Tier 1.
- Carry the **full** header block (TECHNIQUE, CONTRAST, DOSE, anything with `HEADER:` shape) into `clinical_header`, or pass the original text alongside it.
- In `_format_open_ps_template_block` and `_template_defaults_block`, add an explicit "preserve every header line verbatim (EXAMINATION, HISTORY, TECHNIQUE, COMPARISON)" instruction, and run a deterministic post-check that re-inserts any header line present in the input but absent in the output.
- Add a regression test: prefilled normal template + 1 radiograph → output must contain every header line and every normal line that the image read does not contradict.

### Finding 2 — Worksheet values are not making it into merged reports (High)

Today's two worksheet merges carried over 22% and 12% of the technologist's values. The integration guard works (it detects the loss and retries once), but the retry ran in the **same** lane and, because `router_learning` allows `inhouse` for 1–2-worksheet merges, that lane was `inhouse_only` on the 27B model (`_maybe_inhouse_simple_worksheet_mode`, main.py 47851). The retry did not improve; the code then keeps the first draft and only surfaces a warning. A radiologist who does not read the warning panel signs a report missing 78–88% of the measured values.

**Affected PRs.** #1191 (in-house worksheet upgrade), #1193 (router). The guard itself predates the batch and behaved as designed.

**Recommended fix.** When carryover is below 25%, the retry should escalate to the strongest vendor writer (`gpt-6.2-sol-healthcare`, effort medium) rather than repeat the same model; if still below threshold, block confirm until the radiologist acknowledges the dropped-values list, instead of a passive warning. Also lower `_MERGE_CARRYOVER_MIN_NUMBERS` from 5 so small worksheets (the renal case had 8 values) are also protected by the hard path.

### Finding 3 — In-house X-ray reads come back unstructured (High)

`inhouse_llm.same_model_read` (line 1968) returns true when the reading model is the in-house LLM **or any configured Multi-LoRA vision adapter** served from the same URL, provided the text has FINDINGS and IMPRESSION headers. The `myradagent-msk-vision-v1` adapter is a vision reader, not the report writer, but it matches, so the Stage-3 "exact structured radiology report format" rewrite is skipped and only `clean_own_read` runs. Result today: four reads of 579–594 characters with no EXAMINATION line and loose section formatting; two "Section enforce: missing (no auto-repair) EXAMINATION" warnings at 08:29/08:30. The same shortcut appears as "rewrite skipped: downstream writer owns final report" (perfect_batch) and "micro-batch synthesis" (multiview), where it is correct because a writer follows; for single-image `sam_inhouse`/`inhouse_only` nothing follows.

**Affected PRs.** #1180 introduced it; #1186 and #1191 touched `inhouse_llm.py` without changing it.

**Recommended fix.** Exclude LoRA vision adapters from `same_model_read` unless the adapter is explicitly flagged as a writer, and require a minimum structure check (EXAMINATION, FINDINGS with ≥2 subsections, IMPRESSION) before any rewrite is skipped on a lane with no downstream writer.

### Finding 4 — Database migrations fail on every deploy (Medium)

On each of today's deploys (03:16, 04:12, 06:15, 07:38, 14:46) the startup migrations `ALTER TABLE reports ADD COLUMN IF NOT EXISTS draft_id / confirm_operation_key / draft_version / generation_endpoint` and `CREATE INDEX ix_reports_user_draft_id` hit "canceling statement due to lock timeout". At 07:38 the hot-path index creation failed with "duplicate key pg_class_relname_nsp_index", after which "current transaction is aborted" cascaded through four more index statements. At 07:48 the two web replicas deadlocked on `UPDATE reports SET is_teaching = TRUE …`. There was also an idle-in-transaction timeout at 10:05 and "unexpected EOF on client connection with an open transaction".

Confirm worked all day, so the columns exist from an earlier run. The risk is the next column that does not: the first replica to win the lock creates it, the second aborts its whole migration transaction, and anything after that point in the list is silently skipped.

**Affected PRs.** #1191 and #1193 added the draft-id columns and indexes to a list that runs on every pod start, in both the web and worker services, with 2+ replicas racing.

**Recommended fix.** Run migrations once from a single place (a release command or the worker only), wrap each statement in its own transaction with `SET lock_timeout` and `CREATE INDEX CONCURRENTLY IF NOT EXISTS`, and take a `pg_advisory_lock` around the block so replicas serialize instead of colliding.

### Finding 5 — Auto is almost always GPT only, with low effort (Medium)

Every Auto text run today was shielded `inhouse_only → gpt_only (cold_wake_backup)`. The in-house 27B is cold whenever a case arrives, so Auto reports come from `gpt-6.2-sol-healthcare` with `effort=low` on every call I saw. This is relevant to "models are not always accurate": the comparisons you are making between modes are mostly comparisons of prompt wording at low effort, and the in-house model is rarely the one producing a clinical draft. The worker also boots with persisted `CURRENT_MODELS inhouse='myradagent-rad-qwen-14b'` while the runtime uses `myradagent-qwen35-27b`, so the persisted setting and the live model disagree.

**Recommended fix.** Either keep the GPU warm during clinic hours (prewarm already exists; extend `study_prewarm` to fire a wake on attachment upload), or stop presenting Auto as an in-house lane. Raise effort to medium for `perfect`, `merge` and any lane with a template. Reconcile the persisted model name.

### Finding 6 — Mismatch guard deletes the template wholesale (Medium)

PR #1190's exam-mismatch guard in `/api/smart` Phase 4 sets `text=""` when the template is `unfilled_template` and the DICOM modality/body part disagrees with the header. Combined with Finding 1 (a filled template can be classified unfilled), a mislabeled or blank StudyDescription can cause the whole prefilled template to be discarded with only the note "Ignored mismatched … template". It did not fire today. It should downgrade to a `⚑ CLINICAL DISCREPANCY` warning and keep the template unless the role hint explicitly says `template`.

### Finding 7 — Consensus cost rows are an even split, not measured usage (Low)

`record_result_usage` divides one token count across all `models_used`, which is why today's `gpt_gemini` runs show `gemini-4-hydrogen` and `gpt-6.2-sol-healthcare` with identical input/output tokens at the same timestamp (e.g. 19:08:22, 3034/673). This is documented behaviour, but it means per-vendor cost reports are estimates. Record each vendor call's own usage inside `analyze_image_consensus` instead.

### Finding 8 — Hygiene (Low)

- `tests/test_desktop_safety_parity_2026_12_30.py` triggers a network call to the production host during import of `radagent_v14.py` (blocked in my sandbox, passed anyway). Tests should not reach production.
- Ad-hoc SQL against pgvector between 04:17 and 08:18 referenced columns and tables that do not exist (`final`, `final_report`, `is_admin`, `plan`, `plan_tier`, `usage_logs`, `audit_logs`). Something, probably an agent, is probing the production schema blind. Worth knowing who.
- The throwaway Railway services `case-eval-readonly`, `stack-compare-temp`, `replay-steps-temp` are still present, and a staged patch from 2026-11-28 is still pending. Do not accept it without reading it.

---

## 5. Review of yesterday's pull requests

All ten were authored by the Gemini agent, merged by the owner within 20 minutes to 6 hours of opening, each with green CI and tests added. Quality of the tests is good (116 pass in a clean environment). The pattern of concern is **speed and scope**: roughly 2,800 lines changed in `main.py` alone in one day, with behavioural changes to template handling landing in four separate PRs (#1186, #1189, #1190, #1191) that each adjusted the previous one's thresholds.

| PR | Content | Assessment |
|----|---------|------------|
| #1185 | critical alerts, MIPS, prompt optimizer, rapid rules, router_auto, study preambles | Low risk; mostly additive rules. Router change contributes to Finding 5. |
| #1186 | New `input_provenance.py` (403 lines), 3-Tier Authority Contract wiring, ctrle guard, scorecard waivers, admin-only pills | **Core of Findings 1 and 6.** Sound idea, but the "stock" definition is too broad and the header extraction too narrow. |
| #1187 | Role override pills admin-only | Fine; matches the playbook rule. |
| #1188 | Docs | Fine. |
| #1189 | Partial-template thresholds, scorecard, ctrle guard | Tunes Finding 1 without fixing the root cause. |
| #1190 | Noise/non-radiology refusal, DICOM modality peek, exam-mismatch guard | Guards are useful; the template-deletion branch is too aggressive (Finding 6). |
| #1191 | Template cache, in-house worksheet upgrade, ambient draft, draft-id columns | Contributes to Findings 1, 2 and 4. |
| #1192 | Desktop client parity, prepaste validator | Fine; one test reaches production (Finding 8). |
| #1193 | Volume intelligence, router, DICOM integration, migrations | Contributes to Findings 4 and 5. |
| #1194 | Growth/blog, index.html | Not clinical. |

**Process recommendation.** Yesterday's batch is a good example of why a staging environment or at least a 24-hour soak on one replica would pay for itself: five of the ten PRs changed how templates are interpreted, and the regression you reported was only visible on real prefilled templates, which the tests did not include.

---

## 6. Direct answers to the three symptoms

**"Models are not always accurate in their output."** Three contributors, in order: (a) every call today ran at effort `low`; (b) Auto silently fell back to GPT-only every time, so in-house never produced a draft and you are judging one model under several labels; (c) for template+image cases the prompt tells the model your normal lines are placeholders, so a cautious model rewrites or hedges them. Fix effort first, then Findings 1 and 5.

**"Reports are not always structured."** In-house X-ray reads skip the structuring rewrite because the LoRA adapter is mistaken for the writer (Finding 3). On vendor lanes, structure held today; the only section-enforce misses were EXAMINATION on in-house reads.

**"Prefilled fields are removed when a template is uploaded with imaging."** Finding 1: your library sentences make a filled template look unfilled, TECHNIQUE and non-standard headers are dropped from the clinical context, and the template is handed to the model as "layout and defaults only, replace affected normals". The re-run headings-only path and the mismatch guard can remove everything.

---

## 7. What I did not change

No code was modified, no PR opened, no Railway variable, deploy or staged change touched. The venv, probe scripts and diffs live in the session scratchpad only. This document is the deliverable.
