# OPP-11 — 3D asset discovery and curation

- **Opportunity ID:** OPP-11 (source-assigned ID; preserved)
- **Original observation:** OBS-11
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Occasional
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Medium

## Problem

Gemini reports requests for real-world object/model catalogs and quality asset packs. This supports a stated desire to find or use assets in this session if the transcript is accurate. It does not establish friction with licensing, deduplication, style matching, dimensions, or local indexing.

## Intended users (Gemini proposal)

xQc, 3D creators, and Roblox developers.

## Evidence timestamps and source

- **Part 2 observation:** `00:10:50`–`00:11:25`, `57:18`–`58:15`, `01:04:53`–`01:05:05`, `01:07:45`–`01:07:55`; quoted anchors include `11:12`, `57:48`, `01:07:50`.
- **Part 3 register:** `11:12`, `57:48`, `01:04:53`, `01:07:50`.
- **Evidence status:** Gemini reports transcript requests; no cited timestamp is in the six listed visual windows. Timestamp anchors differ by section.

## Proposed solution (Gemini; not validated)

Local asset catalog indexer/CLI and searchable gallery for purchased/approved `.fbx`/`.rbxm` assets, tagging dimensions, style, triangle count, and category for AI-agent use.

## Existing solutions investigated

The official Roblox Studio MCP documentation describes `search_asset` across Creator Store and Creator Inventory with filters such as asset type, price, tags, and scope, plus `insert_asset`. This is a direct first-party alternative for discovery/insertion, though it may not provide the proposed local metadata, licensing, or style-curation workflow. No asset marketplace or plugin market survey was completed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- What did xQc mean by “archive of IKEA” and “buy all the possible good packs”: discovery, budget, license, quality, or agent access?
- Which Creator Store/inventory search features were tried, and what assets could not be found or reused?
- Can a local index reliably preserve asset license/ownership and metadata, and can the agent query it safely?
- Which existing marketplaces, catalogues, plugins, or asset-management tools already solve parts of this?
- Is there demand beyond this stream, and who would maintain the catalog?

## Related opportunity — STREAM-002

New STREAM-002 record OPP-203 concerns generating/importing custom 3D assets from references. It is related to asset discovery but differs from finding and indexing existing Creator Store or purchased assets. Keep the records separate pending evidence review; no merge is implied. See [OPP-203](OPP-203-image-to-3d-asset-bridge.md) and [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Related opportunity — STREAM-004

New [OPP-403](OPP-403-blender-hard-edge-smoothing-export.md) concerns a relayed Blender shading/normal-processing tip. That is an asset preparation/cleanup topic, not discovery or indexing of existing assets; STREAM-004 supplies no new evidence for OPP-11. Keep the records separate pending review. See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | The request is reported, but current search tools and asset-management products may cover parts of the proposed solution. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (reference-based asset specifications, including named asset packs; [STREAM-008 OBS-1105](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1105)). Not merged.
