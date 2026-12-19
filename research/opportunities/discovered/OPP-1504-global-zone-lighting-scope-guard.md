# OPP-1504 — Global versus zone lighting scope guard

- **Status:** DISCOVERED / UNVALIDATED
- **Source:** [STREAM-011, OBS-1504](../../streams/STREAM-011-video-15/findings.md), 00:13:54–00:14:05, 00:29:35, 00:30:10–00:30:25. This is a Gemini report claim, not independent source verification.
- **Gemini classification:** See the original observation; classifications and severity/complexity estimates are not independently assessed.

## Evidence and interpretation

The report quotes lighting at 30% everywhere after a request for a darker basement.

The actor, causal chain, intended scope and exact global changes are unverified; 00:29:35 is outside the observation header.

## Candidate

Warn when proposed global lighting changes appear inconsistent with a requested zone. This is a hypothesis, not a selected solution or development commitment. Potential users and frequency remain unvalidated.

## Related records and duplicate check

Related: [OPP-205](OPP-205-lighting-atmosphere-presets.md) lighting presets; [OPP-09](OPP-09-roblox-scene-quality-checks.md) scene checks; [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) asset pinning. Existing records were searched; these are related scopes, not conclusively duplicates. Compare actual problem boundaries and existing tools before any decision. No external market or technical review was performed.

## Open questions / validation needed

Recheck the cited video and actual artifacts, establish scope and root cause, investigate existing solutions and feasibility, and determine whether the need is distinct and recurring. See the stream's [desk audit](../../streams/STREAM-011-video-15/analysis-review.md).

## Decision history

2026-12-19 — DISCOVERED / UNVALIDATED; imported as a source-issued candidate, no approval or ranking.
