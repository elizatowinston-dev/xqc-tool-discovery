# OPP-1101 — Explicit tech-stack contract & build-target lock

- **Opportunity ID:** OPP-1101 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1101 (Video 11)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated. In this stream: one instance (`15:25`–`17:15`).
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1003](OPP-1003-editor-agent-workspace-path-preflight.md) (Part 4 groups it with this record; not merged), [OPP-07](OPP-07-map-scope-guardrails.md) and [OPP-502](OPP-502-scoped-mvp-gdd-wizard.md) (scope control; related, distinct).

## Problem description

The report says that, when asked to build a UE 5.9 C++ game, the agent first built a browser WebGL prototype to get a preview running quickly. The user objected. The agent later stated on screen: `"You didn't ask for a browser game. I chose WebGL to get a preview running quickly, and that was the wrong engine choice for Missed."`

The report describes this as a silent substitution, but the agent's on-screen statement shows that it made the choice and later acknowledged it. The desk review does not establish whether the instructions named the engine explicitly.

## Person affected

Users who ask an AI agent for a specific engine or stack. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `15:25`–`16:52` (window); `15:25`–`17:15` (observation block) | WebGL prototype; user objection; agent apology | Visual (0.08 fps) + audio | [OBS-1101](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1101) |

## Frequency

Gemini: Repeated. One instance in this stream. The report's frequency label is not supported by a second instance here.

## Impact

Gemini estimates High. Consequence described: wasted build time and a wrong-engine preview. Not measured.

## Complexity

Gemini estimates Low. The report proposes a mandatory manifest such as `target_engine: "UE5.9"`. Feasibility not assessed.

## Existing alternatives investigated

Not investigated. Agent project-manifest and engine-pinning features were not checked.

## Proposed solution (Gemini; unvalidated)

A mandatory project manifest that pins the target engine at workspace creation. It would block WebGL, HTML, or mock fallback builds unless the user explicitly approves a temporary preview.

## Implementation category

Workflow or configuration guard (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `15:25`–`17:15` against source. Confirm what the user asked for before the WebGL build. Test whether a manifest-based guard changes agent behaviour.
- **Results:** Not performed.

## Unresolved questions

- Did the user name UE 5.9 explicitly before the WebGL build?
- Would a manifest prevent the failure, or would the agent ignore it?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1101). No footage or instruction-history verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-1101`, citing `#11: 15:50` and `#12: 25:55`–`26:25`.
- OBS-1204 (`#12: 25:55`–`26:25`, audio) records xQc finding that a quickly "completed" replication scene is a static picture with no playable camera. The report folds this into two extensions of this record: a **Playable Camera / Control Smoke Test** and a **Capability Warning Matrix** (e.g. flag human-face generation, recommend MetaHuman).
- `#11: 15:50` has **no observation behind it**; STREAM-008's OBS-1101 covers `15:25`–`17:15` and its record cites `15:25`–`16:52` (desk review T-8).
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
