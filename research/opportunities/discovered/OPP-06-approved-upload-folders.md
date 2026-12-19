# OPP-06 — Studio MCP approved upload folders

- **Opportunity ID:** OPP-06 (source-assigned ID; preserved)
- **Original observation:** OBS-06
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OP-003 (pre-upload asset QA/staging), which is distinct from approved-folder/path configuration; no merge is assumed.

## Problem

Gemini reports an asset-upload permission error, a change to `Full access`, and a subsequent message that the MCP client could not see which upload folders were approved. If accurate, this is one configuration/diagnostics failure. It does not establish that a new folder-sync utility is necessary or that Studio configuration is opaque for all users.

## Intended users (Gemini proposal)

xQc and Roblox technical artists.

## Evidence timestamps and source

- **Part 2 observation:** `48:46`–`49:53` (visual + audio, per Gemini).
- **Part 3 register:** `48:46`–`49:53`.
- **Evidence status:** Report-only; the original UI and error were not independently inspected.

## Proposed solution (Gemini; not validated)

Shared staging-directory convention and a CLI validator/helper that syncs Blender exports with Roblox Studio's approved upload-directory configuration and reports permissions before upload.

## Existing solutions investigated

Roblox's Studio MCP Open Cloud documentation confirms that permissions are per game and per person, that users approve upload folders, and that upload requests are limited to approved folders; the client cannot move files to bypass the restriction. The documentation reviewed did not establish whether a client can enumerate approved paths or sync them automatically. No third-party solution scan was performed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Which Studio/MCP version, client, Open Cloud scope, local path, and account were involved?
- Did `Full access` grant the needed scope, or was the missing folder approval a separate control?
- Can the user see and manage approved directories clearly in the current UI, and can the MCP client inspect the list?
- Is Blender export path synchronization a recurring problem across users, or a one-time configuration mismatch?
- What official or third-party tools already validate upload permissions and paths?

## Additional report-only evidence — STREAM-002

- **Observations:** OBS-201 and OBS-205 report re-approving `C:\Users\xQC\Desktop\ROTRUN` and changing the MCP access-level setting after a new-PC migration. The report's Part 3 reuses source ID `OPP-06` for the approved-folder/`asset:write` concern.
- **STREAM-002 proposal and estimates (Gemini):** MCP Permission Validator / Configurator that reads local permission state and identifies the missing toggle or folder path. Intended users: xQc and Roblox technical artists. Gemini labels it CONFIRMED; estimates High impact, Low complexity, repeated. The exact settings/API capability was not tested.
- **Evidence status:** Report-only. No UI, account, settings persistence, migration cause, or exact Studio/MCP version was independently checked. A repeated configuration event does not establish that settings reset generally.
- **Cross-stream note:** The report's composite OPP-01 also includes folder setup; keep it related, not merged. See [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Related report-only mapping — STREAM-006

- **Observation / Part 3 label:** OBS-606 reports that an incorrect folder (`C:\Users\xQC\Desktop\garbage\cloud_layout\models`) appeared in the approved-directory list rather than the current project `models` folder (`32:46`–`33:03`, visual + audio per Gemini). The Part 3 register labels its composite row `OPP-06 (v2)` and combines this path issue with permanent-asset, import scale/color, and OBS/file-dialog concerns.
- **Narrow relationship:** The wrong-folder detail is related to approved upload-path configuration, but it does not establish the earlier OPP-06 permission/visibility failure or prove that a new folder-synchronization tool is needed. Only this subcomponent is cross-referenced here; do not treat the other composite components as evidence for OPP-06.
- **Canonical split:** The separate pre-upload QA/staging candidate is recorded as repository-assigned [OP-003](OP-003-roblox-asset-upload-preflight.md). OP-003 does not replace, merge, or change this source-assigned OPP-06 record. The source label `OPP-06 (v2)` is preserved in the [STREAM-006 mapping](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/opportunities.md).
- **Evidence status:** Report-only; the folder list, project path, permissions, visual state, and source timestamps were not independently checked. No lifecycle or validation status change is made.

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Official folder-approval controls exist. The reported failure and any remaining product gap need exact-version testing. |
| 2026-12-18 | Added related mapping note; status unchanged | Linked the narrow STREAM-006 wrong-folder/path claim to OPP-06 without adding the composite `OPP-06 (v2)` row as corroborating evidence or merging its other components. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1003](OPP-1003-editor-agent-workspace-path-preflight.md) (editor and agent project-path mismatch; [STREAM-008 OBS-1004](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1004)). The report cites `#6: 32:46` for OPP-1003, which matches this record's path issue. The workspace mismatch in STREAM-008 is a different problem and is not merged.
