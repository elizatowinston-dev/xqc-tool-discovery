# OPP-04 — Map annotation workflow

- **Opportunity ID:** OPP-04 (source-assigned ID; preserved)
- **Original observation:** OBS-04
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium

## Problem

Gemini reports that xQc annotated a screenshot of a top-down Roblox map in MS Paint and then explained the colored marks to Claude. This supports a manual annotation workflow in this instance if the report is accurate. It does not establish that no integrated canvas exists or that structured JSON/AI export is needed.

## Intended users (Gemini proposal)

xQc, game designers, and Roblox developers.

## Evidence timestamps and source

- **Part 2 observation:** `26:40`–`30:55`; the report separately places the verbal re-explanation at `30:55`–`33:30`.
- **Part 3 register:** `26:40`–`33:30`.
- **Evidence status:** The Paint sequence is reported inside a visual window; the longer verbal explanation is transcript-only according to the coverage report. No source material was independently inspected.

## Proposed solution (Gemini; not validated)

Web/Canvas map annotation or a Roblox Studio plugin with labeled zone/road polygons and structured layout JSON plus an AI prompt payload.

## Existing solutions investigated

The official Studio MCP documentation describes viewport capture and game interaction, but this import did not survey design canvases, image-annotation products, Roblox plugins, or existing spatial interchange formats. Availability of an annotation feature and the need for machine-readable output remain open. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Was the manual method materially slow or inaccurate, and how much time did it take?
- Does xQc or another designer want annotation alone, structured export, or agent-specific prompt generation? These are separate hypotheses.
- What coordinate system, scale, elevation semantics, and round-trip behavior would be required?
- Which existing image, diagram, level-design, or Roblox Studio tools already cover parts of the workflow?
- Do other designers share the problem and would they adopt a dedicated bridge?

## Additional report-only evidence — STREAM-002

- **Observation:** OBS-206 reports another MS Paint circular-layout sketch at `53:05`–`55:42`; the Part 3 register reuses source ID `OPP-04` and cites STREAM-001 `26:40`–`33:30`.
- **STREAM-002 proposal and estimates (Gemini):** Spatial Layout & District Designer for concentric rings, plots, bridges, rivers, and labeled zones, exporting JSON and Roblox stud coordinates. Intended users: xQc, level designers, Roblox developers. Gemini labels it OBSERVED; estimates High impact, Medium complexity, repeated across the two reports. These are not validated user requirements.
- **Evidence status:** Report-only. The later interval is within a stated sample window; the additional `16:25`–`16:55` timestamp in OBS-206 is outside the stated visual windows. No footage, time cost, or need for structured export was independently checked.
- **Cross-stream note:** Two reports from the same creator may indicate a repeated workflow for this person, not broader demand. See [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Additional report-only evidence — STREAM-003

- **Observation:** OBS-302 reports reusing the STREAM-002 MS Paint screenshot and changing world scale at several times. The Part 3 row reuses OPP-04 for a “Spatial Map Sketch & Traversal-Time Calculator.”
- **STREAM-003 proposal and estimates (Gemini):** World Scale & Traversal Time Calculator with walk/bike/car travel-time, density, and stud dimensions; Part 2 estimates High impact / Low complexity and Part 3 Low–Med complexity. No travel-time measurement, scale model, credit waste, or rebuild count was checked.
- **Evidence distinction:** The earlier OPP-04 is map annotation/structured-layout workflow; a scale/traversal calculator may be related to existing OPP-07 map-scope planning, but is not assumed to be the same problem. Keep source OPP-04 and OPP-07 distinct pending review.
- **Coverage note:** The report labels OBS-302 visual + audio, but most scale changes are outside the four sample windows; `02:40` is the clearest overlap. See [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Related opportunity — STREAM-004

New [OPP-401](OPP-401-voice-to-spatial-playtest-bug-reporting.md) proposes capturing voice feedback with spatial context during a playtest. That is an adjacent feedback-capture workflow, not the map annotation/structured-layout task described here. STREAM-004 supplies no new evidence for OPP-04; no duplication or merge is assumed. See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Preserve the observed workflow claim; JSON export, integration, reuse, and product demand are proposed rather than evidenced. |
