# OPP-801 — Blind A/B 3D Model Evaluator

- **Opportunity ID:** OPP-801 (source-assigned; preserved)
- **Source stream:** [STREAM-007](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/README.md)
- **Supporting observations:** OBS-803
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** `CONFIRMED`; report-only and not independently verified.
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low–Med |
- **Related opportunities:** See [STREAM-007 mapping](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/opportunities.md); related IDs are candidates only, not merges.

## Problem description

No fair way to compare AI 3D generators (`Magnific` vs. `Astra`) before burning thousands of credits The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.

## Evidence

See OBS-803 in [report-only findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md). The report states timestamps and modality there; those are retained verbatim but not checked against footage.

## Proposed solution (Gemini; unvalidated)

**Blind A/B 3D Model Evaluator** (Vercel Three.js/GLB web app + Studio showroom plugin)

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

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-801`, citing `#12: 01:01:35`; the corresponding Part 2 block is OBS-1208 (`01:01:35`–`01:02:15`).
- OBS-1208 records a **request** for four sequential style variants (cell shaded, photorealistic, cyberpunk, clay animation). The report states in Part 5 that the video ends as the request is made, so no variant and no comparison exist to evaluate.
- The report pairs the new proposal [OPP-1206](OPP-1206-sequential-style-variant-batch-runner.md) with this record ("feeds `OPP-801`") but provides no comparison evidence. Related only; not merged.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
