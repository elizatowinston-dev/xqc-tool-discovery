# OPP-1001 — Unified agent heartbeat & context budget panel

- **Opportunity ID:** OPP-1001 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1002 (report Part 2; Video 10)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low–Medium
- **Frequency (Gemini):** Repeated; in this stream, one session (`14:35`–`17:20`, Video 10).
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-10](OPP-10-spatial-agent-dashboard.md), [OPP-901](OPP-901-live-agent-wall-telemetry-dashboard.md), [OPP-08](OPP-08-context-and-handoff.md), [OPP-802](OPP-802-headless-cli-usage-visibility.md). Related only; not merged.

## Problem description

The report says that, in one desktop AI coding session, the Codex app printed `Command failed` errors while the screen looked static, so the user felt the agent had stalled. It contrasts this with the Claude desktop app's `Thinking...` indicator and a live context-window breakdown. The report also says a raised `max_subagents`-style limit did not apply until the session was restarted.

The report combines three problems: (1) ambiguous idle versus working state, (2) no live context-composition view, and (3) restart requirement for a configuration change. The desk review does not split them, because the report defines one ID.

## Person affected

The reporting user (xQc) during one session. Other users are not assessed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `14:35`–`16:27`, `16:50`–`17:20` | Codex errors; comparison with Claude's panel; subagent limit | Visual (0.08 fps) + audio; `16:50`–`17:20` transcript-only per report | [OBS-1002](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1002) |

## Frequency

Gemini: Repeated. Within this stream: one session only. Cross-stream recurrence is not established by the report.

## Impact

Gemini estimates High. The affected group is not defined. Consequence described: the user cannot tell whether the agent is working or stalled, and cannot see what consumes the context window. Not measured.

## Complexity

Gemini estimates Low–Medium. Dependencies: access to the vendors' own status and context data. Not assessed.

## Existing alternatives investigated

- Claude Code documents a `/context` command that shows a category breakdown of context usage, including system prompt, system tools, MCP tools, and memory files ([Claude Code docs](https://code.claude.com/docs/en/context-window)). This is the CLI, not the desktop app. The report's observed desktop panel was not tested.
- Codex desktop status, concurrency settings, and restart behaviour were **not investigated**.

## Proposed solution (Gemini; unvalidated)

Unified agent telemetry panel: live `thinking / running / stalled` indicator, token-budget bar across system, tools, MCP, and memory, and hot-reloadable concurrency limits.

## Implementation category

Desktop or IDE UI feature (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `14:35`–`17:20` against source. Test the current Codex and Claude desktop UIs for idle/working state, context breakdown, and whether a concurrency-limit change needs a restart. Check official documentation before asserting missing features.
- **Results:** Not performed.

## Unresolved questions

- Is the Codex "stalled" appearance a UI state or an actual stall? The report does not measure it.
- Does the Claude desktop app expose the same breakdown as Claude Code's `/context`?
- Is the restart requirement a bug, a documented behaviour, or a user-configuration error?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1002). No footage or product verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report OBS-1203, Video 12 `05:50`–`06:25` (audio only; transcript-only interval). Part 3 carries `#10: 14:35`–`17:20` forward from STREAM-008.
- The observation records xQc unable to open a chat that is not attached to a project (`"how do I open a chat that's standalone by itself?"`) and Lauren walking him through the project selector. The report proposes a `+ Standalone Chat` vs `+ Project Sub-Chat` toolbar affordance and labels impact Low / complexity Low.
- No visual verification: the interval is outside every visual window, and the project selector itself is not shown in a sampled frame.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-010 related-only mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1305 at `41:08`, `45:20`–`45:45` (audio) names OPP-1001 as a possible location for **Queued Feedback Mode (`Wait Until Checkpoint`)**.
- This is a solution reference for [OPP-701](OPP-701-multi-provider-agent-task-bus.md), not new evidence of idle-state ambiguity, context-budget visibility, or restart behaviour in this record. No equivalence is assumed.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1501 at 00:02:53–00:03:20; apparent draft loss; permanent loss not established.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
