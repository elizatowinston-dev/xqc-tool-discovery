# OPP-802 — Headless CLI Usage & Subagent Visibility Tracker

- **Opportunity ID:** OPP-802 (source-assigned; preserved)
- **Source stream:** [STREAM-007](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/README.md)
- **Supporting observations:** OBS-804
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** `OBSERVED`; report-only and not independently verified.
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium |
- **Related opportunities:** See [STREAM-007 mapping](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/opportunities.md); related IDs are candidates only, not merges.

## Problem description

Headless `codex` CLI runs stay invisible in ChatGPT desktop UI (`100% left`) & hide model version/effort The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.

## Evidence

See OBS-804 in [report-only findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md). The report states timestamps and modality there; those are retained verbatim but not checked against footage.

## Proposed solution (Gemini; unvalidated)

**Headless CLI Usage & Subagent Visibility Tracker** (model version, effort, token log reader)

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

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1001](OPP-1001-unified-agent-heartbeat-context-budget.md) (agent status and context-budget visibility; [STREAM-008 OBS-1002](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1002)). Distinct surfaces; not merged.
