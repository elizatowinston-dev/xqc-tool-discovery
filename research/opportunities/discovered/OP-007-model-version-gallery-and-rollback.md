# OP-007 — Model version gallery and rollback

- **Opportunity ID:** OP-007 (repository-assigned; not source-issued)
- **Original opportunity ID:** None supplied — the report gives no consistent source opportunity ID for this observation
- **Source stream:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md) — Video 13 `U2OC2o0ecRI`
- **Supporting observations:** OBS-1309 (Video 13)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not independently verified)
- **Initial impact estimate (Gemini):** Medium–High
- **Recurrence estimate (Gemini):** Repeated
- **Initial complexity estimate (Gemini):** Low
- **Created / last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-603](OPP-603-roblox-asset-showroom-generator.md) (asset showroom; Part 2 proposal target), [OPP-904](OPP-904-roblox-upload-idempotency-guard.md) (content-hash manifest; Part 2 proposal target), [OPP-1105](OPP-1105-selective-context-reset-asset-pinning.md) (asset pinning/context reset; related), [OPP-1201](OPP-1201-one-click-agent-loop-skill-launcher.md) and [OPP-1205](OPP-1205-learn-from-correction-game-bible-compiler.md) (Part 3-only mapping conflict; not merged)

## Problem description

The report says xQc wants earlier intermediate `Hank` character iterations (`v1`/`v2`/`v3`) lined up side by side because he prefers some earlier results. Gemini interprets this as AI pipelines overwriting rejected/intermediate 3D models instead of preserving versioned gallery snapshots for comparison and rollback.

The report supplies a request/preference in transcript form, not an actual overwritten model, lost rollback, or measured gallery failure. A versioned comparison/rollback gallery is related to, but not automatically identical with, an asset showroom, an upload manifest, or selective context pinning.

## Person affected

xQc in the reported character-iteration workflow; 3D developers and AI-assisted artists are potential audiences only, not a surveyed group.

## Evidence (report-only)

| Source stream / video | Exact timestamp(s) as supplied | Direct evidence / context in the report | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-010 · Video 13 | `01:22:00`–`01:23:40` (audio) | xQc wants earlier `Hank` v1/v2/v3 iterations side by side; quote: *"I liked it better when he looked like a killer... I like when AI starts to come up with it, just right there, not anything better."* | Audio/transcript; outside all stated visual windows; no asset/version history inspected | [OBS-1309](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/findings.md#obs-1309) |
| STREAM-010 · Part 3 conflict | `#13: 01:22:00` appears in a composite `OPP-1201 + OPP-1205` row | Part 3 associates the timestamp with loop/skill setup and forgotten corrections, while Part 2 proposes OPP-603/OPP-904 for a model-version gallery | Conflicting source mappings retained; neither is silently selected | [Opportunity mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) |

## Frequency

Gemini labels the problem `Repeated`; the report describes one detailed version-comparison request and no independently counted recurrence.

## Impact

Gemini estimates **Medium–High**. Possible consequences are lost comparison/rollback ability and repeated iteration, but no actual asset loss, rework time, or quality outcome is demonstrated.

## Complexity

Gemini estimates **Low**. A simple gallery may be modest, but persistent version metadata, asset identity, thumbnails, rollback, and integration with generation/upload pipelines are unassessed.

## Existing solutions investigated

Not investigated externally. The report names manual side-by-side comparison and proposes integrating a Model Version Gallery into OPP-603 (showroom) and OPP-904 (content-hash manifest). Existing OPP-1105 asset pinning and the conflicting OPP-1201/OPP-1205 records are related, but no version-control system, asset browser, or rollback alternative was practically evaluated.

## Proposed solution

**Model Version Gallery (`v1`…`vN`)** (Gemini proposal): preserve intermediate character iterations for side-by-side comparison and rollback, and integrate them with OPP-603 and OPP-904 as suggested in Part 2. OP-007 is a repository tracking candidate for that distinct workflow, not a new source-issued ID or an implementation specification.

## Implementation category

3D asset gallery / versioning workflow or tool (proposal only; category not established by the report). No application, skill, or implementation was created or approved.

## Preliminary assessment

This is a reasonable candidate for human dedupe review because versioned comparison/rollback is not identical to a showroom or upload manifest. However, the report does not demonstrate an actual overwrite, and its Part 2 and Part 3 mappings conflict. OP-007 preserves the candidate without inventing `OPP-1309`, merging existing records, or asserting that the report's OPP-1201/OPP-1205 citation is correct.

## Unresolved questions

- Did an AI pipeline actually overwrite or lose an intermediate model, or is this only a preference for comparison?
- Is a versioned gallery/rollback workflow distinct from OPP-603, OPP-904, and OPP-1105 in practice?
- What does the Part 3 `OPP-1201 + OPP-1205` reference at `01:22:00` intend to mean?
- Do existing asset version-control, gallery, or context-pinning tools already meet the need?
- Is the problem recurring beyond this creator, and what would a useful rollback workflow require?

## Validation requirements

- Re-check the audio interval and distinguish the request from any observed overwrite.
- Compare OP-007 with OPP-603, OPP-904, OPP-1105, OPP-1201, and OPP-1205; record a human dedupe decision rather than merging automatically.
- If assets/version history are available, inspect whether versions are preserved and whether rollback is possible.
- Investigate existing version-control/gallery alternatives and keep the record DISCOVERED / UNVALIDATED.

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Repository-assigned from STREAM-010 OBS-1309 because no consistent source opportunity ID exists. Part 2 OPP-603/OPP-904 and Part 3 OPP-1201/OPP-1205 mappings are both preserved; no footage or dedupe validation performed. |
