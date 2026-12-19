# OP-001 — Portable cross-session prompt aliases

- **Opportunity ID:** OP-001 (repository-assigned canonical ID; STREAM-005 did not issue a Part 3 ID; STREAM-006 source ID OPP-604 maps to this existing candidate)
- **Original observation:** OBS-503; additional related observation OBS-604
- **Source streams:** [STREAM-005 metadata](../../streams/STREAM-005-roblox-vibe-coding-5/metadata.md) · [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** STREAM-005 says repeated across `#1`–`#5`; STREAM-006 Part 3 carries `#5` and `#6`. Same-creator recurrence claims; the earlier-video events were not independently reviewed in these imports.
- **Initial impact (Gemini estimate):** Low
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-302 (session routing) and OPP-404 (context/decision-log handoff) are adjacent but distinct; no merge is assumed. This record concerns reusable command/alias definitions.

## Problem description

The report says xQc repeatedly re-explained what “swarm” means in new projects or threads, quoting a request to remember the meaning and tell other groups. Gemini interprets this as a need for portable, cross-session prompt aliases. The report does not establish that no existing personal/project commands, skills, settings, or documentation could address it, or that the repeated explanation caused significant friction.

This STREAM-005 Part 2 observation has a distinct problem statement and proposed response, but that report's Part 3 opportunity register contains no `OPP-*` row for OBS-503. The repository architecture assigns `OP-NNN` to distinct candidates lacking a source-issued ID, so OP-001 is repository-assigned only; STREAM-005 did not issue `OPP-503`, and none is created. STREAM-006 later issues a different source ID, `OPP-604`, for a closely matching report-only candidate; that source ID maps to this existing canonical record.

## Person affected

xQc in the reported session. A broader group of AI coding tool users was not assessed.

## Evidence

| Source stream ID | Exact timestamp (elapsed) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-005 | `00:14:35`–`00:15:02` (report supplies `14:35`–`15:02`); quoted request at `00:14:38` | OBS-503 says xQc re-explained “swarm” and quotes: “remember in memory that when I say swarm you actually want... tell the other guys in the other groups as well!” | Audio/transcript claim per Gemini; no independent source review. The cross-video frequency is not supported by this single excerpt. | [Report-only findings](../../streams/STREAM-005-roblox-vibe-coding-5/findings.md) |
| STREAM-006 | `13:25`–`14:05` (OBS-604, audio); Part 3 source ID OPP-604 cites `#5` and `#6:13:25`–`14:05` | The report says xQc asked for a general Claude thread / portable user rules so shorthand such as “swarm,” “checkpoint,” and “tell the other guys” works across threads/projects. | Audio/transcript claim per Gemini; no independent source review. The `#5` carry-forward is not detailed or rechecked in this attachment. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

STREAM-005 labels the issue `Repeated` across `#1`–`#5`; STREAM-006 Part 2 labels OBS-604 repeated (`#5`, `#6`) and Part 3 source ID OPP-604 carries those references forward. The two available observation descriptions are report-only; earlier-video details and comparability are not independently checked. Same-creator recurrence is not market validation.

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

## Additional report-only evidence — STREAM-006

- **Observation / source ID:** OBS-604; the report's Part 3 reuses source ID OPP-604 for a global user-rules / command-alias proposal. Map OPP-604 to this existing repository-assigned OP-001; do not create a second canonical record.
- **Report description:** xQc reportedly asks for a general Claude thread and portable rules so shorthand such as “swarm,” “checkpoint,” and “tell the other guys” works across projects/threads (`13:25`–`14:05`, audio per report). No source audio, client configuration, or command pack was checked.
- **Source labels / estimates (Gemini):** `CONFIRMED`; Medium impact; Low complexity; `Repeated` (`#5`, `#6`). Preserve these as STREAM-006's estimates; they do not replace OP-001's original Low impact estimate or establish a broader market.
- **Evidence status:** Report-only. The Part 3 `#5` reference is a carry-forward with no timestamp/details in this attachment. This is same-creator recurrence, not independent validation.
- **Related concepts:** OPP-302 session routing and OPP-404 context/decision-log handoff remain distinct; no merge or status change is implied.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Assigned repository ID OP-001 to the distinct STREAM-005 Part 2 candidate because it has a problem, cited exchange, and proposed response and no matching record was found. STREAM-005 did not assign a source `OPP-*` ID. Recurrence, impact, and product need remain unverified. |
| 2026-12-18 | Added report-only evidence; status unchanged | Mapped STREAM-006 source ID OPP-604 / OBS-604 to the existing alias candidate. The report's Medium/Low estimates are retained separately from prior estimates; no validation or merge was made. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OP-005](OP-005-viewer-suggestion-intake-triage.md) (viewer suggestion intake; [STREAM-008 OBS-1007](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1007)) and the STREAM-008 colloquial-term observation [OBS-1008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1008), which the report maps to OPP-804 + OPP-604. OBS-1008 is a terminology-to-action mismatch, which may overlap with this alias record. Not merged.
