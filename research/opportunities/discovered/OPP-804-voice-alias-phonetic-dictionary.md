# OPP-804 — Voice-Alias Phonetic Dictionary & Banned-Filler-Phrase Preset

- **Opportunity ID:** OPP-804 (source-assigned; preserved)
- **Source stream:** [STREAM-007](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/README.md)
- **Supporting observations:** OBS-808, OBS-908
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** `CONFIRMED`; report-only and not independently verified.
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Low |
- **Related opportunities:** See [STREAM-007 mapping](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/opportunities.md); related IDs are candidates only, not merges.

## Problem description

STT mangles codenames (`Astra`→`Astrid`/`Astrad`, `Sonnet`→`son set`); voice fillers (`"I'll check that"`) The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.

## Evidence

See OBS-808, OBS-908 in [report-only findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md). The report states timestamps and modality there; those are retained verbatim but not checked against footage.

## Proposed solution (Gemini; unvalidated)

**Voice-Alias Phonetic Dictionary & Banned-Filler-Phrase Preset**

## Implementation category

As proposed in report; not assessed. No implementation or project approved.

## Existing alternatives investigated

Not investigated. The report mentions named tools and workarounds, but their capabilities were not independently evaluated.

## Preliminary assessment

A hypothesis from one creator’s reported experience. Estimates and audience framing are Gemini’s, not validated estimates. Distinctness from related opportunities remains for human review.

## Unresolved questions and validation requirements

- Recheck every cited timestamp and modality against the original video and context.
- Establish whether the described problem is distinct, recurring, consequential, and unmet; interview or test beyond this creator.
- Check official current product documentation and practical alternatives before asserting missing functionality or technical feasibility.
- Test any proposed technical assumptions, security boundaries, costs, and workflow fit before planning implementation.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-007 report; no independent footage or technical verification. |

## STREAM-008 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md), report Part 2 OBS-1008 (Video 10 `37:20`–`37:40`, audio): `load it up on the live server` meant opening the local UE5 build; the agent asked for a remote address.
- **Mapping caveat:** The report places this in a combined Part 3 row with speech-to-text errors (`OPP-804` + `OPP-604`). The desk review considers a terminology-to-action mapping distinct from transcription errors. Not merged; decision pending. OPP-604 is mapped to [OP-001](OP-001-cross-session-prompt-aliases.md) in the repository.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only.
