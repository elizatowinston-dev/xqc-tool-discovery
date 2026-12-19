# OPP-1202 — Casual-to-pro prompt translator & visual art-term glossary

- **Opportunity ID:** OPP-1202 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1202 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated (`#8`–`#12`). In this stream: `03:15`–`04:10`, `31:30`–`32:30`, `33:57`–`34:55`, `45:50`–`46:05`, `53:00`–`55:05`, one session.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** **[OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) (STREAM-008; closest candidate for a duplicate — recorded separately, not merged)**, [OPP-205](OPP-205-lighting-atmosphere-presets.md) (lighting/atmosphere presets; adjacent), [OPP-11](OPP-11-3d-asset-catalog.md) (visual reference catalogue; adjacent), [OPP-1201](OPP-1201-one-click-agent-loop-skill-launcher.md) (same session, different problem).

## Problem description

The report records three linked moments. Lauren advises telling the agent `"I don't know the terminology for graphics, tell me"` (`03:22`–`03:38`). xQc turns that into a product request: `"give me a board that has all the types of art so I know what terminology to use"` (`03:48`–`04:05`). Later he pitches a translator: `"what if I took all the good word prompts right and I built myself a translator and it translates some of the mumbo jumbo that I'm throwing into it... 'he probably means this good word that we know how to operate with'"` (`31:45`–`32:15`). At `33:57`, a `skills/` repository listing includes an `in-your-own-words` skill.

The report's problem statement adds that vague descriptions (`"gritty"`, `"not Play-Doh"`, `"bouncy"`, `"scuffed"`) cause "massive wasted token loops". The vague-description examples are the report's illustration; the token-waste consequence is not measured anywhere in the report.

## Person affected

Non-technical creators and indie developers writing art direction for generative or agentic tools. Observed: one streamer plus two experienced practitioners.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `03:15`–`04:10` | Lauren's advice; xQc's request for an art-term board | Audio (outside any visual window) | [OBS-1202](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1202) |
| STREAM-009 · Video 12 | `31:30`–`32:30` | xQc's explicit translator pitch | Audio (outside any visual window) | [OBS-1202](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1202) |
| STREAM-009 · Video 12 | `33:57`–`34:55` | `skills/` repository listing including `in-your-own-words` | Visual, 0.08 fps | [OBS-1202](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1202) |
| STREAM-009 · Video 12 | `45:50`–`46:05`, `53:00`–`55:05` | Further terminology discussion | Audio (outside any visual window) | [OBS-1202](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1202) |
| STREAM-008 · Video 11 | `#11: 27:20, 35:25, 37:21, 50:25` | Existing record's evidence for the same class of problem | Report claim only (not STREAM-009 evidence) | [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md) |

## Frequency

Gemini: Repeated (`#8`–`#12`) with no timestamps for `#8`–`#11`. In this stream: one session with several mentions. STREAM-008's OPP-1104 already records a similar claim for Video 11 (`27:20`, `35:25`, `37:21`, `50:25`). Recurrence across one creator's videos is not market demand.

## Impact

Gemini estimates High. The observed consequence is a streamer asking for help with vocabulary and then proposing a tool. Wasted tokens, retries, or abandoned prompts are asserted, not shown.

## Complexity

Gemini estimates Low. A glossary with visual examples is genuinely low-complexity; a reliable "translate my rant into an engine-grade prompt" component is a different order of difficulty and is not assessed.

## Existing alternatives (not investigated)

- Existing engine and DCC documentation glossaries, art-direction reference sites, and prompt-guide content were **not** checked.
- An `in-your-own-words` skill is reported on screen at `33:57`; its contents and behaviour were not verified. If it does terminology translation, some of this need is already met.
- Absence of an adequate product is **not** established.

## Proposed solution (Gemini; unvalidated)

A free-tier web app with side-by-side visual examples of engine/art terms (Lumen, global illumination, cell shading, volumetric fog, ambient occlusion, roughness, suspension damping, spring stiffness) that accepts a rough spoken rant and outputs a polished developer-grade prompt.

## Implementation category

Web application (proposal only). Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

This is the strongest *stated-interest* signal in the stream: the streamer asks for a specific product twice. It is also the most likely duplicate in the register, because OPP-1104 already proposes a "visual style extractor & engine prompt compiler" for a non-technical creator who cannot express art direction. The difference is emphasis — glossary and translation here, reference-to-spec compilation there — but the underlying problem statement overlaps heavily. A human dedupe decision is required; this import does not merge the records.

The "side-by-side visual examples" idea also implies a licensing question for any reference imagery, which the proposal does not address.

## Unresolved questions and validation requirements

- Decide whether this record should be merged into OPP-1104 or kept distinct (both are DISCOVERED / UNVALIDATED; merging requires an explicit decision and a documented cross-link).
- Re-check the `31:45`–`32:15` pitch at source and confirm the transcription.
- Establish whether "vagueness causes wasted loops" is observable in the footage; count prompts and re-prompts if it is.
- Test whether an art-term glossary changes a non-expert's prompt quality (small practical test, not a survey).
- Identify existing glossaries or vendor docs that already meet the need.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1202); report-only evidence. Possible duplicate relationship with OPP-1104 recorded, not merged. |

## STREAM-010 related-only mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1302 at `06:40`–`08:50`, `23:40`–`24:15`, `36:20`–`37:45`, `43:10`–`44:45` (audio) explicitly names this record as an extension target for the new [OPP-1301](OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md).
- Part 3's broad `#8`–`#13` citation supplies no distinct new #13 observation for OPP-1202. Treat this as a related prompt-translation relationship, not new corroboration or a merge with [OPP-1104](OPP-1104-visual-style-extractor-prompt-compiler.md).
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1503 at 00:21:06–00:22:13; UI palette complaint, related to but distinct from prompt translation.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.

## STREAM-012 report-only reference (2026-12-19)

[OBS-1602 at 00:01:25–00:02:08, 00:07:25–00:07:40; placeholder text and voices, related to prompt translation.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
