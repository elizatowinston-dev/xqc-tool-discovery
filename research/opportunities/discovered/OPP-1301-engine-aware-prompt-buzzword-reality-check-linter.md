# OPP-1301 — Engine-aware prompt buzzword & reality-check linter

- **Opportunity ID:** OPP-1301 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1301
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 13 `U2OC2o0ecRI`
- **Supporting observations:** OBS-1302 (Video 13)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** High
- **Recurrence estimate (Gemini):** Repeated (`#11`, `#12`, `#13`); earlier recurrence not independently checked
- **Initial complexity estimate (Gemini):** Low
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1202](OPP-1202-casual-to-pro-prompt-translator-glossary.md) (explicit extension target; related, not merged), [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (possible overlap), [OPP-02](OPP-02-ai-session-cost-monitor.md) (token/spend context only)

## Problem description

The report says viewer chat supplies fake, obsolete, or jargon-stuffed rendering advice to xQc, including `"DLSS 5"`, `"nanotechnology"`, `"8K micro textures"`, `"non-reciprocal BSDF"`, `"T3 to 0"`, and `"triple S micro"`. xQc reportedly recognises some advice as outdated or gibberish. Gemini interprets this as a lack of an automated buzzword/hallucination linter for non-technical creators.

The evidence is a reported chat/spoken workflow, not proof that the named terms are invalid or that a linter is absent. The broader claim about non-technical creators is not established.

## Person affected

xQc in the reported stream; creators and indie developers are Gemini's proposed audience, not a surveyed user group.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 13 | `06:40`–`08:50`, `23:40`–`24:15`, `36:20`–`37:45`, `43:10`–`44:45` (audio); quotes at `24:10`, `44:40` | Chat supplies rendering terms; xQc calls one outdated tip *"a dusty book from the Library of Alexandria"* and catches gibberish | Audio/transcript and reported chat; all listed intervals are outside the stated visual windows | [OBS-1302](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1302) |
| STREAM-010 · Part 3 | `#13: 06:40–08:50, 23:40–24:15, 36:20, 44:40` | Consolidated OPP-1301 row | Report claim only; selected subset of Part 2 timestamps | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the observation `Repeated` across `#11`, `#12`, and `#13`. Only the Video 13 account is imported here; the earlier recurrence is not independently verified, and same-creator recurrence is not market evidence.

## Impact

Gemini estimates **High**. The report asserts wasted tokens and bad prompts but supplies no token count, failed generation, or measured consequence. Impact remains a source estimate.

## Complexity

Gemini estimates **Low**. A terminology checker is plausibly simple, but reliable engine/version-aware validation, false-positive handling, and prompt rewriting require testing. No implementation effort is committed.

## Existing solutions investigated

Not investigated externally. The report names viewer chat/social-media advice and valid UE5/Blender features as context, and explicitly proposes an extension to OPP-1202. Existing glossaries, engine documentation, prompt tools, and the prior OPP-1104 workflow were not practically evaluated. No claim is made that no solution exists.

## Proposed solution

**Engine-Aware Prompt Buzzword & Reality-Check Linter** (Gemini proposal): flag nonexistent or questionable features, warn about potential FPS traps, and replace gibberish with verified UE5/Blender flags. The report describes an extension to OPP-1202 / a Vercel web app.

## Implementation category

Web application / prompt-validation workflow (Gemini proposal only). No application or AI skill was created or approved.

## Preliminary assessment

The report provides a clear lead for human verification, but its strongest evidence is chat and spoken opinion. Technical validity, actual token waste, and product distinctness remain unresolved. The possible relationship with OPP-1202 and OPP-1104 must be reviewed before treating this as a separate product need.

## Unresolved questions

- Which exact terms are nonexistent, obsolete, or valid in the engine/DCC versions used?
- Did chat advice cause an actual failed prompt, re-prompt, or token cost?
- Is this distinct from OPP-1202's translator/glossary and OPP-1104's style/prompt compiler?
- Do existing glossaries, documentation, or vendor tools already meet the need?
- What recurrence is supported beyond this creator's reports?

## Validation requirements

- Re-check all Part 2 timestamps and distinguish chat text from xQc speech at source.
- Check current official UE5/Blender documentation for every disputed term and version.
- Test a small, versioned terminology set for precision, false positives, and prompt-rewrite quality.
- Compare against OPP-1202/OPP-1104 and investigate existing alternatives before asserting a gap.
- Keep UNVALIDATED until source and practical validation are completed; no market inference from views.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1302 and Part 3 OPP-1301. Report-only evidence; no footage, documentation, or product validation. |

## STREAM-011 report-only reference (2026-12-19)

[OBS-1503 at 00:21:06–00:22:13; UI palette complaint, related to but distinct from buzzword linting.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.

## STREAM-012 report-only reference (2026-12-19)

[OBS-1602 at 00:01:25–00:02:08, 00:07:25–00:07:40; placeholder audit, related to buzzword linting.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
