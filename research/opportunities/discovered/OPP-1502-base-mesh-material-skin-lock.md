# OPP-1502 — Base-mesh versus material-skin lock

- **Status:** DISCOVERED / UNVALIDATED
- **Source:** [STREAM-011, OBS-1507](../../streams/STREAM-011-video-15/findings.md), 00:32:20–00:32:55, 00:37:30. This is a Gemini report claim, not independent source verification.
- **Gemini classification:** See the original observation; classifications and severity/complexity estimates are not independently assessed.

## Evidence and interpretation

The report says requested material variants appeared as different duck geometries.

Different silhouettes do not establish the change history, intent or resource cost; vertex counts alone cannot prove mesh identity.

## Candidate

Explicit geometry constraints and a mesh change comparison for material-only requests. This is a hypothesis, not a selected solution or development commitment. Potential users and frequency remain unvalidated.

## Related records and duplicate check

Related: [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) asset pinning; [OP-007](OP-007-model-version-gallery-and-rollback.md) model versions. Existing records were searched; these are related scopes, not conclusively duplicates. Compare actual problem boundaries and existing tools before any decision. No external market or technical review was performed.

## Open questions / validation needed

Recheck the cited video and actual artifacts, establish scope and root cause, investigate existing solutions and feasibility, and determine whether the need is distinct and recurring. See the stream's [desk audit](../../streams/STREAM-011-video-15/analysis-review.md).

## Decision history

2026-12-19 — DISCOVERED / UNVALIDATED; imported as a source-issued candidate, no approval or ranking.
