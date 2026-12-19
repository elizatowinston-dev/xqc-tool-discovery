# OPP-1106 — Untrusted prompt & skill sandbox scanner

- **Opportunity ID:** OPP-1106 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1108 (Video 11)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Repeated (`#6`, `#11`). In this stream: `#11` `45:25`, `50:25`–`51:20`; Part 3 also cites `#6` `31:35`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-602](OPP-602-scoped-agent-permission-policies.md) (permission modes; the `#6` `31:35` range is recorded there under a different aspect), [OPP-702](OPP-702-streamer-privacy-curtain.md) (live-stream exposure; related), [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (same moment of pasting prompts).

## Problem description

The report says that during a live stream, the user copied a prompt or repo snippet from chat into a privileged computer-use agent, saying `"is this going to cook my brain? I'm sending it... I don't know what I'm looking at but just do that"` (`50:45`–`51:20`).

The report infers prompt-injection and supply-chain risk from this. It does not reproduce the prompt, and it does not show that the content was malicious or that any harmful action occurred.

## Person affected

Live-coding streamers and AI-agent users who run third-party prompts, skills, or repositories with broad permissions.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `45:00`–`45:10`, `50:20`–`51:20` | Pasting an unverified prompt or repo into an agent | Audio (transcript) | [OBS-1108](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1108) |

## Frequency

Gemini: Repeated (`#6`, `#11`). Within this stream: one passage. The `#6` `31:35` citation is not a STREAM-008 timestamp.

## Impact

Gemini estimates High. Consequence described: possible exfiltration, destructive commands, or suspicious MCP endpoints. These are risks, not observed effects.

## Complexity

Gemini estimates Medium. The proposal is a scanner for prompts, repos, and skill files. Feasibility and coverage not assessed.

## Existing alternatives investigated

Not investigated. Existing prompt, skill, and MCP scanning tools were not checked.

## Proposed solution (Gemini; unvalidated)

A lightweight CLI or browser extension that inspects pasted prompts, GitHub repos, and `SKILL.md` files for exfiltration instructions, destructive shell commands, or suspicious MCP endpoints before they run in privileged mode.

## Implementation category

CLI or browser extension (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `45:00`–`51:20` against source. Confirm what was pasted without reproducing sensitive content. Check whether the agent prompted for approval before running it.
- **Results:** Not performed.

## Unresolved questions

- What did the pasted content contain, and did the agent run anything harmful?
- Would a scanner miss or over-flag prompts in ways that matter?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1108). No footage or content verification. |
