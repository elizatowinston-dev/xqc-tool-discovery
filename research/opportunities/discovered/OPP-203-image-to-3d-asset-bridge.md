# OPP-203 — Image/catalog reference to 3D asset workflow

- **Opportunity ID:** OPP-203 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observations:** OBS-202, OBS-203
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** OBS-202 says repeated; OBS-203 says occasional. No consistent frequency estimate is established.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** High
- **Related or potentially related opportunity IDs:** OPP-11 (asset search/catalog); STREAM-006 OBS-602 (possible overlap with provider/API aggregation, mapping-only); OPP-403 (Blender export cleanup). Adjacent pipeline stages; no merge or additional corroboration is assumed.

## Problem

The report says xQc considered generating furniture-like 3D models from online catalog references and found a described third-party generator download/import workflow too complicated. If accurate, this indicates interest and one reported friction episode. It does not show that no suitable provider or import workflow exists, or that a single MCP adapter can reliably generate, scale, optimize, license, convert, and stage usable assets.

## Intended users (Gemini proposal)

xQc and indie 3D creators / Roblox developers.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `01:30`–`01:55` (OBS-202); `10:55`–`11:45` (OBS-203) | Interest in making furniture assets from catalog references; chat reportedly suggests Meshy/Tripo, followed by a described download/import workflow that xQc calls complicated. Part 3 also cites STREAM-001 `11:12` for an asset/catalog reference. | Audio/transcript claims per Gemini; no source was checked. Provider features and API access were not tested. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

The report's Part 2 labels OBS-202 “Repeated” and OBS-203 “Occasional”; the Part 3 row does not quantify frequency. These are Gemini's estimates, not a count across users. The relationship to STREAM-001 OPP-11 reflects an asset-finding request, not repeated demand for generation.

## Impact

The report does not quantify modeling time, quality, cost, rights, or whether xQc would prefer generated models over purchased assets. Medium impact is Gemini's initial estimate only.

## Complexity

Gemini estimates High. Provider APIs, output quality, scale, geometry cleanup, licensing, conversion, and Studio import could be substantial dependencies. No technical feasibility test was performed.

## Existing solutions investigated

STREAM-001's review notes that Roblox Studio MCP documentation includes `search_asset` and `insert_asset` for finding/inserting existing Creator Store or inventory assets; these do not establish a workflow for generating custom models from web references. The cited Meshy/Tripo workflow comes from the report/chat description only; no current provider API, terms, or integration was checked. See [STREAM-001 analysis review](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md) and [Roblox Studio MCP documentation](https://create.roblox.com/docs/studio/mcp).

## Proposed solution (Gemini; not validated)

An MCP adapter around image/text-to-3D services that downloads and converts assets, optimizes geometry, and places approved output for Studio import. This is a broad proposed pipeline, not a validated feature set or implementation specification.

## Implementation category

CLI/tool or integration middleware (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Confirm the source conversation and exact provider/workflow; compare current provider APIs and usage rights; test output quality, scale, geometry limits, conversion, and Roblox import; compare manual steps and existing asset search.
- **Results:** No provider, API, asset file, license, Studio import, or user demand was independently checked.

## Outstanding research questions

- Was xQc seeking visual-reference-to-mesh generation, catalog scraping, or simply an alternative to purchasing assets?
- What were the actual Meshy/Tripo capabilities, costs, licenses, export formats, and API access at the time?
- Can outputs meet Roblox geometry, scale, material, and performance constraints without extensive manual cleanup?
- Could an existing import/search workflow meet the need with fewer steps?
- Is this need distinct from OPP-11's discovery/indexing of existing assets, and does it recur with other creators?

## Related opportunity — STREAM-004

New [OPP-403](OPP-403-blender-hard-edge-smoothing-export.md) proposes Blender shading/normal post-processing based on one relayed developer tip. It concerns cleanup of models, not image/text-to-3D generation or Studio import, and STREAM-004 provides no new evidence for OPP-203. Keep both IDs pending review; no shared demand or merge is assumed. See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md).

## Related report-only candidate — STREAM-006 OBS-602

- **Mapping:** STREAM-006 Part 2 OBS-602 describes interest in connecting external 3D-generation services, comparing providers, and moving output through a Blender-to-Roblox workflow. Its Part 3 has no discrete row or source ID.
- **Relationship:** This resembles OPP-203's existing image/text-to-3D provider adapter and Studio import proposal. The precise scope may differ (provider aggregation / Blender pipeline versus reference-based asset generation / import), but the supplied report does not define a sufficiently distinct requirement to justify a second canonical record.
- **Evidence treatment:** Cross-reference only; not added to OPP-203's evidence table and not counted as corroboration. No source video, transcript, provider API, or integration was independently checked. No merge or status change is implied.
- See the [STREAM-006 opportunity mapping](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/opportunities.md) and [desk review](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-203. The report describes interest and friction, but API capabilities, quality, cost, rights, and demand are untested. |
| 2026-12-18 | Added related mapping note; status unchanged | Cross-referenced STREAM-006 OBS-602 as a possible overlap only; did not add it to the evidence table or create/merge a canonical opportunity. |

## STREAM-008 cross-reference (added 2026-12-19)

- Adjacent: [OPP-1103](OPP-1103-modular-character-rigging-sanity-checker.md) (character rigging and skin-tone checks; [STREAM-008 OBS-1104](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1104)) and [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (reference-image specifications; [STREAM-008 OBS-1105](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1105)). Not merged.
