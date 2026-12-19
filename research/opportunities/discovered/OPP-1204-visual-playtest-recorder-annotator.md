# OPP-1204 — Visual playtest recorder & annotator ("Point-to-Prompt")

- **Opportunity ID:** OPP-1204 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1206 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Repeated. In this stream: `47:20`–`50:57` and `01:00:05`–`01:02:20`; the visual content is confined to `49:31`–`50:57` (0.07 fps).
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** **[OPP-401](OPP-401-voice-to-spatial-playtest-bug-reporting.md) (STREAM-004; voice-to-spatial playtest reporting — possible overlap, not merged)**, [OP-004](OP-004-post-playtest-audio-state-qa-checklist.md) (post-playtest QA checks; adjacent), [OPP-902](OPP-902-multi-angle-3d-depth-checker.md) (visual defect checking; adjacent), [OPP-1206](OPP-1206-sequential-style-variant-batch-runner.md) (visual comparison; adjacent).

## Problem description

The report records Thariq advising that feedback be given by recording a short narrated playtest clip — `"record yourself playing the game and point at things"` (`47:20`–`47:45`) — rather than dictating comments. At `01:00:05`–`01:02:20`, xQc records a screen clip while narrating wheelie and suspension feedback. At `49:45`–`50:00` and `50:14`–`50:57`, Thariq shares two custom tools he built: a frame-timeline animation editor (`Kesar Meteor Leap`, with states such as `Anticipation` and `Smears`) and an infinite-canvas storyboard/feedback board with sprite sheets and arrow callouts.

The report's problem statement is a "text-only feedback bottleneck": pointing at a bad animation frame or a suspension bounce through speech-to-text "loses spatial and temporal precision".

The evidence has two sides the report does not reconcile. It shows that a rich visual-feedback workflow is valuable — and that **at least two bespoke tools for it already exist and are in use**. The gap described is therefore a productisation gap, not an absence of method.

## Person affected

Game developers and animators giving feedback on motion, feel, and visual defects. Observed: one streamer and one practitioner with self-built tooling.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `47:20`–`48:57` | Thariq recommends recording narrated playtest clips | Audio (outside any visual window) | [OBS-1206](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1206) |
| STREAM-009 · Video 12 | `49:31`–`50:57` | Thariq's X post showing the animation editor and the storyboard board | Visual, 0.07 fps (about 8 sampled frames in the window) | [OBS-1206](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1206) |
| STREAM-009 · Video 12 | `01:00:05`–`01:02:20` | xQc manually records a narrated clip | Audio (outside any visual window) | [OBS-1206](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1206) |

## Frequency

Gemini: Repeated. One session; two related moments (advice, then attempt). "Repeated" is not supported by a second timestamped instance in this video.

## Impact

Gemini estimates High. The observed consequence is a user acting on the advice by recording manually — which suggests the workflow is workable without a product, and undercuts the urgency claim. The claim that precision is lost in speech-to-text is plausible but not demonstrated; no mis-specified fix is shown.

## Complexity

Gemini estimates Medium. Screen recording, timeline scrubbing, and annotation are well-understood; automatic keyframe extraction "at spoken complaint timestamps" needs speech alignment and is the risky part. The report does not address how a complaint maps to a frame.

## Existing alternatives (not investigated)

- Thariq's two tools are shown but not examined; their capability, availability, or licensing is unknown. They are the most relevant existing alternatives in the report's own evidence.
- Generic screen recorders with annotation, and issue trackers with screenshot attachments, were **not** checked.
- No claim is made that no solution exists.

## Proposed solution (Gemini; unvalidated)

A lightweight desktop/web companion: record a 15–60 s playtest clip with microphone, auto-extract keyframes at spoken complaint timestamps, output an annotated contact sheet and a structured fix prompt for the agent.

## Implementation category

Desktop application or web companion, per the report. Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

The underlying behaviour is visible: an expert recommends visual feedback and the streamer tries it. The record's main weakness is that its own evidence shows bespoke tools already doing this, and the proposal does not explain what a generic product would add over them or over a screen recorder plus a chat message. It also overlaps OPP-401 (voice-to-spatial playtest reporting) closely enough that the two should be compared before either is built.

## Unresolved questions and validation requirements

- Re-check `47:20`–`50:57` and `01:00:10`–`01:02:20` at source; establish whether the two X-post tools are identified, downloadable, or described.
- Compare with OPP-401 and decide whether the records are the same underlying problem.
- Test whether spoken complaints align reliably with extractable frames in a real playtest clip.
- Establish whether existing screen recorders plus agent vision input already cover the workflow.
- Check whether the `01:00:05`–`01:02:20` clip was actually handed to the agent and what happened.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1206); report-only evidence. Possible overlap with OPP-401 recorded, not merged. |

## STREAM-010 mapping note — no new evidence asserted (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), Part 3 cites `#13: 01:18:00` for OPP-1204. That anchor aligns with OBS-1304's z-fighting discussion, not an OBS-1308 visual-playtest-recorder observation.
- The citation is retained as an unresolved mapping discrepancy in the [STREAM-010 desk review](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/analysis-review.md). It is **not** appended as corroborating evidence for this record.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-012 report-only reference (2026-12-19)

[OBS-1603 at 00:14:04–00:17:20, 00:35:00–00:35:35, 00:37:53–00:38:05; verbal playtest notes.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
