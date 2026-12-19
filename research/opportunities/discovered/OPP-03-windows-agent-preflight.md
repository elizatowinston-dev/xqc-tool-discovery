# OPP-03 — Windows agent environment preflight

- **Opportunity ID:** OPP-03 (source-assigned ID; preserved)
- **Original observation:** OBS-03
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** One-time per Windows machine
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low

## Problem

Gemini reports a Claude Code warning that Git Bash was not found, PowerShell was used for bash commands, and a Roblox Studio Luau call failed. This describes one fallback/error sequence; it does not show that failure was silent. The reported warning is explicit, and the causal link between the fallback and the Luau failure is unverified.

## Intended users (Gemini proposal)

Windows developers and non-developer creators.

## Evidence timestamps and source

- **Part 2 observation:** `17:10`–`17:20` (visual, per Gemini).
- **Part 3 register:** `17:10`–`17:20`.
- **Evidence status:** Report-only. Exact UI, error, and execution context were not independently checked.

## Proposed solution (Gemini; not validated)

Preflight diagnostic CLI or reusable AI skill checking `git`, `bash`, `PATH`, Node/Python, and MCP prerequisites, optionally offering remediation.

## Existing solutions investigated

The report itself quotes Claude Code's Git for Windows/PATH remediation suggestion. Roblox's coding-harness guide also lists Git as a prerequisite and describes a Windows install path. Whether the detected shell behavior can be configured or repaired by current client settings was not tested. No prevalence or third-party tool scan was performed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Does missing Git Bash cause the reported Luau failure, or are they separate failures?
- Which Claude Code version and shell configuration produced this warning, and what exactly fails under PowerShell?
- How often do Windows users hit this problem after current setup guidance?
- Can existing client diagnostics or standard installation/configuration resolve it without a new preflight product?

## Additional report-only evidence — STREAM-002

- **Observation:** OBS-201 reports the Git Bash warning again at `08:20` and a `winget` Git installation discussion at `10:12`–`10:25` after a PC change. In STREAM-002 Part 3, Gemini groups this shell issue inside its composite source ID `OPP-01`; this repository cross-references the existing OPP-03 record rather than creating a duplicate.
- **Evidence status:** Report-only. The warning, installation, restart, and causal relationship to any failure were not independently checked. The sample window covers only part of the cited range.
- **Cross-stream note:** This may indicate recurrence for one creator across two reports, not prevalence among Windows users. See [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | The visible warning is a specific reported event; silent failure and cross-user prevalence are not established. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1003](OPP-1003-editor-agent-workspace-path-preflight.md) (editor and agent workspace path check; [STREAM-008 OBS-1004](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1004)). Both concern preflight checks; neither is merged.
