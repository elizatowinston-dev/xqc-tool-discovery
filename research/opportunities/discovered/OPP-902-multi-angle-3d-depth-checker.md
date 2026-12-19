# OPP-902 — Multi-Angle 3D Orthographic Depth Checker

- **Opportunity ID:** OPP-902 (source-assigned; preserved)
- **Source stream:** [STREAM-007](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/README.md)
- **Supporting observations:** OBS-902
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** `OBSERVED`; report-only and not independently verified.
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium |
- **Related opportunities:** See [STREAM-007 mapping](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/opportunities.md); related IDs are candidates only, not merges.

## Problem description

Flat "cardboard/slab" 3D model defects pass front-view previews and fail in-game The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.

## Evidence

See OBS-902 in [report-only findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md). The report states timestamps and modality there; those are retained verbatim but not checked against footage.

## Proposed solution (Gemini; unvalidated)

**Multi-Angle 3D Orthographic Depth Checker** (4-angle turntable + `Z/X` thickness ratio gate)

## Implementation category

As proposed in report; not assessed. No implementation or project approved.

## Existing alternatives investigated

Not investigated. The report mentions named tools and workarounds, but their capabilities were not independently evaluated.

## Preliminary assessment

A hypothesis from one creator’s reported experience. Estimates and audience framing are Gemini’s, not validated estimates. Distinctness from related opportunities remains for human review.

## Unresolved questions and validation requirements

- Recheck every cited timestamp and modality against the original video and context.
- Establish whether the described problem is distinct, recurring, consequential, and unmet; interview or test beyond this creator.
- Check official current product documentation and practical alternatives before asserting missing functionality or technical feasibility.
- Test any proposed technical assumptions, security boundaries, costs, and workflow fit before planning implementation.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-007 report; no independent footage or technical verification. |

## STREAM-008 cross-reference (added 2026-12-19)

- Adjacent: [OPP-1103](OPP-1103-modular-character-rigging-sanity-checker.md) (3D character pipeline checks; [STREAM-008 OBS-1104](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1104)). Distinct problem; not merged.
