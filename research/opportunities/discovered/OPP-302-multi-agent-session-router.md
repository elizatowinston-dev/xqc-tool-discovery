# OPP-302 — Multi-agent session routing and ownership cues

- **Opportunity ID:** OPP-302 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-003 Part 3
- **Original observation:** OBS-303
- **Source stream:** [STREAM-003 metadata](../../streams/STREAM-003-roblox-vibe-coding-3/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated within the reported session; no recurrence across other users was assessed.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-10 (spatial status for parallel agents). A session router/ownership cue is distinct from a map-based status or rollback dashboard; no equivalence is assumed.

## Problem description

The report says xQc used at least four named chats (`MAIN`, `FUNCTIONALITY`, `ISLAND`, `CARS`), sent prompts to the wrong chat, forgot which agent owned a bug, asked how to rename/organize sessions, and misclicked targets. If accurate, this is one user's multi-session routing and ownership-confusion episode. It does not establish that the desktop UI lacks labels or warnings generally, or that a separate router is needed.

## Person affected

xQc in the reported session; broader multi-agent developers are Gemini's proposed audience, not an independently assessed user group.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-003 | `06:10`, `16:30`, `17:56`, `19:20`, `20:15`, `23:05` (OBS-303; Part 3 repeats these anchors) | The report quotes “I'm in the wrong chat” at `06:10`, “change titles for each session” at `16:30`, and “who was working on that? I forgot” at `17:56`; it lists misclicks at the later times. | Visual + audio per report. Only `16:30` falls inside a stated visual window (`16:17`–`17:24`); the other events are outside all four windows. No UI or transcript was independently checked. | [Report-only findings](../../streams/STREAM-003-roblox-vibe-coding-3/findings.md) |

## Frequency

Gemini labels the issue repeated, describing multiple confusions in one session. There is no measured misrouting count, other-user sample, or cross-session recurrence count.

## Impact

Gemini estimates Medium. Misrouted prompts could waste time or alter the wrong project/session, but no quantified rework or damage is supplied.

## Complexity

Gemini estimates Low. A wrapper would still need access to session identity, send events, and domain/folder ownership; the report does not establish that a desktop wrapper can reliably intercept or prevent sends.

## Existing solutions investigated

No targeted review of the exact chat client's session naming, pinning, color labels, shortcuts, send confirmation, or APIs was completed. Existing OPP-10 addresses spatial visibility/agent status, not this reported chat-routing interaction.

## Proposed solution (Gemini; not validated)

“Color-Coded Session Router & Ownership Dashboard” / “Multi-Agent Session Router & Ownership Dashboard” with owned folders/domains, persistent labels, and warnings before mismatched prompts are sent. This is a hypothesis, not an approved design.

## Implementation category

Desktop application / local web UI / workflow wrapper (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Resolve the source URL; verify the quoted episodes; inspect exact client/version and built-in session organization; determine whether mistakes caused rework; observe additional users; test what APIs/events a safe router can actually intercept.
- **Results:** No footage, client configuration, UI capabilities, or market evidence was independently checked.

## Outstanding research questions

- Which client UI and version were used, and what naming/color/pinning controls existed?
- Did wrong-chat prompts reach the wrong agent or change project state?
- Is domain ownership stable enough to label automatically?
- Can a wrapper reliably intercept send actions without breaking client behavior or exposing prompt contents?
- Do other parallel-session users experience the same issue, and do existing UI controls suffice?
- How does this differ from OPP-10's spatial agent status/ownership dashboard?

## Related report-only evidence — STREAM-005 (Part 2 reference only)

- **Observation:** OBS-506 reports xQc asking “wait how do you go back to main?” at `31:20`–`31:35` while navigating between projects, folders, and background agent panes. Part 2 explicitly proposes a lightweight session-switcher / dashboard launcher and tags it `(OPP-302)`.
- **Part 3 discrepancy:** STREAM-005 Part 3 does not include OPP-302. Preserve the Part 2 reference and omission; do not create a Part 3 row or treat the source's five-video register as mapping this ID.
- **Source classification / estimates (Gemini):** OBS-506 is `INFERRED`, with Low impact, Occasional frequency, and Low complexity. These labels apply to the report's navigation-switcher candidate, not as a revised estimate for OPP-302's existing wrong-chat/ownership problem.
- **Scope/evidence status:** Audio claim per Gemini; no source, transcript, or client UI was independently checked. This is a navigation question and may be adjacent to the existing multi-session routing problem, but it does not show a wrong-chat send, forgotten ownership, misclick, or missing built-in session control. It is not counted as corroborating evidence for OPP-302's existing problem statement, and no frequency/classification/status change is made.
- See the [STREAM-005 opportunity mapping](../../streams/STREAM-005-roblox-vibe-coding-5/opportunities.md) and [desk review](../../streams/STREAM-005-roblox-vibe-coding-5/analysis-review.md).

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-302. The report gives several one-session confusion examples, but general UI absence and demand remain unverified. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1002](OPP-1002-hierarchical-studio-coordinator-tree.md) (hierarchy and ownership view; from [STREAM-008 OBS-1003](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1003)). OPP-302 concerns wrong-chat routing; OPP-1002 concerns hierarchy display and scheduling. Distinct; not merged.
