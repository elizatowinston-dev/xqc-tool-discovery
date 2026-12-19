# OPP-10 — Spatial status for parallel agents

- **Opportunity ID:** OPP-10 (source-assigned ID; preserved)
- **Original observation:** OBS-10
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** INFERRED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** High

## Problem

The report says a sidebar showed 19 agents building named lots and 62 finished. It then infers that xQc could not see spatial ownership, pause an individual agent, or isolate/roll back its output. A count/list of agents does not establish that those controls or other visualizations were absent, or that xQc needed them.

## Intended users (Gemini proposal)

Power users and development teams.

## Evidence timestamps and source

- **Part 2 observation:** `01:01:02`–`01:02:35` (visual + audio, per Gemini).
- **Part 3 register:** `01:01:02`–`01:02:35`.
- **Evidence status:** The sidebar content is a report-level visual claim within a listed inspection window; “cannot visualize,” “pause,” and “rollback” are inferred absence-of-feature claims.

## Proposed solution (Gemini; not validated)

Local web dashboard synced with MCP logs, showing 2D lot ownership/progress, token spend, and per-lot rollback/revert.

## Existing solutions investigated

No targeted review of Claude Code subagent controls, Roblox MCP logs, spatial-agent interfaces, or rollback mechanisms was completed. The report's sidebar is not a full feature audit. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- What agent interface and subagent controls were available in the exact session?
- Did agents actually overwrite adjacent geometry or lose work, or is that a hypothetical risk?
- Can agent tasks be reliably mapped to world regions and write sets from available logs/tool calls?
- What existing dashboards or orchestration tools provide per-agent cancel/rollback controls?
- Do teams have this problem often enough to justify a spatial UI, and what permission boundary would allow rollback safely?

## Related opportunity — STREAM-003

New OPP-302 concerns reported prompt misrouting, session naming, and ownership confusion in a multi-chat desktop UI. It is related to agent/session visibility but distinct from OPP-10's proposed spatial status, control, and rollback view. The STREAM-003 source was not checked; do not assume the UI lacks existing controls. See [OPP-302](OPP-302-multi-agent-session-router.md) and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Related opportunity — STREAM-002

New STREAM-002 record OPP-201 concerns coordinating concurrent sessions with possible write locks. That is related to agent visibility/control but distinct from a spatial status dashboard; the report does not establish that either capability is absent. Keep both records separate pending evidence review. See [OPP-201](OPP-201-mcp-session-lock-coordinator.md) and [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Retained as an explicitly inferred opportunity; absence of controls and user demand are not established. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1001](OPP-1001-unified-agent-heartbeat-context-budget.md) (status and context budget panel; [STREAM-008 OBS-1002](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1002)) and [OPP-1002](OPP-1002-hierarchical-studio-coordinator-tree.md) (hierarchy tree; [STREAM-008 OBS-1003](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1003)). Not merged.
