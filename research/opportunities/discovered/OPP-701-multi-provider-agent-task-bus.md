# OPP-701 — Multi-provider agent task bus

- **Opportunity ID:** OPP-701 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observations:** OBS-701 and OBS-705 (Video 7)
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBS-701 `CONFIRMED`; OBS-705 `OBSERVED`; Part 3 OPP-701 `OBSERVED`. Preserve the difference; all are report-only labels.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** OBS-701 and OBS-705 are labelled `Repeated`; the report describes one multi-provider coordination episode and one undelivered cross-chat note. No independent count or other-user sample is supplied.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-201 (concurrent Studio-session write coordination), OPP-302 (chat-session routing/ownership cues), and OPP-301 (spatial contract conflicts). These are adjacent coordination concerns, not the same multi-provider task-bus problem; no merge is assumed.

## Problem description

The report says xQc tried to coordinate Claude and OpenAI Codex/Astra, that Claude created `to_astra.md` / `from_astra.md` mailbox files and warned about concurrent edits, and that a later cross-chat note could not be delivered because a named chat was not found. If accurate, these describe friction in routing work and delivering messages across agents/providers. The report does not establish that a multi-provider task bus is absent, that the two events share a cause, that file locking/acknowledgments would solve them, or that a local CLI/web dashboard is preferred. OBS-701's Part 2 problem statement also mentions unified billing, but the Part 3 OPP-701 row omits that element; billing visibility is tracked under existing OPP-02 and is not treated as a separate OPP-701 need.

## Person affected

xQc in the reported workflow. “Multi-model AI developers” are Gemini's proposed broader users; no broader user group was assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-701: `05:35`–`06:58`, `16:05`–`19:15`, `19:31`–`20:35`, `21:11`–`21:25`; Part 3 OPP-701: `#7:20:28` | Report describes multiple AI providers, difficulty making them collaborate, a filesystem mailbox, and a warning that two teams editing the same files could overwrite one another. It says Codex CLI was installed within Claude Code to invoke another model. | `05:35`–`06:58` is audio-only; `16:05`–`19:15` is mostly transcript-only except the first second of a claimed visual window; `19:31`–`20:35` and `21:11`–`21:25` overlap claimed visual coverage. No source or local files were inspected. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |
| STREAM-006 | OBS-705: `25:33` (visual); Part 3 OPP-701: `#7:25:33` | The report quotes a screen message saying a short note for `comms-log` was not delivered because the chat could not be found. | Within the report's `25:00`–`26:17` visual window, but not independently checked. This one message does not establish a general silent-drop rate or a shared cause with the filesystem mailbox. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels both observations `Repeated`; Part 3 cites `20:28` and `25:33`. The report gives no independent count of messages, dropped tasks, providers, or users. These two reported mechanisms may be distinct and are not evidence of market demand.

## Impact

Gemini estimates High. Concurrent editing could overwrite changes and a missing-chat message could delay work if the report is accurate, but no overwrite, lost task, downstream error, duration, or cost was measured.

## Complexity

Gemini estimates Medium. A reliable bridge would need provider-specific task dispatch, identity, file/workspace boundaries, locking, message persistence, acknowledgments, retries, and failure recovery; the report does not establish available APIs or feasible enforcement.

## Existing solutions investigated

Not investigated for STREAM-006. No provider APIs, current agent orchestration tools, message queues, filesystem coordination features, or task-bus products were tested. OPP-201's Studio write coordination and OPP-302's user-facing chat routing are not proof that the same solution applies here.

## Proposed solution (Gemini; not validated)

A local Multi-LLM Agent Router / MCP Bridge with a structured task queue (claim, lock, execute, review, release) and a persistent event bus with acknowledgments, dead-letter queue, and retries. This is a combined source proposal, not a validated product specification. Unified billing references overlap the separate OPP-02 candidate and are not included as a new OPP-701 requirement.

## Implementation category

CLI / local coordination tool / workflow integration (Gemini proposal); no application or implementation was created or approved.

## Validation notes

- **Plan / checks:** Verify the described provider setup and message failure; inspect provider/client capabilities; determine whether the mailbox was actually used and whether any writes conflicted; reproduce a missing-chat delivery; identify current queue, locking, and retry controls; separate task routing, file ownership, and message persistence.
- **Results:** No footage, transcript, provider account, CLI, workspace, mailbox, message log, file write, or task outcome was independently inspected.

## Outstanding research questions

- Which exact Claude, OpenAI/Codex/Astra and other provider versions were used, and what does “Astra 6.3” denote in this report?
- Was the filesystem mailbox actually used, and did any concurrent write overwrite another task?
- Was the `comms-log` message a failed delivery, stale chat name, closed conversation, or another issue?
- Can current clients expose reliable task/message APIs, acknowledgments, and file ownership?
- Should provider routing, file locking, persistent messaging, and spend visibility be separate opportunities?
- How does this differ from OPP-201's Studio locks and OPP-302's chat navigation/routing problem?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-701 and the different Part 2/Part 3 classifications. The report gives a proposed bridge, but its message/task failures, shared cause, feasibility, and user demand remain unverified. |


## Additional report-only evidence — STREAM-007

STREAM-007 report-only: OBS-810 describes a cross-vendor voice handoff and wrong-window capture. It may broaden the existing task-bus/handoff concept; no equivalence is assumed and status remains DISCOVERED / UNVALIDATED.

[STREAM-007 findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md).

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1002](OPP-1002-hierarchical-studio-coordinator-tree.md) (work-stealing and straggler re-dispatch). [STREAM-008 OBS-1102](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1102) is proposed in report Part 2 as an extension of this record, but Part 3 maps the same evidence to OPP-1002. The mapping is unresolved; this record is not changed.

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 composite row `OPP-701` + `OPP-1002`, citing `#12: 02:13` and `#11: 24:22`.
- `#12: 02:13` is the start of the report's first visual window. Part 1 describes a two-worker file-conflict log there (`"Two tests also confirmed that two workers can't claim the same file"`), but **no observation timestamp includes `02:13`** (desk review T-11), so the claim has no addressable record.
- `#11: 24:22` belongs to the new Video 11 window and is recorded against [OPP-1002](OPP-1002-hierarchical-studio-coordinator-tree.md); it is not task-bus evidence.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-010 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1305 at `41:08`, `45:20`–`45:45` (audio). The report quotes concern that feedback to one chat can distract it from finishing tasks and proposes **Queued Feedback Mode (`Wait Until Checkpoint`)** inside OPP-701 / OPP-1001.
- This is a report-only task-queue/feedback lead. It does not show a checkpoint, message log, or reproduced interruption.
- Part 3's composite `OPP-601 + OPP-701` row cites `#13: 45:20`; only the queued-feedback aspect belongs to OPP-701. **No new RAM/USB/resource evidence is attributed to OPP-601.**
- **Related records:** [OPP-1001](OPP-1001-unified-agent-heartbeat-context-budget.md) (solution reference only) and [OPP-302](OPP-302-multi-agent-session-router.md) (chat routing; not merged).
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-012 report-only reference (2026-12-19)

[OBS-1608 at 00:53:03–00:53:20 and 00:54:20–00:54:45; reported stopped/pending jobs and request for parallel work.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
