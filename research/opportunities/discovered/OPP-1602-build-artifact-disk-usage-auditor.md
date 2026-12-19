# OPP-1602 — Build-artifact disk-usage auditor

- **Status:** DISCOVERED / UNVALIDATED
- **Source:** [STREAM-012, OBS-1606](../../streams/STREAM-012-video-16/findings.md), 00:42:55–00:44:30. This is a Gemini report claim, not independent source verification.
- **Gemini classification:** See the original observation; classifications and severity/complexity estimates are not independently assessed.

## Evidence and interpretation

The report quotes 6 GB free on a 2 TB drive and a request to use another SSD.

The disk breakdown is not shown; build artifacts are a hypothesis, not the established cause. Deletion or moving files could lose data.

## Candidate

Inspect storage use and warn about low space; consider safe, reversible relocation only after explicit confirmation. This is a hypothesis, not a selected solution or development commitment. Potential users and frequency remain unvalidated.

## Related records and duplicate check

Related: [OPP-601](OPP-601-local-resource-governor.md) resource governor; [OP-007](OP-007-model-version-gallery-and-rollback.md) model versions. Existing records were searched; these are related scopes, not conclusively duplicates. Compare actual problem boundaries and existing tools before any decision. No external market or technical review was performed.

## Open questions / validation needed

Recheck the cited video and actual artifacts, establish scope and root cause, investigate existing solutions and feasibility, and determine whether the need is distinct and recurring. See the stream's [desk audit](../../streams/STREAM-012-video-16/analysis-review.md).

## Decision history

2026-12-19 — DISCOVERED / UNVALIDATED; imported as a source-issued candidate, no approval or ranking.
