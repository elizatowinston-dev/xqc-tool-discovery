# OPP-1603 — CCTV capture performance profiler

- **Status:** DISCOVERED / UNVALIDATED
- **Source:** [STREAM-012, OBS-1608](../../streams/STREAM-012-video-16/findings.md), 00:52:00–00:53:35. This is a Gemini report claim, not independent source verification.
- **Gemini classification:** See the original observation; classifications and severity/complexity estimates are not independently assessed.

## Evidence and interpretation

The report quotes lag after a CCTV update.

The SceneCapture2D/RenderTarget mechanism and causal attribution are speculative without profiler telemetry.

## Candidate

Profile camera capture cost and suggest conditional update or culling settings if supported by measurement. This is a hypothesis, not a selected solution or development commitment. Potential users and frequency remain unvalidated.

## Related records and duplicate check

Related: [OPP-304](OPP-304-studio-performance-biome-validator.md) performance checks; [OPP-601](OPP-601-local-resource-governor.md) resource governor. Existing records were searched; these are related scopes, not conclusively duplicates. Compare actual problem boundaries and existing tools before any decision. No external market or technical review was performed.

## Open questions / validation needed

Recheck the cited video and actual artifacts, establish scope and root cause, investigate existing solutions and feasibility, and determine whether the need is distinct and recurring. See the stream's [desk audit](../../streams/STREAM-012-video-16/analysis-review.md).

## Decision history

2026-12-19 — DISCOVERED / UNVALIDATED; imported as a source-issued candidate, no approval or ranking.
