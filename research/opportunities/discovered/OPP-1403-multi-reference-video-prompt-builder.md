# OPP-1403 — Multi-reference video prompt builder (typed slots + timestamp clipper)

- **Opportunity ID:** OPP-1403 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1403
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 14 `de6EZdLnBkU`
- **Supporting observations:** OBS-1404 (Video 14)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** High
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Low–Medium in Part 2; Low–Med in Part 3
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1402](OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) (paired AI-video workflow), [OPP-1202](OPP-1202-casual-to-pro-prompt-translator-glossary.md) and [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (prompt translation; related, not merged)

## Problem description

The report describes xQc juggling four reference types—art style image, combat/motion YouTube timestamp, monster scale reference, and real-world character photo—and forgetting which link maps to which slot. It also reports manually invoking `yt-dlp` to extract YouTube frames.

Gemini infers a need for a visual typed-reference board and timestamp clipper. The report does not establish that no such board/clipper exists or that the proposed slots cover every reference type.

## Person affected

xQc in the reported AI-video workflow; AI video/image creators are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 14 | `15:40`–`15:55`, `22:15`–`25:55`, `37:22`, `40:00` (labelled visual + audio); evidence also cites `22:15`, `23:30`–`25:45`, `40:00` | Forgotten/mixed references and manual `yt-dlp` frame extraction; quote at `22:15` | Only `22:40`–`25:00` of the main interval overlaps a stated visual window; other portions are transcript-only | [OBS-1404](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1404) |
| STREAM-010 · Part 3 | `#14: 15:40, 22:15–25:45, 40:00` | Consolidated OPP-1403 row | Report claim only; Part 3 ends the reference range at `25:45`, while Part 2 header ends at `25:55` | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`; multiple reference-handling moments are described in one video, with no independent user sample or recurrence count.

## Impact

Gemini estimates **High**. Possible consequences are forgotten references and manual frame extraction, but no failed render, credit loss, or measured time cost is supplied.

## Complexity

Gemini estimates **Low–Medium / Low–Med**. Typed slots and validation are approachable; reliable URL/timestamp clipping, reference identity, rights/terms, and prompt/JSON export add integration uncertainty.

## Existing solutions investigated

Not investigated externally. The report describes manual reference juggling and `yt-dlp` as workarounds. OPP-1402, OPP-1202, and OPP-1104 are related existing workflows, but no typed-reference board, timestamp clipper, or prompt-builder alternative was practically checked.

## Proposed solution

**Multi-Reference Video Prompt Builder (Typed Slots + Timestamp Clipper)** (Gemini proposal): a Vercel web app pairing with OPP-1402, with drag-and-drop slots for *Style*, *Character*, *Action Clip Start–End*, and *Camera*, enforcing non-empty required references before exporting prompt/JSON.

## Implementation category

Web application / prompt-building workflow (Gemini proposal only). No application or implementation was created or approved.

## Preliminary assessment

The reference-organisation complaint is a plausible lead, but only part of the evidence interval is visually sampled. The problem statement names *Environment* while the proposal names *Camera*, and the timestamp clipper and `yt-dlp` workflow need rights/terms and practical testing. Pairing with OPP-1402 is a design hypothesis, not validation.

## Unresolved questions

- Which reference types are required, and should *Environment* and *Camera* be separate slots?
- Can URLs and timestamps be clipped accurately and lawfully/terms-compliantly?
- Do existing reference managers, prompt builders, or OPP-1402/OPP-1202/OPP-1104 workflows already solve the problem?
- What happens when a required reference is missing or a link is stale?
- Is the problem recurring beyond this creator's workflow?

## Validation requirements

- Re-check the partial visual interval and the `25:45`/`25:55` discrepancy at source.
- Test typed slots and timestamp clipping with representative references; review applicable terms/rights.
- Compare existing prompt/reference tools and related records before asserting a distinct gap.
- Keep DISCOVERED / UNVALIDATED; no market conclusion from the report's audience framing.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1404 and Part 3 OPP-1403. Report-only workflow; no footage, rights, or product testing. |
