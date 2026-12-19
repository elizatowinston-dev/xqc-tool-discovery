# OPP-204 — Game-economy and wave-balance modeling

- **Opportunity ID:** OPP-204 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-002 Part 3
- **Original observation:** OBS-212
- **Source stream:** [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** INFERRED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-07 (map scope/planning); possible planning-tool overlap only, not assumed to be the same problem.

## Problem

The report describes xQc discussing plant rarity tiers and asking for income/wave-balance math. Gemini infers a need for a dedicated economy simulator. The reported conversation does not establish that game-economy planning was being done without spreadsheets or other tools, that the improvised design caused a problem, or that a general-purpose simulator is needed.

## Intended users (Gemini proposal)

xQc and game designers.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-002 | `39:05`–`40:50`, `43:25`–`44:15` (OBS-212); income/balance request at `51:10`–`51:30`; Part 3 lists `40:10`–`44:15`, `51:10`–`51:30` | Plant-variety lookup, rarity names, and a request to work out income for replayability. | Audio/transcript claim per Gemini; timestamp sets differ between Part 2 and Part 3. | [Report-only findings](../../streams/STREAM-002-roblox-vibe-coding-2/findings.md) |

## Frequency

Gemini labels the discussion repeated within this build. No observation across multiple games or independent designers is supplied.

## Impact

Potentially supports balancing iteration, but no failed balance, playtest outcome, time cost, or user consequence is documented. Medium impact is Gemini's estimate, not a measured result.

## Complexity

Gemini estimates Low. A useful simulator would still need explicit game-loop assumptions, rate units, upgrade costs, rarity probabilities, wave progression, and playtest calibration; none is specified or tested.

## Existing solutions investigated

Not investigated for this opportunity. Spreadsheets are mentioned only as a comparison to validate; no market or tool survey was performed.

## Proposed solution (Gemini; not validated)

Browser-based economy/wave-balance simulator for rarity tiers, drop rates, income curves, and zombie HP scaling, with optional Luau configuration export. This is a product hypothesis, not a specification or implementation commitment.

## Implementation category

Web application or game-design tool (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Verify the source discussion; identify the actual game loop and input data; test a spreadsheet/model against playtests; interview additional designers; check existing balancing tools before considering a dedicated product.
- **Results:** No footage, game design document, balance model, playtest data, tool comparison, or market evidence was reviewed.

## Outstanding research questions

- What actual game loop, waves, plant roles, and win/loss conditions were intended?
- Which parameters are known and which need playtest calibration?
- Would a spreadsheet or existing design tool meet the need better than a web app?
- Is Lua export useful or safe, and how would exported values be validated?
- Does this remain distinct from OPP-07's map sizing/scope problem?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Imported source ID OPP-204. The report labels the opportunity inferred; a dedicated product need and feasibility are not established. |

## STREAM-008 cross-reference (added 2026-12-19)

- Possible relationship: [OPP-1005](OPP-1005-game-economy-progression-simulator.md) (game economy and progression simulator, from [STREAM-008 OBS-1001](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1001)). Both concern economy or balance math; the STREAM-008 evidence is one creator's remark about one prior game. Not merged.
