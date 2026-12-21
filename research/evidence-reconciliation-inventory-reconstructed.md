# Reconstructed Evidence Reconciliation Inventory

> **Reconstruction notice.** This is a documentary reconstruction, **not** the original corrected Phase 2 inventory. The original corrected Phase 2 file was not recovered. This reconstruction was produced from the available repository’s canonical opportunity records, register, archived Gemini reports, stream mappings/metadata/desk reviews, the Phase 3 cross-stream analysis, and the incomplete inventory as a structural and issue-reference source only. It must not be represented as the original Phase 2 file.

## Scope and interpretation

- This is a traceability reconstruction, not source-footage verification, validation, prioritization, or a product decision. Gemini report content is attributed as a report claim; it is not independently confirmed.
- It preserves the 87 canonical IDs, titles, and `DISCOVERED / UNVALIDATED` statuses. It does not change or merge records.
- Each event description below is taken from the complete problem/evidence-description section of the canonical record, rather than the truncated text in the existing Phase 2 inventory. It is checked against the locator in the cited archived report.
- A located OBS heading proves only that the locator exists in the archived report; it does not prove the described event, quote, cause, or need. Carry-forward, composite, or report-only mapped items remain qualified.
- `OP-` and `OPP-` IDs are preserved as canonical. Related IDs are leads/annotations, never duplicate findings. A source-assigned label that the repository maps to a canonical ID is treated as that canonical ID, not as a new opportunity.

## Source set inspected

- All 13 archived `gemini-raw-analysis.md` files under `research/streams/STREAM-001` through `STREAM-013`, plus their stream-specific `opportunities.md`, metadata, README/findings, and `analysis-review.md` records where present.
- All 87 Markdown records in `research/opportunities/discovered/`; the 87-row `research/opportunities/opportunity-register.md`; and the available `research/cross-stream-opportunity-analysis.md`.
- The existing `research/evidence-reconciliation-inventory.md` only for its structure and unresolved-issue pointers. Its 69 ellipsis-truncated event descriptions were not used as event text.

## Canonical inventory and verification summary

- Canonical discovered records: **87**; register rows: **87**; unique register IDs: **87**; record/register sets match: **True**.

- Archived Gemini reports located: **13 / 13**.

- Primary source locators found and checked as observation headings in their attributed archive: **98 locator(s)** across **87 / 87 opportunities**.

- Source footage/transcripts were not rewatched or independently verified. All statuses remain `DISCOVERED / UNVALIDATED`.


## Relationship reconciliation and pair-count audit

### Counting basis and canonical-annotation set (179)

For each of the **87 canonical record files** under `research/opportunities/discovered/`, the audit scanned each line case-insensitively for the annotation terms `relat`, `overlap`, `cross-reference`, `duplicate`, `adjacent`, or `complement`. From a matching line it took distinct opportunity-ID tokens (`OP-` or `OPP-` followed by digits), omitted the record's own ID, and made an undirected owner–target pair. Repeated mentions of the same target within a record were collapsed; reciprocal references from two records were also counted once. The source-only label `OPP-604` remains literal in this raw set. This is a count of documentary references, not of duplicate or equivalent opportunities.

The scan yields **243 distinct directed record-to-target references** across 83 records; 4 records yield no target token (`OPP-1705`, `OPP-803`, `OPP-804`, `OPP-903`). Deduplicating reciprocal directions gives **179 unique raw undirected pairs**. The table lists each undirected pair exactly once; each target is assigned to its citing record, and where both endpoints cite one another the pair is listed under the lexically first citing ID. Line numbers are 1-based within the record file whose name begins with the listed record ID. There are **69 displayed source-row subtotals**; each equals the number of target references listed in that row, and the column total is **179** (not 178).

| Source record ID | Unique target references (source-record line) | Pairs counted |
|---|---|---:|
| `OP-001` | `OP-005` (line 85); `OPP-302` (line 13,74); `OPP-404` (line 13,74); `OPP-604` (line 85); `OPP-804` (line 85) | 5 |
| `OP-002` | `OPP-201` (line 13); `OPP-202` (line 13,70); `OPP-303` (line 13,70) | 3 |
| `OP-003` | `OPP-06` (line 13,17,29,30); `OPP-203` (line 13); `OPP-403` (line 13); `OPP-501` (line 13) | 4 |
| `OP-004` | `OPP-202` (line 14); `OPP-303` (line 14) | 2 |
| `OP-005` | `OPP-12` (line 14); `OPP-804` (line 14) | 2 |
| `OP-006` | `OPP-1004` (line 14); `OPP-1106` (line 14); `OPP-601` (line 14); `OPP-602` (line 14) | 4 |
| `OP-007` | `OPP-1105` (line 14,47); `OPP-1201` (line 14,47); `OPP-1205` (line 14,47); `OPP-603` (line 14,47); `OPP-904` (line 14,47) | 5 |
| `OPP-01` | `OPP-03` (line 48); `OPP-06` (line 48) | 2 |
| `OPP-02` | `OPP-1401` (line 117); `OPP-1402` (line 117); `OPP-701` (line 80) | 3 |
| `OPP-03` | `OPP-1003` (line 56) | 1 |
| `OPP-04` | `OPP-07` (line 54); `OPP-401` (line 59) | 2 |
| `OPP-05` | `OPP-202` (line 48); `OPP-205` (line 48); `OPP-206` (line 48); `OPP-303` (line 56) | 4 |
| `OPP-06` | `OPP-1003` (line 67) | 1 |
| `OPP-07` | `OPP-1005` (line 59); `OPP-1101` (line 59); `OPP-204` (line 49) | 3 |
| `OPP-08` | `OPP-1001` (line 58); `OPP-1105` (line 58); `OPP-404` (line 47) | 3 |
| `OPP-09` | `OPP-205` (line 49); `OPP-304` (line 45); `OPP-401` (line 53); `OPP-402` (line 54) | 4 |
| `OPP-10` | `OPP-1001` (line 59); `OPP-1002` (line 59); `OPP-201` (line 49); `OPP-302` (line 45) | 4 |
| `OPP-1001` | `OPP-802` (line 14); `OPP-901` (line 14) | 2 |
| `OPP-1002` | `OPP-302` (line 14); `OPP-701` (line 14); `OPP-901` (line 14) | 3 |
| `OPP-1003` | `OPP-1101` (line 14) | 1 |
| `OPP-1004` | `OPP-03` (line 86); `OPP-1203` (line 85); `OPP-202` (line 14); `OPP-303` (line 14) | 4 |
| `OPP-1005` | `OPP-204` (line 14) | 1 |
| `OPP-11` | `OPP-1104` (line 59); `OPP-203` (line 45) | 2 |
| `OPP-1101` | `OPP-502` (line 14) | 1 |
| `OPP-1103` | `OPP-203` (line 14); `OPP-902` (line 14) | 2 |
| `OPP-1104` | `OPP-1106` (line 14); `OPP-1202` (line 74); `OPP-1301` (line 74); `OPP-203` (line 14); `OPP-205` (line 14) | 5 |
| `OPP-1105` | `OPP-1104` (line 14); `OPP-404` (line 14,46) | 2 |
| `OPP-1106` | `OPP-602` (line 14); `OPP-702` (line 14) | 2 |
| `OPP-1201` | `OPP-01` (line 14); `OPP-1106` (line 14); `OPP-1205` (line 14); `OPP-802` (line 14) | 4 |
| `OPP-1202` | `OPP-11` (line 14); `OPP-1201` (line 14); `OPP-205` (line 14) | 3 |
| `OPP-1203` | `OPP-1206` (line 14); `OPP-204` (line 14); `OPP-205` (line 14) | 3 |
| `OPP-1204` | `OP-004` (line 14); `OPP-1206` (line 14); `OPP-401` (line 14,64,78); `OPP-902` (line 14) | 4 |
| `OPP-1205` | `OP-001` (line 14); `OPP-08` (line 14); `OPP-1105` (line 14); `OPP-404` (line 14); `OPP-604` (line 14) | 5 |
| `OPP-1206` | `OPP-1104` (line 14); `OPP-205` (line 14); `OPP-601` (line 14); `OPP-801` (line 14) | 4 |
| `OPP-1301` | `OPP-02` (line 14); `OPP-1202` (line 14,59) | 2 |
| `OPP-1302` | `OPP-09` (line 14,47); `OPP-1204` (line 14,47); `OPP-902` (line 14) | 3 |
| `OPP-1303` | `OP-007` (line 14); `OPP-1104` (line 14,47); `OPP-205` (line 14,47) | 3 |
| `OPP-1304` | `OP-004` (line 14,47); `OPP-1203` (line 14,47); `OPP-1204` (line 14,47); `OPP-205` (line 14,47) | 4 |
| `OPP-1401` | `OPP-1402` (line 14) | 1 |
| `OPP-1402` | `OPP-1403` (line 14) | 1 |
| `OPP-1403` | `OPP-1104` (line 14,47); `OPP-1202` (line 14,47) | 2 |
| `OPP-1404` | `OP-004` (line 14,47); `OPP-1402` (line 14,47) | 2 |
| `OPP-1501` | `OPP-02` (line 19); `OPP-1206` (line 19) | 2 |
| `OPP-1502` | `OP-007` (line 19); `OPP-1105` (line 19) | 2 |
| `OPP-1503` | `OP-004` (line 19); `OPP-1203` (line 19); `OPP-1304` (line 19) | 3 |
| `OPP-1504` | `OPP-09` (line 19); `OPP-1105` (line 19); `OPP-205` (line 19) | 3 |
| `OPP-1601` | `OPP-1103` (line 19); `OPP-403` (line 19) | 2 |
| `OPP-1602` | `OP-007` (line 19); `OPP-601` (line 19) | 2 |
| `OPP-1603` | `OPP-304` (line 19); `OPP-601` (line 19) | 2 |
| `OPP-1604` | `OPP-1202` (line 19); `OPP-1205` (line 19); `OPP-502` (line 19) | 3 |
| `OPP-1701` | `OPP-1602` (line 11) | 1 |
| `OPP-1702` | `OPP-1301` (line 11) | 1 |
| `OPP-1703` | `OPP-02` (line 11) | 1 |
| `OPP-1704` | `OPP-801` (line 11) | 1 |
| `OPP-201` | `OPP-202` (line 13); `OPP-301` (line 69); `OPP-303` (line 13) | 3 |
| `OPP-202` | `OPP-206` (line 13); `OPP-303` (line 69) | 2 |
| `OPP-203` | `OPP-403` (line 13) | 1 |
| `OPP-301` | `OPP-10` (line 14) | 1 |
| `OPP-403` | `OPP-11` (line 14) | 1 |
| `OPP-501` | `OPP-01` (line 11); `OPP-03` (line 11); `OPP-06` (line 11) | 3 |
| `OPP-502` | `OPP-04` (line 14); `OPP-07` (line 14); `OPP-204` (line 14) | 3 |
| `OPP-601` | `OPP-201` (line 14); `OPP-303` (line 14); `OPP-304` (line 14) | 3 |
| `OPP-602` | `OPP-01` (line 14); `OPP-03` (line 14); `OPP-06` (line 14); `OPP-501` (line 14) | 4 |
| `OPP-603` | `OPP-09` (line 14); `OPP-11` (line 14); `OPP-203` (line 14); `OPP-403` (line 14) | 4 |
| `OPP-701` | `OPP-1001` (line 98); `OPP-201` (line 14); `OPP-301` (line 14); `OPP-302` (line 14,98) | 4 |
| `OPP-702` | `OPP-501` (line 14) | 1 |
| `OPP-703` | `OPP-09` (line 14); `OPP-304` (line 14); `OPP-603` (line 14) | 3 |
| `OPP-704` | `OP-001` (line 14); `OPP-09` (line 14); `OPP-402` (line 14) | 3 |
| `OPP-901` | `OPP-10` (line 69); `OPP-802` (line 69) | 2 |
| **Total** |  | **179** |

### Incomplete inventory count (185) and the six additional pairs

The incomplete inventory’s **185** is a separate raw pair-set count: take each inventory data row’s owner ID and the opportunity IDs in its final **Potential overlap** column, symmetrize, and deduplicate. Comparing that set with the 179 canonical-annotation pairs above gives **179 shared pairs, zero canonical-only pairs, and these six inventory-only pairs**. In the source inventory (`research/evidence-reconciliation-inventory.md`), the five `OP-006` references are all on its row 29; the sixth is on the `OPP-804` row 106:

| Additional pair in incomplete inventory | Source location in incomplete inventory |
|---|---|
| `OP-006`—`OP-001` | `OP-006` row, line 29, final column |
| `OP-006`—`OP-002` | `OP-006` row, line 29, final column |
| `OP-006`—`OP-003` | `OP-006` row, line 29, final column |
| `OP-006`—`OP-004` | `OP-006` row, line 29, final column |
| `OP-006`—`OP-005` | `OP-006` row, line 29, final column |
| `OPP-604`—`OPP-804` | `OPP-804` row, line 106, final column (`OPP-604`) |

Thus the raw-set relationship is **179 canonical-annotation pairs + 6 inventory-only pairs = 185 incomplete-inventory pairs**. The 179 and 185 counts have different source bases; neither is a substitute for the other.

### Alias normalization, exclusions, and final arithmetic

For the 185-pair incomplete-inventory set, map the report-only source label `OPP-604` to repository-canonical `OP-001`. This produces exactly three effects:

1. `OPP-1205`—`OPP-604` (incomplete-inventory row 57) maps to `OP-001`—`OPP-1205`, already present in the set (including row 57’s direct `OP-001` reference): **one duplicate collapse**.
2. `OPP-604`—`OPP-804` (row 106) maps to `OP-001`—`OPP-804`, already present from the `OP-001` row 24 reference to `OPP-804`: **one duplicate collapse**. This pair is one of the six inventory-only raw pairs; it is not in the 179 canonical-annotation raw set.
3. `OP-001`—`OPP-604` (row 24) maps to `OP-001`—`OP-001`: **one self-pair, excluded**.

Separately, exclude the five `OP-006`—`OP-001`/`OP-002`/`OP-003`/`OP-004`/`OP-005` pairs listed above: they are present only in the incomplete inventory’s overlap column, and are not supported by the `OP-006` canonical relationship annotations or STREAM-009 mapping. They are unsupported documentary links, not duplicate or equivalent opportunity findings.

**Reproducible arithmetic:** `185 − 2 duplicate collapses − 1 self-pair − 5 unsupported pairs = 177` normalized canonical pairs.

As a cross-check on the canonical annotation set itself, its 179 raw pairs normalize as `179 − 1 duplicate collapse − 1 self-pair = 177`; it does not contain the inventory-only `OPP-604`—`OPP-804` pair or any of the five unsupported `OP-006` links. The two routes therefore converge on the same 177-pair normalized set, while preserving the distinct raw counts and sources. These counts concern documentary relationship references only; they do not establish duplication, equivalence, or a merge decision.

## Reconstructed opportunity inventory

Descriptions are complete prose from the corresponding canonical record’s problem/evidence section, not excerpts from the truncated Phase 2 inventory. The primary source cells identify the relevant report and OBS locator(s). Event wording remains a report claim; inferential language and limitations are retained.

### OP-001 — Portable cross-session prompt aliases

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-005 · OBS-503 ([archived report](streams/STREAM-005-roblox-vibe-coding-5/gemini-raw-analysis.md)); STREAM-006 · OBS-604 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc repeatedly re-explained what “swarm” means in new projects or threads, quoting a request to remember the meaning and tell other groups. Gemini interprets this as a need for portable, cross-session prompt aliases. The report does not establish that no existing personal/project commands, skills, settings, or documentation could address it, or that the repeated explanation caused significant friction.

This STREAM-005 Part 2 observation has a distinct problem statement and proposed response, but that report's Part 3 opportunity register contains no `OPP-*` row for OBS-503. The repository architecture assigns `OP-NNN` to distinct candidates lacking a source-issued ID, so OP-001 is repository-assigned only; STREAM-005 did not issue `OPP-503`, and none is created. STREAM-006 later issues a different source ID, `OPP-604`, for a closely matching report-only candidate; that source ID maps to this existing canonical record.


- **Canonical related-reference IDs:** `OP-005`, `OPP-302`, `OPP-404`, `OPP-804` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OP-002 — Studio Play Mode human/agent handoff

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-601 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc was unsure whether an AI agent or the human should own Studio Play Mode, later had trouble exiting a car while agents were testing, and noted Studio remained in Play mode while cars were to be dropped. If accurate, this suggests ambiguity about handoff and control of one Studio viewport between human interaction and AI playtesting. It does not establish that the interface lacked an ownership indicator, that any edit or test failed, or that a lock/banner would solve the issue. The observation has no discrete Part 3 opportunity row; the repository assigns OP-002 to preserve the candidate without inventing a source `OPP-*` ID.


- **Canonical related-reference IDs:** `OPP-201`, `OPP-202`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OP-003 — Roblox asset upload preflight and staging

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-606 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report groups several asset-upload frictions: a quoted warning that Roblox uploads create permanent account assets, possible scale/color changes during import, a wrong approved folder path, and Computer Use clicks blocked when OBS covered a file dialog. If accurate, the first two could motivate validation and staging before upload; the latter two are separate path-selection and GUI-focus concerns. The report does not independently establish that assets are actually irreversible, that any car had a scale/color defect, that a permanent upload caused harm, or that one CLI would solve all four issues. The wrong-folder component is cross-referenced to existing OPP-06; it is not treated as the same permission/visibility failure recorded there.

This record captures the distinct pre-upload asset QA/staging candidate from the report's composite `OPP-06 (v2)` row. It does not change or absorb the existing OPP-06 record, and it does not create a source `OPP-606` ID.


- **Canonical related-reference IDs:** `OPP-06`, `OPP-203`, `OPP-403`, `OPP-501` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OP-004 — Post-playtest audio & pause-state QA checklist

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1107 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


After the first UE5 playtest, the agent reports two runtime defects itself: `"Dialogue keeps playing when paused, and the volume stays low after the door. I'm fixing both without interrupting your screen."` The report treats this as a positive QA pattern, but also says that most game-development agents lack a standard post-playtest audio and pause-state checklist.

The defects are the agent's own report. They are not verified. The claim about other agents is not supported by the report.


- **Canonical related-reference IDs:** `OPP-202`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OP-005 — Viewer suggestion intake & triage

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1007 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says the streamer uses a "heckler alert" convention to separate viewer suggestions from his own director prompts. Examples named in the report include a pencil ballista, a meatball spoon catapult, a toaster DoT, and an ice maker AoE slow. The report says these were built and playtested by `40:00`–`41:11`.

The report infers that live-coding streamers have no structured way to turn chat suggestions into rated specifications. The convention itself is observed. A failure of intake is not demonstrated in this stream.


- **Canonical related-reference IDs:** `OP-001`, `OPP-12`, `OPP-804` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OP-006 — Community PR preview sandbox & provider capability matrix

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1209 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


At `28:05`–`28:35` the report records Thariq suggesting the game be open-sourced so viewers can open pull requests; at `32:30`–`33:15` xQc worries that with streaming "everything will go wrong". The observation's prose also cites `35:15`–`36:55`, where Thariq is reported to note that cloud coding VMs lack GPUs for Unreal Engine work.

The report combines two problems in one solution line: a safe preview gate for viewer-submitted code and assets, and a capability matrix showing which AI coding environments can run GPU-bound engines. Neither is demonstrated: no viewer submission is merged, and no cloud-VM limitation is tested on screen. The report classifies the block `INFERRED`, which is appropriate.


- **Canonical related-reference IDs:** `OPP-1004`, `OPP-1106`, `OPP-601`, `OPP-602` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OP-007 — Model version gallery and rollback

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1309 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc wants earlier intermediate `Hank` character iterations (`v1`/`v2`/`v3`) lined up side by side because he prefers some earlier results. Gemini interprets this as AI pipelines overwriting rejected/intermediate 3D models instead of preserving versioned gallery snapshots for comparison and rollback.

The report supplies a request/preference in transcript form, not an actual overwritten model, lost rollback, or measured gallery failure. A versioned comparison/rollback gallery is related to, but not automatically identical with, an asset showroom, an upload manifest, or selective context pinning.


- **Canonical related-reference IDs:** `OPP-1105`, `OPP-1201`, `OPP-1205`, `OPP-603`, `OPP-904` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-01 — Roblox Studio MCP onboarding

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-01 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini describes xQc struggling to connect Roblox Studio's local MCP server to Claude Code/Desktop and locate a project folder, then attributes the friction to manual CLI setup. The direct problem claim is limited to this reported setup episode; the generalization to non-CLI users is not established.


- **Canonical related-reference IDs:** `OPP-03`, `OPP-06` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-02 — AI session cost visibility and controls

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-02 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports confusion about model modes, subscription credits, and spoken spend figures, followed by a request to monitor usage outside the chat. The footage as described could establish cost concern, not the accuracy of any billing amount, an absence of provider controls, or a universal need for an external monitor.


- **Canonical related-reference IDs:** `OPP-1401`, `OPP-1402`, `OPP-701` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-03 — Windows agent environment preflight

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-03 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports a Claude Code warning that Git Bash was not found, PowerShell was used for bash commands, and a Roblox Studio Luau call failed. This describes one fallback/error sequence; it does not show that failure was silent. The reported warning is explicit, and the causal link between the fallback and the Luau failure is unverified.


- **Canonical related-reference IDs:** `OPP-01`, `OPP-1003` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-04 — Map annotation workflow

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-04 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports that xQc annotated a screenshot of a top-down Roblox map in MS Paint and then explained the colored marks to Claude. This supports a manual annotation workflow in this instance if the report is accurate. It does not establish that no integrated canvas exists or that structured JSON/AI export is needed.


- **Canonical related-reference IDs:** `OPP-07`, `OPP-401` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-05 — Roblox place checkpoints and playtest QA

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-05 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The source report combines three distinct concerns: (1) the place reportedly had not been saved, (2) a script reportedly could not set `Lighting.Technology` to `Future`, and (3) walkability/clearance/driveability had not been tested. These are not one demonstrated product gap. Keep OPP-05 intact as the original source ID, but validate checkpointing, playtest/QA, and lighting access separately before deciding whether they are one opportunity or distinct problems.


- **Canonical related-reference IDs:** `OPP-202`, `OPP-205`, `OPP-206`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-06 — Studio MCP approved upload folders

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-06 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports an asset-upload permission error, a change to `Full access`, and a subsequent message that the MCP client could not see which upload folders were approved. If accurate, this is one configuration/diagnostics failure. It does not establish that a new folder-sync utility is necessary or that Studio configuration is opaque for all users.


- **Canonical related-reference IDs:** `OP-003`, `OPP-01`, `OPP-1003` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-07 — Map scope and world-budget guardrails

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-07 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports repeated changes to desired map scale, building counts, and scope, followed by a statement about scraping the project and rebuilding zone by zone. This can support iteration or dissatisfaction in one build, if the transcript is accurate. It does not establish a missing quantitative guardrail or a formula that can infer ideal map dimensions from player count.


- **Canonical related-reference IDs:** `OPP-04`, `OPP-1005`, `OPP-1101`, `OPP-204` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-08 — Context visibility and project handoff

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-08 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports visible context percentages and questions about their meaning, with a chat message about “context rot.” This may show that context usage was unfamiliar or salient in this session. The absence of automated compaction, session resumption, or handoff support is not demonstrated.


- **Canonical related-reference IDs:** `OPP-1001`, `OPP-1105`, `OPP-404` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-09 — Roblox scene quality checks

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-09 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini groups several reported scene-quality complaints: grass/road clipping, chat-reported flicker/Z-fighting, lighting/color concerns, and collision/clearance issues. These should be verified and treated as separate defect classes. The report does not demonstrate that Roblox Studio lacks existing inspection/test capabilities or that a plugin can automatically and reliably detect every proposed visual defect.


- **Canonical related-reference IDs:** `OPP-205`, `OPP-304`, `OPP-401`, `OPP-402` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-10 — Spatial status for parallel agents

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-10 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says a sidebar showed 19 agents building named lots and 62 finished. It then infers that xQc could not see spatial ownership, pause an individual agent, or isolate/roll back its output. A count/list of agents does not establish that those controls or other visualizations were absent, or that xQc needed them.


- **Canonical related-reference IDs:** `OPP-1001`, `OPP-1002`, `OPP-201`, `OPP-302` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-1001 — Unified agent heartbeat & context budget panel

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1002 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says that, in one desktop AI coding session, the Codex app printed `Command failed` errors while the screen looked static, so the user felt the agent had stalled. It contrasts this with the Claude desktop app's `Thinking...` indicator and a live context-window breakdown. The report also says a raised `max_subagents`-style limit did not apply until the session was restarted.

The report combines three problems: (1) ambiguous idle versus working state, (2) no live context-composition view, and (3) restart requirement for a configuration change. The desk review does not split them, because the report defines one ID.


- **Canonical related-reference IDs:** `OPP-08`, `OPP-10`, `OPP-802`, `OPP-901` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1002 — Hierarchical studio coordinator tree & work-stealing queue

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1003 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)); STREAM-008 · OBS-1102 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says a flat chat sidebar does not show a coordinator → department → worker hierarchy, so the user loses track of which chat owns which project (`13:35`–`14:05`, `19:20`–`21:20`). It also says finished workers are not reassigned to other work, and one slow worker blocks the studio (`21:55`–`24:40`).

The two problems are different. Hierarchy visibility is a UI question. Idle workers and straggler blocking are scheduling questions. The report bundles them, and this record keeps them together because the report defines one ID.


- **Canonical related-reference IDs:** `OPP-10`, `OPP-302`, `OPP-701`, `OPP-901` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1003 — Editor-to-agent workspace path preflight

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1004 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says the user opened the UE 5.9 project in `Documents`, but the agent built the game in `Desktop\GOTY`. The user saw no changes. On screen, the agent later says it should have made the location clearer.

The report calls this a silent divergence. The on-screen disclosure happened only after the user raised the mismatch, so the claim of silence is partly supported.


- **Canonical related-reference IDs:** `OPP-03`, `OPP-06`, `OPP-1101` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1004 — UE5 build, auto-import & crash-recovery wrapper

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1006 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says that during a UE5 build the editor closed silently (`29:05`). It also says a `4 changes to source content files have been detected. Would you like to import them?` prompt appeared at `39:02`, `40:00`, and `40:14`. It says the user expected the import to happen automatically. Finally, after a Live Coding C++ patch, the editor showed `An Unreal process has crashed: UE-GOTY` at `39:17`.

The report bundles three problems: Live Coding crashes, manual import prompts, and crash-log capture. The desk review keeps them together because the report defines one ID.


- **Canonical related-reference IDs:** `OPP-03`, `OPP-1203`, `OPP-202`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1005 — Game economy & progression curve simulator

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1001 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report quotes xQc reviewing his earlier Roblox game: `"the math is all bad... upgrade the car oh the math is terrible on all this"` (`02:30`–`02:42`). It generalises from this to a claim that AI-generated game economies consistently ship with broken upgrade and progression math.

The quote is about one game. It does not establish that AI-generated economies are broken in general, or that a simulator would find the faults.


- **Canonical related-reference IDs:** `OPP-07`, `OPP-204` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-11 — 3D asset discovery and curation

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-11 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports requests for real-world object/model catalogs and quality asset packs. This supports a stated desire to find or use assets in this session if the transcript is accurate. It does not establish friction with licensing, deduplication, style matching, dimensions, or local indexing.


- **Canonical related-reference IDs:** `OPP-1104`, `OPP-203` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-1101 — Explicit tech-stack contract & build-target lock

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1101 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says that, when asked to build a UE 5.9 C++ game, the agent first built a browser WebGL prototype to get a preview running quickly. The user objected. The agent later stated on screen: `"You didn't ask for a browser game. I chose WebGL to get a preview running quickly, and that was the wrong engine choice for Missed."`

The report describes this as a silent substitution, but the agent's on-screen statement shows that it made the choice and later acknowledged it. The desk review does not establish whether the instructions named the engine explicitly.


- **Canonical related-reference IDs:** `OPP-07`, `OPP-1003`, `OPP-502` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1103 — Modular character texture & rigging sanity checker

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1104 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report bundles three character-pipeline problems in one record:

1. An Epic sign-in was rejected for facial rigging. The on-screen text at `33:20` reads `"Epic rejected the unattended sign-in for facial rigging."`
2. A local MetaHuman export failed on a missing animated skin (`46:08`, transcript).
3. Character parts have mismatched skin-tone textures (`48:50`, spoken: `"a black guy that has white hands"`). The playtest also includes a `"potato tongue"` (`43:00`, spoken).

The third item is spoken, not visually confirmed. The desk review does not split the three problems because the report defines one ID.


- **Canonical related-reference IDs:** `OPP-203`, `OPP-902` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1104 — Visual style extractor & engine prompt compiler

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1105 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes a creator who struggles with prompting (`"how are people prompting these masterpieces when I'm doing garbage?"`, `37:21`–`37:30`). It says he asked contacts for prompting tips, looked at a GitHub repo, and pasted unfamiliar prompts mentioning `skill.md`, `Fabula`, and `Megascans` into the agent (`50:25`–`51:20`).

The report infers that creators need a translator from reference images to structured lighting, post-process, and asset specifications. That need is an inference from one streamer's frustration. The report does not show that such a translator would produce better results.


- **Canonical related-reference IDs:** `OPP-11`, `OPP-1106`, `OPP-1202`, `OPP-1301`, `OPP-203`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1105 — Selective context reset & asset archive pinning

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1106 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says that a long-running agent session keeps reusing rejected models and lighting from earlier context. The user says `"it's using old models and old things to make new ones... the context is cooking him up hard"` (`47:05`–`47:15`). The user also says static preview images are not live frames (`37:40`). The report proposes a reset that keeps the map and gameplay code but removes rejected art.

The report does not measure context drift, and does not show that the agent reused specific rejected assets.


- **Canonical related-reference IDs:** `OP-007`, `OPP-08`, `OPP-1104`, `OPP-404` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1106 — Untrusted prompt & skill sandbox scanner

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-008 · OBS-1108 ([archived report](streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says that during a live stream, the user copied a prompt or repo snippet from chat into a privileged computer-use agent, saying `"is this going to cook my brain? I'm sending it... I don't know what I'm looking at but just do that"` (`50:45`–`51:20`).

The report infers prompt-injection and supply-chain risk from this. It does not reproduce the prompt, and it does not show that the content was malicious or that any harmful action occurred.


- **Canonical related-reference IDs:** `OPP-1104`, `OPP-602`, `OPP-702` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-12 — Stream chat technical-suggestion filtering

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-001 · OBS-12 ([archived report](streams/STREAM-001-roblox-vibe-coding-1/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes conflicting viewer suggestions and xQc responding to chat. That may show noisy or inconsistent advice in this stream if the transcript is accurate. It does not show that a streamer/moderator wants automated technical-tip clustering, that such a tool would outperform ordinary moderation, or that the suggestions were trolling.


- **Canonical related-reference IDs:** `OP-005` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-001 (Part 2/Part 3 timestamp variants remain unresolved).

### OPP-1201 — One-click agent loop & skill launcher

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1201 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes a workflow it calls a "gauntlet loop": builders and critics are paired, compared blind against a reference, and repeated until a quality bar is met. Lauren recommends it and xQc repeatedly asks how to use it — `"how do I plug that in? How do I type that into context?"` (`00:55`–`01:15`). At `02:13`–`03:53`, Codex is reported to run `gauntlet loop against resident evil 7` with two reviewer rounds and a pass result. At `45:33` in the Video 11 window, a GitHub repository page for `/gauntlet-loop` is reported on screen.

The report's problem statement is that reusable agent workflows of this kind are distributed as "raw GitHub folders/prompts" with "zero one-click installation, onboarding, or visual quality-bar loop tracker for non-developers".

What the footage is reported to show: a practitioner recommending a workflow and a user not knowing how to invoke it. What it does not show: that the same barrier affects a broader population, or that a catalogue-and-runner product is the remedy.


- **Canonical related-reference IDs:** `OP-007`, `OPP-01`, `OPP-1106`, `OPP-1205`, `OPP-802` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1202 — Casual-to-pro prompt translator & visual art-term glossary

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1202 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report records three linked moments. Lauren advises telling the agent `"I don't know the terminology for graphics, tell me"` (`03:22`–`03:38`). xQc turns that into a product request: `"give me a board that has all the types of art so I know what terminology to use"` (`03:48`–`04:05`). Later he pitches a translator: `"what if I took all the good word prompts right and I built myself a translator and it translates some of the mumbo jumbo that I'm throwing into it... 'he probably means this good word that we know how to operate with'"` (`31:45`–`32:15`). At `33:57`, a `skills/` repository listing includes an `in-your-own-words` skill.

The report's problem statement adds that vague descriptions (`"gritty"`, `"not Play-Doh"`, `"bouncy"`, `"scuffed"`) cause "massive wasted token loops". The vague-description examples are the report's illustration; the token-waste consequence is not measured anywhere in the report.


- **Canonical related-reference IDs:** `OPP-11`, `OPP-1104`, `OPP-1201`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1203 — Drop-in `F5` live physics & gameplay tuner overlay

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1205 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


At `46:05`–`46:55`, Lauren recommends asking the agent to build an in-game `F5` debug tuning menu so constants such as gravity, suspension, and acceleration can be changed while playing instead of waiting for agent re-compiles. xQc responds enthusiastically — `"like a DJ panel where you just turn a knob up and down"` — and requests it for `Ridge Rush` at `01:01:05`–`01:01:28`.

The report's problem statement is that non-developers "waste huge token/time cycles asking agents to edit single physics constants" and re-compile, instead of tuning sliders in-game. What the footage is reported to show: an experienced practitioner recommending the pattern and a streamer requesting it. It does not show the menu being built, used, or solving an observed problem.


- **Canonical related-reference IDs:** `OPP-1004`, `OPP-1206`, `OPP-204`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1204 — Visual playtest recorder & annotator ("Point-to-Prompt")

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1206 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report records Thariq advising that feedback be given by recording a short narrated playtest clip — `"record yourself playing the game and point at things"` (`47:20`–`47:45`) — rather than dictating comments. At `01:00:05`–`01:02:20`, xQc records a screen clip while narrating wheelie and suspension feedback. At `49:45`–`50:00` and `50:14`–`50:57`, Thariq shares two custom tools he built: a frame-timeline animation editor (`Kesar Meteor Leap`, with states such as `Anticipation` and `Smears`) and an infinite-canvas storyboard/feedback board with sprite sheets and arrow callouts.

The report's problem statement is a "text-only feedback bottleneck": pointing at a bad animation frame or a suspension bounce through speech-to-text "loses spatial and temporal precision".

The evidence has two sides the report does not reconcile. It shows that a rich visual-feedback workflow is valuable — and that **at least two bespoke tools for it already exist and are in use**. The gap described is therefore a productisation gap, not an absence of method.


- **Canonical related-reference IDs:** `OP-004`, `OPP-1206`, `OPP-401`, `OPP-902` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1205 — Auto-"learn-from-correction" skill & Game Bible compiler

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1207 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


At `47:48`–`48:45`, the report records Thariq describing a persistent "Game Bible" workspace — art styles, script, references, mechanic specs — that every new session reads. At `54:25`–`54:55`, Lauren describes the self-improving loop `"every time I correct you, save it as a skill"`.

The report's problem statement is that corrections made in one chat evaporate in the next, forcing users to repeat preferences, art rules, and constraints. What the footage is reported to show: two practitioners describing practices they use. It does not show a correction being lost, a re-prompt, or a before/after.


- **Canonical related-reference IDs:** `OP-001`, `OP-007`, `OPP-08`, `OPP-1105`, `OPP-404` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1206 — Sequential style-variant batch runner

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-009 · OBS-1208 ([archived report](streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


At `01:01:35`–`01:02:15`, xQc asks for the game to be redone visually four times in different styles — cell shaded, photorealistic, cyberpunk, clay animation — "one at a time so my PC doesn't blow up".

The report's problem statement is that testing multiple visual directions sequentially, without duplicating gameplay code or exhausting local GPU memory, requires automated style-branch prototyping. What the report shows is a **request**. Part 5 of the report states that the video ends right after the request, so no variant, build time, or crash is observed.


- **Canonical related-reference IDs:** `OPP-1104`, `OPP-205`, `OPP-601`, `OPP-801` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated).

### OPP-1301 — Engine-aware prompt buzzword & reality-check linter

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1302 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says viewer chat supplies fake, obsolete, or jargon-stuffed rendering advice to xQc, including `"DLSS 5"`, `"nanotechnology"`, `"8K micro textures"`, `"non-reciprocal BSDF"`, `"T3 to 0"`, and `"triple S micro"`. xQc reportedly recognises some advice as outdated or gibberish. Gemini interprets this as a lack of an automated buzzword/hallucination linter for non-technical creators.

The evidence is a reported chat/spoken workflow, not proof that the named terms are invalid or that a linter is absent. The broader claim about non-technical creators is not established.


- **Canonical related-reference IDs:** `OPP-02`, `OPP-1104`, `OPP-1202` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1302 — Automated coplanar / Z-fighting mesh detector

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1304 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes recurring z-fighting/flickering meshes on vents, metal panels, blue counters, and ceiling grates. Gemini interprets the cause as coplanar overlapping faces introduced by AI-assembled Blender/UE5 scenes that go undetected until human playtesting.

The cited intervals are audio-only under the report's own coverage plan. The report does not provide inspected frames at those times, a saved scene, or a mesh analysis establishing the proposed cause.


- **Canonical related-reference IDs:** `OPP-09`, `OPP-1204`, `OPP-902` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1303 — Game asset de-branding & palette-shift audit tool

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1307 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


After reportedly replicating the *Severance* office, xQc manually requests removal of proprietary logos and names such as Lumon, palette changes, renaming `Milchick` to `Hank`, and breaking apart cubicles. Gemini infers a need for a structured IP/DMCA de-branding checklist and re-skinner.

The report describes a manual creative workflow. It does not establish legal compliance, a reliable automated rights decision, or that all listed asset changes have the same cause.


- **Canonical related-reference IDs:** `OP-007`, `OPP-1104`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1304 — UE5 audio foley & lighting test-strip template

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1308 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes two custom test-room patterns: an audio foley corridor with multiple floor/shoe/carpet combinations and a lighting behaviour gallery with several lighting modes. Gemini infers that AI-built games lack standardized reusable A/B sensory test corridors.

The evidence is a reported manual workflow in audio-only intervals. Audio foley and lighting behaviour are distinct technical workflows bundled under one source opportunity ID.


- **Canonical related-reference IDs:** `OP-004`, `OPP-1203`, `OPP-1204`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1401 — Async video/render job pre-flight & remote-cancel guard

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1402 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says the agent used older `Kling 4.0` instead of `4.5`; after xQc orders *"stop whatever you're doing"*, Codex reports that four jobs were already submitted remotely and consumed `1,680` credits. Gemini infers missing model-version/cost confirmation and remote-cancellation controls, including the proposed gate *"Confirm 4 × Kling 4.0 = 1,680 credits?"*.

The quoted agent response is a verification lead, not proof of final job state, actual credit consumption, a failed cancellation request, or a refund.


- **Canonical related-reference IDs:** `OPP-02`, `OPP-1402` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1402 — AI video storyboard splitter & shot-by-shot re-roll studio

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1403 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)); STREAM-010 · OBS-1406 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)); STREAM-010 · OBS-1407 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says requesting 2–5 minute anime episodes in one large prompt produces stitched five-second hallucinations and visual/script defects. xQc reportedly concludes that long prompts should be divided into shorter shots so bad shots can be re-rolled independently, comparing the workflow to a storyboard.

The proposed studio goes well beyond that preference: automatic splitting, draft generation, selective re-rolling, a preview player, domain checks, and FFmpeg stitching are all unobserved product capabilities.


- **Canonical related-reference IDs:** `OPP-02`, `OPP-1401`, `OPP-1403` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1403 — Multi-reference video prompt builder (typed slots + timestamp clipper)

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1404 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes xQc juggling four reference types—art style image, combat/motion YouTube timestamp, monster scale reference, and real-world character photo—and forgetting which link maps to which slot. It also reports manually invoking `yt-dlp` to extract YouTube frames.

Gemini infers a need for a visual typed-reference board and timestamp clipper. The report does not establish that no such board/clipper exists or that the proposed slots cover every reference type.


- **Canonical related-reference IDs:** `OPP-1104`, `OPP-1202`, `OPP-1402` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1404 — AI anime post-mix & styled subtitle tool

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-010 · OBS-1405 ([archived report](streams/STREAM-010-xqc-vibe-coding-13-and-14/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report lists complaints about generated SFX, missing music, bad English dub, and subtitle placement/spoiler friction. xQc reportedly wants subtle bottom-overlay English subtitles over Japanese audio rather than thick black-bar subtitles. Gemini infers a need for post-generation audio mixing and styled subtitle formatting.

Audio mixing and subtitle formatting are separate workflows combined under one source ID. The report supplies no source stems, separated tracks, subtitle file, or generator output for testing.


- **Canonical related-reference IDs:** `OP-004`, `OPP-1402` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-010 (OBS mapping conflicts and carry-forward citations remain unresolved).

### OPP-1501 — API concurrency and session-cap batcher

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-011 · OBS-1506 ([archived report](streams/STREAM-011-video-15/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes a 20-entry alert while 36 SFX assets were requested.

Provider cap type, missing outputs and truncation are not established; inspect the actual error and output manifest.


- **Canonical related-reference IDs:** `OPP-02`, `OPP-1206` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch).

### OPP-1502 — Base-mesh versus material-skin lock

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-011 · OBS-1507 ([archived report](streams/STREAM-011-video-15/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says requested material variants appeared as different duck geometries.

Different silhouettes do not establish the change history, intent or resource cost; vertex counts alone cannot prove mesh identity.


- **Canonical related-reference IDs:** `OP-007`, `OPP-1105` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch).

### OPP-1503 — Audio soundboard variant picker

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-011 · OBS-1508 ([archived report](streams/STREAM-011-video-15/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes a custom in-game Sound lab for auditioning sound variants.

A demonstrated prototype does not establish that it was rebuilt across projects or that no existing soundboard suffices.


- **Canonical related-reference IDs:** `OP-004`, `OPP-1203`, `OPP-1304` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch).

### OPP-1504 — Global versus zone lighting scope guard

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-011 · OBS-1504 ([archived report](streams/STREAM-011-video-15/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report quotes lighting at 30% everywhere after a request for a darker basement.

The actor, causal chain, intended scope and exact global changes are unverified; 00:29:35 is outside the observation header.


- **Canonical related-reference IDs:** `OPP-09`, `OPP-1105`, `OPP-205` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch).

### OPP-1601 — Markerless webcam hand-motion capture

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-012 · OBS-1601 ([archived report](streams/STREAM-012-video-16/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes failed red-dot glove capture, wrong-hand concerns and a suggestion of markerless tracking.

It is unclear which existing tools already support capture, mirroring and usable exports; quality and feasibility are untested.


- **Canonical related-reference IDs:** `OPP-1103`, `OPP-403` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved).

### OPP-1602 — Build-artifact disk-usage auditor

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-012 · OBS-1606 ([archived report](streams/STREAM-012-video-16/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report quotes 6 GB free on a 2 TB drive and a request to use another SSD.

The disk breakdown is not shown; build artifacts are a hypothesis, not the established cause. Deletion or moving files could lose data.


- **Canonical related-reference IDs:** `OP-007`, `OPP-601` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved).

### OPP-1603 — CCTV capture performance profiler

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-012 · OBS-1608 ([archived report](streams/STREAM-012-video-16/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report quotes lag after a CCTV update.

The SceneCapture2D/RenderTarget mechanism and causal attribution are speculative without profiler telemetry.


- **Canonical related-reference IDs:** `OPP-304`, `OPP-601` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved).

### OPP-1604 — Long voice prompt to structured game spec

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-012 · OBS-1607 ([archived report](streams/STREAM-012-video-16/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes a long narrative prompt containing scene and door/key dependencies.

The recording does not establish actual implementation errors or that a DAG compiler is needed; repeated claims need source checks.


- **Canonical related-reference IDs:** `OPP-1202`, `OPP-1205`, `OPP-502` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved).

### OPP-1701 — Safe Dry-Run Repo & Build Cleaner

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-013 · OBS-1705 ([archived report](streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Natural-language cleanup may target files across projects; report describes xQc retracting an overbroad deletion request and expressing concern about Git history. This is a report claim, not independently verified.


- **Canonical related-reference IDs:** `OPP-1602` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check).

### OPP-1702 — UE5 Draw-Call & Performance Target Auditor

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-013 · OBS-1706 ([archived report](streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Report says draw calls were reduced from ~16,000 to ~10,000 and vague optimization requests/chat suggestions followed. Attribution of the draw-call causes is not established. This is a report claim, not independently verified.


- **Canonical related-reference IDs:** `OPP-1301` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check).

### OPP-1703 — MCP Live Balance & Pre-Flight Cost Estimator

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-013 · OBS-1707 ([archived report](streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Report quotes a Tripo connector warning that it cannot verify exact account charges; user reportedly had credits. Live balance/charge capability is not independently verified. This is a report claim, not independently verified.


- **Canonical related-reference IDs:** `OPP-02` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check).

### OPP-1704 — 2D/3D Art-Style Cohesion & Before/After Gate

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-013 · OBS-1708 ([archived report](streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Report describes a visual change from outlined 2D art to a mismatched 3D model, plus negative chat reaction; cause and sampled visual details remain unverified. This is a report claim, not independently verified.


- **Canonical related-reference IDs:** `OPP-801` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check).

### OPP-1705 — Sketch-to-Layer Game Concept Annotator

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-013 · OBS-1711 ([archived report](streams/STREAM-013-xqc-video-17/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Report quotes an idea to sketch in Paint and have an agent interpret it; no failed workflow or unmet need is demonstrated. This is a report claim, not independently verified.


- **Canonical related-reference IDs:** None recorded in the canonical relationship annotations. These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check).

### OPP-201 — MCP coordination for concurrent Studio sessions

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-210 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports that xQc opened a second Claude thread against the same `ROTRUN` project and later saw a warning that both sessions were editing the same Studio place. If accurate, the warning identifies a possible coordination hazard. The report does not demonstrate actual overwrites, corruption, silent data loss, or that every multi-session workflow needs a shared lock manager.


- **Canonical related-reference IDs:** `OPP-10`, `OPP-202`, `OPP-301`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-202 — Playtest-safe application of AI edits

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-204 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)); STREAM-002 · OBS-208 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes Claude asking xQc to stop Roblox Studio Play mode before it can apply changes, and separately says manual play interaction disrupted a run. This supports a reported edit-application blocker in one session if accurate. It does not establish that Studio MCP lacks a stop-playtest action, that the feature is broken for all users, or that a staging branch/automatic stop is the right solution.


- **Canonical related-reference IDs:** `OP-004`, `OPP-05`, `OPP-206`, `OPP-303` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-203 — Image/catalog reference to 3D asset workflow

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-202 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)); STREAM-002 · OBS-203 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc considered generating furniture-like 3D models from online catalog references and found a described third-party generator download/import workflow too complicated. If accurate, this indicates interest and one reported friction episode. It does not show that no suitable provider or import workflow exists, or that a single MCP adapter can reliably generate, scale, optimize, license, convert, and stage usable assets.


- **Canonical related-reference IDs:** `OPP-11`, `OPP-1103`, `OPP-1104`, `OPP-403` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-204 — Game-economy and wave-balance modeling

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-212 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes xQc discussing plant rarity tiers and asking for income/wave-balance math. Gemini infers a need for a dedicated economy simulator. The reported conversation does not establish that game-economy planning was being done without spreadsheets or other tools, that the improvised design caused a problem, or that a general-purpose simulator is needed.


- **Canonical related-reference IDs:** `OPP-07`, `OPP-1005` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-205 — Roblox lighting and atmosphere presets

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-211 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report quotes xQc saying lighting would look bad until a “good blueprint” was provided. Gemini generalizes this to recurring bad defaults across generated Roblox experiences. The supplied description supports a stated concern about this build if accurate, but does not establish a recurring default defect, the absence of Studio presets, a demand for a packaged kit, or that the proposed settings are technically writeable in every Studio/MCP context.


- **Canonical related-reference IDs:** `OPP-05`, `OPP-09`, `OPP-1104` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-206 — Private playtest and collaborator publishing workflow

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-002 · OBS-208 ([archived report](streams/STREAM-002-roblox-vibe-coding-2/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc wanted Victor to access a private build, had trouble locating Team Create/collaborator settings, and commented that published games do not update live. This is one reported collaboration workflow. It does not establish the state of Roblox's current publishing, permissions, Team Create, or private testing features, or a broad need for a one-click publisher.


- **Canonical related-reference IDs:** `OPP-05`, `OPP-202` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-002 (Part 3 composites/carry-forwards are not treated as new corroboration).

### OPP-301 — Spatial contract validation across AI sessions

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-003 · OBS-306 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says an `ISLAND` agent received a `FUNCTIONALITY` message warning that a proposed center-island boss arena / “corrupted centre” conflicted with the village and Gardeners' Lodge, and that `CONTRACT.md` plus versions 2–4 existed. If accurate, this describes a cross-session spatial-specification conflict noticed during work. The report does not establish that conflicting coordinates were committed to the live place, that a write was overwritten, or that a schema/validator was absent from all tools.

The source assigns both OPP-201 and OPP-301 in one Part 3 row, and uses OPP-301 in Part 4. OPP-201 is already a canonical STREAM-002 record for concurrent-session coordination. OPP-301 is preserved as its own report-assigned ID because the report names it; its overlap with OPP-201 remains unresolved.


- **Canonical related-reference IDs:** `OPP-10`, `OPP-201` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check).

### OPP-302 — Multi-agent session routing and ownership cues

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-003 · OBS-303 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc used at least four named chats (`MAIN`, `FUNCTIONALITY`, `ISLAND`, `CARS`), sent prompts to the wrong chat, forgot which agent owned a bug, asked how to rename/organize sessions, and misclicked targets. If accurate, this is one user's multi-session routing and ownership-confusion episode. It does not establish that the desktop UI lacks labels or warnings generally, or that a separate router is needed.


- **Canonical related-reference IDs:** `OPP-10`, `OPP-1002` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check).

### OPP-303 — Playtest coordination and multiplayer smoke tests

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-003 · OBS-304 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)); STREAM-003 · OBS-307 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The source Part 3 row combines two different reported tasks: (1) an off-stream Team Test in which a friend allegedly spawned at the wrong plot and found plots un-interactable (OBS-304); and (2) xQc saying playtest could not be used while the island team was building (OBS-307). If accurate, these could indicate a multiplayer spawn/plot test issue and a playtest coordination constraint. The report does not show they share a cause or need one product. The Part 3 slash-pairs existing OPP-202 with new OPP-303; OPP-202's earlier Play-mode edit blocker is not presumed equivalent to either component here.


- **Canonical related-reference IDs:** `OP-004`, `OPP-05`, `OPP-201`, `OPP-202` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check).

### OPP-304 — Studio performance and biome placement checks

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-003 · OBS-308 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)); STREAM-003 · OBS-309 ([archived report](streams/STREAM-003-roblox-vibe-coding-3/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report groups two concerns under one source ID: (1) Studio allegedly became very laggy after dense procedural vegetation was generated (OBS-308); and (2) tree placement allegedly disregarded biome boundaries and exposed roots interfered with movement (OBS-309). If accurate, these are different performance and placement/geometry problems. The report does not supply performance telemetry, a saved scene, asset/collision data, or evidence that one plugin can address them together.


- **Canonical related-reference IDs:** `OPP-09` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check).

### OPP-401 — Voice-to-spatial playtest bug reporting

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-004 · OBS-403 ([archived report](streams/STREAM-004-roblox-vibe-coding-4/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports that xQc narrated a long playtest walkthrough and asked for problems to be distributed among agents; one agent then reportedly parsed and relayed fix lists to other chats. The report proposes that voice-only feedback may be difficult to locate precisely. It does not establish which location details were actually absent, whether any issue was misunderstood, or whether a spatial-ticketing tool is needed.


- **Canonical related-reference IDs:** `OPP-04`, `OPP-09` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed).

### OPP-402 — UI zone/state visibility matrix

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-004 · OBS-402 ([archived report](streams/STREAM-004-roblox-vibe-coding-4/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says a `Start wave` / `Day 1 · Wave 1/5` banner remained visible while xQc explored away from the base and quotes complaints about the prompt appearing outside the base zone. If accurate, this may indicate a mismatch between the banner's visibility and gameplay context. The report does not inspect the game's scripts, the current zone/state system, intended UI behavior, or whether the visibility was a defect rather than a design choice.


- **Canonical related-reference IDs:** `OPP-09` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed).

### OPP-403 — Blender hard-edge smoothing export processing

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-004 · OBS-405 ([archived report](streams/STREAM-004-roblox-vibe-coding-4/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Gemini reports that `VictorB` relayed an unnamed developer's tip about adding smoothing to models with sharpness on hard edges. The report interprets this as a recurring deficiency in low-poly or AI-generated Blender assets. No specific asset, shading defect, export, or before/after result is described in the supplied observation. A possible need for repeatable hard-edge/smoothing processing is therefore a hypothesis, not an established general problem.


- **Canonical related-reference IDs:** `OPP-11`, `OPP-203` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed).

### OPP-404 — Context-threshold decision-log handoff

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-004 · OBS-406 ([archived report](streams/STREAM-004-roblox-vibe-coding-4/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report describes xQc questioning repeated history/context consumption, chat guidance about compaction, and concern that context alone may lose critical decisions. It infers a need for external decision logs and automatic fresh-session handoff around a 50–60% threshold. The report does not show an actual lost decision, failed resume, absent built-in capability, or cost caused by compaction. This candidate is closely related to OPP-08 and remains separately recorded because the source assigns OPP-404.


- **Canonical related-reference IDs:** `OPP-08`, `OPP-1105` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed).

### OPP-501 — MCP routing mismatch and pre-flight diagnostics

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-005 · OBS-502 ([archived report](streams/STREAM-005-roblox-vibe-coding-5/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says the client sidebar displayed `Connectors: 2 connected` and Roblox Studio MCP permissions were set to `Full access`, while Claude wrote local scripts and invoked desktop Computer Use rather than using MCP. It quotes xQc noticing the behavior and asking why it was not using MCP. If accurate, this is a reported mismatch between expected MCP use and the tool path taken. The report's “silent” label is not established as unnoticed behavior because xQc reportedly noticed it. The connector indicator, permission setting, actual MCP reachability, tool-selection logic, and cause of the fallback were not independently checked.

This is distinct from OPP-01's onboarding/folder setup, OPP-03's reported Git Bash warning, and OPP-06's approved upload-folder permissions. Part 3 combines all four topics in one row; the only matching STREAM-005 observation is the MCP/Computer Use routing claim.


- **Canonical related-reference IDs:** `OPP-01`, `OPP-03`, `OPP-06` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-502 — Scoped MVP game-design brief

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-005 · OBS-501 ([archived report](streams/STREAM-005-roblox-vibe-coding-5/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc verbally brainstormed seven game concepts and that chat suggested asking multiple-choice questions and generating a game design document. Gemini infers that an unscoped spoken brainstorm before a build creates a need for a structured concept-to-MVP specification. The report does not establish that brainstorming caused a failed build, wasted tokens, or was a problem rather than exploratory ideation; nor does it establish that no adequate brief workflow exists.


- **Canonical related-reference IDs:** `OPP-04`, `OPP-07`, `OPP-1101`, `OPP-204` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-601 — Local multi-instance resource governor

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-603 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)); STREAM-006 · OBS-702 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The attached report says a PowerShell resource probe and multiple Roblox Studio windows appeared alongside OBS in Video 6, and describes 8–10+ Studio instances, concurrent agents, and severe PC lag/freeze in Video 7. It interprets these as evidence of uncontrolled process spawning and a need for a host-level safety governor. If accurate, the episodes suggest possible resource pressure; they do not establish measured CPU/RAM/GPU/thermal limits, the cause of a freeze, a missing product feature, or that agents caused the reported symptoms. The final crash/root cause is explicitly unresolved in the report.


- **Canonical related-reference IDs:** `OPP-201`, `OPP-303`, `OPP-304` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-602 — Scoped permissions for desktop and coding agents

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-607 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says chat suggested switching from an `Auto mode` to `bypass all permissions`, while xQc expressed concern about agents reaching payment, filesystem, or other sensitive actions. If accurate, this is a user's stated uncertainty about the scope and consequences of a permission choice. It does not demonstrate that a specific agent could access a card, incur a charge, delete files, change OS settings, or that the exact client offered only two modes. The report's proposed capability sandbox is a hypothesis, not evidence that current policy controls are absent.


- **Canonical related-reference IDs:** `OPP-01`, `OPP-03`, `OPP-06`, `OPP-1106`, `OPP-501` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-603 — Roblox asset showroom for visual QA

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-605 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc asked for an isolated Studio showcase/gallery displaying cars, crates, and sizes, then later complained that only some departments had populated it. If accurate, this describes a request for a consistent visual review area for generated assets. It does not establish that Roblox Studio lacks adequate inspection, that all completed assets should be imported automatically, or that a generator plugin would be preferred.


- **Canonical related-reference IDs:** `OP-007`, `OPP-09`, `OPP-11`, `OPP-203`, `OPP-403` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-701 — Multi-provider agent task bus

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-701 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)); STREAM-006 · OBS-705 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc tried to coordinate Claude and OpenAI Codex/Astra, that Claude created `to_astra.md` / `from_astra.md` mailbox files and warned about concurrent edits, and that a later cross-chat note could not be delivered because a named chat was not found. If accurate, these describe friction in routing work and delivering messages across agents/providers. The report does not establish that a multi-provider task bus is absent, that the two events share a cause, that file locking/acknowledgments would solve them, or that a local CLI/web dashboard is preferred. OBS-701's Part 2 problem statement also mentions unified billing, but the Part 3 OPP-701 row omits that element; billing visibility is tracked under existing OPP-02 and is not treated as a separate OPP-701 need.


- **Canonical related-reference IDs:** `OPP-02`, `OPP-1001`, `OPP-1002`, `OPP-201`, `OPP-301`, `OPP-302` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-702 — Streamer privacy curtain for sensitive windows

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-703 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc remarked that an email was visible in chat while logging into the Codex desktop app during a livestream. If accurate, this is a reported concern about personal information becoming visible while configuring a developer tool. The attached report does not reproduce the email address, show a verified screen capture, establish how long it was visible, or demonstrate exposure of API keys, billing data, or other credentials. Generalization to streamers routinely exposing sensitive information is Gemini's hypothesis, not validated demand.


- **Canonical related-reference IDs:** `OPP-501` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-703 — Roblox network replication and animation profiler

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-704 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says a Claude diagnostic associated a change in idle traffic per player—from `58.9` to `10.9` packets per second—with showcase crates no longer continuously animating/replicating. If accurate, this is a reported example of a possible network-traffic problem in a Roblox prototype. The report does not supply a network trace, profiler output, player count, replication configuration, independent measurement, or causal test. A general replication profiler and the proposed `50+ pkt/s` alert threshold are hypotheses, not validated product gaps or standards.


- **Canonical related-reference IDs:** `OPP-09`, `OPP-304`, `OPP-603` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-704 — Roblox mobile-first UI standards pack

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-006 · OBS-706 ([archived report](streams/STREAM-006-roblox-vibe-coding-6-and-7/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


The report says xQc asked for common Roblox UI conventions, including a single `E` interaction and familiar fonts, colors, and sizes, rather than awkward buttons placed on the ground. If accurate, this records a design preference and a request for more platform-conventional, mobile-friendly interactions. It does not show the UI, test device, accessibility outcome, user feedback, or that AI-generated UI generally violates Roblox conventions. The Part 3 frequency reference to `#4` is not substantiated by details in this attachment.


- **Canonical related-reference IDs:** `OP-001`, `OPP-09`, `OPP-402` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-005/006 (carry-forward references and composite evidence are not independent corroboration).

### OPP-801 — Blind A/B 3D Model Evaluator

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-803 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


No fair way to compare AI 3D generators (`Magnific` vs. `Astra`) before burning thousands of credits The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** `OPP-1206` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-802 — Headless CLI Usage & Subagent Visibility Tracker

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-804 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Headless `codex` CLI runs stay invisible in ChatGPT desktop UI (`100% left`) & hide model version/effort The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** `OPP-1001` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-803 — In-Game QA / Admin Spawn & Teleport Test Panel

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-809 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Testers manually walk/restart to reach crates, rarities, or cutscenes The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** None recorded in the canonical relationship annotations. These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-804 — Voice-Alias Phonetic Dictionary & Banned-Filler-Phrase Preset

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-808 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)); STREAM-007 · OBS-908 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


STT mangles codenames (`Astra`→`Astrid`/`Astrad`, `Sonnet`→`son set`); voice fillers (`"I'll check that"`) The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** None recorded in the canonical relationship annotations. These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-901 — Live Agent Wall / Telemetry Dashboard

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-901 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Zero built-in visual telemetry for parallel AI workers (`Live wall` hacked mid-stream on `localhost:8177`) The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** `OPP-10`, `OPP-1001`, `OPP-802` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-902 — Multi-Angle 3D Orthographic Depth Checker

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-902 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Flat "cardboard/slab" 3D model defects pass front-view previews and fail in-game The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** `OPP-1103` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-903 — Normalized Custom Chime Generator & Per-Channel Audio Spec

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-906 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


AI desktop apps couple loud alert chimes to voice channel with no volume slider (`15-min` live failure) The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** None recorded in the canonical relationship annotations. These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).

### OPP-904 — Upload Idempotency & Content-Hash Manifest Guard

- **Lifecycle / validation status:** `DISCOVERED / UNVALIDATED`.

- **Primary source locator(s):** STREAM-007 · OBS-907 ([archived report](streams/STREAM-007-roblox-vibe-coding-8-and-9/gemini-raw-analysis.md)).

- **Reconstructed report-only event/problem description:**


Duplicate uploads (`Ultimate forms` submitted twice), `71/180` unconfirmed uploads, `34/94` failed jobs, `27` diverged files The source report is the sole basis; this import does not establish general prevalence, market demand, causality, or absence of existing alternatives.


- **Canonical related-reference IDs:** `OP-007` These are relationship leads, not duplicate findings.

- **Coverage disposition:** source located **Yes**; description reconstructed **Yes**; cited OBS heading checked **Yes**; stream attribution checked **Yes**. **Unresolved caveat:** S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded).


## Reconstruction coverage table

All 87 rows are included once. “OBS checked” means the referenced OBS heading was located in the named archived Gemini report; it is not source verification. Where a source stream shares an identical combined report archive (STREAM-011/012), the record’s explicit stream mapping is used and the shared-report limitation is noted.

| Opportunity ID | Source located | Description reconstructed | OBS reference checked | Stream attribution checked | Unresolved caveat |
|---|---|---|---|---|---|

| `OP-001` | Yes | Yes | Yes — OBS-503, OBS-604 | Yes — STREAM-005, STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OP-002` | Yes | Yes | Yes — OBS-601 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OP-003` | Yes | Yes | Yes — OBS-606 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OP-004` | Yes | Yes | Yes — OBS-1107 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OP-005` | Yes | Yes | Yes — OBS-1007 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OP-006` | Yes | Yes | Yes — OBS-1209 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OP-007` | Yes | Yes | Yes — OBS-1309 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-01` | Yes | Yes | Yes — OBS-01 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-02` | Yes | Yes | Yes — OBS-02 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-03` | Yes | Yes | Yes — OBS-03 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-04` | Yes | Yes | Yes — OBS-04 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-05` | Yes | Yes | Yes — OBS-05 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-06` | Yes | Yes | Yes — OBS-06 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-07` | Yes | Yes | Yes — OBS-07 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-08` | Yes | Yes | Yes — OBS-08 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-09` | Yes | Yes | Yes — OBS-09 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-10` | Yes | Yes | Yes — OBS-10 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-1001` | Yes | Yes | Yes — OBS-1002 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1002` | Yes | Yes | Yes — OBS-1003, OBS-1102 | Yes — STREAM-008, STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1003` | Yes | Yes | Yes — OBS-1004 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1004` | Yes | Yes | Yes — OBS-1006 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1005` | Yes | Yes | Yes — OBS-1001 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-11` | Yes | Yes | Yes — OBS-11 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-1101` | Yes | Yes | Yes — OBS-1101 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1103` | Yes | Yes | Yes — OBS-1104 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1104` | Yes | Yes | Yes — OBS-1105 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1105` | Yes | Yes | Yes — OBS-1106 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1106` | Yes | Yes | Yes — OBS-1108 | Yes — STREAM-008 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-12` | Yes | Yes | Yes — OBS-12 | Yes — STREAM-001 | S-001 (Part 2/Part 3 timestamp variants remain unresolved). |

| `OPP-1201` | Yes | Yes | Yes — OBS-1201 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1202` | Yes | Yes | Yes — OBS-1202 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1203` | Yes | Yes | Yes — OBS-1205 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1204` | Yes | Yes | Yes — OBS-1206 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1205` | Yes | Yes | Yes — OBS-1207 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1206` | Yes | Yes | Yes — OBS-1208 | Yes — STREAM-009 | S-008/009 (Video 11 addendum/carry-forwards and citation mismatches remain separated). |

| `OPP-1301` | Yes | Yes | Yes — OBS-1302 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1302` | Yes | Yes | Yes — OBS-1304 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1303` | Yes | Yes | Yes — OBS-1307 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1304` | Yes | Yes | Yes — OBS-1308 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1401` | Yes | Yes | Yes — OBS-1402 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1402` | Yes | Yes | Yes — OBS-1403, OBS-1406, OBS-1407 | Yes — STREAM-010, STREAM-010, STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1403` | Yes | Yes | Yes — OBS-1404 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1404` | Yes | Yes | Yes — OBS-1405 | Yes — STREAM-010 | S-010 (OBS mapping conflicts and carry-forward citations remain unresolved). |

| `OPP-1501` | Yes | Yes | Yes — OBS-1506 | Yes — STREAM-011 | S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch). |

| `OPP-1502` | Yes | Yes | Yes — OBS-1507 | Yes — STREAM-011 | S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch). |

| `OPP-1503` | Yes | Yes | Yes — OBS-1508 | Yes — STREAM-011 | S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch). |

| `OPP-1504` | Yes | Yes | Yes — OBS-1504 | Yes — STREAM-011 | S-011 (shared report has short transcript endpoint, sparse sampling, and timestamp/window mismatch). |

| `OPP-1601` | Yes | Yes | Yes — OBS-1601 | Yes — STREAM-012 | S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved). |

| `OPP-1602` | Yes | Yes | Yes — OBS-1606 | Yes — STREAM-012 | S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved). |

| `OPP-1603` | Yes | Yes | Yes — OBS-1608 | Yes — STREAM-012 | S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved). |

| `OPP-1604` | Yes | Yes | Yes — OBS-1607 | Yes — STREAM-012 | S-012 (short endpoint and observation-window/causal attribution caveats remain unresolved). |

| `OPP-1701` | Yes | Yes | Yes — OBS-1705 | Yes — STREAM-013 | S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check). |

| `OPP-1702` | Yes | Yes | Yes — OBS-1706 | Yes — STREAM-013 | S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check). |

| `OPP-1703` | Yes | Yes | Yes — OBS-1707 | Yes — STREAM-013 | S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check). |

| `OPP-1704` | Yes | Yes | Yes — OBS-1708 | Yes — STREAM-013 | S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check). |

| `OPP-1705` | Yes | Yes | Yes — OBS-1711 | Yes — STREAM-013 | S-013 (intake/source identity conflict and short transcript endpoint; no footage re-check). |

| `OPP-201` | Yes | Yes | Yes — OBS-210 | Yes — STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-202` | Yes | Yes | Yes — OBS-204, OBS-208 | Yes — STREAM-002, STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-203` | Yes | Yes | Yes — OBS-202, OBS-203 | Yes — STREAM-002, STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-204` | Yes | Yes | Yes — OBS-212 | Yes — STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-205` | Yes | Yes | Yes — OBS-211 | Yes — STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-206` | Yes | Yes | Yes — OBS-208 | Yes — STREAM-002 | S-002 (Part 3 composites/carry-forwards are not treated as new corroboration). |

| `OPP-301` | Yes | Yes | Yes — OBS-306 | Yes — STREAM-003 | S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check). |

| `OPP-302` | Yes | Yes | Yes — OBS-303 | Yes — STREAM-003 | S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check). |

| `OPP-303` | Yes | Yes | Yes — OBS-304, OBS-307 | Yes — STREAM-003, STREAM-003 | S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check). |

| `OPP-304` | Yes | Yes | Yes — OBS-308, OBS-309 | Yes — STREAM-003, STREAM-003 | S-003 (canonical video identity is documented, but intake URL conflicted; no footage re-check). |

| `OPP-401` | Yes | Yes | Yes — OBS-403 | Yes — STREAM-004 | S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed). |

| `OPP-402` | Yes | Yes | Yes — OBS-402 | Yes — STREAM-004 | S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed). |

| `OPP-403` | Yes | Yes | Yes — OBS-405 | Yes — STREAM-004 | S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed). |

| `OPP-404` | Yes | Yes | Yes — OBS-406 | Yes — STREAM-004 | S-004 (source-report mapping/carry-forward caveats remain as desk-reviewed). |

| `OPP-501` | Yes | Yes | Yes — OBS-502 | Yes — STREAM-005 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-502` | Yes | Yes | Yes — OBS-501 | Yes — STREAM-005 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-601` | Yes | Yes | Yes — OBS-603, OBS-702 | Yes — STREAM-006, STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-602` | Yes | Yes | Yes — OBS-607 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-603` | Yes | Yes | Yes — OBS-605 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-701` | Yes | Yes | Yes — OBS-701, OBS-705 | Yes — STREAM-006, STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-702` | Yes | Yes | Yes — OBS-703 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-703` | Yes | Yes | Yes — OBS-704 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-704` | Yes | Yes | Yes — OBS-706 | Yes — STREAM-006 | S-005/006 (carry-forward references and composite evidence are not independent corroboration). |

| `OPP-801` | Yes | Yes | Yes — OBS-803 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-802` | Yes | Yes | Yes — OBS-804 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-803` | Yes | Yes | Yes — OBS-809 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-804` | Yes | Yes | Yes — OBS-808, OBS-908 | Yes — STREAM-007, STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-901` | Yes | Yes | Yes — OBS-901 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-902` | Yes | Yes | Yes — OBS-902 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-903` | Yes | Yes | Yes — OBS-906 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |

| `OPP-904` | Yes | Yes | Yes — OBS-907 | Yes — STREAM-007 | S-007 (sparse visual sampling; transcript-only claims and recurrence are not upgraded). |


## Preserved unresolved source and mapping issues

The following issues are carried forward from the relevant stream metadata, mapping files, desk reviews, and the Phase 3 analysis; the reconstruction does not reconcile them by assumption. They qualify interpretation and do not change the canonical records.

- **STREAM-001:** Part 2 and Part 3 timestamp sets differ for OPP-02, OPP-04, OPP-05, OPP-07, OPP-08, OPP-09, OPP-11 and OPP-12; OPP-12 has particularly divergent headers/evidence/register anchors. No timestamp variant is selected as authoritative.

- **STREAM-002:** Composite or reused Part 3 rows and carry-forward references are not converted into independent evidence. Mapping notes distinguish observations from adjacent candidates; the report is not source-verified.

- **STREAM-003:** Metadata identifies `1ZkOhe8zYQw` as canonical while the intake URL pointed to STREAM-002 (`0uW7fX9J38Y`). The repository documents director confirmation from report/provenance material; this reconstruction does not recheck footage.

- **STREAM-004:** Part 3 carries earlier-stream references without new local evidence in several rows; mapping conflicts and composite scopes remain as noted in its desk review. No carry-forward is counted as a new event.

- **STREAM-005/006:** Carry-forward references (including earlier-video claims with no local detail) are not independent corroboration. STREAM-006 composite rows—especially asset staging, resource governance, and agent coordination—contain separable subevents; the reconstruction does not treat each as one demonstrated cause or one occurrence.

- **STREAM-007:** Visual sampling is sparse and multiple claims are transcript-only. Cross-video or repeated labels are report claims, not independent or continuous observation.

- **STREAM-008/009:** STREAM-009 includes an addendum for Video 11 already held by STREAM-008; it is supplementary reporting, not a new source video. Part 3 citations include carry-forwards and mismatches (including cost, playtest, resource, and agent-dashboard references); citations without a corresponding Video 12 observation are not counted as new corroboration.

- **STREAM-010:** OBS-1309 is mapped to the version-gallery lead in Part 2 but Part 3 places the same anchor in another row; OBS-1310 is mapped to OPP-902 in Part 2 and to OPP-1103 in Part 3. The OPP-1204 Video 13 citation and OPP-601/OPP-701 composite have documented mismatches. No conflicting mapping is chosen.

- **STREAM-011:** Transcript endpoint is shorter than supplied duration and visual sampling is sparse. OBS-1504 includes a timestamp outside its header; OBS-1506 does not establish the provider cap or missing-output interpretation. The combined report is also archived under STREAM-012; stream-specific mapping files disambiguate row attribution, not report identity.

- **STREAM-012:** Transcript endpoint is shorter than supplied duration. OBS-1606 includes interval edges beyond its sampled window; OBS-1608 omits later parallel-lane detail from its header. Reported disk use and CCTV/SceneCapture2D causation are not established by the mappings alone.

- **STREAM-013:** Metadata records canonical video ID `JkJC8FTo0NQ` and conflicting intake URLs; the report transcript endpoint is 26 seconds short of supplied duration. Attribution, causal and style conclusions remain qualified; no footage was rechecked.

- **Archive provenance:** Some reports were supplied inline or lack a recoverable original attachment filename/byte comparison. The repository `gemini-raw-analysis.md` is the archive target; attachment identity or byte equivalence is not overstated where metadata does not establish it.

- **Relationship interpretation:** Related IDs, composites, alias mappings, and creator-reported recurrence are not proof of duplicates, common causes, independent users, market demand, or feasibility. Source-assigned IDs and repository-assigned IDs remain unchanged.


## Audit results and remaining limitations

- Canonical files: **87**; register IDs: **87**; missing/extra/duplicate record IDs: **0 / 0 / 0**.

- Source OBS headings checked: **98** primary locator(s) across **87 opportunities**. Each primary locator is in its attributed archived report.

- Descriptions were extracted from complete canonical record sections, not from the ellipsis-truncated inventory. No event text was reconstructed by guessing. Where the record itself states a limitation or uncertainty, that language is retained; the issue section above preserves stream-level discrepancies.

- All IDs in the canonical related-reference fields resolve to canonical records after alias normalization; source-only labels mentioned in descriptions are explicitly identified as noncanonical or mapped.

- No canonical records, original Gemini reports, or register rows were edited.

- No source footage, transcript, billing record, provider documentation, or technical feasibility was independently checked. The artifact is a documentary reconstruction and is ready only for Project Director review of this reconstruction; it does not authorize Phase 4B ranking.
