# OPP-1702 — UE5 Draw-Call & Performance Target Auditor

- **Opportunity ID:** OPP-1702
- **Original opportunity ID:** OPP-1702
- **Source stream:** [STREAM-013](../../streams/STREAM-013-xqc-video-17/README.md)
- **Lifecycle status:** DISCOVERED
- **Classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related or duplicate opportunity IDs:** Potential relation to OPP-1301 engine-aware prompt reality-check; no equivalence established.

## Problem description

Report says draw calls were reduced from ~16,000 to ~10,000 and vague optimization requests/chat suggestions followed. Attribution of the draw-call causes is not established. This is a report claim, not independently verified.

## Person affected

As proposed by Gemini; affected population and broader need are unassessed.

## Evidence

| Source stream ID | Timestamp | Supporting observation | Evidence type / uncertainty | Source |
|---|---|---|---|---|
| STREAM-013 | 23:20–24:05; 26:50–27:45 | OBS-1706; see exact report text in [findings](../../streams/STREAM-013-xqc-video-17/findings.md) | OBSERVED; report-only; footage not checked | [Report](../../streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md) |

## Supporting observation IDs

OBS-1706.

## Frequency

Gemini reports recurrence in selected earlier videos for some candidates; those claims were not independently checked. Current-stream count/market recurrence: unknown.

## Impact

Gemini estimate: High. Not independently assessed.

## Complexity

Gemini estimate: Medium. Planning hypothesis only; feasibility not assessed.

## Proposed solution

Parse `stat unit` / RenderDoc data into ranked culprits and concrete tickets (proposal, untested).

## Implementation category

CLI or data/automation; category only, no implementation approved.

## Existing alternatives investigated

Not investigated for this import.

## Unresolved questions

Does the cited event occur as described? Is the proposed problem distinct and recurring? What current tools/workarounds exist? Is the proposed intervention technically feasible and safe?

## Validation requirements

Review exact source timestamps and context; independently confirm event and classification; define user/problem scope; investigate existing alternatives; test feasibility, risks, and demand with relevant users.

## Decision history

| Date (UTC) | Status or decision | Rationale |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from Gemini report; no source footage validation. |
