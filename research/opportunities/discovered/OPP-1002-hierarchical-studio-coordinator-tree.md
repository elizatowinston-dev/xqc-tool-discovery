# OPP-1002 — Hierarchical studio coordinator tree & work-stealing queue

- **Opportunity ID:** OPP-1002 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1003 (Video 10); OBS-1102 (Video 11). Part 2 also proposes OBS-1102 as an extension of OPP-701.
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium–High
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Repeated (`#6`, `#10`, `#11`). In this stream: `#10` `13:40`, `20:10`–`21:20`; `#11` `21:55`, `24:20`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-302](OPP-302-multi-agent-session-router.md) (wrong-chat ownership; distinct), [OPP-10](OPP-10-spatial-agent-dashboard.md) (agent spatial status), [OPP-701](OPP-701-multi-provider-agent-task-bus.md) (task bus; Part 2 proposes the work-stealing element here), [OPP-901](OPP-901-live-agent-wall-telemetry-dashboard.md). Related only; not merged.

## Problem description

The report says a flat chat sidebar does not show a coordinator → department → worker hierarchy, so the user loses track of which chat owns which project (`13:35`–`14:05`, `19:20`–`21:20`). It also says finished workers are not reassigned to other work, and one slow worker blocks the studio (`21:55`–`24:40`).

The two problems are different. Hierarchy visibility is a UI question. Idle workers and straggler blocking are scheduling questions. The report bundles them, and this record keeps them together because the report defines one ID.

## Person affected

The reporting user (xQc) in one multi-agent session. Other users are not assessed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `13:40`–`14:00`, `20:10`–`21:20` | Escalation word; request for a hierarchical "coordinator" chat | Audio | [OBS-1003](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1003) |
| STREAM-008 · Video 11 | `21:55`–`22:15`, `24:20`–`24:40` | Idle workers; straggler blocks the studio | Audio | [OBS-1102](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1102) |

## Frequency

Gemini: Repeated (`#6`, `#10`, `#11`). The `#6` reference is not supported by a STREAM-008 timestamp. Existing STREAM-006 records contain no `coordinator`, `hive`, or `zerg` text, so the `#6` claim is unchecked.

## Impact

Gemini estimates Medium–High. Affected users are multi-agent users. Consequence described: lost track of agent ownership, and idle capacity while a task is blocked. Not measured.

## Complexity

Gemini estimates Medium. Dependencies: agent state and ownership data from each tool. Not assessed.

## Existing alternatives investigated

Not investigated. Current chat-list grouping and subagent display features in desktop tools were not checked.

## Proposed solution (Gemini; unvalidated)

Hierarchical coordinator tree UI (local dashboard or IDE sidebar grouping agents as `HQ Coordinator → Department → Worker`, with active counts and escalation macros). Work-stealing queue with straggler timeout and re-dispatch.

## Implementation category

Desktop or web dashboard feature, plus scheduling logic (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `13:35`–`21:20` and `21:55`–`24:40` against source. Resolve the OBS-1102 mapping (OPP-1002 or OPP-701). Test the current tools' grouping and reassignment behaviour.
- **Results:** Not performed.

## Unresolved questions

- Is the hierarchy problem distinct from ownership confusion already recorded under OPP-302?
- Did idle workers exist in the sense of the report, and were they available for reassignment?
- Which parts of the proposal (UI grouping vs. queue) would be separately validated?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1003, OBS-1102). No footage or product verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 composite row `OPP-701` + `OPP-1002`, citing `#11: 24:22`.
- The new Video 11 window `23:57`–`25:12` (0.08 fps) is reported to show a `Context automatically compacted` banner at `24:22`–`24:47` immediately before a straggler delay. STREAM-008's Part 3 cited `#11: 24:20` for the same claim (2 s difference; desk review T-10). Neither report contains a Video 11 observation block for it.
- `#12: 02:13` from the same composite row is recorded against [OPP-701](OPP-701-multi-provider-agent-task-bus.md) and has no observation timestamp (T-11).
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only; no frame was reviewed here.
