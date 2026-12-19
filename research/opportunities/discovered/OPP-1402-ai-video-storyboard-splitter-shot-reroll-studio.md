# OPP-1402 — AI video storyboard splitter & shot-by-shot re-roll studio

- **Opportunity ID:** OPP-1402 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1402
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 14 `de6EZdLnBkU`
- **Supporting observations:** OBS-1403 (primary); OBS-1406 and OBS-1407 are explicitly included as components in Part 2
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** High
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Medium
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1403](OPP-1403-multi-reference-video-prompt-builder.md) (typed references; paired proposal), [OPP-02](OPP-02-ai-session-cost-monitor.md) (credits/USD context), [OPP-1401](OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md) (async cost/cancellation; related)

## Problem description

The report says requesting 2–5 minute anime episodes in one large prompt produces stitched five-second hallucinations and visual/script defects. xQc reportedly concludes that long prompts should be divided into shorter shots so bad shots can be re-rolled independently, comparing the workflow to a storyboard.

The proposed studio goes well beyond that preference: automatic splitting, draft generation, selective re-rolling, a preview player, domain checks, and FFmpeg stitching are all unobserved product capabilities.

## Person affected

xQc in the reported AI-video workflow; AI filmmakers and YouTubers are Gemini's proposed audience, not a validated market segment.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 14 | `00:30`, `04:15`, `13:10`–`14:50`, `36:40`, `40:00`–`40:30`, `42:33`–`42:45`, `46:00`, `49:03`, `01:12:02`, `01:19:40`–`01:23:10` (labelled visual + audio); evidence also cites `47:55`, `48:45`, `01:13:50` | Long-prompt defects and explicit storyboard/shot-splitting conclusions; quotes at `42:33`, `46:00`, `01:22:43` | Mostly transcript-only. Only `46:00` in the header overlaps a stated visual window; other evidence anchors have coverage discrepancies | [OBS-1403](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1403) |
| STREAM-010 · Video 14 | `09:20` (audio) | Fullscreen preview-player complaint | Audio only; component of OPP-1402, not a separate opportunity | [OBS-1406](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1406) |
| STREAM-010 · Video 14 | `13:10`–`13:25`, `29:20` (audio) | Poker/script-logic concern and proposed pre-render sanity check | Audio only; overlaps OBS-1403 and requires domain verification | [OBS-1407](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1407) |
| STREAM-010 · Part 3 | `#14: 00:30, 13:10, 42:33, 46:00, 47:55, 01:22:43` | Consolidated OPP-1402 row | Report claim only; selected/different timestamp set | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`. The report describes multiple moments in one video but no independently counted recurrence or other-user sample. OBS-1406 is labelled `One-time` despite the word “keeps”; OBS-1407 is `Occasional`.

## Impact

Gemini estimates **High**. Possible consequences are wasted credits and difficult shot-level iteration, but no credit total, time measurement, or user outcome is supplied.

## Complexity

Gemini estimates **Medium**. Storyboard splitting and preview are approachable, but provider-specific shot generation/re-rolling, reference continuity, cost estimation, domain checks, and FFmpeg stitching introduce substantial integration risk.

## Existing solutions investigated

Not investigated externally. The report itself mentions manual storyboarding, shorter prompts, cheap `480p` drafts, final `1080p` output, FFmpeg, and a preview player. No existing storyboard, AI-video editing, shot-re-roll, or subtitle/post-production alternative was practically evaluated. View counts are not treated as evidence of alternatives or demand.

## Proposed solution

**AI Video Storyboard Splitter & Shot-by-Shot Re-Roll Studio** (Gemini proposal): a Vercel web app that turns a 1–5 minute script rant into 5–15 second shots with duration, camera angle, framing, and dialogue; previews cheap `480p` drafts; re-rolls only broken shots; and stitches a final `1080p` cut with FFmpeg. Part 2 also includes a minimal preview-player modal and a pre-render script sanity checker.

## Implementation category

Web application plus media/FFmpeg workflow (Gemini proposal only). No application, media pipeline, or implementation was created or approved.

## Preliminary assessment

The storyboard/per-shot preference is a coherent workflow lead, but the report's coverage and timestamp inconsistencies weaken its visual-defect account. The full product proposal, market claims, and technical feasibility are unvalidated. OBS-1406 and OBS-1407 are components of this source opportunity, not separate canonical IDs; their player and poker-rule claims need independent checks.

## Unresolved questions

- Which defects were actually visible at the cited times, and which were only spoken assessments?
- Can target providers support shot-level splitting, draft generation, selective re-rolling, and final stitching?
- What are the real credit/USD costs and how do draft/final settings affect them?
- Which preview player and fullscreen browser behaviour caused OBS-1406?
- What exact poker hand/rules context supports OBS-1407, and does a sanity checker add value?
- Do existing storyboard/editing tools already cover the workflow, and is there demand beyond this creator?

## Validation requirements

- Re-check every Part 2/Part 3 timestamp and separate audio-only claims from sampled visual claims.
- Test a small shot-splitting/draft/re-roll/stitch workflow with a named provider and FFmpeg configuration.
- Verify preview fullscreen behaviour and the domain-rules example independently.
- Compare existing storyboard, AI-video, and post-production tools; do not infer demand from views.
- Keep DISCOVERED / UNVALIDATED until source and practical validation are complete.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1403 with OBS-1406/OBS-1407 as source components. No footage, provider, or product validation. |
