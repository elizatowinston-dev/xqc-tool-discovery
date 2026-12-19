# OPP-1404 — AI anime post-mix & styled subtitle tool

- **Opportunity ID:** OPP-1404 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1404
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 14 `de6EZdLnBkU`
- **Supporting observations:** OBS-1405 (Video 14)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** Medium
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Low–Medium in Part 2; Low–Med in Part 3
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1402](OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) (AI-video workflow; related), [OP-004](OP-004-post-playtest-audio-state-qa-checklist.md) (audio/pause QA; adjacent, not equivalent)

## Problem description

The report lists complaints about generated SFX, missing music, bad English dub, and subtitle placement/spoiler friction. xQc reportedly wants subtle bottom-overlay English subtitles over Japanese audio rather than thick black-bar subtitles. Gemini infers a need for post-generation audio mixing and styled subtitle formatting.

Audio mixing and subtitle formatting are separate workflows combined under one source ID. The report supplies no source stems, separated tracks, subtitle file, or generator output for testing.

## Person affected

xQc in the reported AI-anime workflow; AI video creators are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 14 | `21:30`, `26:10`, `30:50`, `41:55`–`42:05`, `57:50`–`58:05` (audio) | Complaints about generated SFX, missing music, bad English dub, and subtitle placement; quotes at `41:55` and `26:10` | Audio/transcript; all intervals are outside stated visual windows | [OBS-1405](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1405) |
| STREAM-010 · Part 3 | `#14: 21:30, 26:10, 30:50, 41:55, 57:50` | Consolidated OPP-1404 row | Report claim only; selected anchors | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`; several complaints are listed in one video, but no independent count or other-user sample is supplied.

## Impact

Gemini estimates **Medium**. Possible consequences are poor audio/subtitle experience and post-production rework, but no measured outcome is supplied.

## Complexity

Gemini estimates **Low–Medium / Low–Med**. FFmpeg mixing and ASS subtitles are established technical building blocks in principle, but clean-stem extraction, dub replacement, music ducking, codec/filter support, rights, and usability require testing. The two halves may warrant separate scope.

## Existing solutions investigated

Not investigated externally. The report mentions generated SFX/music/dub and `.srt`/`.ass` subtitles, plus a proposed local FFmpeg wrapper/web companion. OPP-1402 and OP-004 are related records, but no actual post-mix, stem-separation, dubbing, or subtitle alternative was evaluated.

## Proposed solution

**AI Anime Post-Mix & Styled Subtitle Tool** (Gemini proposal): a local FFmpeg wrapper / web companion adding background music ducking, SFX mute/replace, and clean bottom-margin ASS subtitles over Japanese audio.

## Implementation category

Local CLI/tool or web companion / media workflow (Gemini proposal only). No media tool or implementation was created or approved.

## Preliminary assessment

The complaints provide a post-production lead, but not proof that raw generators universally lack the proposed features or that clean stems are available. Audio and subtitle needs should be validated separately before treating the combined record as one product.

## Unresolved questions

- Are clean stems, separate music/SFX/dub tracks, or provider replacements available for the reported clips?
- Which FFmpeg filters/codecs and ASS styling are needed for the target workflow?
- Do existing editors, subtitle tools, or AI-video post-production services already meet the need?
- Should audio mixing and subtitle formatting be separate opportunities?
- What rights and usability constraints apply to replacement audio and subtitles?

## Validation requirements

- Re-check the audio-only timestamps and obtain a representative output/stem set if available.
- Test a small audio/subtitle workflow and inspect existing alternatives and rights constraints.
- Decide whether to split audio and subtitle scope during validation; do not merge with OPP-1402 without a decision.
- Keep DISCOVERED / UNVALIDATED until source and practical validation are complete.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1405 and Part 3 OPP-1404. Report-only complaints; no media or footage testing. |
