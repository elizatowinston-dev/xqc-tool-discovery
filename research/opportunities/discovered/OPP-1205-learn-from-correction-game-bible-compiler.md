# OPP-1205 — Auto-"learn-from-correction" skill & Game Bible compiler

- **Opportunity ID:** OPP-1205 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1207 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated (`#5`–`#12`). In this stream: `47:48`–`48:45` and `54:25`–`55:05` (Part 3 cites `54:25`–`54:55`), one session.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OP-001](OP-001-cross-session-prompt-aliases.md) (the repository mapping for `OPP-604`, which the report says this would wrap), [OPP-08](OPP-08-context-and-handoff.md) (context and handoff), [OPP-404](OPP-404-context-threshold-decision-log-handoff.md) (decision log at context thresholds), [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) (selective reset and pinning). None merged.
- **Source-ID note:** the report's proposed solution says it wraps `OPP-604`, which has no definition in this report. Per the repository mapping, `OPP-604` → OP-001 (STREAM-006).

## Problem description

At `47:48`–`48:45`, the report records Thariq describing a persistent "Game Bible" workspace — art styles, script, references, mechanic specs — that every new session reads. At `54:25`–`54:55`, Lauren describes the self-improving loop `"every time I correct you, save it as a skill"`.

The report's problem statement is that corrections made in one chat evaporate in the next, forcing users to repeat preferences, art rules, and constraints. What the footage is reported to show: two practitioners describing practices they use. It does not show a correction being lost, a re-prompt, or a before/after.

## Person affected

Multi-session AI coding users, particularly creators with durable project preferences. Observed: a streamer and two practitioners.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `47:48`–`48:45` | Thariq describes a persistent `Game Bible` workspace | Audio (outside any visual window) | [OBS-1207](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1207) |
| STREAM-009 · Video 12 | `54:25`–`55:05` | Lauren: `"every time I correct you, save it as a skill"` | Audio (outside any visual window) | [OBS-1207](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1207) |
| STREAM-006 / STREAM-008 | earlier streams | Existing records covering cross-session preference loss | Report-only elsewhere; not STREAM-009 evidence | [OP-001](OP-001-cross-session-prompt-aliases.md), [OPP-08](OPP-08-context-and-handoff.md) |

## Frequency

Gemini: Repeated (`#5`–`#12`) with no timestamps for the earlier videos. In this stream: two remarks in one session. The repository already holds related records from earlier streams, but their evidence is also report-only.

## Impact

Gemini estimates High. Observed consequence: none. The problem is asserted through advice, not through a demonstrated loss. This is the weakest evidence-to-impact link among the new records.

## Complexity

Gemini estimates Low. Detect-a-correction and draft-a-diff are tractable; deciding *which* corrections deserve persistence, deduplicating conflicting rules, and keeping the file small enough to matter are not addressed.

## Existing alternatives (not investigated)

- Claude-Code-style `CLAUDE.md`/`skills/` conventions, Cursor rules files, and repository instruction files already provide persistent project context. Their adequacy was **not** checked here, and the report's own evidence shows one practitioner already using a `skills/` directory (OBS-1202 at `33:57`).
- The report's proposed solution assumes those conventions; portability to Codex or other agents is unverified.
- No claim is made that no solution exists.

## Proposed solution (Gemini; unvalidated)

A lightweight MCP hook or CLI that detects user corrections, drafts a diff into `PROJECT_BIBLE.md` or `skills/`, and asks for one-click confirmation — described as "wrapping `OPP-604`".

## Implementation category

AI skill, MCP hook, or CLI, per the report. Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

A recurring theme in the register (cross-session memory), restated with fresh testimony rather than new evidence. The proposal is narrow enough to test: capture one correction, propose one diff, measure whether the next session honours it. It should be scoped under the existing records (OP-001, OPP-08, OPP-404, OPP-1105) rather than developed as an independent product, but no merge is performed here.

## Unresolved questions and validation requirements

- Re-check `47:48`–`48:45` and `54:25`–`55:05` at source; resolve the Part 2 / Part 3 end-time difference (`55:05` vs `54:55`).
- Find at least one instance in any stream where a correction was visibly repeated in a later chat; without that, the problem remains inferred.
- Compare with OP-001, OPP-08, OPP-404, and OPP-1105 and decide whether this is a distinct opportunity or an implementation detail of an existing one.
- Establish whether vendor-native instruction files and skills already satisfy the need.
- Define what a "correction" is well enough to test precision and recall.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1207); report-only evidence. `OPP-604` mapped to OP-001, not re-created. |

## STREAM-010 mapping note — no new evidence asserted (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), Part 3's composite `OPP-1201 + OPP-1205` row cites `#13: 01:22:00`. OBS-1309 at that time concerns model-version galleries, not forgotten corrections or a Game Bible.
- The conflicting reference is preserved in the [STREAM-010 mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) and related to [OP-007](OP-007-model-version-gallery-and-rollback.md). It is **not** appended as corroborating evidence for this record.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1509 at 00:38:25–00:44:25, 00:48:30–00:48:45, 00:51:30–00:51:50; reported spec changes and HUD request.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
