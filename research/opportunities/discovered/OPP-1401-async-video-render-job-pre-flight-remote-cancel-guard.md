# OPP-1401 — Async video/render job pre-flight & remote-cancel guard

- **Opportunity ID:** OPP-1401 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1401
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 14 `de6EZdLnBkU`
- **Supporting observations:** OBS-1402 (Video 14)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** High
- **Recurrence estimate (Gemini):** Repeated; no second instance is detailed in this report
- **Initial complexity estimate (Gemini):** Low (Part 2/Part 3; desk review questions this across providers)
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-02](OPP-02-ai-session-cost-monitor.md) (spend/credit visibility), [OPP-1402](OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) (shot-level AI-video workflow; related, not merged)

## Problem description

The report says the agent used older `Kling 4.0` instead of `4.5`; after xQc orders *"stop whatever you're doing"*, Codex reports that four jobs were already submitted remotely and consumed `1,680` credits. Gemini infers missing model-version/cost confirmation and remote-cancellation controls, including the proposed gate *"Confirm 4 × Kling 4.0 = 1,680 credits?"*.

The quoted agent response is a verification lead, not proof of final job state, actual credit consumption, a failed cancellation request, or a refund.

## Person affected

xQc and the reported Codex agent; AI video/render developers are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 14 | `22:40`–`25:00` (visual + audio); stop order `23:00`; agent response `23:20`–`25:00` | Codex reportedly says: *"Stopped all active work. The four Kling 4.0 video jobs were already submitted and may continue rendering remotely. They consumed 1,680 credits."* | Claimed sampled visual + audio within `22:40`–`25:00` at `0.05` fps; no independent job-system/account inspection | [OBS-1402](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1402) |
| STREAM-010 · Part 3 | `#14: 22:40–25:00` (report says “visual verified!”) | Consolidated OPP-1401 row | Report claim only; “visual verified” is not independent verification | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`, but this observation supplies one detailed remote-job episode and no second timestamped instance. Part 5 leaves the jobs' final outcome unknown.

## Impact

Gemini estimates **High**. The report implies avoidable credit cost and wrong-model work, but no invoice, completed render, refund, or measured loss is supplied.

## Complexity

Gemini estimates **Low**. Provider-specific asynchronous job APIs, model/config confirmation, USD pricing, cancellation semantics, and in-flight job tracking may make a reliable guard substantially more complex than a simple confirmation dialog.

## Existing solutions investigated

Not investigated externally. The report mentions Kling's generation UI and leaves possible completion/failure/manual refund on its web dashboard unresolved. Manual stop orders and OPP-02 spend monitoring are related workarounds, but no provider cancellation API, dashboard, or other alternative was practically tested.

## Proposed solution

**Async Video/Render Job Pre-Flight & Remote-Cancel Guard** (Gemini proposal): require confirmation showing exact model version, resolution, duration, and USD cost before remote API calls; track returned `job_id`s and support real remote cancellation.

## Implementation category

Local daemon / CLI or tool (Part 4 proposal; no implementation approved).

## Preliminary assessment

The quoted message makes this a concrete lead for source and provider verification. It does not establish that cancellation failed or that the proposed guard is feasible across providers. The report's Low complexity and Repeated labels are not independently supported.

## Unresolved questions

- Did the four jobs complete, fail, continue, or get refunded? What do provider records show?
- Was the model actually `Kling 4.0` rather than `4.5`, and what exact configuration was submitted?
- Did `1,680` credits represent actual consumption, an estimate, or another account display?
- Which providers expose job IDs, status, cancellation, and refunds, and what are their semantics?
- Is the problem recurring beyond this episode, and what existing confirmation/cancellation tools suffice?

## Validation requirements

- Re-check `22:40`–`25:00` at source and preserve the quoted response separately from any account evidence.
- Inspect provider documentation and a safe test account for model/config confirmation, job IDs, cancellation, and refunds.
- Reconcile any credit figures with provider invoices; do not treat the quote as a bill.
- Test a non-destructive async-job scenario before assessing feasibility or complexity; compare OPP-02 and OPP-1402.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1402 and Part 3 OPP-1401. Job outcome, cost, cancellation behaviour, and feasibility remain unverified. |
