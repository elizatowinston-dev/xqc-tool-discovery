# OPP-02 — AI session cost visibility and controls

- **Opportunity ID:** OPP-02 (source-assigned ID; preserved)
- **Original observation:** OBS-02
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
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

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Spoken spend statements are not verified invoices or usage records. Existing provider controls and feasibility require further investigation. |
