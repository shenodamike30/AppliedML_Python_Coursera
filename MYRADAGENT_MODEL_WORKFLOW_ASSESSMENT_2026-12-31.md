# MyRadAgent model and workflow assessment — optimization plan

**Date:** 2026-12-31 (UTC) · **Scope:** the full report-generation workflow (intake, classification, OCR, context, generation, deterministic finishing, scoring, confirm) and every model the platform calls, measured on the last 24 hours of production traffic (2026-12-30 21:00 to 2026-12-31 21:00 UTC, 424 billed model calls, about 75 signed reports) · **Goal stated by the owner:** lower latency and cost while keeping accuracy and quality high · **Author:** independent review session. Two fixes from this session are already live (PR #1195 template contract and verifier, PR #1196 liver-only scope); everything else here is a recommendation.

---

## 1. Bottom line

- **API cost is already low and is not the lever.** The whole fleet cost about $1.60 in model fees for the day, roughly $0.02 per signed report. Sol Healthcare is 90% of that. Cutting it further changes nothing a radiologist feels.
- **The in-house tier is the biggest hidden problem.** In 24 hours the in-house 27B model served 25 calls and was refused or cold on 42 occasions. Since 20:47 UTC today its Modal endpoint answers 404 to everything. Every explicit in-house request since then was silently written by `gpt-6-luna`, the cheapest and weakest text model in the fleet, and the four worst grades of the day (redo lane, grade D) all came from that path. The owner's model-accuracy impressions are being formed on a model they did not choose.
- **Latency is concentrated in two places:** multi-image volume and multiview runs (median 21 to 28 s, worst 91 s, driven by two-model consensus over 30 images) and image-plus-text runs (median 17 s). Text-only perfect runs are fine at 7 s median.
- **The scorecard measures form, not fidelity.** Wrong TCD velocities and liver reports stuffed with six unexamined organs both scored Grade A today. The deterministic verifiers now in production produce the signals a fidelity grade needs; they are not yet wired into the grade.
- **Recommended direction:** keep Sol as the single writer for every clinical lane, use luna only for classification, OCR first pass and rapid impressions, run the in-house model in shadow mode until it proves parity per study type, cut consensus to cases where the first read is positive or uncertain, and move the quality grade onto input-carryover and scope metrics. Expected effect: p90 latency down about 40% on image lanes, no cost increase, and the two accuracy failure classes seen today become visible and blocked.

---

## 2. How the workflow runs today

| Stage | What happens | Models involved |
|---|---|---|
| Intake (`/api/smart/stream`) | Text, images and worksheets arrive; early upload and context prewarm run in parallel. Route chosen from input shape: `perfect`, `xray`, `multiview`, `volume`, `merge`, `perfect_with_images`, `perfect_from_worksheets`, `perfect_with_all`. | none |
| Image classification | Every attachment is classified radiograph vs worksheet. 153 AI classifications in 24 h, cached by image hash across replicas. | `gpt-6-luna` (407 input tokens each) |
| Worksheet OCR | PHI-redacted text extracted once per sheet, cached 10 min in RAM and Redis. Since today a thin read is re-read with Sol and never cached. | `gpt-6-luna-vision`, Sol vision on escalation |
| Context | Study type and body part detection, template link, RAG of prior reports (adaptive by edit rate), style rules, teaching notes, classification rules, lean prompt assembly (about 25 K characters, 6.2 K tokens). Embedding wait 400 to 600 ms when not prewarmed. | `text-embedding-3-small` |
| Mode resolution | Explicit user pick is honoured. Auto consults the admin lane table, then the in-house shield (`cold_wake_backup` when the GPU is cold or unhealthy), then the complexity gate. | — |
| Generation | One writer call per lane, optionally a first look (SAM outline), a terse vision read, or two-model consensus. In-house path uses the 27B VLM or the MSK LoRA adapter. | `gpt-6.2-sol-healthcare` (default), `gpt-6-luna`, `gemini-4-hydrogen`, `gpt-5.6-terra` (fallback), `myradagent-qwen35-27b`, `myradagent-msk-vision-v1` |
| Finishing (`_finalize_report`) | About 20 deterministic stages: section casing, numeric carryover, BPP, carotid angle, US organ scope, dedupe, template skeleton guard, template contract verifier (new), exam completeness, second look (model), scorecard. | second look only |
| Scorecard and confirm | Grade A to D with flags; confirm stores the signed report and feeds edit-rate learning. 73 confirms in 24 h. | — |

The architecture is sound: one writer, deterministic guards around it, learning from edits. The problems are in which model actually answers, how often two models are asked, and what the grade rewards.

---

## 3. The 24-hour numbers

### 3.1 Volume and routes

| Route | Runs | Median latency | p90 | Worst |
|---|---|---|---|---|
| perfect (text only) | 26 | 7.3 s | 13.0 s | 26.6 s |
| xray (single image) | 21 | 12.0 s | 17.7 s | 46.4 s |
| merge (worksheet into report) | 17 | 4.9 s | 17.8 s | 38.8 s |
| perfect_with_images | 9 | 17.6 s | 25.3 s | 27.4 s |
| multiview | 8 | 28.5 s | 84.6 s | 90.8 s |
| perfect_from_worksheets | 5 | 10.3 s | 15.8 s | 18.2 s |
| perfect_with_all | 3 | 11.0 s | 11.0 s | 13.9 s |
| volume / volume_with_text | 2 | 19 to 28 s | — | 27.8 s |

The 26.6 s text-only outlier was the in-house 404 case: luna failover, then an escalation to `gpt-5.6-terra` which rejected the temperature parameter and was retried.

### 3.2 Grades by lane

| Lane | A | B | C | D |
|---|---|---|---|---|
| perfect | 29 | 6 | 8 | — |
| xray | 21 | — | — | — |
| merge | 14 | 1 | 2 | — |
| multiview | 8 | — | — | — |
| rapid | 6 | 1 | 4 | — |
| redo | — | — | — | 4 |
| confirm (draft / final) | 73 / 73 | — | 1 / 2 | — |

Most frequent flags: `no_restatement` 30, `consistency` 26, `findings_vs_impression` 13, `hedging` 11, `structure` 9, `nonpertinent_negatives` 8.

Grades joined to the model that actually wrote the draft:

| Lane | Resolved mode | Serving model | Grades |
|---|---|---|---|
| perfect | gpt_only | gpt-6-luna (via in-house shield) | A 9, B 2, C 1 |
| perfect | gpt_only | gpt-6.2-sol-healthcare | A 6, B 2 |
| perfect | inhouse_only | mixed (mostly luna failover) | A 7, C 3 |
| perfect | sam_inhouse | myradagent-msk-vision-v1 | C 2 |
| merge | inhouse_only | 27B / luna | A 5, C 2 |
| redo | gpt_only | gpt-6-luna | D 4 |
| rapid | — | gpt-6-luna | A 6, B 1, C 4 |

Every C and D on text lanes sits on luna or on the in-house path. Sol produced no grade below B.

### 3.3 Tokens and cost

| Model | Calls | Input tokens | Cached | Output tokens | Approx. cost |
|---|---|---|---|---|---|
| gpt-6.2-sol-healthcare (+vision) | 144 | 523,923 | 33,359 (7%) | 41,170 | $1.40 |
| gpt-6-luna (+vision) | 200 | 184,057 | 16,086 (9%) | 17,477 | $0.03 |
| gemini-4-hydrogen | 14 | 30,785 | 0 | 7,543 | about $0.10 |
| gpt-5.6-terra | 1 | 6,327 | 0 | 1,401 | $0.03 |
| myradagent-qwen35-27b | 20 | 43,094 | — | 7,935 | $0 API (GPU time separate) |
| myradagent-msk-vision-v1 | 5 | 33,706 | — | 738 | $0 API |
| text-embedding-3-small | 16 | 2,658 | — | — | < $0.01 |

Prices are the platform's own table in `usage_tracking.py`. The Sol prompt-cache hit rate of 7% is low for a prompt whose stable prefix is 9,848 characters; the cache probe lines show the same stable hash all day, so the miss is ordering, not content.

### 3.4 In-house availability

| Signal | Count (24 h) |
|---|---|
| In-house writer calls that succeeded | 25 (20 on the 27B, 5 on the MSK adapter) |
| `cold_wake_backup` shield re-routes | 15 |
| `call_text/inhouse failover (cold_or_unhealthy)` | 27 |
| Corrective merge retries on the 27B | 2, both discarded (12% and 22% carryover) |
| Hard 404 from the Modal endpoint | 1 at 20:54:57, unhealthy on every probe since 20:47 |

---

## 4. Findings, ranked

### F1. The in-house tier is mostly absent, and its stand-in is the weakest model

Explicit `inhouse_only` and `sam_inhouse` choices, and Auto's in-house lane, are re-routed to `gpt-6-luna` whenever the Modal GPU is cold or unhealthy. That happened on 42 of 67 in-house opportunities today. Luna is a classifier-grade model priced at 5% of Sol; it wrote all four grade-D redo drafts and most of the C grades. The user interface still labels the run as in-house.

Why it was built this way: the shield exists so a cold GPU never stalls a case, and luna was chosen as the cheapest instant answer. That is right for latency and wrong for quality. The fallback for a report-writing lane should be the model the owner would otherwise have chosen, which is Sol.

**Fix:** failover target for `text_report`, `merge`, `redo` and `impression` lanes becomes the lane's Sol version at medium effort; luna stays the fallback only for `rapid` and classification. Surface the actual serving model in the result badge, and raise an admin alert when the in-house health probe fails for more than five minutes.

### F2. Why the Modal endpoint returned 404

Timeline from the logs: the in-house 27B served merges at 20:28 and 20:31 UTC and the confirm log at 20:33 still records "experimental in-house draft (myradagent-qwen35-27b)". At 20:47:30 the first `cold_or_unhealthy` probe failed. At 20:54:57 a text request hit `https://shenodamike--myradagent-vlm-qwen-fastapi-app.us-east.modal.run/v1/chat/completions` and got HTTP 404. Every probe since has failed.

What this is not: nothing in today's two radagent deploys touched `inhouse_llm.py`, the in-house environment variables or the Modal side, and the radagent repository has no Modal deploy automation. The URL path is the one that worked all day.

What a 404 from a Modal web endpoint means: the app or the function behind that URL is stopped, was redeployed under another name, or the ASGI app no longer mounts the route. The health path on the same app fails too, so this is the whole app, not one route. The most common way this happens is an app started with `modal serve` from a laptop (it dies when the terminal closes) rather than `modal deploy`, or a deploy that replaced the app under a new label.

**What to check, in order:** `modal app list` for `myradagent-vlm-qwen-fastapi-app` and its state; if stopped, `modal deploy` the serving script and confirm `/health` returns 200; set `min_containers=1` (or a scheduled keep-warm) if cold starts are the reason the shield fires so often; then watch the radagent log for "In-House VLM responded". Platform-side, add the five-minute unhealthy alert from F1 so the next outage is noticed in minutes, not hours.

### F3. Two-model consensus and 30-image stacks drive the worst latency

The two 73 to 91 s multiview runs were 30-image stacks read by Sol and Gemini together (`gpt_gemini`), then merged. Consensus doubles vision tokens and adds a merge call. Across the day, consensus found HIGH-severity disagreements in 7 of 20 runs and 0 in the remaining 13. Image-plus-text runs spend 5 to 19 s in vision before the writer starts.

**Fix:** make consensus conditional. Run Sol first; invoke the second model only when the first read reports a positive finding, hedges, or the SAM first look disagrees. Keep stack micro-batching (already parallel) but cap at 15 images per call and read the second half only when the first half is abnormal. Start the embedding prefetch at upload time for every route (it is already done for text; `embed_wait` still costs 400 to 600 ms on merges and perfects).

### F4. Prompt cache is mostly missed

Sol caches 7% of input although the stable prefix is nearly 10 K characters and identical all day. The cache probe shows `cached=2298` when it hits, which means only the system block is being matched. The study page, classification rules and lane rules are stable per study type and should sit before the case text.

**Fix:** order the prompt as system → core rules → study-type page → style rules → case. Expected Sol input cache hit of 40 to 60%, which lowers time-to-first-token on every Sol call. Cost impact is small in dollars; the latency gain is the point.

### F5. The grade rewards form, not fidelity

Today a TCD merge with velocities invented from prior reports scored A/100, and a liver worksheet merge with six unexamined organs scored A/100. The scorecard dimensions are structure, restatement, consistency between findings and impression, hedging and indication answering. None measures whether the input made it into the output.

**Fix:** add three deterministic dimensions that already have data sources: worksheet value carryover (from `_worksheet_carryover`), template lines restored or corrected (from the new contract verifier), and out-of-scope organs removed (from the scope guard). Any restoration or removal caps the grade at B; carryover below 80% caps at C. These need no model calls.

### F6. OCR model tiering is one-size-fits-all

Luna reads most sheets well and in under a second, but returned 39 to 274 characters for dense Doppler sheets. Today's fix re-reads thin results with Sol and never caches them. The remaining gap is sheets that read long but incompletely.

**Fix:** choose the OCR model by sheet type before the first read: Doppler, TCD, OB biometry and carotid tables go straight to Sol vision; everything else starts on luna. Add a numeric-density check (numbers per 100 characters) as a second escalation trigger.

### F7. Model routing policy

| Lane | Today | Recommended | Why |
|---|---|---|---|
| Text perfect / redo / impression | Sol or luna (via shield) | Sol, medium effort; luna never writes a report | all C and D grades sat on luna |
| Rapid | luna | luna, effort low | speed is the point; grades are acceptable |
| Merge (worksheets) | in-house by Auto upgrade; retry in same lane | Sol; retry escalates to Sol medium; in-house only after carryover ≥ 90% on 50 TCD and OB sheets | carryover failures were all in-house |
| X-ray single view | Sol vision, sometimes consensus | Sol single read; second model only on positive or uncertain first read | 13 of 20 consensus runs added nothing |
| Multiview / volume | Sol + Gemini consensus | Sol micro-batch, Gemini as tie-breaker only | the two slowest runs of the day |
| Worksheet OCR | luna → Sol on thin read | sheet-type pre-selection plus density gate | F6 |
| Image classification | luna | local heuristics first (aspect ratio, text density), luna only when ambiguous | 153 calls a day, each adds latency before the route is chosen |
| In-house 27B / MSK adapter | user-selectable, Auto lane | shadow mode for two weeks: run alongside Sol, grade both, promote per study type on parity | protects the owner's accuracy judgement |

### F8. Template handling in the merge lane

Today's template contract verifier runs on image lanes and template-intent text. In the merge lane the open template is not passed as a source, so a prefilled template line that the writer drops is not restored there.

**Fix:** pass the linked template text to `_finalize_report` as `template_text` in the merge lane so the verifier and the scope guard both see it. Then set `TEMPLATE_SLOT_CONTRACT=all` once the admin trial of the slot contract looks right.

### F9. Observability

Everything in section 3 was reconstructed from free-text print lines with regular expressions. Per-run facts live in six different log lines.

**Fix:** write one structured record per run (lane, requested mode, resolved mode, serving model, tokens, stage timings, grade, carryover %, lines restored, organs removed, fallbacks). Railway's RailQL can then roll these up directly, and the admin dashboard can show "in-house actually served X% of in-house requests" without anyone reading logs.

---

## 5. Prioritized plan

**Now (hours, no model behaviour change)**
1. Restore the Modal app and confirm `/health` (F2). Add the unhealthy-for-five-minutes alert.
2. Change the in-house failover target to Sol for report-writing lanes (F1). One routing table change plus a test.
3. Pass the open template into the merge lane's finalize call (F8).

**This week (latency and fidelity)**
4. Conditional consensus and a 15-image cap per vision call (F3). Expect multiview p90 from 85 s to about 40 s.
5. Prompt ordering for cache hits (F4). Expect faster first token on every Sol call.
6. Fidelity dimensions in the scorecard (F5). Expect today's two failure classes to grade C or worse and show why.
7. Sheet-type OCR routing (F6).

**This month (model strategy)**
8. In-house shadow mode with per-study-type promotion (F7). Decide from data whether the 27B earns a writer role, and where.
9. Structured per-run records and dashboard (F9).
10. Enable `TEMPLATE_SLOT_CONTRACT=all` after the admin trial.

Expected outcome if all ten land: p90 latency roughly 40% lower on image lanes and unchanged on text, API cost flat at about $0.02 per report, every in-house label true, and the three accuracy failures reported this week (dropped template lines, invented worksheet numbers, unexamined organs) either blocked in code or visible in the grade.

---

## Appendix A. Method

Production logs were pulled with RailQL from the `radagent` web service for 2026-12-30 21:00 to 2026-12-31 21:00 UTC: all `[cost]` lines (424), all `[quality]`, `[smart] Done`, `[ai_mode]` and `[smart] Route` lines (500), and all failover, consensus, OCR cache and stage-timing lines. Grades were joined to the serving model by the nearest preceding cost line within 60 seconds and to the resolved mode by the nearest preceding `[ai_mode]` line. Costs use `MODEL_PRICING` from `cloud/app/usage_tracking.py`. Code paths were read in the `shenodamike30/radagent` repository at commit `c0628f3`. No PHI was read or recorded; the PHI redactor runs before every log line used here.
