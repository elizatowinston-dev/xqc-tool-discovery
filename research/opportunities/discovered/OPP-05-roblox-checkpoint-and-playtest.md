# OPP-05 — Roblox place checkpoints and playtest QA

- **Opportunity ID:** OPP-05 (source-assigned ID; preserved)
- **Original observation:** OBS-05
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium

## Problem

The source report combines three distinct concerns: (1) the place reportedly had not been saved, (2) a script reportedly could not set `Lighting.Technology` to `Future`, and (3) walkability/clearance/driveability had not been tested. These are not one demonstrated product gap. Keep OPP-05 intact as the original source ID, but validate checkpointing, playtest/QA, and lighting access separately before deciding whether they are one opportunity or distinct problems.

## Intended users (Gemini proposal)

Roblox developers using AI agents.

## Evidence timestamps and source

- **Part 2 observation:** `28:45` (visual, per Gemini; a Claude-generated summary is quoted).
- **Part 3 register:** `28:45`, `52:28`, `01:07:10`.
- **Evidence status:** The quoted summary is a secondary report inside Gemini's analysis, not direct confirmation of the save state, API limitation, or absence of tests. Later timestamps are not all within the stated visual windows.

## Proposed solution (Gemini; not validated)

Auto-snapshot / git-like backup hook for `.rbxl`/`.rbxlx` before an AI run, plus a reusable playtest QA script/skill that tests walkability, doorway and roof clearance, road continuity, and bridges. The original also proposes a lighting-related fix, but no solution is established for that claim.

## Existing solutions investigated

Roblox's current Studio MCP documentation describes `save_place`, playtest controls, and character navigation; it notes that a place that has never been saved must first be saved manually. Roblox Version History provides saved/published checkpoints, and `StudioTestService` supports plugin-driven test/run automation. These existing capabilities narrow the claim but do not prove automated pre-run snapshots or generic map-clearance tests are available. The exact `Lighting.Technology` permission remains unresolved. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Was this a local `.rbxl`/`.rbxlx` file or a cloud place, and what does “never been saved” mean in that context?
- Does the current `save_place` flow meet the need for an automatic checkpoint before agent edits? How do cloud Version History and local-file backups differ?
- Which playtest controls and APIs can be used to automate walkability/clearance checks, and how reliably can a bot/vehicle exercise the map?
- Can the three concerns be separated into distinct opportunities after evidence review? Do not create replacement IDs in this import.
- Can a Studio Plugin or MCP tool write `Lighting.Technology`, or is it restricted to UI/manual editing? See unresolved question 4 in the stream review.

## Additional report-only evidence and related records — STREAM-002

- **Observation:** OBS-209 reports selected views of an `Untitled Experience` title bar and a `Save the place now?` prompt at `53:34`; the Part 3 report reuses source ID `OPP-05` for unsaved-state/backup concerns. OBS-208 separately reports a playtest edit blocker.
- **STREAM-002 proposal and estimates (Gemini):** Timestamped `.rbxl` backups every N minutes and before AI mutation batches. Intended users: Roblox developers using AI agents. Gemini labels the save/backup row OBSERVED; estimates High impact, Low complexity, repeated. This differs from STREAM-001's Medium complexity estimate; retain both estimates rather than reconciling them. The backup behavior was not tested.
- **Evidence status:** Report-only. The title-bar claim spans far beyond the sampled windows; no autosave, cloud state, backup, or place history was checked. The reported playtest blocker does not establish the entire composite OPP-05.
- **Related opportunity IDs:** New OPP-202 (playtest-safe edit application) and OPP-206 (private test/collaborator workflow); new OPP-205 (lighting presets) is also related to OPP-05's separate lighting topic. Keep these distinct until evidence review; no merge or status change is implied.
- See [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Additional report-only evidence — STREAM-003

- **Observation:** OBS-305 reports selected `Untitled Experience` title-bar moments and an `ISLAND` agent message, `The place is not saved.`, at `36:31`. Part 3 reuses OPP-05 for the three-video unsaved-place / backup proposal.
- **Evidence status:** Report-only; only selected endpoints overlap stated sample windows. No local/cloud save state, autosave, Version History, backup, or data loss was checked. The title-bar text alone does not establish an unsaved place.
- **STREAM-003 proposal and estimates (Gemini):** Automated local `.rbxl` snapshots before large AI rebuilds; Part 2 estimates High impact / Low complexity. This is an estimate and proposal, not a demonstrated gap. Retain prior STREAM-001 Medium and STREAM-002 Low complexity estimates without reconciling them.
- **Related opportunity:** New OPP-303 combines playtest coordination and multiplayer spawn/plot smoke testing. It is related to OPP-05's QA aspect but is not assumed to be the same problem or a replacement ID. See [OPP-303](OPP-303-playtest-and-multiplayer-smoke-tests.md) and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Additional report-only evidence — STREAM-004

- **Observation:** OBS-407 reports `The place is not saved.` notices in `MAIN` and `ISLAND` panes at `27:30`–`27:38`; Part 3 reuses OPP-05 for `#4:27:30`.
- **Evidence coverage:** Those moments are inside the report's claimed `27:13`–`27:46` sample window. The OBS-407 header also lists `48:15`, but its evidence description does not identify a save-state event there; Part 3 instead assigns `#4:48:15` to OPP-301's spatial/UI-conflict row. This mismatch is documented in the [STREAM-004 review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).
- **Evidence status:** Report-only. No local/cloud save state, autosave, backup, Version History, actual data loss, or merge behavior was checked. The notice is not proof of absent backups or an unsaved canonical place.
- **STREAM-004 proposal and estimates (Gemini):** Automated `.rbxl` snapshots before mutation batches and temporary test clones. Part 2 labels the observation `OBSERVED` and estimates High impact / Low complexity; the Part 3 row calls the place unsaved across four streams. Retain these report claims and estimates without upgrading this record's validation status.

## Additional report-only evidence — STREAM-005

- **Observation:** OBS-505 says the Roblox Studio title bar read `Untitled Experience` from `13:36`–`31:28` and generalizes that the game was never saved to disk or cloud across all five videos. Part 3 reuses OPP-05 for a five-video auto-snapshot proposal.
- **Coverage limitation:** Part 1 reports only sparse visual samples at `13:36`–`14:10`, `28:36`–`29:18`, and `30:22`–`31:28`; the title-bar state was not continuously inspected through the full OBS-505 interval. The report does not establish save state, local/cloud status, absence of backups, or data loss. The cross-video claim was not independently checked.
- **Source classification / estimates (Gemini):** `OBSERVED`; impact `High`, complexity `Low`, frequency `Repeated` across `#1`–`#5`. These are report-level estimates and the recurrence is a same-creator claim.
- **Evidence status:** Report-only. Keep OBS-505's source label and estimates without changing this record's validation status or reconciling earlier estimates. A title-bar string alone does not validate the proposed backup watchdog.
- See the [STREAM-005 opportunity mapping](../../streams/STREAM-005-roblox-vibe-coding-5/opportunities.md) and [desk review](../../streams/STREAM-005-roblox-vibe-coding-5/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | The source observation is composite. Existing save/playtest facilities were checked, but the exact footage, technical limits, and user need are not validated. |
