# OPP-1104 — Visual style extractor & engine prompt compiler

- **Opportunity ID:** OPP-1104 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1105 (Video 11)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Repeated. In this stream: `#11` `27:20`, `35:25`, `37:21`, `50:25`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-205](OPP-205-lighting-atmosphere-presets.md) (STREAM-002; lighting presets; possible overlap, not merged), [OPP-203](OPP-203-image-to-3d-asset-bridge.md) (reference-based generation; adjacent), [OPP-11](OPP-11-3d-asset-catalog.md) (asset catalogue; related), [OPP-1106](OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) (same moment of pasting unverified prompts).

## Problem description

The report describes a creator who struggles with prompting (`"how are people prompting these masterpieces when I'm doing garbage?"`, `37:21`–`37:30`). It says he asked contacts for prompting tips, looked at a GitHub repo, and pasted unfamiliar prompts mentioning `skill.md`, `Fabula`, and `Megascans` into the agent (`50:25`–`51:20`).

The report infers that creators need a translator from reference images to structured lighting, post-process, and asset specifications. That need is an inference from one streamer's frustration. The report does not show that such a translator would produce better results.

## Person affected

Non-technical creators and indie game developers. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `27:20`–`27:40`, `35:25`–`36:05`, `37:20`–`39:25`, `45:25`–`45:50`, `50:20`–`51:20` | Prompting frustration; pasted prompts; reference asset names | Audio (transcript) | [OBS-1105](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1105) |

## Frequency

Gemini: Repeated. One creator, multiple remarks in one video.

## Impact

Gemini estimates High. Consequence described: trial-and-error prompting and unsafe prompt use. Not measured.

## Complexity

Gemini estimates Medium. The proposal combines image analysis, a structured specification, and asset-search queries. Feasibility not assessed.

## Existing alternatives investigated

Not investigated. The report names Poly Haven and Quixel Megascans as asset sources; their search features and licence terms were not checked.

## Proposed solution (Gemini; unvalidated)

A web app that accepts 1–5 reference screenshots or frames and outputs structured UE5 lighting, post-process, and material settings, a colour palette, CC0 or Megascans search queries, and a copy-ready agent prompt pack.

## Implementation category

Web application (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck the cited timestamps against source. Test whether the output improves results compared with a plain prompt. Verify asset licence terms before recommending any source.
- **Results:** Not performed.

## Unresolved questions

- Does a structured specification outperform reference images and plain prompts in practice?
- Which parts (style extraction, prompt compilation, asset lookup) would be separately validated?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1105). No footage or tool verification. |

## STREAM-010 related-only mapping (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1302 concerns fake/obsolete rendering buzzwords and proposes [OPP-1301](OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md), an extension related to [OPP-1202](OPP-1202-casual-to-pro-prompt-translator-glossary.md).
- This is a possible prompt-translation/style overlap for human dedupe review, not evidence that this record's original style-extractor problem recurred or that the records are identical.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
