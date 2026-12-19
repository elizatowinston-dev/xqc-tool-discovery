# OPP-603 — Roblox asset showroom for visual QA

- **Opportunity ID:** OPP-603 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observation:** OBS-605
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED (OBS-605 and Part 3); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; the report describes one asset-showcase request and a later complaint, not a count across creators.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-09 (scene quality checks), OPP-11 (asset catalog/search), OPP-403 (Blender export cleanup), and OPP-203 (3D asset generation/import). A labeled in-world QA gallery is distinct from searching for assets, cleaning a model, generating/importing it, or linting the scene; no merge is assumed.

## Problem description

The report says xQc asked for an isolated Studio showcase/gallery displaying cars, crates, and sizes, then later complained that only some departments had populated it. If accurate, this describes a request for a consistent visual review area for generated assets. It does not establish that Roblox Studio lacks adequate inspection, that all completed assets should be imported automatically, or that a generator plugin would be preferred.

## Person affected

xQc and the teams producing models in the reported workflow. “Game dev teams” are Gemini's proposed broader users; no other team was interviewed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-605: `19:50`–`20:35`, `29:10`–`29:35`, `36:30`–`36:40` (audio); Part 3 OPP-603: `#6:20:05`, `29:15` | Report quotes a request for a “showcase area” containing asset categories/sizes and a later complaint that car agents had not populated it while crate agents had. | Audio/transcript claims per Gemini; none of these moments falls within the listed visual sample windows. No Studio place, model set, agent outputs, or gallery was inspected. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels OBS-605 `Repeated`. Two statements in one reported video concern a requested gallery and its incomplete population; this does not establish repeated gallery failures, broader developer demand, or a market.

## Impact

Gemini estimates Medium. A shared gallery might make model review easier, but no review time, missed defect, rework, or quality outcome is measured.

## Complexity

Gemini estimates Low. A grid placement script may be simple in a known project, but automatic import, asset categorization, labels, dimensions, safe positioning, collision, scale, and concurrent team outputs could add complexity. No Studio project was tested.

## Existing solutions investigated

Not investigated for STREAM-006. No Studio model browser, workspace organization convention, plugin, or asset-review workflow was examined. OPP-11 concerns discovery/indexing of existing assets; it does not establish a gallery for visual QA of generated outputs.

## Proposed solution (Gemini; not validated)

A Roblox Asset Showroom Generator Script / Plugin that places approved models on a labeled grid or category row when imported. This is a source proposal, not a validated workflow or implementation specification.

## Implementation category

Roblox Studio plugin / Luau automation (Gemini proposal); no implementation was created or approved.

## Validation notes

- **Plan / checks:** Verify the request and later complaint; inspect the place and existing model organization; determine how assets were approved, imported, and assigned to departments; test a small gallery with safe placement/scale rules; compare built-in and existing review workflows.
- **Results:** No video, transcript, Studio project, asset, output folder, or existing plugin was independently examined.

## Outstanding research questions

- Was an asset showcase already present, and what did “populate” mean for each team?
- Were the assets approved and ready for review, or still in generation/import?
- Which model properties (category, size, tier, scale, color, ownership) need to be visible?
- Would a static Studio folder, thumbnail browser, or playtest suffice instead of an in-world gallery?
- How does this differ in practice from OPP-09's scene checks and OPP-11's asset discovery?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-603 and Gemini's CONFIRMED / Medium / Low labels. The source describes a request, but no repeated need, failure, quality impact, or existing workflow was verified. |

## STREAM-010 related-only mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1309 at `01:22:00`–`01:23:40` (audio) proposes integrating a Model Version Gallery into this showroom record and OPP-904.
- The related repository-assigned candidate is [OP-007](OP-007-model-version-gallery-and-rollback.md). The observation is a request for version comparison/rollback, not evidence that this showroom failed to populate or that assets were overwritten.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
