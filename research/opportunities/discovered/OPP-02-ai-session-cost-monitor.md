# OPP-02 — AI session cost visibility and controls

- **Opportunity ID:** OPP-02 (source-assigned ID; preserved)
- **Original observation:** OBS-02
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated; STREAM-006 Part 3 claims recurrence across `#1`–`#7`. All are same-creator report claims, not independent-user or market evidence.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium

## Problem

Gemini reports confusion about model modes, subscription credits, and spoken spend figures, followed by a request to monitor usage outside the chat. The footage as described could establish cost concern, not the accuracy of any billing amount, an absence of provider controls, or a universal need for an external monitor.

## Intended users (Gemini proposal)

xQc and developers paying API credits.

## Evidence timestamps and source

- **Part 2 observation header:** `09:50`–`10:40`, `15:45`–`16:00`, `18:35`–`19:15`, `01:03:54`–`01:04:20`.
- **Other Part 2 anchors:** `10:15`, `15:30`, `19:05`, `36:20`, `01:01:28`, `01:04:15`.
- **Part 3 register anchors:** `09:50`, `15:30`, `36:20`, `01:01:28`, `01:03:54`.
- **Evidence status:** Report-only; verbal estimates are not billing records. Timestamp sets differ between report sections; see [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Proposed solution (Gemini; not validated)

Desktop tray/local dashboard for session spend, subscription-vs-API mode, active subagents, alerts, and a kill switch.

## Existing solutions investigated

Official Claude Code documentation describes `/usage` session token counts and estimated costs, OpenTelemetry export, organization reporting, and spend controls. It also documents `--max-budget-usd` for print-mode runs, with estimation/overshoot limitations. These are meaningful existing alternatives; the actual account/provider mode in the stream is unknown. See the cost-control audit and cited sources in [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md). No third-party market scan was performed.

## Outstanding research questions

- Was this Claude subscription usage, Claude Console API billing, a cloud-hosted provider, or another account mode?
- Do billing records substantiate the STREAM-001 `$100`, `$500` auto-reload, and `$10,000` limit claims and STREAM-002's `$1,000` top-up / `$170` spend figure? What account mode and period do they refer to?
- Which provider data is available at session granularity, with what latency and accuracy?
- Can the target client expose events reliably, and what is already covered by `/usage`, OpenTelemetry, provider reports, spend limits, `--max-budget-usd`, or an LLM gateway?
- What does “kill switch” mean operationally? A process/gateway can block future requests under some configurations, but in-flight requests, subagents, estimates, subscription usage, and provider differences require testing.

## Additional report-only evidence — STREAM-002

- **Observation:** OBS-207 reports a spend-limit question (`08:28`), a `$1,000` top-up (`20:38`), a `$100` credit remark (`21:16`), and a `$170` spend check (`44:38`). The Part 3 report reuses source ID `OPP-02`.
- **STREAM-002 proposal and estimates (Gemini):** External AI Spend Monitor & Kill-Switch tray/overlay, with an optional OBS widget, usage polling, hard alerts, or auto-pause. Intended users: xQc, Victor, API-credit users. Gemini labels it CONFIRMED; estimates High impact, Medium complexity, repeated. These remain hypotheses; polling/auto-pause capability and billing accuracy were not tested.
- **Evidence status:** Report-only; the report says the `$170` figure was checked off-screen or briefly shown outside the sampled frames. No invoice, billing dashboard, provider mode, or per-model/subagent breakdown was independently checked. Do not treat these numbers as verified charges.
- **Cross-stream note:** The second report is another account from the same creator, not market validation. See [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Additional report-only evidence — STREAM-003

- **Observation:** OBS-301 reports Settings → Usage balances of `$877.26` at `02:33` and `$617.53` at `16:17` (a report-supplied difference of `$259.73`), remarks about Fast mode and per-minute cost, a wrong-card statement at `02:50`, and a further `$1,000` credit pack at `52:22`. The STREAM-003 Part 3 row reuses OPP-02.
- **Evidence coverage:** Only the balance moments at `02:33` and `16:17` overlap stated sample windows. The `$1,000` event and other cited anchors are outside those windows. No billing record, account mode, payment method, or invoice was independently checked.
- **STREAM-003 proposal and estimates (Gemini):** AI Spend Monitor & Circuit Breaker showing active billing profile, `$/min`, and auto-pause thresholds; Part 3 says High impact / Medium complexity. These remain unvalidated. The observed Usage panel does not establish that no cost visibility exists elsewhere in the client/account.
- **Cross-stream note:** Three reports from one creator do not prove a universal pain point or market demand. See [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Additional report-only evidence — STREAM-004

- **Observation:** OBS-404 reports a `Claude Usage` widget showing `Extra Spend: $1,783.23` at `22:21`, `$2,533` at `52:10`, and `$2,583` at `53:10`; it also reports Fast mode auto-disabling at `54:31`. Part 1 separately says `Settings → Usage` showed `$788.57` remaining in the `22:13`–`22:46` window, while OBS-404 places the `$1,783.23` `Extra Spend` widget reading at `22:21`. The report does not establish exact simultaneity or explain how the remaining-balance figure relates to the `Extra Spend` total. The two Extra Spend snapshots differ by `$799.77` arithmetically if comparable, while OBS-404 refers to `$800`; no billing equivalence is established. The STREAM-004 Part 3 row reuses OPP-02 and Part 4 describes this as validating demand for attribution and controls.
- **Evidence status:** The report claims the widget was visible in two sampled visual windows; the Fast-mode statement is audio per the report. No account mode, invoice, charge, billing period, spend interval, relationship between the two displayed values, per-agent attribution, or stop-control behavior was independently checked. The report labels OBS-404 and its Part 3 row `OBSERVED`; Part 4's “validated demand” language is not established by the report alone.
- **STREAM-004 proposal and estimates (Gemini):** Per-session cost attribution, `$/min` projections, delta alerts, and a circuit breaker / automatic pause. Impact `High`, complexity `Medium`; frequency `Repeated` across `#1`–`#4` per Gemini. These are unvalidated estimates and proposals, not demonstrated billing controls.
- **Cross-stream note:** Four reports from one creator are not market validation. The displayed total does not establish billed charges or the amount any individual agent used. See [STREAM-004 review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).

## Additional report-only evidence — STREAM-005

- **Observation:** OBS-504 reports a model-routing concern at `28:48`, `Total Spend` widget readings of `$2,693` at `13:36`, `$2,949` at `28:36`, `$3,020` at `30:22`, and `$3,112` at `31:06`, plus a `Settings → Usage` value of `$23.29 remaining` at `30:22`. A `30:44` toast is reported as saying Fast mode is off and Blender hangar/plaza props failed until the monthly limit is raised and Fast mode is turned back on. Part 3 reuses OPP-02 and attributes the `#5:30:22–31:06` readings to a `+$92` change in 44 seconds. Its composite row also mentions a wrong card, but OBS-504 supplies no matching #5 wrong-card observation; do not attribute that detail to STREAM-005.
- **Source classification / estimates (Gemini):** `CONFIRMED`; impact `High`, complexity `Medium`, frequency `Repeated` across `#1`–`#5`. These are report-level labels/estimates, not validated metrics.
- **Evidence status:** Report-only; no source video, transcript, billing record, account mode, or model configuration was independently checked. The $92 difference is arithmetic on the report's displayed values only if comparable; the relation between the `Total Spend` widget and `$23.29 remaining` is not established. The report does not establish that either widget reading is a charge, what billing period/account they represent, or the final invoice total.
- **Distinct proposed controls:** OBS-504 combines (1) model-tier policy for coordinator/workers and (2) a queue/checkpoint mechanism for failed jobs. These are separate proposed controls bundled under the source's existing OPP-02 ID. The report names “fable” / Fable / Opus but does not verify models, prices, or tier hierarchy. The toast reports failed tasks; Part 5 says whether they resumed cleanly is `UNKNOWN`. Do not treat Part 4's “aborted” wording or the proposed retry queue as a verified job outcome.
- **Frequency / market note:** The Part 3 row claims repeated cost/model issues across `#1`–`#5`. This is a same-creator report series, not independent market validation. The specific #5 model-routing and failure claims are not a verified recurrence count.
- See the [STREAM-005 opportunity mapping](../../streams/STREAM-005-roblox-vibe-coding-5/opportunities.md) and [desk review](../../streams/STREAM-005-roblox-vibe-coding-5/analysis-review.md).

## Additional report-only evidence — STREAM-006

- **Video 6 / OBS-608:** The report lists `Total Spend` widget readings of `$3,509` (`12:42`), `$3,578` (`25:12`), `$3,584` (`26:02`), `$3,618` (`31:40`), `$3,628` (`33:03`), and `$3,642` (`34:10`). Part 2 OBS-608 lists `25:50`–`26:02` and `31:23`–`34:10`; the report's Part 1 visual windows also include `12:42`–`13:45` and `25:12`–`26:15`. Part 3 OPP-02 highlights `#6:34:10`. Preserve these source ranges; no billing period or relation to charges is established.
- **Video 7 / OBS-707:** The report lists `Total Spend` widget readings of `$4,713` (`15:25`), `$4,771` (`19:17`), `$4,805` (`21:25`), and `$4,887` (`25:00`). It separately mentions an OpenAI/Codex subscription and a spoken `$500+` credit reload/top-up at `24:25`; their relationship and amounts are not established. The attachment says no OpenAI billing screenshot was captured; no invoice, account context, provider balance, or cross-provider total was checked.
- **Source classifications / estimates (Gemini):** OBS-608 is `OBSERVED`; OBS-707 and the Part 3 OPP-02 row are `CONFIRMED`. Part 3 proposes a multi-provider monitor, labels impact High and complexity Medium, and claims recurrence across `#1`–`#7`. Keep the source-label difference. The `Total Spend` strings are widget readings as reported, not verified charges; the spoken OpenAI reload and subscription statements are not assumed to be comparable to them.
- **Evidence status:** Report-only; the cited intervals are within claimed visual windows but no source frame, usage panel, provider account, or billing record was independently examined. The report's Part 4 “validated” wording is not validation. Same-creator recurrence is not market validation.
- **Related candidate:** OPP-701's task-bus proposal includes a unified-billing phrase, but billing visibility is tracked here under OPP-02; the task-routing problem remains distinct.
- See the [STREAM-006 opportunity mapping](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/opportunities.md) and [desk review](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Spoken spend statements are not verified invoices or usage records. Existing provider controls and feasibility require further investigation. |
| 2026-12-18 | Added report-only evidence; status unchanged | Added STREAM-006 OBS-608 / OBS-707 and source Part 3 references to the existing record. The amounts remain widget/spoken report claims; billing, account context, and provider comparison are unverified. |


## Additional report-only evidence — STREAM-007

STREAM-007 report-only: OBS-806/OBS-909 report visual usage-overlay values and multi-provider/asset-credit context. Amounts are not verified charges; see STREAM-007 findings. Status remains DISCOVERED / UNVALIDATED.

[STREAM-007 findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md).

## STREAM-008 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md), report Part 2 OBS-1009 (Video 10, visual overlay sampled at `14:35`, `24:26`, `28:03`, `39:17`). The overlay reads `$8,703.74` / `$8,708`, with itemised `Claude: $8,231.74` and `ChatGPT: $532.00`. The report's own headline-vs-component difference (`$60`) is recorded as unreconciled (see [analysis review T-13](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/analysis-review.md)).
- **Part 3 references without an observation block:** `#11: 33:07`.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Overlay values are unverified displays, not charges.

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-02`, which cites `#12: 33:32` and `#12: 49:31`. There is **no Video 12 observation block** for this record.
- `33:32` is the start of the report's second visual window (`33:32`–`35:00`, 0.08 fps). Part 1 records an `AI Stats` overlay reading `$8,249` / `Claude 100%` / `ChatGPT 62%` in that window.
- `49:31` is the timestamp of the Thariq X-post screenshot in OBS-1206. No observation reports an overlay reading there (desk review T-12).
- Part 5 notes that the `#12` total (`$8,249`) is **lower** than the `#10`/`#11` total (`$8,708`) while the ChatGPT percentage is higher, and offers billing-window or manual-edit explanations. Unreconciled; all values are overlay displays, not charges.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-010 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1301 at `00:00`–`00:08`, `11:30`–`11:48`, `02:20:15`–`02:20:35` (audio), and OBS-1401 at `02:00`–`03:20` (Video 14; `02:00`–`02:21` is transcript-only under the report's coverage plan).
- OBS-1301 reports a spend-notification policy (`Silent` / `Digest` / `Warn` / `Hard-Stop`); OBS-1401 reports a Kling credit error and `10s 480p = 20 credits`, `45s 1080p = 450 credits`, `470 credits total`. These are report claims, not invoices or verified USD prices.
- Part 3's consolidated OPP-02 row cites `#13: 00:00` and `#14: 02:22–03:20` and repeats the `$8,708+` / credit framing. The actual cumulative total and provider/account context remain unknown (Part 5).
- **Estimate discrepancy retained:** OBS-1301 is `Medium` impact / `Low` complexity, while the consolidated OPP-02 row is `High` / `Medium`.
- **Related new records:** [OPP-1401](OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md) and [OPP-1402](OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md). These are related cost/workflow candidates, not merged.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only; no billing or footage verification.
