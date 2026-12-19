# OP-003 — Roblox asset upload preflight and staging

- **Opportunity ID:** OP-003 (repository-assigned; STREAM-006 Part 3 reuses the source label `OPP-06 (v2)` for a composite row. OP-003 is not a source-issued ID and does not replace OPP-06.)
- **Original observation:** OBS-606 (composite)
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBS-606 and Part 3 OPP-06 (v2) are `OBSERVED`; report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Part 3 says `Repeated` across `#1`, `#2`, and `#6`; this attachment gives detail only for `#6`, with no prior episode evidence or count. Same-creator recurrence claim, not market validation.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Low–Medium (Part 3 says Low–Med; not a tested estimate)
- **Related or potentially related opportunity IDs:** OPP-06 (approved upload-folder/path configuration), OPP-203 (3D asset generation/import), OPP-403 (Blender export cleanup), and OPP-501 (reported MCP/Computer Use routing mismatch). Adjacent pipeline stages only; no merge is assumed.

## Problem description

The report groups several asset-upload frictions: a quoted warning that Roblox uploads create permanent account assets, possible scale/color changes during import, a wrong approved folder path, and Computer Use clicks blocked when OBS covered a file dialog. If accurate, the first two could motivate validation and staging before upload; the latter two are separate path-selection and GUI-focus concerns. The report does not independently establish that assets are actually irreversible, that any car had a scale/color defect, that a permanent upload caused harm, or that one CLI would solve all four issues. The wrong-folder component is cross-referenced to existing OPP-06; it is not treated as the same permission/visibility failure recorded there.

This record captures the distinct pre-upload asset QA/staging candidate from the report's composite `OPP-06 (v2)` row. It does not change or absorb the existing OPP-06 record, and it does not create a source `OPP-606` ID.

## Person affected

xQc in the reported Roblox asset workflow. Roblox developers and technical artists are Gemini's proposed broader users; no wider user sample was assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-606: `25:12`–`25:45`, `32:46`–`34:10` (visual + audio); Part 3 `OPP-06 (v2)`: `#1`, `#2`, `#6:25:12`, `32:46`–`34:10` | At `25:12`, the report quotes a claim that each Roblox upload becomes a permanent account asset and that import scale/colors may need checking/fixing. At `33:03`, the report says the file dialog opened behind OBS and Computer Use clicks were refused. At `34:10`, it reports one successful upload with `37` remaining. | `25:12`–`25:45` overlaps the `25:12`–`26:15` sample; `32:46`–`34:10` is inside the second visual window. All claims remain report-only. The `#1`/`#2` Part 3 carry-forwards have no matching detailed evidence in this attachment. The `34:10` result does not establish the outcome of the remaining uploads. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |
| STREAM-006 (related component only) | OBS-606 / Part 3: `32:46`–`33:03` | The report says an unrelated/stale folder was in the approved-directory list instead of the current project `models` folder. | Mapped to existing OPP-06 for cross-reference only; this does not establish the earlier OPP-06 permission/visibility failure or justify merging scopes. | [Existing OPP-06](OPP-06-approved-upload-folders.md) · [STREAM-006 mapping](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/opportunities.md) |

## Frequency

Gemini labels the composite `Repeated` and cites prior videos `#1` and `#2` alongside `#6`. This attachment provides detailed evidence only for `#6`; the earlier references are not independently checked here. Asset permanence, import drift, path selection, and window focus are separate claims, so the composite recurrence count is unknown.

## Impact

Gemini estimates High. A defective or unwanted upload could cause account clutter or rework if the report's platform claims are accurate; no defect rate, deletion restriction, cost, lost asset, or work impact was verified. The folder and focus issues may separately interrupt a GUI workflow.

## Complexity

Gemini estimates Low–Medium. A preflight would need to validate asset dimensions/scale/materials, preview Roblox import behavior, preserve a canonical staging path, and respect Roblox approval and upload permissions. No CLI/API capability or safe dry-run mode was tested.

## Existing solutions investigated

Not investigated for STREAM-006. No Creator Dashboard deletion/archive behavior, Roblox import pipeline, asset preview, Open Cloud upload API, staging tool, Blender export workflow, or GUI-focus workaround was independently checked. OPP-203 concerns generating and importing custom 3D assets; OPP-403 concerns Blender-side smoothing/export processing. Neither establishes a solution to post-import scale/color drift or account-level upload consequences.

## Proposed solution (Gemini; not validated)

A CLI-based pre-upload normalizer and staging manager with bounding-box/scale and vertex/texture-color checks, a dry-run preview, and a canonical staging directory to avoid file dialogs. The report's proposal also includes upload integration; permissions, reversibility, and upload safeguards require separate testing.

## Implementation category

CLI / asset-validation and staging workflow (Gemini proposal); no tool or implementation was created or approved.

## Validation notes

- **Plan / checks:** Verify each source subclaim and relevant UI; check current Creator Dashboard asset lifecycle/deletion controls and upload API; compare source and imported model dimensions/materials; reproduce any drift; determine whether a safe preview/dry-run exists; test the folder path and OBS focus issue separately; identify current official workflows and plugins.
- **Results:** No video, transcript, car model, Blender export, Roblox asset, folder permission list, file dialog, Creator Dashboard, or upload endpoint was independently inspected.

## Outstanding research questions

- Are Roblox uploads actually permanent in the stated sense, and what deletion, archival, or privacy controls exist?
- Did any of the reported cars have wrong scale or colors, or was this only a general warning?
- Can import validation happen before asset creation, or only after upload?
- Was the approved path wrong because of configuration, stale folder selection, or the GUI focus conflict?
- Can an upload CLI avoid the dialog while still respecting approved-folder permissions and user confirmation?
- Which parts of the composite belong in existing OPP-06, OPP-203, or OPP-403, and should the remaining candidate be split further?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Assigned repository ID OP-003 to the distinct asset preflight/staging slice because the source Part 3 row reused OPP-06 (v2) and bundled it with existing folder-path and GUI-focus issues. The source label is preserved; the candidate is kept separate from OPP-06 pending validation. |
