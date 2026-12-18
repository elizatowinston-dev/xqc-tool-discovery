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
- Do billing records substantiate the reported `$100`, `$500` auto-reload, and `$10,000` limit, and what periods do they refer to?
- Which provider data is available at session granularity, with what latency and accuracy?
- Can the target client expose events reliably, and what is already covered by `/usage`, OpenTelemetry, provider reports, spend limits, `--max-budget-usd`, or an LLM gateway?
- What does “kill switch” mean operationally? A process/gateway can block future requests under some configurations, but in-flight requests, subagents, estimates, subscription usage, and provider differences require testing.

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Spoken spend statements are not verified invoices or usage records. Existing provider controls and feasibility require further investigation. |
