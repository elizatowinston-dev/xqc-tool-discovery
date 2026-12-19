# OPP-07 — Map scope and world-budget guardrails

- **Opportunity ID:** OPP-07 (source-assigned ID; preserved)
- **Original observation:** OBS-07
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium

## Problem

Gemini reports repeated changes to desired map scale, building counts, and scope, followed by a statement about scraping the project and rebuilding zone by zone. This can support iteration or dissatisfaction in one build, if the transcript is accurate. It does not establish a missing quantitative guardrail or a formula that can infer ideal map dimensions from player count.

## Intended users (Gemini proposal)

xQc, indie game developers, and “vibe coders.”

## Evidence timestamps and source

- **Part 2 observation:** `23:13`–`23:40`, `40:35`–`42:10`, `56:41`–`57:00`, `01:05:15`–`01:06:35`, `01:08:25`–`01:09:05`; specific requests at `23:20`, `40:55`, `41:12`, `41:20`, and `01:05:50`.
- **Part 3 register:** `23:20`, `40:35`–`42:10`, `01:05:50`.
- **Evidence status:** The key numeric revision/scrap anchors are mostly outside the six visual windows; Gemini reports a full transcript but the transcript was not provided or independently checked. Timestamp variants are retained.

## Proposed solution (Gemini; not validated)

Map Scale & Scope Calculator plus structured milestone/prompt generation, using player count, density, district budgets, and generation gates.

## Existing solutions investigated

No quantitative map-budget product or comparable level-design workflow was surveyed for this import. The proposed `studs-per-player` model is a hypothesis, not a documented industry standard or validated calculation. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Were the revisions caused by incorrect generation, changing requirements, unclear prompts, or an intentionally exploratory stream?
- What game genre, gameplay loop, player count, movement speed, session length, and map density are being targeted?
- Can measurements from playtests support useful guardrails, and are they transferable between games?
- What existing map-design/level-design tools provide budgets, scale checks, or zone planning?
- Would users prefer constraints inside their coding agent, a design tool, a playtest loop, or no extra product?

## Related opportunity — STREAM-003

STREAM-003's reused OPP-04 row adds a proposed scale/traversal-time calculator to its map-annotation workflow. This may overlap with map-scope planning, but drawing/annotation, world-size budgeting, and movement-time estimation are distinct hypotheses; no merge or equivalence is assumed. See [OPP-04](OPP-04-map-annotation-bridge.md), [STREAM-003 opportunity mapping](../../streams/STREAM-003-roblox-vibe-coding-3/opportunities.md), and [STREAM-003 review](../../streams/STREAM-003-roblox-vibe-coding-3/analysis-review.md).

## Related opportunity — STREAM-002

New STREAM-002 record OPP-204 concerns game-economy and wave-balance modeling. It has a weak relationship to map-scope/planning tools, but the report describes a different problem. Keep the records distinct pending evidence review; no duplicate or merge is implied. See [OPP-204](OPP-204-game-economy-wave-balance.md) and [STREAM-002 review](../../streams/STREAM-002-roblox-vibe-coding-2/analysis-review.md).

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Repeated changes are reported; an ideal-map formula and demand for a calculator are not established. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1101](OPP-1101-explicit-tech-stack-build-target-lock.md) (explicit engine choice; [STREAM-008 OBS-1101](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1101)) and [OPP-1005](OPP-1005-game-economy-progression-simulator.md) (economy simulation). Distinct problems; not merged.
