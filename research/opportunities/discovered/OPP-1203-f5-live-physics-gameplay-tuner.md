# OPP-1203 — Drop-in `F5` live physics & gameplay tuner overlay

- **Opportunity ID:** OPP-1203 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1205 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated (`#8`, `#12`). In this stream: `46:05`–`46:55` and `01:01:05`–`01:01:30`, one session. The `#8` reference carries no timestamp.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-204](OPP-204-game-economy-wave-balance.md) (balance tuning; adjacent, different values), [OPP-205](OPP-205-lighting-atmosphere-presets.md) (presets; adjacent), [OPP-1206](OPP-1206-sequential-style-variant-batch-runner.md) (same session, different iteration loop), [OPP-1004](OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) (recompile/crash cost; adjacent cause).

## Problem description

At `46:05`–`46:55`, Lauren recommends asking the agent to build an in-game `F5` debug tuning menu so constants such as gravity, suspension, and acceleration can be changed while playing instead of waiting for agent re-compiles. xQc responds enthusiastically — `"like a DJ panel where you just turn a knob up and down"` — and requests it for `Ridge Rush` at `01:01:05`–`01:01:28`.

The report's problem statement is that non-developers "waste huge token/time cycles asking agents to edit single physics constants" and re-compile, instead of tuning sliders in-game. What the footage is reported to show: an experienced practitioner recommending the pattern and a streamer requesting it. It does not show the menu being built, used, or solving an observed problem.

## Person affected

Non-developer game creators iterating on feel: physics, camera, vehicle handling. Observed: one streamer on one Unreal Engine 5 project (`Ridge Rush`).

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `46:05`–`46:55` | Lauren describes the in-game tuning menu pattern | Audio (outside any visual window) | [OBS-1205](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1205) |
| STREAM-009 · Video 12 | `01:01:05`–`01:01:28` | xQc requests it for `Ridge Rush` | Audio (outside any visual window) | [OBS-1205](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1205) |
| STREAM-009 · Video 12 | `39:17`–`40:28` | Playtest HUD observed in a sampled window (context for the tuning target: `WHEELIE`, `STUNT POINTS`, `R Recover`, `P Pause`) | Visual, 0.07 fps | [Findings, Part 1 coverage](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/metadata.md) |

## Frequency

Gemini: Repeated (`#8`, `#12`). One timestamped instance here; the `#8` instance is unlocated, so recurrence is unverified.

## Impact

Gemini estimates High. Plausible consequence: slow iteration on game feel through recompile cycles. No measured cycle time, token count, or failed iteration is given in the report, although the same stream documents Live Coding crashes and re-import prompts in the previous video ([OPP-1004](OPP-1004-ue5-live-coding-crash-recovery-wrapper.md)) — which is corroborating context, not evidence for this record.

## Complexity

Gemini estimates Low. That estimate holds only if the target project already exposes constants in a bindable form. A "drop-in" plugin across Unreal, Unity, and Roblox is three separate implementations, and auto-binding arbitrary constants is the hard part; the report does not address it.

## Existing alternatives (not investigated)

- Engine-native debug tooling (Unreal console variables, Blueprint debug/watch values, `stat` commands) and Unity's inspector-while-playing were **not** checked. Engine-level live editing of values during play is a long-standing feature; whether it covers arbitrary gameplay constants in a packaged or AI-generated project is the open question.
- Existing debug-menu plugins for Unreal were not searched.
- No claim is made here that no solution exists.

## Proposed solution (Gemini; unvalidated)

A reusable overlay (Unreal UMG, Unity, Roblox Luau) that auto-binds exported constants to sliders, adds a "Copy Tuned JSON" button, and lets the user commit tuned values back to the coding agent.

## Implementation category

Plugin or desktop tool, per the report. Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

The clearest, most concrete workflow improvement in this stream, and the one least entangled with unsupported claims: the moment is easy to check, the mechanism is testable, and the value proposition does not depend on a demographic argument. Two caveats: the proposed multi-engine scope is understated as "Low" complexity, and the "Copy Tuned JSON" step presumes a constants-export convention that does not exist yet in the observed project.

## Unresolved questions and validation requirements

- Re-check `46:05`–`46:55` and `01:01:05`–`01:01:30` at source.
- Establish whether the menu was built in a later video; if it was, review it instead of building a generic plugin.
- Confirm that `Ridge Rush` exposes the constants (gravity, suspension, wheelie torque) in a bindable form.
- Compare against engine-native live tuning; measure whether recompile cycles are actually the bottleneck.
- Scope one engine first; treat cross-engine support as a separate proposition.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1205); report-only evidence, no footage verification. |

## STREAM-010 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1306 at `50:50`–`55:00` (inside the report's second Video 13 visual window at `0.04` fps). The reset/default-state aspect is reported at `54:50`–`55:00` with the quote *"reset all didn't reset it to the correct value"*.
- The report proposes snapshot/restore-defaults verification in this record. No before/after slider-state test is supplied, so the reset bug is not independently established.
- **Classification discrepancy retained:** Part 2 labels OBS-1306 `OBSERVED`, impact `Medium`; Part 3 labels the combined OPP-1203 row `CONFIRMED`, impact `High`.
- The same observation's Windows Firewall popup at `51:15` is a separate lead mapped to [OPP-1004](OPP-1004-ue5-live-coding-crash-recovery-wrapper.md), not merged into this tuner record.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1502 at 00:05:31–00:06:50 and OBS-1505 at 00:15:20–00:15:50, 00:46:50; tuning/debug requests.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
