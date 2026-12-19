# OPP-09 — Roblox scene quality checks

- **Opportunity ID:** OPP-09 (source-assigned ID; preserved)
- **Original observation:** OBS-09
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Medium

## Problem

Gemini groups several reported scene-quality complaints: grass/road clipping, chat-reported flicker/Z-fighting, lighting/color concerns, and collision/clearance issues. These should be verified and treated as separate defect classes. The report does not demonstrate that Roblox Studio lacks existing inspection/test capabilities or that a plugin can automatically and reliably detect every proposed visual defect.

## Intended users (Gemini proposal)

Roblox developers.

## Evidence timestamps and source

- **Part 2 observation:** `01:00:50`, `37:50`, `41:45`, `48:25`, `52:10`–`52:35`, `01:05:20`, `01:10:50`; detail anchors include `01:05:00`, `01:05:25`, `01:07:02`, `52:28`, and `01:07:10`.
- **Part 3 register:** `37:50`, `41:45`, `01:00:50`, `01:05:25`, `01:10:50`.
- **Evidence status:** Gemini labels the claim visual and verbal, but the cited timestamps are outside its six inspected visual windows (including `48:25`, immediately before the `48:26` window). Chat comments are not independent verification of a defect. Timestamp sets differ between report sections.

## Proposed solution (Gemini; not validated)

Roblox Studio plugin/Luau linter for overlaps/Z-fighting, terrain/road clipping, palette variation, lighting presets, and interior clearance.

## Existing solutions investigated

Roblox APIs provide DataModel enumeration and spatial-query building blocks; StudioTestService and the built-in MCP server support automated playtesting. This establishes some technical primitives, not a turnkey linter or reliable detection of Z-fighting, color harmony, or all clearance defects. `Lighting.Technology` access is separately unresolved. No plugin-market scan or defect-reproduction test was performed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Which of the listed defects are actually visible at the cited times, and which are chat commentary or aesthetic preference?
- Are defects reproducible in a saved place? What constitutes a false positive for overlap, clipping, or clearance?
- Which checks can be implemented with available Studio APIs and which require rendering/image analysis or gameplay tests?
- What quality tools/plugins already exist, and what do they detect reliably?
- Is the Lighting issue caused by a restricted property, a deprecated setting, a version change, or a different failure?

## Related opportunity — STREAM-003

New OPP-304 groups reported vegetation performance/LOD concerns with biome and root-clearance validation. These relate to scene quality but include distinct performance and placement tasks; they are not assumed to duplicate OPP-09's reported geometry/lighting/clearance checks. See [OPP-304](OPP-304-studio-performance-biome-validator.md) and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Related opportunity — STREAM-002

New STREAM-002 record OPP-205 concerns lighting/atmosphere presets. It overlaps only with the lighting portion of this broader scene-quality candidate; applying a preset differs from detecting geometry, collision, or visual defects. Keep the records distinct pending evidence review. See [OPP-205](OPP-205-lighting-atmosphere-presets.md) and [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Related opportunities — STREAM-004

- New [OPP-401](OPP-401-voice-to-spatial-playtest-bug-reporting.md) proposes spatially tagged voice feedback during playtesting. It concerns issue capture/triage, not the static or runtime scene checks proposed here; no duplicate or merge is assumed.
- New [OPP-402](OPP-402-ui-zone-state-visibility-matrix.md) concerns UI visibility across game zones/states. It is adjacent to scene QA but has a distinct state/behavior focus. No STREAM-004 source-footage verification or code review was performed.
- STREAM-004 Part 3 carries OPP-09-related context only through the new IDs; it supplies no direct new OPP-09 evidence. See the [STREAM-004 opportunity mapping](../../streams/STREAM-004-roblox-vibe-coding-4/opportunities.md) and [review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Defect claims are not independently verified; proposed linting capabilities exceed the report's evidence. |
