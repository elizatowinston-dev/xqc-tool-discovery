# OPP-1302 — Automated coplanar / Z-fighting mesh detector

- **Opportunity ID:** OPP-1302 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1302
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 13 `U2OC2o0ecRI`
- **Supporting observations:** OBS-1304 (Video 13)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** Medium–High in Part 2; Med–High in Part 3
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Medium
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-09](OPP-09-roblox-scene-quality-checks.md) (scene-quality checks; related, not merged), [OPP-1204](OPP-1204-visual-playtest-recorder-annotator.md) (visual feedback capture; related), [OPP-902](OPP-902-multi-angle-3d-depth-checker.md) (3D defect checking; adjacent)

## Problem description

The report describes recurring z-fighting/flickering meshes on vents, metal panels, blue counters, and ceiling grates. Gemini interprets the cause as coplanar overlapping faces introduced by AI-assembled Blender/UE5 scenes that go undetected until human playtesting.

The cited intervals are audio-only under the report's own coverage plan. The report does not provide inspected frames at those times, a saved scene, or a mesh analysis establishing the proposed cause.

## Person affected

xQc in the reported Blender/UE5 workflow; UE5/Blender developers are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 13 | `31:35`–`31:55`, `34:40`, `01:07:20`, `01:17:50`–`01:18:10`, `01:25:25` (audio); quote at `31:35`, further anchors `01:18:00`, `01:25:25` | xQc reportedly says the wall and back of a metal panel are at the same exact Z location and describes flickering meshes | Spoken visual assessment; no cited interval falls in a stated visual window | [OBS-1304](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1304) |
| STREAM-010 · Part 3 | `#13: 31:35, 34:40, 01:07:20, 01:18:00, 01:25:25` | Consolidated OPP-1302 row | Report claim only; selected anchors | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`; the report describes several remarks in one video but no independently counted recurrence or other-user sample.

## Impact

Gemini estimates **Medium–High / Med–High**. Possible consequence is defective rendering discovered during playtest, but no reproducible visual defect, rework time, or quality outcome is measured.

## Complexity

Gemini estimates **Medium**. Coplanar detection requires mesh geometry, scale, export context, and false-positive tuning; Blender and UE5 may require different implementations. The `< 1 mm` threshold is an untested assumption.

## Existing solutions investigated

Not investigated externally. Human playtesting and visual inspection are the workaround described in the report. Existing scene-quality records OPP-09 and OPP-1204 are related, but no Blender/UE5 mesh validator, official API, or third-party alternative was practically checked.

## Proposed solution

**Automated Coplanar / Z-Fighting Mesh Detector** (Gemini proposal): a Blender/UE5 preflight script that flags near-zero-offset overlapping faces `< 1 mm` before scene export.

## Implementation category

CLI or tool / Blender-UE5 preflight automation (Gemini proposal only). No implementation was created or approved.

## Preliminary assessment

This is a plausible technical lead, but the report's evidence is spoken rather than visually verified at the cited times. The causal explanation, detection threshold, and cross-engine feasibility require direct scene inspection and testing. It should not be treated as a confirmed general product gap.

## Unresolved questions

- Are the reported defects actually coplanar overlapping faces, and can they be reproduced in a saved scene?
- Is `< 1 mm` appropriate across asset scales and engine units?
- What false positives and false negatives would a detector produce?
- Are existing Blender/UE5 validation tools or OPP-09/OPP-1204 workflows sufficient?
- How recurring and consequential is the problem beyond this stream?

## Validation requirements

- Inspect the cited source intervals and obtain a reproducible scene/export if available.
- Test geometry detection against known coplanar and non-coplanar meshes in both target environments.
- Check official Blender/UE5 documentation and existing validators before claiming a missing feature.
- Keep the record DISCOVERED / UNVALIDATED until source and practical validation are complete.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1304 and Part 3 OPP-1302. Audio-only report claims; no scene or footage verification. |
