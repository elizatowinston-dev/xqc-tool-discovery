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

## STREAM-010 related mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1310 at `02:09:10`–`02:14:00` (mixed). Part 2 proposes hand/finger landmark and silhouette validation with MediaPipe/OpenPose and an adversarial critic.
- This is a related 3D-QA extension, not independent evidence of the record's original flat/slab defect. Part 3 instead uses the malformed `OPP-1103 + OBS-1310` row; see [OPP-1103](OPP-1103-modular-character-rigging-sanity-checker.md). The mapping conflict remains unresolved.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1503 at 00:21:06–00:22:13, 00:31:50–00:32:00, 00:51:05–00:51:12; reported rig complaints; this record is a depth checker, not an existing dedicated hand checker.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
