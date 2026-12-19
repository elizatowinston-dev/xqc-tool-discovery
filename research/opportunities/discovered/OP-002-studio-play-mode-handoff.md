# OP-002 — Studio Play Mode human/agent handoff

- **Opportunity ID:** OP-002 (repository-assigned; OBS-601 has no Part 3 row or source-issued ID. This is not the source ID OPP-601.)
- **Original observation:** OBS-601
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED (OBS-601); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** `Repeated`; three timestamp groups in one video are listed, without a count of distinct handoff failures or users.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-202 (applying AI edits while Play mode is active), OPP-303 (playtest coordination / multiple Studio copies), and OPP-201 (concurrent Studio-session write coordination). Similar Play-mode context, but their recorded problems differ; no merge is assumed.

## Problem description

The report says xQc was unsure whether an AI agent or the human should own Studio Play Mode, later had trouble exiting a car while agents were testing, and noted Studio remained in Play mode while cars were to be dropped. If accurate, this suggests ambiguity about handoff and control of one Studio viewport between human interaction and AI playtesting. It does not establish that the interface lacked an ownership indicator, that any edit or test failed, or that a lock/banner would solve the issue. The observation has no discrete Part 3 opportunity row; the repository assigns OP-002 to preserve the candidate without inventing a source `OPP-*` ID.

## Person affected

xQc in the reported workflow. The broader category of Roblox developers sharing a viewport with AI playtest agents is a hypothesis; no other users were assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-601: `02:30`–`03:15`, `10:40`–`10:52`, `34:45`–`35:25` (audio) | Report quotes uncertainty about who should test, difficulty getting out of a car while agents tested, and Studio remaining in Play mode as cars were to be dropped. | Audio/transcript claims per Gemini. All three ranges are outside the stated visual inspection windows; they fall within the report's claimed transcript interval, which was not independently verified. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels the uncertainty `Repeated` and supplies three separate timestamp groups. The report does not count distinct Play-mode transitions, identify the agent/client controls, or establish recurring demand beyond this one creator's session.

## Impact

Gemini estimates Medium. Confusing handoffs could interrupt a playtest or human interaction, but no lost work, collision, failed edit, delay, or user consequence was measured.

## Complexity

Gemini estimates Medium. A handoff/lock overlay or queue would need to identify the active owner, coordinate human input and agent actions, handle interruptions, and recover from stale states. No Studio/MCP capability or control boundary was tested.

## Existing solutions investigated

Not investigated for STREAM-006. OPP-202 documents a reported blocker when applying edits during Play mode; OPP-303 documents playtest scheduling and parallel Studio test workflows. Neither establishes whether a current Studio or agent UI already displays ownership or supports safe handoff for the event described here.

## Proposed solution (Gemini; not validated)

A Studio Control Banner / Lock Overlay indicating `AI QA` or `Human` ownership of Play Mode, with a queue/resume hook. This is a report proposal only; the right owner model and controls remain unknown.

## Implementation category

Studio plugin / client integration / workflow coordination (Gemini proposal); no application or implementation was created or approved.

## Validation notes

- **Plan / checks:** Review the exact transcript and video moments; identify the Studio/MCP/agent versions; observe who entered and exited Play mode; determine whether human and agent input conflicted; inspect existing ownership/status cues and playtest controls; separately compare OPP-202 and OPP-303.
- **Results:** No video, transcript, Studio session, UI state, tool call, or agent action was independently examined.

## Outstanding research questions

- Was a human and an agent trying to control the same Play-mode session at the same time?
- Did the user know who had control, or was the remark ordinary narration rather than a product failure?
- What current Studio/MCP indicators and actions are available for Play-mode ownership?
- Is this the same problem as OPP-202's edit blocker or OPP-303's playtest coordination, or a distinct human/agent handoff issue?
- Would a visible banner, explicit lock, queue, or simple verbal convention actually help?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Assigned repository ID OP-002 because OBS-601 has a distinct handoff description and proposal but no Part 3 ID. It remains cross-referenced with OPP-202 / OPP-303 pending evidence review; no source-issued ID was invented. |
