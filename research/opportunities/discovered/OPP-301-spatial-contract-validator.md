# OPP-301 — Spatial contract validation across AI sessions

- **Opportunity ID:** OPP-301 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-003 Part 3 lists `OPP-201` / `OPP-301`; Part 4 ranks OPP-301 separately.
- **Original observation:** OBS-306
- **Source stream:** [STREAM-003 metadata](../../streams/STREAM-003-roblox-vibe-coding-3/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; source Part 3 cites a related STREAM-002 event. The underlying problem and recurrence outside this creator's reports are unverified.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** Existing OPP-201 (concurrent Studio-session coordination), OPP-10 (agent status/visibility). Related themes only; no equivalence, duplicate finding, or merge is assumed.

## Problem description

The report says an `ISLAND` agent received a `FUNCTIONALITY` message warning that a proposed center-island boss arena / “corrupted centre” conflicted with the village and Gardeners' Lodge, and that `CONTRACT.md` plus versions 2–4 existed. If accurate, this describes a cross-session spatial-specification conflict noticed during work. The report does not establish that conflicting coordinates were committed to the live place, that a write was overwritten, or that a schema/validator was absent from all tools.

The source assigns both OPP-201 and OPP-301 in one Part 3 row, and uses OPP-301 in Part 4. OPP-201 is already a canonical STREAM-002 record for concurrent-session coordination. OPP-301 is preserved as its own report-assigned ID because the report names it; its overlap with OPP-201 remains unresolved.

## Person affected

Multi-agent Roblox developers (Gemini's proposed audience); only xQc's reported workflow is described.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-003 | OBS-306 header: `35:20`–`36:35`; Part 3: `35:50`–`36:35`; Part 4 anchor `35:58` | An agent reportedly warns of a center-island zone conflict: island radius `882`, village radius/outreach around `440`, with possible overlap into named biomes. Gemini says four contract files were present and the issue was caught mid-run. | Visual + audio per report. The stated sample window is `35:50`–`36:31`, overlapping the `35:58` message but not the full observation interval. No project state or actual conflicting write was checked. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |
| STREAM-002 (related record only) | `53:05` (Part 3) | Earlier canonical OPP-201 records a report-level warning about two sessions editing the same Studio place. | Prior report-only evidence; not independently reviewed and not assumed equivalent to the spatial-contract concern. | [Existing OPP-201](OPP-201-mcp-session-lock-coordinator.md) |

## Frequency

Gemini calls the issue repeated. The supplied Part 3 cites a prior STREAM-002 warning and the STREAM-003 spatial warning, both from the same creator's reports. This is not a population estimate or a verified count of actual conflicting writes.

## Impact

Gemini estimates High. A spec conflict could lead to rework or invalid map layout if implemented, but no committed geometry, spawn failure, overwrite, lost work, or measured consequence is documented in the report.

## Complexity

Gemini estimates Medium. A useful validator would need a defined spatial schema, coordinate conventions, conflict rules, state freshness, and a trustworthy boundary around every relevant agent/Studio write. None was specified or tested. JSON bounding-box locks and MCP hooks remain proposed mechanisms, not technical findings.

## Existing solutions investigated

The report mentions `CONTRACT.md` and versioned Markdown files as a human coordination artifact. No contract parser, schema check, source-control workflow, MCP client boundary, or agent-coordination product was examined. OPP-201 covers a related concurrency concern; no lock protocol has been tested.

## Proposed solution (Gemini; not validated)

“Spatial Contract Validator & MCP Lock Coordinator” / “Spatial Contract Validator CLI / MCP Hook”: replace or supplement free-text contracts with JSON/YAML zone/radius data, check bounding-box overlap, and block conflicting agent mutations. This is a source proposal only, not an implementation specification or proof that all writes can be intercepted.

## Implementation category

CLI / MCP hook / workflow tooling (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Resolve the source URL; inspect the exact warning and surrounding frames; obtain the place/contract history; establish whether the conflicting specs were applied or only detected; define schema and coordinate semantics; map MCP and manual write paths; check existing collaboration/source-control options; test stale state, partial writes, and bypasses.
- **Results:** No footage, transcript, Studio place, agent log, contract file, write, schema, or lock behavior was independently checked.

## Outstanding research questions

- Did either agent mutate conflicting geometry, or did the warning prevent it?
- What exact coordinate system and zone definitions were in the contract files?
- Were the contract files shared and current across both sessions?
- Can a hook observe and block every MCP write, and what about manual Studio edits or other clients?
- How would concurrent edits, stale locks, crashes, and partial writes be handled?
- Is this distinct from OPP-201's more general concurrent-session coordination need?
- Does any existing Studio, source-control, or agent orchestration workflow already provide adequate conflict detection?

## Related report-only mapping — STREAM-004

- STREAM-004 Part 3 carries OPP-301 forward and cites `#4:48:15` under “Cross-session spatial/UI conflicts & uncoordinated live edits,” with classification `OBSERVED`.
- The supplied Part 2 does not describe a spatial/UI conflict at that time. OBS-401 maps `48:10`–`48:45` to playtest contention; OBS-407 lists `48:15` in its header but describes unsaved-place notices only at `27:30`–`27:38`. No matching OPP-301 event is identified in the report-only findings.
- **Handling:** Preserve the source row and its timestamp as an unresolved mismatch, but do not add `48:15` as corroborating spatial-conflict evidence or update OPP-301's evidence-based classification. No new OPP-301 record is created. See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md) and [desk review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-301. The report describes a warning/spec conflict, not confirmed overwrite damage or a tested validator gap. Related OPP-201 remains separate pending review. |
