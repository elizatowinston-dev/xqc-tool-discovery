# OP-004 — Post-playtest audio & pause-state QA checklist

- **Opportunity ID:** OP-004 (repository-assigned; not source-issued)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1107 (Video 11, `41:40`; the report gives no Part 3 source ID)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated. In this stream: one timestamp (`41:40`).
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-303](OPP-303-playtest-and-multiplayer-smoke-tests.md) (playtest smoke tests; related, not merged), [OPP-202](OPP-202-playtest-safe-ai-edits.md) (playtest-safe edits; related).

## Problem description

After the first UE5 playtest, the agent reports two runtime defects itself: `"Dialogue keeps playing when paused, and the volume stays low after the door. I'm fixing both without interrupting your screen."` The report treats this as a positive QA pattern, but also says that most game-development agents lack a standard post-playtest audio and pause-state checklist.

The defects are the agent's own report. They are not verified. The claim about other agents is not supported by the report.

## Person affected

Game developers who use AI agents to build and test game levels. Only one session is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `41:40` | Agent self-review after playtest | Visual (window `39:31`–`41:40`) | [OBS-1107](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1107) |

## Frequency

Gemini: Repeated. This is one timestamp in one session.

## Impact

Gemini estimates Medium. Consequence described: audio and pause-state bugs that persist until found by a playtest. Not measured.

## Complexity

Gemini estimates Low. Dependencies: a checklist and access to the game's audio and pause state. Not assessed.

## Existing alternatives investigated

Not investigated. Existing playtest checklists and audio test tools were not checked.

## Proposed solution (Gemini; unvalidated)

A reusable game audio and state QA checklist, covering pause-menu audio muting, zone-transition volume and reverb reset, and subtitle sync. The report suggests bundling it with OPP-604 or UE5 automation scripts. OPP-604 is mapped to [OP-001](OP-001-cross-session-prompt-aliases.md) in the repository.

## Implementation category

Workflow or checklist (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `41:40` against source. Reproduce the two reported defects. Check whether existing playtest tooling covers pause audio.
- **Results:** Not performed.

## Unresolved questions

- Were the two defects real and fixed?
- Do other AI-assisted game projects lack this check? The report does not establish it.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Repository-assigned from STREAM-008 OBS-1107 (no Part 3 source ID). No footage or game verification. |
