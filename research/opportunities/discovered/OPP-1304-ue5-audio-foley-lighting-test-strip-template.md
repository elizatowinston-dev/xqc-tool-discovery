# OPP-1304 — UE5 audio foley & lighting test-strip template

- **Opportunity ID:** OPP-1304 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1304
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 13 `U2OC2o0ecRI`
- **Supporting observations:** OBS-1308 (Video 13)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** Medium
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Low
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1203](OPP-1203-f5-live-physics-gameplay-tuner.md) (live tuner; explicit bundle target in report), [OPP-1204](OPP-1204-visual-playtest-recorder-annotator.md) (playtest feedback; related), [OP-004](OP-004-post-playtest-audio-state-qa-checklist.md) (audio/pause QA; related), [OPP-205](OPP-205-lighting-atmosphere-presets.md) (lighting presets; related)

## Problem description

The report describes two custom test-room patterns: an audio foley corridor with multiple floor/shoe/carpet combinations and a lighting behaviour gallery with several lighting modes. Gemini infers that AI-built games lack standardized reusable A/B sensory test corridors.

The evidence is a reported manual workflow in audio-only intervals. Audio foley and lighting behaviour are distinct technical workflows bundled under one source opportunity ID.

## Person affected

xQc in the reported UE5 workflow; game audio and level designers are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 13 | `01:18:30`–`01:19:50`, `01:31:40`–`01:36:30`, `01:41:40`–`01:54:50` (audio) | Audio foley corridor: `10` solid floor surfaces × `5` shoe types + `5` carpet weaves + `F4` switcher + `35 Hz` rumble + `5` tracks. Lighting gallery: `5` rooms testing instant-off, fade, motion sensor, neon flicker, and darkness/revert | Audio/transcript; all intervals are outside stated visual windows | [OBS-1308](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1308) |
| STREAM-010 · Part 3 | `#13: 01:18:30–01:54:50` | Consolidated OPP-1304 row | Report claim only; continuous-looking range collapses separate Part 2 intervals and is not continuous evidence | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`; the report describes two related custom patterns in one video, not an independently counted recurrence across users.

## Impact

Gemini estimates **Medium**. Possible benefit is easier repeatable audio/lighting comparison, but no time saving, defect reduction, or user outcome is measured.

## Complexity

Gemini estimates **Low**. A sample template may be modest, but UE5 input bindings, audio/reverb controls, lighting modes, packaging, and compatibility with generated projects require testing. Bundling audio and lighting may increase scope.

## Existing solutions investigated

Not investigated externally. The report itself describes custom corridors/galleries as workarounds. OPP-1203, OPP-1204, OP-004, and OPP-205 are related existing records, but no reusable UE5 template, official audio/lighting API, or third-party alternative was evaluated.

## Proposed solution

**Reusable UE5 Audio Foley & Lighting Test-Strip Template** (Gemini proposal): a drop-in sample corridor with an `F4` switcher and 35 Hz/reverb sliders, bundled with OPP-1203.

## Implementation category

UE5 plugin / template / workflow (Gemini proposal only). No plugin, template, or implementation was created or approved.

## Preliminary assessment

The custom patterns are a reasonable lead for reusable test infrastructure. The report does not establish that no template exists, and the audio and lighting halves may need separate validation and scope decisions. The proposed bundle with OPP-1203 is not an observed requirement.

## Unresolved questions

- Are the audio and lighting test rooms better handled as one template or two distinct opportunities?
- Do existing UE5 audio/lighting debug tools or OPP-1203/OPP-1204/OP-004 workflows already cover the need?
- Can the `F4`, 35 Hz, and reverb controls be implemented reliably in the target project?
- What time or QA benefit is actually measured?
- Is the Part 3 continuous timestamp range supported by the source, or only a summary of separate intervals?

## Validation requirements

- Re-check the three audio intervals and distinguish them from Part 3's continuous range.
- Prototype or inspect a small reusable corridor/gallery and test UE5 input, audio, and lighting behaviour.
- Compare existing templates and related opportunity records before asserting a gap.
- Keep DISCOVERED / UNVALIDATED; do not treat bundling with OPP-1203 as approved scope.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1308 and Part 3 OPP-1304. Report-only workflow; no UE5 or footage testing. |

## STREAM-011 report-only reference (2026-12-19)

[OBS-1505 at 00:15:20–00:15:50 and 00:46:50; debug overlay proposal is related to the existing audio/lighting test strip, not identical.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
