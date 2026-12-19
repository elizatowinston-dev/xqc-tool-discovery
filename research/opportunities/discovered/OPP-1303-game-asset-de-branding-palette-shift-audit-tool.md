# OPP-1303 — Game asset de-branding & palette-shift audit tool

- **Opportunity ID:** OPP-1303 (source-assigned; preserved)
- **Original opportunity ID:** OPP-1303
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 13 `U2OC2o0ecRI`
- **Supporting observations:** OBS-1307 (Video 13)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** Medium
- **Recurrence estimate (Gemini):** Occasional
- **Initial complexity estimate (Gemini):** Low–Medium in Part 2; Low–Med in Part 3
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (style/prompt compilation; related), [OPP-205](OPP-205-lighting-atmosphere-presets.md) (palette/atmosphere presets; related), [OP-007](OP-007-model-version-gallery-and-rollback.md) (asset iteration/review workflow; related only)

## Problem description

After reportedly replicating the *Severance* office, xQc manually requests removal of proprietary logos and names such as Lumon, palette changes, renaming `Milchick` to `Hank`, and breaking apart cubicles. Gemini infers a need for a structured IP/DMCA de-branding checklist and re-skinner.

The report describes a manual creative workflow. It does not establish legal compliance, a reliable automated rights decision, or that all listed asset changes have the same cause.

## Person affected

xQc in the reported game-asset workflow; indie developers and creators are Gemini's proposed audience.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 13 | `59:10`–`01:01:40` (audio) | xQc reportedly asks to remove proprietary logos/names, shift the palette, rename `Milchick` to `Hank`, and break apart cubicles | Audio/transcript; outside all stated visual windows | [OBS-1307](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1307) |
| STREAM-010 · Part 3 | `#13: 59:10–01:01:40` | Consolidated OPP-1303 row describes `Severance`→`Annex`/`Hank` | Report claim only; `Annex` wording is not present in the Part 2 account and is preserved as a discrepancy | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Occasional`; one detailed manual de-branding sequence is described. No broader recurrence count is supplied.

## Impact

Gemini estimates **Medium**. Potential consequence is publication/reputational risk, but no legal determination, publish outcome, or measured rework is supplied.

## Complexity

Gemini estimates **Low–Medium / Low–Med**. Asset-name and text scanning may be modest, but logo/texture recognition, palette substitution, rights review, and false-positive handling are substantial uncertainties.

## Existing solutions investigated

Not investigated externally. The report describes a manual prompt-based de-branding pass. Existing style/prompt and palette/preset records (OPP-1104 and OPP-205) are related, but no legal checklist, asset scanner, or rights-clearance alternative was evaluated. No legal conclusion is made.

## Proposed solution

**Game Asset De-Branding & Palette-Shift Audit Tool** (Gemini proposal): a CLI/agent skill that scans asset names, text/logo textures, and color tokens against a user-supplied banned-IP list and generates compliant substitutions.

## Implementation category

CLI or tool / AI skill or workflow (Gemini proposal only). No skill, application, or legal-clearance implementation was created or approved.

## Preliminary assessment

The manual workflow is a useful lead, but the proposed solution goes beyond the footage by implying reliable recognition and legal compliance. Names, logos, colors, signage, and cubicle design should be evaluated as separate concerns. The Part 2/Part 3 `Annex` discrepancy remains open.

## Unresolved questions

- What exactly constitutes prohibited IP in this workflow, and who determines it?
- Can asset names, text/logo textures, and color tokens be recognised reliably enough for a useful audit?
- Do existing asset-review, style, or palette tools already cover the need?
- What does Part 3's `Annex` wording refer to, and is it supported by the source?
- Is a legal review or rights/licence check required before any substitution?

## Validation requirements

- Re-check the audio interval and the Part 3 `Annex` reference at source.
- Obtain official rights/licence guidance or qualified legal review before calling substitutions compliant.
- Test recognition and substitution on a small set of synthetic assets; measure false positives and missed cases.
- Compare existing style/palette/asset-review workflows and keep the opportunity UNVALIDATED.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-010 OBS-1307 and Part 3 OPP-1303. Report-only workflow; no legal, footage, or technical validation. |
