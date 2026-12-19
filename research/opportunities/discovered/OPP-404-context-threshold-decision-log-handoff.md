# OPP-404 — Context-threshold decision-log handoff

- **Opportunity ID:** OPP-404 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-004 Part 3
- **Original observation:** OBS-406
- **Source stream:** [STREAM-004 metadata](../../streams/STREAM-004-roblox-vibe-coding-4/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated across `#1`, `#3`, and `#4`; the source is the same creator's reports and does not establish prevalence.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-08 (context visibility and project handoff). OPP-404 emphasizes a threshold-triggered decision log/fresh-session workflow; OPP-08 covers context visibility and handoff. The scope distinction is provisional, possible duplication is unresolved, and no merge is made.

## Problem description

The report describes xQc questioning repeated history/context consumption, chat guidance about compaction, and concern that context alone may lose critical decisions. It infers a need for external decision logs and automatic fresh-session handoff around a 50–60% threshold. The report does not show an actual lost decision, failed resume, absent built-in capability, or cost caused by compaction. This candidate is closely related to OPP-08 and remains separately recorded because the source assigns OPP-404.

## Person affected

xQc is the reported user. Multi-session AI coders are Gemini's proposed broader audience; no additional users were interviewed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-004 | OBS-406 header: `32:58`–`34:45`, `44:10`–`44:35`, `50:15`–`50:28`, `52:58` (audio); Part 3: `#4:33:00, 44:15, 53:00` | The report quotes “all context again — insta token robbery” (`33:00`), advice to “do /compact around 50% context,” warnings about hallucinations after compaction (`44:15`, `53:00`), and xQc realizing context alone loses decisions (`34:35`). | Audio per report; no transcript independently checked. Part 2's final header time `52:58` differs from the body/Part 3 `53:00`; both are retained. No actual context loss or compaction result was tested. | [Report-only findings](../../streams/STREAM-004-roblox-vibe-coding-4/findings.md) |
| Earlier reports carried by Part 3 | `#1:55:55`; `#3:39:32` | Part 3 lists these as cross-video evidence for OPP-404. | Earlier-stream references are not new STREAM-004 evidence and are not independently re-reviewed here. | [Archived STREAM-004 report](../../streams/STREAM-004-roblox-vibe-coding-4/gemini-raw-analysis.md) |

## Frequency

Gemini labels the opportunity `Repeated` across `#1`, `#3`, and `#4`. The prior-video timestamps are carried forward by a consolidated report from the same creator. This does not establish independent users, a measured event count, or market frequency.

## Impact

Gemini estimates Medium. If critical decisions are lost during compaction or session changes, rework may result; no such loss, rework, delay, or cost is directly demonstrated in the supplied STREAM-004 account.

## Complexity

Gemini estimates Low. A reliable handoff would need to identify and preserve relevant decisions, project state, agent ownership, and resumable context; a threshold trigger would depend on client access and context measurement. Neither was specified or tested.

## Existing solutions investigated

No new product or feature audit was performed for STREAM-004. Existing OPP-08 records prior documentation research on context inspection, compaction, session resume, and local session history; those notes do not establish whether those features meet this exact workflow. No current client/version, handoff, decision-log, or competitor workflow was tested here.

## Proposed solution (Gemini; not validated)

An “Automated Context Threshold & Decision-Log Handoff CLI/Skill” that writes versioned `DECISIONS.md` / `STATE.md` and starts a fresh session when context reaches roughly 50–60%. This proposal is not a confirmed missing feature or implementation plan.

## Implementation category

CLI / workflow tooling (Gemini proposal). No implementation, AI skill, or separate repository is approved or included.

## Validation notes

- **Plan / checks:** Review the exact source and surrounding context; determine what was actually lost or difficult to resume; inspect the relevant client's context, compaction, resume, and memory features; identify required durable state; test a handoff on a project; compare existing products and measure benefit; resolve distinctness from OPP-08.
- **Results:** No source transcript, client, context window, decision log, session handoff, or implementation was independently checked.

## Outstanding research questions

- What decision or project state was actually lost or costly to recover?
- Which model/client/context measurement and compaction behavior were involved?
- Do built-in compaction, resume, memory, and project files already meet the need?
- What information must be written to `DECISIONS.md` / `STATE.md`, and how would correctness be checked?
- Can a safe threshold trigger be observed and acted on before compaction, including in-flight agents?
- Is OPP-404 a distinct threshold-triggered decision-log workflow or an overlapping formulation of OPP-08? Preserve both IDs until that question is reviewed.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-404 and Gemini's CONFIRMED / Medium / Low labels. The report describes context concerns and compaction guidance, not a demonstrated decision loss, missing feature, or validated product gap; possible overlap with OPP-08 remains open. |

## STREAM-008 cross-reference (added 2026-12-19)

- Possible relationship: [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) (selective context reset; [STREAM-008 OBS-1106](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1106)). OPP-404 concerns threshold handoff and decision logs; OPP-1105 concerns stale asset context. Distinct; not merged.
