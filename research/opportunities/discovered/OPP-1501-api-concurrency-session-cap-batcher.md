# OPP-1501 — API concurrency and session-cap batcher

- **Status:** DISCOVERED / UNVALIDATED
- **Source:** [STREAM-011, OBS-1506](../../streams/STREAM-011-video-15/findings.md), 00:29:35–00:30:12. This is a Gemini report claim, not independent source verification.
- **Gemini classification:** See the original observation; classifications and severity/complexity estimates are not independently assessed.

## Evidence and interpretation

The report describes a 20-entry alert while 36 SFX assets were requested.

Provider cap type, missing outputs and truncation are not established; inspect the actual error and output manifest.

## Candidate

A configurable queue, retry policy and output-manifest check. This is a hypothesis, not a selected solution or development commitment. Potential users and frequency remain unvalidated.

## Related records and duplicate check

Related: [OPP-1206](OPP-1206-sequential-style-variant-batch-runner.md) sequential batch runner; [OPP-02](OPP-02-ai-session-cost-monitor.md) cost monitor. Existing records were searched; these are related scopes, not conclusively duplicates. Compare actual problem boundaries and existing tools before any decision. No external market or technical review was performed.

## Open questions / validation needed

Recheck the cited video and actual artifacts, establish scope and root cause, investigate existing solutions and feasibility, and determine whether the need is distinct and recurring. See the stream's [desk audit](../../streams/STREAM-011-video-15/analysis-review.md).

## Decision history

2026-12-19 — DISCOVERED / UNVALIDATED; imported as a source-issued candidate, no approval or ranking.
