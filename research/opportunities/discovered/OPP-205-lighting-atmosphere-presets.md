# OPP-205 — Roblox lighting and atmosphere presets

- **Opportunity ID:** OPP-205 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observation:** OBS-211
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated across STREAM-001 and STREAM-002, per Gemini; the source clips were not independently reviewed.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-09 (scene-quality checks) and OPP-05 (lighting-property access); related topics, not assumed duplicates.

## Problem

The report quotes xQc saying lighting would look bad until a “good blueprint” was provided. Gemini generalizes this to recurring bad defaults across generated Roblox experiences. The supplied description supports a stated concern about this build if accurate, but does not establish a recurring default defect, the absence of Studio presets, a demand for a packaged kit, or that the proposed settings are technically writeable in every Studio/MCP context.

## Intended users (Gemini proposal)

Roblox developers using AI-generated scenes.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `46:53`–`47:15` (OBS-211); Part 3 also cites STREAM-001 `28:45`, `01:07:02`, `01:10:50` | A reported spoken comment about lighting looking bad until a blueprint is supplied. | Audio/transcript claim in STREAM-002; prior citations are Gemini report references, not independently verified evidence. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

Gemini's Part 3 calls the issue repeated across two streams. This is a recurrence claim about two reports from the same creator, not a population estimate or independent video review.

## Impact

No visual comparison, user impact, preference test, or time/cost consequence is supplied. Medium impact is Gemini's initial estimate only.

## Complexity

Gemini estimates Low for a packaged preset kit. No Studio project, property permissions, asset packaging, compatibility, or maintenance work was tested.

## Existing solutions investigated

STREAM-001's review records the current Creator Hub `Lighting` reference as marking `Lighting.Technology` deprecated, while the exact write permissions from a Studio Plugin/MCP context remained unresolved. This does not establish whether ordinary lighting/atmosphere presets are already available or sufficient. No plugin/asset market scan was performed. See [STREAM-001 analysis review](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md) and [Roblox Lighting reference](https://create.roblox.com/docs/reference/engine/classes/Lighting).

## Proposed solution (Gemini; not validated)

Packaged Studio lighting/atmosphere presets (suggested examples include “Sunny Cartoon,” “Night Defense,” and “Vibrant City”) with an AI reference. These are report-supplied examples, not tested presets or approved design requirements.

## Implementation category

Packaged Studio asset/workflow (Gemini proposal); the report also mentions an AI skill, but no skill or project is being created or approved here.

## Validation notes

- **Plan / checks:** Confirm the cited source comments and visual outcome; inspect existing Studio presets/plugins; test property access and compatibility in the relevant version; identify whether users need preset discovery, repeatable application, or a quality checker.
- **Results:** No footage, Studio place, lighting configuration, plugin market, or user preference was tested.

## Outstanding research questions

- What exact lighting or shader issue was present, and was it visible in the cited frames?
- Which properties or assets were intended by “blueprint,” and can they be set by the relevant Studio/MCP context?
- What existing Roblox lighting presets, plugins, or Creator Store assets already cover the need?
- Is the request for a reusable style preset distinct from OPP-09's scene linting and OPP-05's `Lighting.Technology` question?
- Do other Roblox developers have a recurring problem, and how would they judge a preset's quality?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-205 and Gemini's CONFIRMED label. The report's broader “bad defaults” and product-gap claims exceed the supplied evidence description. |

## STREAM-008 cross-reference (added 2026-12-19)

- Possible relationship: [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (reference-image to lighting and post-process specification, from [STREAM-008 OBS-1105](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1105)). Both concern lighting presets; the STREAM-008 problem is prompting skill and reference translation. Not merged.
