# OPP-201 — MCP coordination for concurrent Studio sessions

- **Opportunity ID:** OPP-201 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observation:** OBS-210
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated; only one concurrent-session episode is described in this video
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-10 (concurrent-agent visibility/control); OPP-202 (playtest-safe edits); OPP-303 (playtest coordination and parallel testing). Related themes only; no equivalence or merge assumed.

## Problem

Gemini reports that xQc opened a second Claude thread against the same `ROTRUN` project and later saw a warning that both sessions were editing the same Studio place. If accurate, the warning identifies a possible coordination hazard. The report does not demonstrate actual overwrites, corruption, silent data loss, or that every multi-session workflow needs a shared lock manager.

## Intended users (Gemini proposal)

Developers running multiple AI sessions against one Roblox Studio place; Gemini generalizes to multi-session coders and other engines, which remains untested.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `45:11`–`45:45`, `48:00`–`48:30`, `53:05` (Part 2); Part 3 lists `45:11`–`45:45`, `53:05` | Second Claude thread on `ROTRUN`; a reported warning says two sessions are editing one Studio place and asks the new session to avoid map/flower-motion work. | Gemini labels visual + audio. Only portions overlap stated sample windows. No damage was confirmed. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

Gemini labels this repeated. The supplied report describes one two-session episode; it supplies no sample of other projects, users, or independent recurrence count.

## Impact

Potential conflicting edits could disrupt work, but no overwrite or loss is documented in the report. Gemini's High impact is an initial estimate, not a measured consequence.

## Complexity

Gemini estimates Medium. The proposed coordination depends on intercepting all relevant writes, identifying session identity and write scope, handling stale locks/retries, and coordinating direct Studio actions; none was prototyped or tested.

## Existing solutions investigated

No targeted survey of Roblox Studio, MCP clients, source-control workflows, or AI-agent orchestration/locking tools was conducted for this record. STREAM-001's OPP-10 concerns visibility/control of concurrent agents; the exact overlap is open. See [STREAM-001 OPP-10](OPP-10-spatial-agent-dashboard.md).

## Proposed solution (Gemini; not validated)

Local MCP middleware and a `locks.json`-style ownership manifest assigning write leases to Studio folders, scripts, or regions. This is a proposed mechanism only, not an implementation specification or feasibility claim.

## Implementation category

CLI/tool or workflow middleware (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Inspect the source warning and surrounding frames; determine whether sessions actually wrote conflicting instances; map client/tool-call boundaries; test whether locks can cover MCP and manual Studio edits; compare existing collaboration and source-control workflows.
- **Results:** No footage, Studio project, agent logs, or lock behavior was independently checked.

## Outstanding research questions

- Did either session actually overwrite or corrupt work, or did the warning prevent a conflict?
- What exact MCP clients, tools, project files, and Studio place did the sessions share?
- Can write leases be enforced across different clients and direct UI edits, and how are crashes/stale locks handled?
- Do current source-control or agent orchestration tools already provide adequate isolation?
- Is the problem recurring outside this single reported stream episode?

## Related report-only evidence — STREAM-003

- The consolidated Part 3 row pairs existing OPP-201 with new source ID OPP-301. OBS-306 reports an agent warning about a spatial-spec conflict despite multiple `CONTRACT*.md` files (`35:20`–`36:35`; Part 3 `35:50`–`36:35`; warning anchor `35:58`).
- This may be related to concurrent-session coordination but is not assumed to demonstrate the same problem as OPP-201, actual conflicting writes, overwrite damage, or a need for locks. OPP-301 is preserved as a separate discovered record pending human/source review.
- The stated visual window covers only `35:50`–`36:31`; no place, contract file, or agent write was checked. See [OPP-301](OPP-301-spatial-contract-validator.md) and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-201. A reported warning suggests risk, not proven overwrite damage or demand. |
