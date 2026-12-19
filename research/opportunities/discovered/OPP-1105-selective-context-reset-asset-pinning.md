# OPP-1105 — Selective context reset & asset archive pinning

- **Opportunity ID:** OPP-1105 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1106 (Video 11)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium–High
- **Initial complexity estimate (Gemini):** Low–Medium
- **Frequency (Gemini):** Repeated. In this stream: `#11` `37:40`, `47:05`–`47:40`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-08](OPP-08-context-and-handoff.md) (context visibility and handoff), [OPP-404](OPP-404-context-threshold-decision-log-handoff.md) (threshold handoff; possible overlap, not merged), [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (style and art direction).

## Problem description

The report says that a long-running agent session keeps reusing rejected models and lighting from earlier context. The user says `"it's using old models and old things to make new ones... the context is cooking him up hard"` (`47:05`–`47:15`). The user also says static preview images are not live frames (`37:40`). The report proposes a reset that keeps the map and gameplay code but removes rejected art.

The report does not measure context drift, and does not show that the agent reused specific rejected assets.

## Person affected

AI-assisted artists and developers in long sessions. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `34:55`–`36:05`, `37:40`, `47:05`–`47:40` | Static previews; stale context; reset wish | Audio (transcript) | [OBS-1106](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1106) |

## Frequency

Gemini: Repeated. One session in this stream.

## Impact

Gemini estimates Medium–High. Consequence described: iterations spent on stale assets. Not measured.

## Complexity

Gemini estimates Low–Medium. Dependencies: agent-context management and asset versioning. Not assessed.

## Existing alternatives investigated

Not investigated. Existing context-clear and compaction features were not checked in this record. See the related [OPP-08](OPP-08-context-and-handoff.md) and [OPP-404](OPP-404-context-threshold-decision-log-handoff.md) records for other streams' notes.

## Proposed solution (Gemini; unvalidated)

A selective "Archive & Purge" action that retires rejected asset versions from the active prompt context while keeping approved level geometry and gameplay code.

## Implementation category

Workflow or tool feature (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `34:55`–`47:40` against source. Test whether rejected assets were actually reused. Check the agent tool's own context-reset options.
- **Results:** Not performed.

## Unresolved questions

- Were the rejected models actually reused, or did the user only perceive that they were?
- Is a selective reset distinct from the threshold handoff in OPP-404?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1106). No footage or context-behaviour verification. |

## STREAM-010 related-only mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1309 at `01:22:00`–`01:23:40` (audio) concerns preserving intermediate character versions for comparison.
- This is related to asset versioning/pinning and the repository-assigned [OP-007](OP-007-model-version-gallery-and-rollback.md), but it does not show rejected assets being reused or a selective context reset failing.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
