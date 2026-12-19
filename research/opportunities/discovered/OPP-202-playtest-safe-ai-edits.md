# OPP-202 — Playtest-safe application of AI edits

- **Opportunity ID:** OPP-202 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observations:** OBS-204, OBS-208 (desk-review mapping; Part 3 does not explicitly map all observations)
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-05 (checkpoint/playtest QA); OPP-206 (private test/collaborator workflow). Related workflow areas; no merge assumed.

## Problem

The report describes Claude asking xQc to stop Roblox Studio Play mode before it can apply changes, and separately says manual play interaction disrupted a run. This supports a reported edit-application blocker in one session if accurate. It does not establish that Studio MCP lacks a stop-playtest action, that the feature is broken for all users, or that a staging branch/automatic stop is the right solution.

## Intended users (Gemini proposal)

xQc and Roblox developers using AI-assisted Studio workflows.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `30:25`–`31:15` (OBS-208); `35:43`–`36:50` and quote at `36:50` (OBS-204); Part 3 anchors `31:06`, `36:50` | A reported message says Studio is in playtest and asks the user to stop it before changes can be applied; xQc reportedly says he bugged a run by playing manually. | OBS-208 is labelled visual + audio, but its last 9 seconds extend beyond the `30:16`–`31:06` visual window. OBS-204 is audio-only by report and outside the stated visual windows. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

Gemini labels the issue repeated. The report provides one explicit playtest blocker and one separate play-interaction remark; recurrence across users or sessions is unknown.

## Impact

The reported workflow may pause an edit/test cycle. No duration, lost work, or user impact was measured. Gemini's Medium impact is an initial estimate.

## Complexity

Gemini estimates Medium. Safe coordination between playtest state, queued edits, and apply/revert behavior would need version-specific tool/API testing; no prototype or Studio test was performed.

## Existing solutions investigated

STREAM-001's documentation review records that current Roblox Studio MCP documentation describes playtest controls and player navigation. It did not establish whether the exact client/version in this report exposed a reliable stop-playtest tool or whether it could stop an active session automatically. See [STREAM-001 analysis review](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md) and [Roblox Studio MCP documentation](https://create.roblox.com/docs/studio/mcp). No feature-market scan was performed.

## Proposed solution (Gemini; not validated)

Queue or stage AI edits, then safely stop/resume playtest or show a preview before applying. Gemini suggests a wrapper/hotkey or staging area; these are hypotheses, not validated requirements.

## Implementation category

Studio plugin, CLI/tool, or workflow integration (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Review the exact source event; check the current tool list/version for playtest-stop and edit-during-play behavior; test whether queued/staged edits solve the reported issue without losing test state; separate this from publishing/inviting a collaborator.
- **Results:** No source footage, MCP tool call, Studio session, or build was independently checked.

## Outstanding research questions

- Does the relevant Studio MCP version expose a reliable stop-playtest operation, and with what permissions?
- Was Studio actually in Play mode when the edit failed, and what happened after the prompt?
- Can edits be safely queued/applied without interrupting playtest or losing state?
- Is the desired workflow playtest interruption handling, human/agent edit isolation, or collaborator publishing?
- What existing Studio controls, plugins, and collaboration workflows already address this?

## Related report-only evidence — STREAM-003

- Part 3 pairs existing OPP-202 with new source ID OPP-303. OBS-307 says playtest could not be used while the island team was working on the forest (`49:40`–`50:15`), outside the stated visual windows.
- This is related playtest friction but may be work sequencing or shared-resource contention, not the STREAM-002 request to stop Play mode before applying edits. Do not count it as proof that the same MCP action is missing or merge OPP-303 into OPP-202.
- New OPP-303 also includes a separate multi-player plot/spawn smoke-test proposal from OBS-304. See [OPP-303](OPP-303-playtest-and-multiplayer-smoke-tests.md) and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Related report-only evidence — STREAM-004

- STREAM-004 Part 3 reuses OPP-303 for reported Studio Play-mode contention and a proposed queue/delta-sync runner; OBS-401 includes agents reportedly blaming one another for holding Play mode at `02:51` and copied Studio windows later in the report.
- This is related playtest/coordination friction but does not show that Studio failed to apply an edit while Play mode was active, which is the narrower OPP-202 claim. No missing stop-playtest control, queue, or lock was independently checked.
- Keep OPP-303 and OPP-202 separate pending validation; see [OPP-303](OPP-303-playtest-and-multiplayer-smoke-tests.md) and the [STREAM-004 review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-202. The report describes a blocker, but exact tool limits and a broader gap remain unverified. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OP-004](OP-004-post-playtest-audio-state-qa-checklist.md) (post-playtest audio and pause-state checks; [STREAM-008 OBS-1107](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1107)). Not merged.
