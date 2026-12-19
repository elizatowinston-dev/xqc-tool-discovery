# OP-005 — Viewer suggestion intake & triage

- **Opportunity ID:** OP-005 (repository-assigned; not source-issued)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1007 (Video 10, `34:20`–`34:50`; the report gives no Part 3 source ID)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report label; desk review considers OBSERVED more accurate because only the workflow, not a failure, is shown)
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Low–Medium
- **Frequency (Gemini):** Repeated (`#10`, `#11`). In this stream: `34:20`–`34:50`, plus the playtest of viewer suggestions at `40:00`–`41:11`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-12](OPP-12-stream-chat-suggestion-filter.md) (STREAM-001; filtering conflicting chat advice; possible overlap, not merged), [OP-001](OP-001-cross-session-prompt-aliases.md) (aliases; distinct), [OPP-804](OPP-804-voice-alias-phonetic-dictionary.md) (voice aliases; distinct).

## Problem description

The report says the streamer uses a "heckler alert" convention to separate viewer suggestions from his own director prompts. Examples named in the report include a pencil ballista, a meatball spoon catapult, a toaster DoT, and an ice maker AoE slow. The report says these were built and playtested by `40:00`–`41:11`.

The report infers that live-coding streamers have no structured way to turn chat suggestions into rated specifications. The convention itself is observed. A failure of intake is not demonstrated in this stream.

## Person affected

Live-coding streamers who build from viewer suggestions. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `34:20`–`34:50`; playtest `40:00`–`41:11` | Heckler-alert convention; viewer suggestions built | Audio; playtest partly visual (`39:02`–`41:11`) | [OBS-1007](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1007) |

## Frequency

Gemini: Repeated (`#10`, `#11`). In this stream: one convention, one playtest sequence.

## Impact

Gemini estimates Medium. Consequence described: time spent sorting suggestions by hand. Not measured.

## Complexity

Gemini estimates Low–Medium. The proposal is a chat listener with approve or reject controls and JSON output. Feasibility, platform terms, and moderation not assessed.

## Existing alternatives investigated

Not investigated. Existing chat-bot and overlay tools for streamers were not checked.

## Proposed solution (Gemini; unvalidated)

A chat idea triage bot or overlay: a Twitch or Kick listener captures tagged suggestions, de-duplicates them, and lets the streamer approve or reject each one with a hotkey into JSON specifications.

## Implementation category

Web application with platform integration (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `34:20`–`34:50` and `40:00`–`41:11` against source. Compare the current manual workflow with any tools that already exist. Check platform terms before any listener is proposed.
- **Results:** Not performed.

## Unresolved questions

- Is the problem distinct from OPP-12, which concerns conflicting technical advice?
- Did the manual sorting cause delay, errors, or lost suggestions? The report does not show it.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Repository-assigned from STREAM-008 OBS-1007 (no Part 3 source ID). No footage or platform verification. |
