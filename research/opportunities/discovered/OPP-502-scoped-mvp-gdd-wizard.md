# OPP-502 — Scoped MVP game-design brief

- **Opportunity ID:** OPP-502 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-005 Part 3
- **Original observation:** OBS-501
- **Source stream:** [STREAM-005 metadata](../../streams/STREAM-005-roblox-vibe-coding-5/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** INFERRED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated across `#1`, `#2`, and `#5`; same-creator recurrence claim, not independently reviewed.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-04 (map annotation), OPP-07 (map scope), and OPP-204 (economy/wave planning) are adjacent design/planning topics, not assumed to be the same problem.

## Problem description

The report says xQc verbally brainstormed seven game concepts and that chat suggested asking multiple-choice questions and generating a game design document. Gemini infers that an unscoped spoken brainstorm before a build creates a need for a structured concept-to-MVP specification. The report does not establish that brainstorming caused a failed build, wasted tokens, or was a problem rather than exploratory ideation; nor does it establish that no adequate brief workflow exists.

## Person affected

The report names xQc in the described session and proposes indie developers / “vibe coders” as a broader audience. No broader user group was assessed.

## Evidence

| Source stream ID | Exact timestamp (elapsed) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-005 | `00:00:48`–`00:06:10`; also `00:04:30`–`00:04:45` (report supplies `00:48`–`06:10`, `04:30`–`04:45`) | OBS-501 says seven concepts were pitched before a new game at `10:54`; chat's `04:32` suggestion is quoted as “tell it to create a game design document... ask a lot of multiple-choice questions.” Part 3 cites `#5:00:48–04:45`, ending before the Part 2 observation's `06:10` endpoint. | Audio / transcript claim per Gemini; transcript and source audio were not independently checked. Part 2 and Part 3 timestamp ranges are retained without reconciliation. | [Report-only findings](../../streams/STREAM-005-roblox-vibe-coding-5/findings.md) |
| STREAM-001 and STREAM-002 | Not supplied for this specific candidate in STREAM-005 Part 3; it lists `#1` and `#2` without their individual timestamps or supporting observations. | Part 3 attributes this candidate to earlier reports, but the STREAM-005 report does not provide their underlying evidence or establish that they describe this same need. | Carry-forward claim only; do not treat as independently audited evidence. | [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md) · [STREAM-002 metadata](../../streams/STREAM-002-roblox-vibe-coding-2/metadata.md) |

## Frequency

Gemini labels frequency `Repeated` across `#1`, `#2`, and `#5`. This is an unverified same-creator recurrence claim. The STREAM-005 report describes one brainstorm episode; it gives no independent count, other-user sample, or market evidence.

## Impact

Gemini estimates Medium. A scoped brief might reduce rework if unclear goals are causing it, but the report gives no measured token spend, build failure, discarded work, or consequence attributable to the brainstorm.

## Complexity

Gemini estimates Low. The suggested wizard would need to capture a game's core loop, target players, monetization, and non-goals in useful questions and a portable spec; no question set, output quality, or workflow integration was tested.

## Existing solutions investigated

Not investigated for this candidate. The report proposes using an existing AI skill or a web wizard but does not compare built-in planning prompts, templates, documents, or game-design tools.

## Proposed solution (Gemini; not validated)

Interactive **Game Concept → Scoped MVP GDD Wizard** asking 8–10 multiple-choice questions and exporting `GAME_SPEC.md` plus `NON_GOALS.md`, as a Vercel free-tier web app or reusable AI skill. This is a proposal, not an approved design, project, or implementation specification.

## Implementation category

Web application or AI skill/workflow (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Verify the source conversation and prior-video references; determine whether a real build problem or token waste occurred; interview additional creators; compare existing prompts/templates and game-design workflows; test whether a short structured brief improves decisions without constraining exploration.
- **Results:** No source, prior report evidence, build history, token records, alternative workflow, or broader demand was checked.

## Outstanding research questions

- Did the brainstorm delay or derail a build, or was exploring ideas the intended activity?
- Which decisions were actually unresolved before prompting?
- Would an ordinary prompt/template or the user's current AI workflow suffice?
- Do intended users want a web wizard, reusable skill, or no additional tool?
- What evidence supports the `#1` and `#2` recurrence claim for this same candidate?
- How does this differ from map-scope planning (OPP-07), map annotation (OPP-04), and economy planning (OPP-204)?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-502 and Gemini's `INFERRED` classification. One report-described brainstorming episode and a chat suggestion do not establish a market gap, token waste, or a need for a new product. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1101](OPP-1101-explicit-tech-stack-build-target-lock.md) (explicit engine and build-target lock; [STREAM-008 OBS-1101](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1101)). Both concern agent scope decisions; the problems are distinct.
