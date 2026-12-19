# OPP-08 — Context visibility and project handoff

- **Opportunity ID:** OPP-08 (source-assigned ID; preserved)
- **Original observation:** OBS-08
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low

## Problem

Gemini reports visible context percentages and questions about their meaning, with a chat message about “context rot.” This may show that context usage was unfamiliar or salient in this session. The absence of automated compaction, session resumption, or handoff support is not demonstrated.

## Intended users (Gemini proposal)

AI coding tool users and developers.

## Evidence timestamps and source

- **Part 2 observation:** `39:32`, `55:50`–`56:00`, `01:01:02`–`01:01:27`, `01:02:41`; the report also cites a visual `29%` at `17:10`.
- **Part 3 register:** `39:32`, `55:55`, `01:01:02`, `01:02:41`.
- **Evidence status:** Gemini reports both visual context readings and spoken questions/chat. Only the `17:10` and `01:01:02`–`01:03:57` spans fall within its listed visual windows; none were independently inspected.

## Proposed solution (Gemini; not validated)

A CLI/skill that writes a durable `STATE.md` or memory graph from project context and triggers clean handoff at a configurable context threshold.

## Existing solutions investigated

Current Claude Code documentation describes `/context`, manual and automatic compaction, session resume/continue, and local session history. These features may address context management, but do not prove they preserve Roblox map geometry, agent ownership, or durable game-specific state. The exact client/version in the video and competing tools were not market-surveyed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Were the reported percentages and questions transcribed accurately, and which client/model/account was active?
- What state was actually lost or hard to resume: conversation, instructions, generated assets, spatial plan, agent status, or billing context?
- Do built-in compaction, resume, auto-memory, and project files already solve the user's real need?
- What durable information must a game-build handoff capture, and how would it be verified?
- Is there demand beyond this single stream, and what privacy implications arise from automatically collecting project state?

## Additional report-only evidence — STREAM-004

- **Observation:** OBS-406 reports questions about repeated context/history consumption, chat guidance to compact around 50% context, and a concern that context alone loses decisions (`32:58`–`34:45`, `44:10`–`44:35`, `50:15`–`50:28`, `52:58`). Part 3 reuses this context/handoff theme for new source ID OPP-404 and also cites `53:00`; the Part 2 header/body timestamp difference is retained in the [STREAM-004 review](../../streams/STREAM-004-roblox-vibe-coding-4/analysis-review.md).
- **Evidence status:** Audio claims per Gemini; no transcript or client was independently checked. The report does not demonstrate a specific lost decision, failed session handoff, or absence of built-in compaction/resume features.
- **Related opportunity:** New [OPP-404](OPP-404-context-threshold-decision-log-handoff.md) proposes threshold-triggered decision logs and fresh-session handoff. It may overlap this existing context visibility/project handoff record. Preserve both IDs and their separate report claims; scope distinction and duplication remain unresolved. No merge or status change is implied.
- **Cross-stream note:** The repeated references are reports about the same creator, not independent market validation.

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Context usage is reported; the missing-handoff claim and proposed automation remain hypotheses. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) (selective reset of rejected assets; [STREAM-008 OBS-1106](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1106)) and [OPP-1001](OPP-1001-unified-agent-heartbeat-context-budget.md) (context-budget display; [STREAM-008 OBS-1002](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1002)). Not merged.
