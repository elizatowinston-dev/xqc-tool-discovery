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

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Context usage is reported; the missing-handoff claim and proposed automation remain hypotheses. |
