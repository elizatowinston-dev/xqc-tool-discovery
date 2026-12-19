# OPP-304 — Studio performance and biome placement checks

- **Opportunity ID:** OPP-304 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-003 Part 3
- **Original observations:** OBS-308, OBS-309
- **Source stream:** [STREAM-003 metadata](../../streams/STREAM-003-roblox-vibe-coding-3/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini, Part 3 row):** CONFIRMED. Part 2 also labels OBS-308 and OBS-309 `CONFIRMED`.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** `Repeated`; no consistent recurrence count or independent-user sample is supplied. OBS-308 and OBS-309 describe separate reported issue types.
- **Initial impact (Gemini estimate):** High for the combined Part 3 row; OBS-309's Part 2 estimate is Medium.
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** Existing OPP-09 (scene quality checks). Performance profiling, geometry/LOD, biome selection, and ground-clearance checks are distinct capabilities; no duplicate or merge is assumed.

## Problem description

The report groups two concerns under one source ID: (1) Studio allegedly became very laggy after dense procedural vegetation was generated (OBS-308); and (2) tree placement allegedly disregarded biome boundaries and exposed roots interfered with movement (OBS-309). If accurate, these are different performance and placement/geometry problems. The report does not supply performance telemetry, a saved scene, asset/collision data, or evidence that one plugin can address them together.

## Person affected

xQc in the reported session; Roblox developers and 3D creators are Gemini's proposed audience.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-003 | OBS-308 Part 2: `52:30`–`53:18`, `54:40`–`54:55`; Part 4 anchor: `52:38` | Dense forest/tree generation and a lag remark attributed to xQc. | Visual + audio per report; only `52:30`–`53:03` overlaps the stated `52:21`–`53:03` frame window. The later Part 2 interval is outside it. No FPS or profiler data was checked. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |
| STREAM-003 | OBS-309 Part 2: `53:35`–`54:40`, `58:00`–`58:40`; Part 4 anchor: `54:15` | Reported biome-inconsistent tree placement and above-ground baobab/mangrove roots; quote at `54:15`: “those roots are bugging out the gameplay”. | Audio per report; all cited moments are outside the visual sample windows. No place or geometry was checked. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |
| STREAM-003 (composite Part 3 row) | `52:30`–`53:18`, `54:15`–`54:40` | The Part 3 OPP-304 row combines lag, un-LOD'd trees, and root/geometry clipping without allocating each timestamp to OBS-308 versus OBS-309. | Do not silently assign the combined row's `54:15`–`54:40` range to only one observation. | [Archived report](../../streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md) |
| STREAM-001 (related record only) | `01:00:50`, `41:45`, and other OPP-09 anchors as recorded there | Existing OPP-09 tracks separate reported scene-quality concerns such as clipping and chat-reported visual issues. | Prior report-only claims; not independently verified for this import and not assumed to be the same defect or solution. | [Existing OPP-09](OPP-09-roblox-scene-quality-checks.md) |

## Frequency

Gemini labels both observations repeated, but the combined Part 3 row gives a single estimate without separating performance from biome placement. The cited episodes are from the same creator; no multi-user recurrence count is supplied.

## Impact

Part 3 estimates High for the composite; Part 2 estimates Medium for OBS-309. The report describes lag and a gameplay-path concern, but provides no measured frame rate, blocked-player count, test outcome, or time/cost impact. Keep the source estimates distinct.

## Complexity

Gemini estimates Medium. Performance budgets may require profiling and clear device/scene thresholds; LOD, mesh reuse, streaming, and collision settings are not interchangeable checks. Biome constraints require asset metadata and authored zone rules, while root clearance/ground penetration needs geometry and collision validation. No single implementation path or complexity was tested.

## Existing solutions investigated

No focused current Roblox performance, LOD, biome placement, or geometry-validation review was performed for STREAM-003. Prior STREAM-001 research records DataModel enumeration, spatial-query building blocks, and Studio test automation, but those primitives do not establish a ready-made performance/biome gate. See [STREAM-001 analysis review](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md) and [OPP-09](OPP-09-roblox-scene-quality-checks.md).

## Proposed solution (Gemini; not validated)

The source proposes a “Studio Performance Budget, Biome & LOD Gate Plugin” / “Performance Budget & LOD Gate Plugin” and, for OBS-309, a “Biome Rule Spec + Placement Validator” using allowed-asset lists, biome polygons, root/clearance rules, and Luau placement checks. These proposals remain grouped under OPP-304 as supplied; they may need to be split after source and problem validation. No implementation or specifications were approved.

## Implementation category

Roblox Studio plugin / Luau validation / performance and placement automation (Gemini proposals); no implementation approved.

## Validation notes

- **Plan / checks:** Resolve the source URL; inspect frames/audio and project; capture reproducible profiler and device measurements; compare before/after generation; identify asset count, reuse, LOD, streaming, and collision settings; reproduce root/ground and biome-placement issues; test each proposed rule for false positives; survey existing Studio tools/plugins.
- **Results:** No footage, transcript, device, profiler, Studio place, asset, geometry, biome rule, or plugin was independently reviewed or tested.

## Outstanding research questions

- What were the device, frame rate, frame-time, memory, part/triangle counts, and project settings when lag occurred?
- Was the lag caused by tree count, geometry, scripts, terrain, client hardware, or another factor?
- Which assets and biome polygons were intended, and how was “unrelated” defined?
- Did roots actually collide with or block players, and can the issue be reproduced?
- Can current Studio tools measure the relevant performance and placement conditions reliably?
- Should performance/LOD checks and biome/ground-clearance rules remain one opportunity or be separated while retaining OPP-304's source ID?
- How does either component differ from existing OPP-09, and what existing tools address each?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-304. The report combines performance and biome/placement claims; neither the causes nor the proposed gate were independently tested. |
