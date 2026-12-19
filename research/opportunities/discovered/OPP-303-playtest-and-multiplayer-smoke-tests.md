# OPP-303 — Playtest coordination and multiplayer smoke tests

- **Opportunity ID:** OPP-303 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-003 Part 3 lists `OPP-202` / `OPP-303`.
- **Original observations:** OBS-304, OBS-307
- **Source stream:** [STREAM-003 metadata](../../streams/STREAM-003-roblox-vibe-coding-3/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini, Part 3 row):** CONFIRMED. Part 2 classifies OBS-304 as `OBSERVED` and OBS-307 as `CONFIRMED`; the distinction is retained.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Mixed within this composite: OBS-304 is `Occasional`; playtest contention is `Repeated` across reports `#2` and `#3`. No single recurrence estimate is established for both components.
- **Initial impact (Gemini estimate):** High (Part 3 composite estimate); OBS-304's Part 2 estimate is Medium.
- **Initial complexity (Gemini estimate):** `Med–High` in Part 3; OBS-304 is Medium and OBS-307 High in Part 2. These estimates are not reconciled.
- **Related or potentially related opportunity IDs:** Existing OPP-202 (reported inability to apply edits while Play mode is active), OPP-05 (broader playtest/QA), and OPP-201 (concurrent Studio-session coordination). Related workflow areas only; no duplicate or merge is assumed.

## Problem description

The source Part 3 row combines two different reported tasks: (1) an off-stream Team Test in which a friend allegedly spawned at the wrong plot and found plots un-interactable (OBS-304); and (2) xQc saying playtest could not be used while the island team was building (OBS-307). If accurate, these could indicate a multiplayer spawn/plot test issue and a playtest coordination constraint. The report does not show they share a cause or need one product. The Part 3 slash-pairs existing OPP-202 with new OPP-303; OPP-202's earlier Play-mode edit blocker is not presumed equivalent to either component here.

## Person affected

xQc and an unidentified off-stream friend in the reported Team Test; Roblox developers and multi-agent workflows are Gemini's proposed broader audience.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-003 | OBS-304: `09:51`–`10:35` (audio); Part 3: `09:51`–`10:35` | Wrong house plot at `09:55`, un-interactable plots at `10:08`, repeated test stop/restart at `10:31`, per report. | Audio-only by report; no listed visual window covers it. Friend is off-stream and unidentified. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |
| STREAM-003 | OBS-307: `49:40`–`50:15` (audio); Part 3: `49:40`–`50:15` | xQc reportedly says playtest is unavailable while the island team works on the forest. | Audio-only by report; no listed visual window covers it. This may be deliberate sequencing rather than a software mutex/deadlock. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |
| STREAM-004 | OBS-401: `02:40`–`03:18`, `48:10`–`48:45`, `49:20`–`50:00`, `52:10`–`53:10`; Part 3: `#4:02:51`, `52:10`–`53:10` | Agents reportedly blame one another for holding Studio Play Mode at `02:51`; the report describes temporary `GardenTest3.rbxl` / `GardenTest4.rbxl` copies, `CARS` waiting `5–10+` minutes, and PC load during multiple Studio windows. | OBS-401 is visual + audio per report, but only the last interval overlaps a listed visual window. The timestamp claims, lock cause, resource impact, and copy state were not independently checked. | [Report-only findings](../../streams/STREAM-004-roblox-vibe-coding-4/findings.md) |
| STREAM-002 (related record only) | `30:25`–`31:15` (OBS-208); Part 3 anchor `31:06` | Existing OPP-202 records a report that Studio asked the user to stop Play mode before applying changes. | Prior report-only claim, not independently checked. Different stated situation; not merged with OPP-303. | [Existing OPP-202](OPP-202-playtest-safe-ai-edits.md) |

## Frequency

The report calls the plot/spawn problem occasional and the playtest contention repeated (`#2` and `#3`). The latter is a same-creator report comparison. These are distinct components; the row-level combined frequency is unknown.

## Impact

Gemini rates the combined row High, while its individual OBS-304 impact is Medium. A failed plot assignment could undermine a test, and delayed playtesting could slow work, but the report supplies no duration, failure rate, loss, or test result. Keep the Part 2 and Part 3 estimates separate.

## Complexity

Gemini gives Medium for the smoke-test script, High for the playtest mutex/queue, and `Med–High` for the consolidated row. A multi-client test would need a defined game, player ownership/spawn setup, and reliable test hooks; a playtest coordinator/headless instance would require current Studio/MCP capability and state-isolation testing. No feasibility work was done.

## Existing solutions investigated

Prior STREAM-001 documentation research records Studio MCP playtest controls/player navigation and `StudioTestService` as test automation primitives. It does not establish that the exact Studio version can run the proposed 2–9 client plot test or two isolated headless instances. See [STREAM-001 analysis review](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md) and [OPP-05](OPP-05-roblox-checkpoint-and-playtest.md). No current-version test, multi-client setup, or market scan was performed.

## Proposed solution (Gemini; not validated)

The source combines a “Playtest FIFO Queue & Multi-Player Spawn Smoke Tester”: queue playtest runs and/or sync scripts into a separate headless test place, plus a Luau/Studio CLI smoke test simulating 2–9 client joins and checking unique plot ownership, prompts, and spawn coordinates. These are two proposals attached to one source ID, not a validated product specification.

## Implementation category

Studio test automation / CLI / workflow coordination (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Resolve the source URL; inspect exact audio/video and place; reproduce the plot assignment with known Team Test settings; inspect current Studio/MCP playtest and multi-client capabilities; separately test whether building and playtest can run in isolated instances; identify whether queueing, human scheduling, or automated QA is the actual need.
- **Results:** No source, place, Studio instance, spawn, plot, API, multi-instance flow, or test was independently checked.

## Outstanding research questions

- Did the friend join the intended place/team and what plot/spawn configuration applied?
- Were the plots actually un-interactable, and can the issue be reproduced?
- Was playtest blocked technically, or deferred because another agent was editing shared state?
- Does the exact Studio MCP support two isolated instances or any reliable headless test workflow?
- Are spawn assignment and playtest scheduling separate opportunities? Which one does the source's OPP-303 intend to represent?
- Is OPP-303 distinct from OPP-202's edit-during-Play-mode blocker and OPP-05's existing QA record?
- What existing Studio test facilities can cover the specific multiplayer checks?

## Additional report-only evidence — STREAM-004

- **Observation / mapping:** OBS-401 reports Play-mode contention, temporary copies `GardenTest3.rbxl` / `GardenTest4.rbxl`, and multiple full Studio windows. Part 3 reuses OPP-303 and proposes a “Playtest FIFO Queue & Delta-Sync Runner.” Gemini labels OBS-401 and the Part 3 row `CONFIRMED`, with High impact and High complexity; it calls frequency `Repeated` across `#2`, `#3`, and `#4`.
- **Coverage and uncertainty:** The report claims visual + audio evidence, but only `52:10`–`53:10` overlaps a stated visual window; earlier events are transcript-only by the claimed method. No Studio lock, copy state, actual resource usage, drift, or technical cause was independently checked. Same-creator repetition is not market validation.
- **Scope note:** This extends the existing source-assigned OPP-303 composite from STREAM-003's reported plot/spawn test and playtest scheduling to a parallel-runner / multiple-Studio-window proposal. Preserve the shared source ID as supplied, but do not assume one root cause or validated product. OPP-202's edit-during-Play blocker, OPP-201's concurrent-session coordination, and OPP-05's checkpoint/QA concern remain distinct; no merge is implied.
- See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md) and [desk review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-303. Part 3 combines a reported spawn-test issue with playtest contention and pairs the new ID with existing OPP-202; no equivalence or unified need is established. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OP-004](OP-004-post-playtest-audio-state-qa-checklist.md) (post-playtest audio and pause-state checklist; [STREAM-008 OBS-1107](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1107)). Not merged.
