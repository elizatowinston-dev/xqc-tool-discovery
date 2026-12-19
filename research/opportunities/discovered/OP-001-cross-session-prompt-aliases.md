# OP-001 — Portable cross-session prompt aliases

- **Opportunity ID:** OP-001 (repository-assigned; the source report did not issue a Part 3 ID)
- **Original observation:** OBS-503
- **Source stream:** [STREAM-005 metadata](../../streams/STREAM-005-roblox-vibe-coding-5/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated across `#1`–`#5`; same-creator recurrence claim, not independently reviewed.
- **Initial impact (Gemini estimate):** Low
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** None identified. This is a candidate for reusable command/alias definitions, not an inferred duplicate of context handoff or session routing.

## Problem description

The report says xQc repeatedly re-explained what “swarm” means in new projects or threads, quoting a request to remember the meaning and tell other groups. Gemini interprets this as a need for portable, cross-session prompt aliases. The report does not establish that no existing personal/project commands, skills, settings, or documentation could address it, or that the repeated explanation caused significant friction.

This Part 2 observation has a distinct problem statement and proposed response, but the source's Part 3 opportunity register contains no `OPP-*` row for it. The repository architecture assigns `OP-NNN` to distinct candidates lacking a source-issued ID. `OP-001` is therefore repository-assigned only; it is not a source ID, and no `OPP-503` is created.

## Person affected

xQc in the reported session. A broader group of AI coding tool users was not assessed.

## Evidence

| Source stream ID | Exact timestamp (elapsed) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-005 | `00:14:35`–`00:15:02` (report supplies `14:35`–`15:02`); quoted request at `00:14:38` | OBS-503 says xQc re-explained “swarm” and quotes: “remember in memory that when I say swarm you actually want... tell the other guys in the other groups as well!” | Audio/transcript claim per Gemini; no independent source review. The cross-video frequency is not supported by this single excerpt. | [Report-only findings](../../streams/STREAM-005-roblox-vibe-coding-5/findings.md) |

## Frequency

Gemini labels the issue `Repeated` across `#1`–`#5`. The STREAM-005 report describes one exchange; no count, prior-video detail, or independent recurrence check is available in this import. Same-creator recurrence is not market validation.

## Impact

Gemini estimates Low. The report does not quantify time lost, error, rework, or any other consequence.

## Complexity

Gemini estimates Low. A command/alias pack might be straightforward if the target client supports portable commands, but command distribution, scope, compatibility, and synchronization were not investigated.

## Existing solutions investigated

Not investigated. The report mentions `~/.claude/commands/` and a project-template repository as possible implementation locations, but does not establish their availability, adequacy, portability, or current use in the reported setup.

## Proposed solution (Gemini; not validated)

Shareable **AI Skill / Command Alias Bundle** with shorthand commands such as `swarm`, `verify`, `checkpoint`, and `budget-safe-mode`, distributed through user commands or a project template repository. This is a hypothesis, not an approved design or implementation specification.

## Implementation category

AI skill / workflow / command configuration (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Verify the cited exchange and prior-video references; inspect the exact client version and existing command/skill features; determine whether xQc already had a command definition; assess the actual cost of re-explaining; interview other users before estimating broader need.
- **Results:** No source, client configuration, existing command bundle, cross-user sample, or market evidence was checked.

## Outstanding research questions

- What did “swarm” mean in the user's workflow and what details had to be repeated?
- Was an existing memory, project command, or skill already configured?
- Could project-level and user-level aliases be shared safely across sessions and collaborators?
- Do other users experience a similar problem, and would they prefer a template, skill, or client-native feature?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Assigned repository ID OP-001 to the distinct Part 2 candidate because it has a problem, cited exchange, and proposed response and no matching record was found. The source did not assign an `OPP-*` ID; recurrence, impact, and product need remain unverified. |
