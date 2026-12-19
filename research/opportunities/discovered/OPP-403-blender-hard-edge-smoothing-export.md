# OPP-403 — Blender hard-edge smoothing export processing

- **Opportunity ID:** OPP-403 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-004 Part 3
- **Original observation:** OBS-405
- **Source stream:** [STREAM-004 metadata](../../streams/STREAM-004-roblox-vibe-coding-4/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; STREAM-004 describes one relayed tip, and the underlying repetition is not established.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-203 (image-to-3D asset generation/import) and OPP-11 (asset discovery/curation). These cover adjacent pipeline stages; no duplicate, shared demand, or merge is assumed.

## Problem description

Gemini reports that `VictorB` relayed an unnamed developer's tip about adding smoothing to models with sharpness on hard edges. The report interprets this as a recurring deficiency in low-poly or AI-generated Blender assets. No specific asset, shading defect, export, or before/after result is described in the supplied observation. A possible need for repeatable hard-edge/smoothing processing is therefore a hypothesis, not an established general problem.

## Person affected

xQc is the only creator named in the report. 3D creators and Roblox developers are Gemini's proposed broader users; none were interviewed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-004 | `27:21` (OBS-405; Part 3 `#4:27:21`) | `VictorB` reportedly posts: “Dev msged me this, he said you'll like it: 'add smoothing to models with sharpness on hard edges' wp”. The referenced developer is unnamed. | Visual + audio per report, in a sparse sample window. This is a relayed tip, not a direct developer interview or demonstration of an asset defect. | [Report-only findings](../../streams/STREAM-004-roblox-vibe-coding-4/findings.md) |

## Frequency

Gemini labels the issue `Repeated`, but the supplied STREAM-004 evidence is one relayed tip at `27:21`. The count, asset examples, and basis for “consistently” are not supplied. The report also says `a_developer` was not observed across Videos `#1`–`#4`; that statement is unverified and does not identify the unnamed tip source.

## Impact

Gemini estimates Medium. Better shading could improve asset appearance, but the report does not show a defective model, quantify cleanup time, identify a delivery failure, or measure user impact.

## Complexity

Gemini estimates Low. A reusable preprocessing step would depend on Blender version, mesh attributes, smoothing/normal workflows, export format, Roblox import settings, and user control of angle thresholds. No script or export pipeline was tested.

## Existing solutions investigated

Not investigated for STREAM-004. No Blender version, modifier, normals workflow, export setting, plugin, marketplace, or current asset-processing product was checked. OPP-203 concerns generating/importing custom assets; OPP-11 concerns discovering existing assets. Neither establishes whether they solve this proposed shading task.

## Proposed solution (Gemini; not validated)

A reusable “Blender Export Post-Processing Skill / Script” applying auto-smooth normals, angle-threshold sharp-edge tagging, scale normalization, and face-orientation checks before export to Roblox Studio. This is a source proposal, not an implementation specification.

## Implementation category

Blender automation / CLI / workflow tool (Gemini proposal). No AI skill or implementation was created or approved as part of this research import.

## Validation notes

- **Plan / checks:** Obtain the specific asset and developer tip context; inspect the relevant Blender project and current shading/export setup; reproduce a before/after workflow; verify the exported normals and Roblox import result; compare existing Blender settings, modifiers, and scripts; determine whether the task recurs across creators.
- **Results:** No asset, Blender file, export, tip source, Studio import, or broader demand was independently checked.

## Outstanding research questions

- Which model, Blender version, or shading artifact prompted the tip?
- What did “smoothing to models with sharpness on hard edges” mean in the original context, and which existing Blender workflow already supports it?
- Does the workflow apply to generated assets, hand-authored models, or both?
- What angle/normal thresholds are appropriate, and how would the script avoid smoothing intentional hard edges?
- Is this distinct from OPP-203's asset generation/import pipeline and OPP-11's asset catalog?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-403 and Gemini's CONFIRMED / Medium / Low labels. One relayed tip does not establish recurring asset defects, user demand, or a validated Blender workflow. |
