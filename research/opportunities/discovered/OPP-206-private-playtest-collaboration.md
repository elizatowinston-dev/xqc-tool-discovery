# OPP-206 — Private playtest and collaborator publishing workflow

- **Opportunity ID:** OPP-206 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observation:** OBS-208
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Not stated
- **Initial impact (Gemini estimate):** Low
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-202 (playtest-safe edit application) and OPP-05 (checkpoint/playtest QA); sharing/publishing is distinct from editing during Play mode.

## Problem

The report says xQc wanted Victor to access a private build, had trouble locating Team Create/collaborator settings, and commented that published games do not update live. This is one reported collaboration workflow. It does not establish the state of Roblox's current publishing, permissions, Team Create, or private testing features, or a broad need for a one-click publisher.

## Intended users (Gemini proposal)

xQc, Victor, and small development teams.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `30:25`–`31:05` (Part 3); OBS-208 header `30:25`–`31:15` | xQc reportedly says he wants to publish privately for Victor, looks for Team Create/collaborator settings, and says a published game does not update in real time. | Audio/transcript claim; only `30:16`–`31:06` is in a stated visual sampling window. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

Not stated in Part 2 or the Part 3 row; no repeat count is assigned here.

## Impact

The report gives no measured delay, failed invitation, access incident, or impact on collaboration. Low impact is Gemini's initial estimate only.

## Complexity

Gemini estimates Medium. Publishing, access control, private testing, and live collaboration may be separate workflows; no integration requirements or permissions were assessed.

## Existing solutions investigated

No targeted review of current Team Create, collaborator access, private testing, or publishing tools was completed for this opportunity. Do not interpret the report's confusion as proof those features are absent or insufficient.

## Proposed solution (Gemini; not validated)

A one-click workflow for creating/publishing a private test build and inviting a tester, potentially linked with live collaboration. This is a proposal, not a validated implementation path.

## Implementation category

Workflow automation or CLI/tool (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Review the source and exact account/place context; test current Roblox collaborator, Team Create, private test, and update behavior; determine which step is confusing and whether a separate helper is needed.
- **Results:** No source footage, place settings, invitation, live-synchronization test, or user interview was reviewed.

## Outstanding research questions

- Was the place published, private, owned by an individual or group, and configured for Team Create?
- What exactly did “published games don't update in real time” refer to: live editing, publish cadence, or a separate test copy?
- Did Victor receive access, and what step failed or caused confusion?
- What current Studio workflows already support private testing and invitations?
- Is a helper needed beyond clearer instructions or existing Studio controls?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-206. One reported collaboration episode does not establish missing functionality or market demand. |
