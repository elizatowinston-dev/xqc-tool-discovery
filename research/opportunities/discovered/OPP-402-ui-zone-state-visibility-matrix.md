# OPP-402 — UI zone/state visibility matrix

- **Opportunity ID:** OPP-402 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-004 Part 3
- **Original observation:** OBS-402
- **Source stream:** [STREAM-004 metadata](../../streams/STREAM-004-roblox-vibe-coding-4/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; no independent count or reproducible state transition is available.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-09 (Roblox scene quality checks). UI-state visibility is a distinct reported concern; no duplicate or merge is assumed.

## Problem description

The report says a `Start wave` / `Day 1 · Wave 1/5` banner remained visible while xQc explored away from the base and quotes complaints about the prompt appearing outside the base zone. If accurate, this may indicate a mismatch between the banner's visibility and gameplay context. The report does not inspect the game's scripts, the current zone/state system, intended UI behavior, or whether the visibility was a defect rather than a design choice.

## Person affected

xQc is the reported player. Roblox developers and game designers are Gemini's proposed broader users; no broader user sample was gathered.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-004 | OBS-402 header: `14:30`–`15:00`, `39:15`–`39:30`, `40:45`–`41:35`, `46:25`–`47:05`, `49:10`–`49:20`; Part 3: `#4:14:35, 22:13, 39:22, 46:25` | Gemini reports that `Start wave` / `Day 1 · Wave 1/5` / `All quiet, get your plants ready!` stayed pinned top-center outside the base. It separately cites visual sample moments `22:13` and `27:13`; spoken complaints include “never ever ever give the start wave prompt on the UI when I'm outside of the zone of the base” (`14:35`) and “this UI is still doing this — it's so annoying” (`39:22`). | Visual + audio per report. `22:13` and `27:13` are within claimed sample windows but are absent from the OBS-402 header; most listed header times are outside visual windows. No source or game state was checked. | [Report-only findings](../../streams/STREAM-004-roblox-vibe-coding-4/findings.md) |

## Frequency

Gemini labels this `Repeated`. The report lists several complaints and selected UI samples within one creator's video, but does not establish a reproducible frequency across sessions or users.

## Impact

Gemini estimates Medium. An out-of-context prompt could distract or frustrate a player, but the report gives no gameplay outcome, accessibility impact, retention measure, or user comparison.

## Complexity

Gemini estimates Low. A visibility matrix/linter would require a defined state model and complete enumeration of UI elements and transitions; no code, test rules, false-positive rate, or Studio integration was reviewed.

## Existing solutions investigated

Not investigated for STREAM-004. No game scripts, UI hierarchy, state machine, Studio APIs, plugin marketplace, or existing UI testing tools were inspected. OPP-09 concerns broader scene-quality checks; it does not establish that UI-state linting is covered.

## Proposed solution (Gemini; not validated)

A “UI Zone/State Visibility Matrix Spec” using a JSON/Luau template and Studio linter that maps `ScreenGui` elements to permitted states such as `AtBase`, `Exploring`, `InVehicle`, and `Combat`. The report's statement that no state/visibility matrix is checked during generation is a hypothesis, not a verified product gap.

## Implementation category

Studio plugin / linter / workflow template (Gemini proposal). No implementation is approved or included here.

## Validation notes

- **Plan / checks:** Inspect the cited source and surrounding gameplay; identify actual zone and UI states; inspect UI scripts and intended behavior; reproduce the banner while outside base; test current visibility rules and Studio APIs; evaluate existing UI test or lint tools; interview other developers before generalizing.
- **Results:** No footage, scripts, UI hierarchy, game state, or existing tool was independently inspected or tested.

## Outstanding research questions

- Was the player outside the intended base state when the banner appeared, and was the behavior reproducible?
- What gameplay states and transitions exist in the project, and which UI elements are intentionally persistent?
- Is the issue with a missing rule, a faulty implementation, a prompt/specification, or a design preference?
- Can a static linter reliably map all relevant `ScreenGui` elements to dynamic states?
- Is this distinct from OPP-09's broader scene-quality checks, and what existing tools cover it?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-402 and Gemini's CONFIRMED / Medium / Low labels. Selected-window claims do not verify the game state, absence of a visibility system, or demand for a linter. |
