# OPP-1103 — Modular character texture & rigging sanity checker

- **Opportunity ID:** OPP-1103 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1104 (Video 11)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium–High
- **Frequency (Gemini):** Repeated. In this stream: `#11` `33:20`, `43:00`–`43:20`, `46:08`, `48:50`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-203](OPP-203-image-to-3d-asset-bridge.md) (3D asset pipeline; adjacent, not merged), [OPP-902](OPP-902-multi-angle-3d-depth-checker.md) (3D model defects; adjacent, not equivalent).

## Problem description

The report bundles three character-pipeline problems in one record:

1. An Epic sign-in was rejected for facial rigging. The on-screen text at `33:20` reads `"Epic rejected the unattended sign-in for facial rigging."`
2. A local MetaHuman export failed on a missing animated skin (`46:08`, transcript).
3. Character parts have mismatched skin-tone textures (`48:50`, spoken: `"a black guy that has white hands"`). The playtest also includes a `"potato tongue"` (`43:00`, spoken).

The third item is spoken, not visually confirmed. The desk review does not split the three problems because the report defines one ID.

## Person affected

UE5 and 3D developers who use character pipelines. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 11 | `33:20` | Epic sign-in rejection (on-screen) | Visual (window `32:55`–`33:57`) | [OBS-1104](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1104) |
| STREAM-008 · Video 11 | `43:00`–`43:30`, `46:05`–`46:15`, `48:45`–`49:00` | Tongue, skin, and skin-tone remarks | Labelled visual + audio; transcript-based per report windows | [OBS-1104](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1104) |

## Frequency

Gemini: Repeated. In this stream: multiple remarks within one video. No cross-stream recurrence is cited.

## Impact

Gemini estimates High. Consequence described: failed exports and visibly mismatched character models. Not measured.

## Complexity

Gemini estimates Medium–High. Dependencies: Epic account and export tooling, and skeleton and texture data. Not assessed.

## Existing alternatives investigated

Not investigated. Epic's MetaHuman sign-in and export policy, and existing skin-tone or rigging validators, were not checked.

## Proposed solution (Gemini; unvalidated)

A pre-import validator that checks skin-tone albedo differences across head, neck, hands, and body; checks skeleton compatibility and mouth or tongue bone weights; and flags manual Epic OAuth steps before headless export.

## Implementation category

Data or automation tool (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `33:20`, `43:00`–`49:00` against source. Confirm the skin-tone mismatch visually. Check Epic's current MetaHuman policy.
- **Results:** Not performed.

## Unresolved questions

- Was the skin-tone mismatch visible, or only described by the user?
- Is the Epic sign-in rejection a policy limit, a configuration issue, or a temporary failure?
- Which of the three sub-problems is most consequential?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1104). No footage or Epic-policy verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), Video 11 addendum bullets (no observation IDs) at `46:06` and `48:20`, both inside the new window `45:16`–`48:53` (0.06 fps). Part 3 cites the same two timestamps.
- `46:06`: a verbatim MetaHuman error is reported — `"The first local MetaHuman export failed on a missing animated-skin file for Sam... The full facial rig still needs Epic sign-in, which I've kept in a separate setup chat."` This record quotes the same error at `46:08` from STREAM-008 (2 s difference; desk review T-13).
- `48:20`: the report claims a **visual** confirmation of the mismatched skin tone (dark face, pale hands). The spoken defect in STREAM-008 is at `48:50`, 30 s later, and STREAM-008 explicitly recorded the defect as unverified visually. A colour judgement on one sampled compressed frame is weak evidence (T-5). The report's statement that this "previously relied on audio alone" does match STREAM-008's record.
- Neither claim carries an observation ID, so neither is addressable in the report's Part 2.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-010 report-only evidence and mapping conflict (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1310 at `02:09:10`–`02:14:00` (mixed). The report describes Glock/hand anatomy defects and an agent self-audit claim; the visual window ends at `02:13:20`, leaving the header's tail transcript-only.
- Part 3 uses the malformed row **`OPP-1103 + OBS-1310`** at `#13: 02:10:00–02:13:20`; Part 2 instead proposes enhancing **OPP-902**. Both mappings are preserved, and no `OPP-1310` opportunity ID is created.
- The report also places the self-audit claim at `02:11:15` and xQc's quote at `02:10:55`; Part 1 mentions a `V5` note while Part 5 leaves the final `V6` outcome unknown. These are not reconciled.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only; no anatomy, footage, or pipeline verification.

## STREAM-012 report-only reference (2026-12-19)

[OBS-1605 at 00:29:55–00:31:35; reported character defect/version regression, not proof of an overwrite.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
