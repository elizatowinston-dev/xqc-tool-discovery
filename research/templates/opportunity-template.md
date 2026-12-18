# Opportunity record template

Create one canonical file per distinct opportunity as `OP-NNN-short-name.md` in the folder matching its current lifecycle status. Search the register first; add further stream evidence to an existing ID instead of duplicating the opportunity. Move the same file when lifecycle status changes, preserving the ID and decision history. When importing a report with source-issued IDs such as `OPP-01`, preserve those IDs verbatim rather than converting or renumbering them.

```markdown
# OP-NNN — <short, neutral title>

- **Opportunity ID:** OP-NNN
- **Lifecycle status:** DISCOVERED | VALIDATED | APPROVED | REJECTED
- **Classification:** CONFIRMED | OBSERVED | INFERRED
- **Validation status:** UNVALIDATED | IN_PROGRESS | VALIDATED | NOT_VALIDATED | NOT_APPLICABLE
- **Created (UTC):** YYYY-MM-DD
- **Last updated (UTC):** YYYY-MM-DD
- **Related or duplicate opportunity IDs:** None identified

## Problem description

<Describe the task or problem without assuming a solution. Distinguish what the stream shows from interpretation.>

## Person affected

<Who experiences the problem? Use only what the evidence supports; otherwise state what is unknown.>

## Evidence

| Source stream ID | Exact timestamp (elapsed HH:MM:SS) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-NNN | HH:MM:SS | <quote or observable action and context> | <direct / observed / inferred; qualify as needed> | <YouTube link or stream record> |

## Frequency

<Observed count, time window, reviewed coverage, and relevant stream IDs. Use Unknown if not assessed.>

## Impact

<Who is affected and the observed or plausible consequence. State assumptions; use Unknown if not assessed.>

## Complexity

<Initial Low / Medium / High / Unknown estimate, with assumptions, dependencies, and reason. This is a planning estimate, not an implementation commitment.>

## Existing solutions investigated

<List products, workarounds, or workflows actually checked, with dates and findings; or state Not investigated. Do not claim no solution exists without evidence.>

## Proposed solution

<Describe a testable response to the problem, or state TBD. Separate the proposed approach from the evidence.>

## Implementation category

<Web application / mobile application / desktop application / browser extension / CLI or tool / data or automation / AI skill / workflow / other / TBD. This is a category only; implementation belongs in a separate repository.>

## Validation notes

- **Plan / checks:** <what remains to verify>
- **Results:** <what the evidence supports and what remains uncertain>

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| YYYY-MM-DD | DISCOVERED | <initial basis; cite stream IDs and timestamps> |
```

Classification meanings: **CONFIRMED** = the source explicitly states the problem or directly demonstrates the problem or its impact; **OBSERVED** = relevant behavior/context is visible, but the problem itself is not stated or demonstrated; **INFERRED** = a hypothesis from context without direct evidence of the problem. Lifecycle and validation statuses are separate: approval is an explicit decision to plan a project, not a confidence label. Keep this history when decisions change.
