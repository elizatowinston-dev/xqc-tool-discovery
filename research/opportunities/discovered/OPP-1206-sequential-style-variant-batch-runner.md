# OPP-1206 — Sequential style-variant batch runner

- **Opportunity ID:** OPP-1206 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1208 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Occasional. In this stream: `01:01:35`–`01:02:15`, the final action before the video ends.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-801](OPP-801-blind-ab-3d-model-evaluator.md) (blind comparison; the report says this record "feeds" it), [OPP-205](OPP-205-lighting-atmosphere-presets.md) (style/atmosphere presets; adjacent), [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (style specification; adjacent), [OPP-601](OPP-601-local-resource-governor.md) (resource exhaustion; the crash framing is borrowed from here).

## Problem description

At `01:01:35`–`01:02:15`, xQc asks for the game to be redone visually four times in different styles — cell shaded, photorealistic, cyberpunk, clay animation — "one at a time so my PC doesn't blow up".

The report's problem statement is that testing multiple visual directions sequentially, without duplicating gameplay code or exhausting local GPU memory, requires automated style-branch prototyping. What the report shows is a **request**. Part 5 of the report states that the video ends right after the request, so no variant, build time, or crash is observed.

## Person affected

Indie developers and art directors comparing art directions on an existing prototype. Observed: one streamer on one project.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `01:01:35`–`01:02:15` | The four-style sequential request | Audio (outside any visual window) | [OBS-1208](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1208) |
| STREAM-009 · Video 12 | `01:01:05`–`01:01:28` | Immediately preceding request to build the tuning menu (same project context) | Audio | [OBS-1205](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1205) |
| STREAM-009 · Part 5, Q3 | — | Report states the outcome is unknown because the video ends | Report statement | [Opportunity mapping](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/opportunities.md) |

## Frequency

Gemini: Occasional. One instance, at the end of the session.

## Impact

Gemini estimates Medium. The stated consequence — duplicating gameplay code or crashing the GPU — is not observed in this video. The only local resource-exhaustion evidence in the register is STREAM-006/008's Unreal/Blender memory crash ([OPP-601](OPP-601-local-resource-governor.md)), a different workload; borrowing it here is an inference.

## Complexity

Gemini estimates Medium. Branching a project per style and capturing comparable screenshots is non-trivial in Unreal specifically (content duplication, asset references, shader recompiles), and the report's "does not exhaust VRAM/RAM" is a mechanism claim with no test.

## Existing alternatives (not investigated)

- Engine-native approaches (level variants, style-parameterised materials, render presets) were **not** checked.
- OPP-801's blind-comparison proposal is the natural consumer of any variant batch; the pairing was not evaluated.
- No claim is made that no solution exists.

## Proposed solution (Gemini; unvalidated)

A batch runner that applies N art-style presets sequentially against a locked gameplay branch, captures standardised screenshots, and presents them side by side inside OPP-801 without exhausting VRAM/RAM.

## Implementation category

CLI/tool or plugin, per the report. Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

The weakest-evidence new record in this stream: a request that the footage never follows through. It is honestly classified as a request, but the report still labels it CONFIRMED with a Medium impact and asserts GPU pressure as though observed. It is closely tied to OPP-801, which already exists; the distinct part is *variant generation and sequencing*, not comparison.

## Unresolved questions and validation requirements

- Check the next video in the series for the outcome; the report itself says the result is unknown.
- Establish whether style variants can be produced without duplicating gameplay content in the actual project.
- Measure memory use during sequential variant builds; do not assume exhaustion.
- Decide whether this belongs with OPP-801 as one workflow.
- Confirm the transcription of the four style names.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1208); request-only evidence, no footage verification. |
