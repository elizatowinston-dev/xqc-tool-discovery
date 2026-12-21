# Phase 5B — Product Group Formation

**Status:** Conceptual product group formation only. No opportunity or concept is validated, approved, selected, ranked, prioritised, merged, renamed, deleted, rescored, or moved out of `DISCOVERED / UNVALIDATED`. No weighted product score, average opportunity score, ranking formula, or implementation plan is created here. All 15 proposed product concepts (`PC-01`–`PC-15`) use **categorical, non-priority IDs** solely for stable reference.

---

## Part A — Scope and Methodology

### A1. Preflight and Repository State

- **Active branch:** `arena/dafa6b27-xqc-tool-discovery` (Arena-assigned).
- **Base commit / `origin/main`:** `07aaf38670565b22fae735337adf310eae538203` (`Merge pull request #19`).
- **PR #19 status:** `MERGED` at `2026-12-21T08:21:20Z` (`Phase 5A: Complete Opportunity Clustering Analysis (87 records)`).
- **Canonical inventory verified:** exactly **87** Markdown records exist under `research/opportunities/discovered/`, matching the 87 canonical rows in [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md). Three non-canonical source labels (`OPP-503`, `OPP-604`, `OPP-1102`) remain mappings/carry-forwards only and are not treated as opportunities.
- **Documentary path note:** the Phase 5B task brief referenced `research/opportunity-register.md`; no file exists at that path. The canonical register lives at [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md) and was reviewed there.

### A2. Purpose and Scope Boundary

Phase 5B transforms the analytical clusters and cross-linked product-family hypotheses produced in Phase 5A into **coherent, boundary-defined proposed product concepts** and reconciles them against the eight conceptual product directions (A–H) introduced in Phase 3.

In scope:
- Accounting for every Phase 5A same-idea cluster (`S-01`–`S-02`), functional-overlap cluster (`F-01`–`F-12`), complementary cluster (`C-01`–`C-07`, `C-09`–`C-12`), cross-linked product-family hypothesis (`H-01`–`H-02`), isolated record (10 records), and related-only entry (`R-01`–`R-14`).
- Forming proposed product concepts with explicit boundaries, separable sub-components, primary vs. secondary/cross-linked roles, and explicit deferrals/exclusions.
- Reconciling concepts against all eight Phase 3 directions (A–H).
- Carrying forward Phase 4B individual scores, priority bands, and evidence confidence strictly as **context**.

Out of scope:
- Phase 5C prioritisation, ranking, or final product selection.
- Weighted concept scores, averages, sums, normalized indices, or rankings of any kind.
- Validation of opportunities, source-footage verification, or market/competitor testing.
- Mandatory system architecture, implementation plans, product repositories, app code, AI skills, or deployments.
- Any edit to canonical opportunity records, register rows, archived stream reports, reconstructed Phase 2, Phase 3, Phase 4A, Phase 4B, or Phase 5A artifacts.

### A3. Sources Reviewed

Every core artifact and **all 87 canonical opportunity records** were read in full prior to grouping (problem descriptions, proposed solutions, evidence tables, modalities, existing-alternatives notes, related links, and unresolved questions — not titles alone):

1. [`research/phase-5a-opportunity-clustering.md`](phase-5a-opportunity-clustering.md) — primary clustering foundation (merged PR #19).
2. [`research/cross-stream-opportunity-analysis.md`](cross-stream-opportunity-analysis.md) — Phase 3 themes, relationship matrix, 8 conceptual directions (A–H), and 12-item isolated list.
3. [`research/phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) — authoritative individual scores, priority bands, confidence labels, audit dispositions (Part A5), and qualitative concept evaluation (Part E).
4. [`research/opportunity-ranking-framework.md`](opportunity-ranking-framework.md) — approved Phase 4A scoring framework and concept-evaluation rules.
5. [`research/evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) — controlled documentary reconstruction of Phase 2 (179/185→177 pair audit, 98 primary OBS locators).
6. [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md) — canonical 87-row index, composite/duplicate flags, and non-canonical source-ID mappings.
7. All **87** canonical files in [`research/opportunities/discovered/`](opportunities/discovered/).

### A4. Grouping Methodology and Classification Taxonomy

Each proposed item and opportunity is classified using five explicit categories:

| Classification | Meaning applied in Phase 5B |
|---|---|
| **Standalone product concept** | A cohesive, independently usable product hypothesis solving a focused workflow problem that does not require a broader suite to justify its boundary. |
| **Product component** | A distinct module, plugin, guard, or capability layer inside a proposed product concept (often labeled `PC-xx.y`), which may remain separable or optional if later validated. |
| **Potential integrated product** | A broader modular workflow concept (or cross-concept integration hypothesis `I-1`–`I-4`) that could optionally combine cohesive components under shared identifiers/UX — **never** a mandatory monolith or architecture decision. |
| **Separate but complementary products** | Distinct concepts serving different user tasks, trust boundaries, data domains, billing units, or engines that could connect via loose handoffs/exports while remaining independent products. |
| **Unassigned / deferred opportunity** | An isolated, composite-unsplit, cross-domain, legally distinct, or evidence-insufficient opportunity deliberately **not** forced into a product concept for coverage. |

**Membership and non-duplication rules applied:**
- **Single primary placement:** across Part C (`PC-01`–`PC-15`) and Part F (Unassigned / Deferred), every one of the **87 canonical IDs** appears **exactly once** as either a primary-placed member of a single `PC-xx` (core primary or primary-here supporting component) or a deferred/unassigned record in Part F.
- **Secondary cross-links:** where a record connects meaningfully to another concept (for example, `OPP-1401` bridging spend gates and async video jobs, or `OPP-301` bridging concurrent-edit guards and spatial layout specs), it is listed explicitly as a **cross-linked secondary participant (primary in `PC-yy` / Part F)** without creating a second primary role.
- **No mechanical 1:1 clustering or mega-bundling:** clusters are not turned automatically into products, nor are loosely themed clusters forced into a single suite. Weakly evidenced multi-member clusters (`F-04`, `F-05`, `C-10`) and boundary/composite records (`OPP-1004`, `OPP-1303`, `OPP-11`, `OPP-203`, `OP-006`) are deferred explicitly rather than padded into concepts.
- **Same-idea / functional-overlap / complementary / related-only boundaries preserved:** `S-01` and `S-02` remain duplicate-risk pairs (both IDs preserved, unmerged); `F-xx` clusters mark shared functionality rather than proven duplicates; `R-01`–`R-14` are never treated as cluster or product-equivalence grounds.
- **Phase 4B score handling:** member scores/bands/confidence are transcribed verbatim from Phase 4B Part A5 (verified programmatically: 73 scored — High 3, Medium 44, Low 26; Very high 0, Very low 0; Confidence: 26 MEDIUM, 47 LOW, 0 HIGH; 14 `N/A / Needs further evidence / INSUFFICIENT`, including post-audit `OPP-1701` at `59 / Medium / MEDIUM`). No concept receives a score, mean, median, sum, or rank.

### A5. Inherited Limitations and Preserved Documentary Discrepancies

- **Single-creator, report-only evidence ceiling:** all 87 records derive from archived Gemini reports over one creator's stream series (`STREAM-001`–`STREAM-013`). No source footage, transcript, invoice, hardware telemetry, provider account, or implementation has been independently inspected. Same-creator repetition across videos is **not** independent-user corroboration, and conceptual compatibility is **not** evidence of market demand, willingness to pay, or technical feasibility.
- **Reconstructed Phase 2 limitation:** [`evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) is a controlled documentary reconstruction, not the recovered original Phase 2 artifact. Its pair counts and OBS locator checks verify document traceability only — not the underlying events or duplicate status.
- **Composite records (12 flagged in register/Phase 5A):** `OP-003`, `OP-006`, `OPP-05`, `OPP-303`, `OPP-304`, `OPP-804`, `OPP-1001`, `OPP-1002`, `OPP-1004`, `OPP-1103`, `OPP-1304`, and `OPP-1404` bundle distinct sub-problems inside single canonical IDs. (See also `OPP-1201`'s discovery-vs-progress-tracking bundle and `OPP-701`'s mailbox-vs-missing-chat bundle.) Product-group placement operates at record level; internal sub-problem splits are carried forward as scope caveats and do not require a separate validation phase before Phase 5C prioritisation.
- **Unresolved mapping conflicts preserved (not used to strengthen any concept):**
  - `OBS-1102`: mapped to `OPP-701` in STREAM-008 Part 2 vs. `OPP-1002` in Part 3.
  - `OBS-1309`: supports `OP-007` (version gallery) in STREAM-010 Part 2 vs. `OPP-1201`/`OPP-1205` in Part 3.
  - `OBS-1310`: mapped to `OPP-902` in STREAM-010 Part 2 vs. malformed `OPP-1103 + OBS-1310` in Part 3.
  - `STREAM-004 #4:48:15`: cited under `OPP-301` in Part 3 while Part 2 assigns `48:10`–`48:45` to `OBS-401` (playtest contention) and `48:15` in `OBS-407`'s header without a save-state description.
  - `OBS-1703` vs. `OPP-1703`: `OBS-1703` maps to existing `OPP-601` (resource observations), whereas canonical `OPP-1703` comes from `OBS-1707` (provider live balance/cost).
- **Documentary discrepancies noted in upstream artifacts (not edited here):**
  - Phase 5A Part H lists `OPP-09` and `OPP-1302` as secondary participants in `C-06`, whereas Phase 5A Parts B and E omit them from `C-06` (assigning them only to `F-06` and `H-02`). Phase 5B treats `OPP-09` and `OPP-1302` primarily in `PC-12` (Scene QA) with a loose optional cross-link to `PC-14` (Asset Preflight), consistent with Parts B and E.
  - Phase 3 contains minor ID typos (`OP-202`/`OP-206` in §3.6; `OP-501` in Part 5 Concept B), and Phase 4B `OPP-1705` prose cites `OP-04` instead of `OPP-04`; canonical IDs (`OPP-202`, `OPP-206`, `OPP-501`, `OPP-04`) are used throughout Phase 5B.
  - Phase 5A notes `C-08` and `C-13` were reclassified during PR #19 review into cross-linked product-family hypotheses `H-01` and `H-02`; no `C-08` or `C-13` clusters exist.

---

## Part B — Phase 5A Cluster Disposition

Every Phase 5A cluster (2 `S`, 12 `F`, 11 `C`), both cross-linked product-family hypotheses (`H-01`, `H-02`), all 10 isolated records, and all 14 related-only entries (`R-01`–`R-14`) are accounted for below. Zero items are omitted.

### B1. Same-Idea Clusters (2 clusters, 4 primary records)

| Phase 5A ID | Cluster Name | Primary Members | Phase 5B Disposition | Target Concept / Destination | Rationale |
|---|---|---|---|---|---|
| **S-01** | Threshold-triggered context handoff with durable state file | `OPP-08`, `OPP-404` | **Absorbed as paired core module** (unmerged; duplicate-risk retained) | `PC-05` (`PC-05.1`) | Near-identical proposed capability (`STATE.md`/`DECISIONS.md` at context threshold). Both IDs remain canonical and unmerged; duplicate risk is carried forward as a caveat for Phase 5C prioritisation rather than a validation prerequisite. |
| **S-02** | Casual-to-pro prompt translation with visual terminology | `OPP-1104`, `OPP-1202` | **Absorbed as paired core module** (unmerged; duplicate-risk retained) | `PC-09` (`PC-09.1`) | Closest register-flagged duplicate candidate. Input emphasis differs (images vs. speech) and Phase 3 dissents on equivalence; both IDs stay separate inside `PC-09`, with duplicate risk carried forward as a caveat rather than a validation prerequisite. |

### B2. Functional-Overlap Clusters (12 clusters, 27 primary records)

| Phase 5A ID | Cluster Name | Primary Members | Phase 5B Disposition | Target Concept / Destination | Rationale |
|---|---|---|---|---|---|
| **F-01** | Spend visibility and pre-execution cost gates | `OPP-02`, `OPP-1703`, `OPP-1401` | **Formed into standalone concept** | `PC-06` | Shared spend/balance/cost-gate responsibility across session monitoring, MCP preflight, and async video jobs. Controls differ by moment and provider (`OPP-1401` also cross-linked to `PC-15`). |
| **F-02** | Agent observability dashboards | `OPP-10`, `OPP-901`, `OPP-1001`, `OPP-802` | **Formed into standalone concept** | `PC-03` | Shared read-only telemetry surface across live wall, headless CLI logs, and heartbeat/context panel. `OPP-10` (`N/A`) is placed as supporting/optional scope because its spatial rollback claim is unverified. |
| **F-03** | Structured playtest feedback capture | `OPP-401`, `OPP-1204` | **Split out as standalone concept** | `PC-11` | Engine-agnostic/companion capture-to-ticket workflow (live hotkey vs. recorded clip) is cleanly separable from in-engine session control (`PC-10`). |
| **F-04** | Viewer suggestion processing | `OPP-12`, `OP-005` | **Deferred — not formed into concept** | Part F (`F-D2`) | Both members are `N/A / Needs further evidence / INSUFFICIENT`; no consequential problem or failure is established for either. Weakest multi-member cluster by evidence. |
| **F-05** | Game economy modeling and checking | `OPP-204`, `OPP-1005` | **Deferred — not formed into concept** | Part F (`F-D3`) | Distinct tabular/math data model from spatial map layout (`PC-08`); `OPP-204` is `N/A` and `OPP-1005` is `49 / Low / LOW`. Register retains a more conservative related-only link. Cross-linked as optional future worksheet from `PC-08`. |
| **F-06** | Overlap / z-fighting defect detection | `OPP-09`, `OPP-1302` | **Combined with `H-02` into component-based concept** | `PC-12` (`PC-12.1`) | Shared z-fighting/overlap detection responsibility across Roblox (`OPP-09`, multi-defect composite) and Blender/UE5 (`OPP-1302`). Engine split preserved explicitly. |
| **F-07** | Pre-ingest asset normalization and validation | `OP-003`, `OPP-403` | **Combined with `C-07` + `C-06` integrity slice** | `PC-14` (`PC-14.1`, `PC-14.2`) | Deterministic pre-export/pre-upload checks (`OPP-403` is `N/A`, supporting/optional; `OP-003` is composite). Stage and engine differences (Blender export vs. Roblox upload) preserved. |
| **F-08** | Image/sketch annotation to structured specification | `OPP-04`, `OPP-1705` | **Combined with `H-01` + `F-11` into modular workspace** | `PC-08` (`PC-08.1`) | Shared annotate-then-export workflow anchored by `OPP-04` (`64 / Medium / MEDIUM`); `OPP-1705` (`N/A`, idea-only) placed as optional supporting layer format. |
| **F-09** | Play-mode human/agent contention management | `OP-002`, `OPP-202` | **Absorbed as component track** | `PC-10` (`PC-10.1`) | Play-mode ownership banner and edit staging coordinate the same Studio Play-mode boundary; combined inside `PC-10` while keeping signalling vs. staging distinct. |
| **F-10** | Concurrent-edit conflict prevention | `OPP-201`, `OPP-301` | **Absorbed as component track** | `PC-04` (`PC-04.3`) | Write-lease locks and spatial bounding-box contracts both guard shared state against concurrent mutations; distinct mechanisms preserved. `OPP-301` cross-links to `PC-08` layout specs. |
| **F-11** | Structured game-specification generation from loose input | `OPP-502`, `OPP-1604` | **Absorbed as optional supporting track** | `PC-08` (`PC-08.3`) | Both members are `N/A / INSUFFICIENT` and use different input modes (multiple-choice vs. long voice narrative). Retained as optional supporting modules rather than core anchors of `PC-08`. |
| **F-12** | Side-by-side visual comparison with approval | `OPP-801`, `OPP-1704` | **Combined with `C-06` review/version slice** | `PC-13` (`PC-13.1`) | Shared side-by-side human visual-judgment workflow (blind A/B generator fairness vs. 2D→3D style-cohesion gate with rollback). Core anchor of `PC-13`. |

### B3. Complementary Clusters (11 clusters, 44 primary records)

*(Note: Phase 5A originally drafted `C-08` and `C-13`, which were reclassified during PR #19 review into cross-linked product-family hypotheses `H-01` and `H-02`; see B4.)*

| Phase 5A ID | Cluster Name | Primary Members | Phase 5B Disposition | Target Concept / Destination | Rationale |
|---|---|---|---|---|---|
| **C-01** | Cross-session agent knowledge management | `OP-001`, `OPP-1105`, `OPP-1201`, `OPP-1205` | **Combined with `S-01` into modular toolkit** | `PC-05` (`PC-05.2`–`PC-05.4`) | Complements durable handoff (`S-01`) with portable aliases, selective context purge/pinning, and correction memory (`OPP-1205`, `N/A`). `OPP-1201` (loop/skill launcher) kept explicitly separable as an optional component inside `PC-05`. |
| **C-02** | Setup and execution preflight suite | `OPP-01`, `OPP-03`, `OPP-501`, `OPP-06`, `OPP-1003`, `OPP-1101`, `OPP-1004` | **Split: 6 formed into concept; 1 deferred** | `PC-01` (6) + Part F `F-D1` (`OPP-1004`) | Six records verify setup, connector, permissions, path, and engine target **before** execution. `OPP-1004` (UE5 Live Coding crash/build/import/firewall composite) is runtime recovery/launch automation and sits outside preflight — deferred as an unsplit composite caveat. |
| **C-03** | Delegated-code safety | `OPP-602`, `OPP-1106` | **Formed into separate standalone concept** | `PC-02` | Kept deliberately **separate** from `PC-01` (setup ergonomics): permission blast-radius control and untrusted-input supply-chain scanning share a security threat model incompatible with casual preflight diagnostics. |
| **C-04** | Multi-agent coordination and routing modules | `OPP-302`, `OPP-1002`, `OPP-701` | **Combined with `F-10` into modular control plane** | `PC-04` (`PC-04.1`, `PC-04.2`, `PC-04.4`) | Routing/ownership cues, coordinator tree/work-stealing composite, and cross-provider task bus (`39 / Low`, weakest anchor, optional) form a distinct control plane separate from read-only observability (`PC-03`). |
| **C-05** | Playtest workbench modules | `OPP-05`, `OPP-206`, `OPP-303`, `OPP-803`, `OPP-1203`, `OP-004`, `OPP-402` | **Combined with `F-09` into modular workbench** | `PC-10` (`PC-10.2`–`PC-10.4`) | Retains all 7 staged playtest/runtime modules in explicit sub-tracks while splitting feedback capture (`F-03` → `PC-11`) and scene QA (`H-02`/`F-06` → `PC-12`) out. Composites `OPP-05` and `OPP-303` preserve internal splits. |
| **C-06** | Asset lifecycle pipeline | `OPP-11`, `OPP-203`, `OPP-603`, `OP-007`, `OPP-904`, `OPP-1502`, `OPP-1206` | **Split across 2 concepts + 1 deferral (not one monolith)** | `PC-13` (3), `PC-14` (2), Part F `F-D5` (2) | Visual human review/versioning (`OPP-603`, `OP-007`, `OPP-1206` `N/A`) → `PC-13`; automated integrity/lock checks (`OPP-904`, `OPP-1502` `N/A`) → `PC-14`; upstream sourcing/external 3D generation API brokerage (`OPP-11`, `OPP-203`) deferred to Part F due to distinct licensing/marketplace/API domains and unassessed Creator Store alternatives. |
| **C-07** | Pre-import asset sanity validators | `OPP-902`, `OPP-1103` | **Combined with `F-07` + `C-06` integrity slice** | `PC-14` (`PC-14.3`) | Both are deterministic pre-import checks (orthographic depth vs. character texture/rig composite); engine/input differences preserved. `OBS-1310` conflict unresolved. |
| **C-09** | AI video creation and finishing suite | `OPP-1402`, `OPP-1403`, `OPP-1404` | **Formed as single-source modular workflow** | `PC-15` | Narrative script-to-cut sequence from STREAM-010 Video 14 (all `LOW` confidence). `OPP-1404` retains its audio-mix vs. subtitle split; `OPP-1401` remains primary in `PC-06` with secondary cross-link here. |
| **C-10** | Lighting authoring, scope, and test modules | `OPP-205`, `OPP-1504`, `OPP-1304` | **Deferred — tentative cross-engine cluster** | Part F (`F-D4`) | All three are `LOW` confidence, span Roblox (`OPP-205`, `OPP-1504`) and UE5 (`OPP-1304`, composite with audio foley half), and use incompatible mechanisms (presets vs. scope diff vs. test corridor). Cross-linked to `PC-10`/`OPP-1203` and `PC-12`. |
| **C-11** | Local machine resource management | `OPP-601`, `OPP-1602`, `OPP-1701` | **Formed into standalone concept** | `PC-07` | Cohesive host-level resource layer (`OPP-601` runtime load + `OPP-1602`→`OPP-1701` measure-then-clean storage pair), strictly split from provider spend (`PC-06`) and in-engine profiling (Part F). |
| **C-12** | Creator prompt-assistance toolkit | `OPP-1301`, `OPP-804`, `OPP-1303` | **Split: 2 combined with `S-02`; 1 deferred** | `PC-09` (2) + Part F `F-D6` (`OPP-1303`) | `OPP-1301` (buzzword linter, explicitly extending `OPP-1202`) and `OPP-804` (optional STT-hygiene input module) join `S-02` in `PC-09`. `OPP-1303` (IP/DMCA de-branding & palette-shift audit, `41 / Low`) is a legal/rights compliance risk surface, not prompt translation — deferred. |

### B4. Cross-Linked Product-Family Hypotheses (2 hypotheses, 2 anchor primary records)

| Phase 5A ID | Hypothesis Name | Anchor (Primary) | Phase 5A Cross-Linked Participants | Phase 5B Disposition | Rationale |
|---|---|---|---|---|---|
| **H-01** | Design scoping and authoring workspace | `OPP-07` | `OPP-04`, `OPP-1705` (`F-08`); `OPP-502`, `OPP-1604` (`F-11`); thematic `OPP-204`, `OPP-1005` (`F-05`) | **Core converted to modular concept `PC-08`; economy (`F-05`) deferred** | `OPP-07` (`61 / Medium / MEDIUM`) and `OPP-04` (`64 / Medium / MEDIUM`) provide two concrete Roblox map anchors; `F-11`/`OPP-1705` remain optional `N/A` modules. `F-05` economy sheets have no shared spatial data model and are deferred to Part F. |
| **H-02** | Scene QA check suite | `OPP-304` | `OPP-09`, `OPP-1302` (`F-06`) | **Converted to component-based concept `PC-12`** | Forms a cohesive geometry/placement inspection suite (`OPP-09`, `OPP-1302`, `OPP-304`) with explicit engine-split tracks (Roblox vs. Blender/UE5) and `OPP-304` composite caveat retained. |

### B5. Isolated Opportunities (10 records — none forced into a product concept)

| Canonical ID | Working Title | Phase 4B (Score / Band / Confidence) | Phase 5B Disposition | Destination |
|---|---|---|---|---|
| `OPP-1702` | UE5 Draw-Call & Performance Target Auditor | `61 / Medium / MEDIUM` | **Unassigned — standalone single-record candidate** | Part F (`F-I1`) |
| `OPP-704` | Roblox mobile-first UI standards pack | `54 / Medium / LOW` | **Unassigned — standalone single-record candidate** | Part F (`F-I1`) |
| `OPP-903` | Normalized Custom Chime Generator & Per-Channel Audio Spec | `54 / Medium / LOW` | **Unassigned — standalone single-record candidate** | Part F (`F-I1`) |
| `OPP-702` | Streamer privacy curtain for sensitive windows | `46 / Low / LOW` | **Unassigned — standalone single-record candidate** | Part F (`F-I1`) |
| `OPP-703` | Roblox network replication and animation profiler | `41 / Low / LOW` | **Unassigned — deferred niche/low-evidence candidate** | Part F (`F-I2`) |
| `OPP-1601` | Markerless webcam hand-motion capture | `41 / Low / LOW` | **Unassigned — deferred niche/low-evidence candidate** | Part F (`F-I2`) |
| `OPP-1603` | CCTV capture performance profiler | `41 / Low / LOW` | **Unassigned — deferred niche/low-evidence candidate** | Part F (`F-I2`) |
| `OPP-1501` | API concurrency and session-cap batcher | `N/A / Needs further evidence / INSUFFICIENT` | **Unassigned — deferred N/A candidate** | Part F (`F-I2`) |
| `OPP-1503` | Audio soundboard variant picker | `N/A / Needs further evidence / INSUFFICIENT` | **Unassigned — deferred N/A candidate** | Part F (`F-I2`) |
| `OP-006` | Community PR preview sandbox & provider capability matrix | `N/A / Needs further evidence / INSUFFICIENT` | **Unassigned — deferred incoherent composite** | Part F (`F-I3`) |

### B6. Related-Only Entries (`R-01`–`R-14`) — Boundaries Preserved

None of the 14 Phase 5A related-only entries was used to merge products or establish equivalence:

| Ref | Records | Preserved Phase 5B Separation |
|---|---|---|
| `R-01` | `OP-001` ↔ `OPP-804` | Prompt shorthand aliases (`PC-05`) kept strictly separate from STT phonetic alias dictionary (`PC-09`, optional input module). |
| `R-02` | `OPP-703`, `OPP-1603`, `OPP-1702`, `OPP-304`, `OPP-601`, `OPP-1602` | Split across four distinct layers: host resources (`PC-07`), scene QA (`PC-12`), and three separate isolated in-engine/network profilers (Part F). No umbrella "performance product." |
| `R-03` | `OPP-903`, `OPP-1503`, `OPP-1304`, `OP-004`, `OPP-1404` | Five distinct audio surfaces kept separate across Part F (`OPP-903`, `OPP-1503`, `OPP-1304`), `PC-10` (`OP-004`), and `PC-15` (`OPP-1404`). No umbrella "audio product." |
| `R-04` | `OPP-702` ↔ `C-03` (`PC-02`) | Stream screen-privacy masking (Part F) kept separate from delegated-code permissions & prompt scanning (`PC-02`). |
| `R-05` | `OPP-704` ↔ `OPP-402` | Mobile UI design-standards pack (Part F) kept separate from UI zone/state visibility linting (`PC-10`). |
| `R-06` | `OPP-1501` ↔ `F-01` (`PC-06`) | Provider concurrency/rate-cap batching (Part F) kept separate from spend visibility/cost gates (`PC-06`). |
| `R-07` | `OPP-1403` ↔ `S-02` (`PC-09`) | Video-reference slot assembly (`PC-15`) kept separate from scene-style/prompt translation (`PC-09`). |
| `R-08` | `OPP-1604` ↔ `OPP-1202` | Long spoken game-spec extraction (`PC-08`, optional) kept separate from casual-to-pro prompt translation (`PC-09`). |
| `R-09` | `OPP-1004` ↔ `OPP-1203` | UE5 crash/build recovery (Part F) kept separate from `F5` live gameplay tuner (`PC-10`). |
| `R-10` | `OPP-1201` ↔ `OPP-01` | Skill/loop catalogue & runner (`PC-05`, optional) kept separate from Studio MCP onboarding (`PC-01`). |
| `R-11` | `OPP-205` ↔ `S-02` (`OPP-1104`) | Roblox lighting preset application (Part F) kept separate from reference-image prompt compilation (`PC-09`). |
| `R-12` | `OPP-1101` ↔ `OPP-07` | Engine build-target lock (`PC-01`) kept separate from map world-budget guardrails (`PC-08`). |
| `R-13` | `OPP-1601` ↔ `C-07` (`PC-14`) | Webcam hand-motion capture (Part F) kept separate from pre-import character/depth validation (`PC-14`). |
| `R-14` | `OP-006` ↔ `C-03` (`PC-02`), `F-01` (`PC-06`) | Composite PR-sandbox / cloud-GPU capability record remains isolated in Part F; neither half is absorbed. |

---

## Part C — Proposed Product Concepts (`PC-01`–`PC-15`)

> **ID ordering note:** `PC-01` through `PC-15` are grouped neutrally by workflow domain (preflight/safety → agent ops → spend/local resources → design/prompting → playtest/scene QA → 3D assets → AI video). **ID order is not a rank, priority, score, or build sequence.**
>
> **Score context note:** All Phase 4B scores, priority bands, and confidence labels below are **verbatim individual record values** from [`phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) Part A5. Every record remains `DISCOVERED / UNVALIDATED`. **No concept-level score, average, sum, or ranking exists.**
>
> **Role notation:** Under item 7 (*Supporting / complementary opportunity IDs*), **(primary here)** marks a record whose single primary Phase 5B placement is inside that concept (e.g., optional, `N/A`, or composite component), whereas **(cross-link; primary in `PC-yy` / Part F)** marks a secondary relationship whose primary placement lives elsewhere.

### Summary Index (Categorical, Non-Ranked)

| Concept ID | Working Name | Classification | Core Primary | Supporting (Primary Here) | Cross-Links (Primary Elsewhere) | Phase 5A Origins | Phase 3 Origin |
|---|---|---|---|---|---|---|---|
| `PC-01` | AI Coding Workspace Preflight & Target Guard | Standalone product concept | 6 | 0 | `OPP-1004`, `OPP-602`, `OPP-1106`, `OPP-1201`, `OP-003` | `C-02` (6 of 7) | B |
| `PC-02` | Delegated-Code Safety & Untrusted-Input Guard | Standalone product concept | 2 | 0 | `OPP-01`, `OPP-06`, `OPP-1201`, `OP-006`, `OPP-702` | `C-03` | B / H (adj.) |
| `PC-03` | Parallel-Agent Observability Dashboard | Standalone product concept | 3 | 1 | `OPP-302`, `OPP-1002`, `OPP-08`, `OPP-404` | `F-02` | A |
| `PC-04` | Multi-Agent Routing & Coordination Plane | Potential integrated product | 4 | 1 | `OPP-901`, `OPP-10`, `OPP-04`, `OPP-07` | `C-04`, `F-10` | A |
| `PC-05` | Cross-Session Context Handoff & Project Memory Kit | Standalone product concept | 4 | 2 | `OPP-1001`, `OPP-1106`, `OPP-01`, `OPP-1502`, `OPP-804` | `S-01`, `C-01` | A (opt.) |
| `PC-06` | AI Spend Visibility & Pre-Execution Cost Guard | Standalone product concept | 3 | 0 | `OPP-1402`, `OPP-801`, `OPP-1501` | `F-01` | F / G |
| `PC-07` | Local Machine Resource & Storage Manager | Standalone product concept | 3 | 0 | `OPP-1702`, `OPP-1603`, `OPP-703`, `OPP-1206` | `C-11` | F |
| `PC-08` | Game Design Brief & Spatial Layout Workspace | Potential integrated product | 2 | 3 | `OPP-301`, `OPP-204`, `OPP-1005`, `OPP-1104`, `OPP-1202` | `H-01`, `F-08`, `F-11` | C |
| `PC-09` | Creator Prompt & Art-Direction Assistant | Standalone product concept | 2 | 2 | `OP-001`, `OPP-1403`, `OPP-205`, `OPP-1303` | `S-02`, `C-12` (2 of 3) | C / H |
| `PC-10` | Playtest Session Control & QA Workbench | Potential integrated product | 7 | 2 | `OPP-401`, `OPP-1204`, `OPP-1304`, `OPP-1004` | `C-05`, `F-09` | D |
| `PC-11` | Narrated Playtest Feedback Reporter | Standalone product concept | 2 | 0 | `OPP-05`, `OPP-303`, `OPP-09`, `OPP-1302` | `F-03` | D |
| `PC-12` | Scene Geometry & Placement QA Suite | Component-based concept | 3 | 0 | `OPP-05`, `OPP-402`, `OPP-902`, `OPP-1103`, `OPP-1504`, `OPP-1702` | `F-06`, `H-02` | D / E |
| `PC-13` | 3D Asset Review, Comparison & Version Gallery | Standalone product concept | 4 | 1 | `OPP-904`, `OP-003`, `OPP-11`, `OPP-203`, `OPP-1105` | `F-12`, `C-06` (3 of 7) | E / F |
| `PC-14` | Asset Preflight, Upload Integrity & Sanity Pipeline | Standalone product concept | 3 | 3 | `OPP-06`, `OPP-801`, `OP-007`, `OPP-09`, `OPP-1302`, `OPP-1601` | `C-06` (2 of 7), `F-07`, `C-07` | B (`OP-003`) / E / D |
| `PC-15` | AI Video Storyboard, Reference & Finishing Suite | Potential integrated product | 2 | 1 | `OPP-1401`, `OPP-1104`, `OPP-1202` | `C-09` | G |

*(Totals: 50 core primary + 16 supporting primary-here = **66** records in `PC-01`–`PC-15`; **21** records in Part F; 66 + 21 = **87**.)*

---

### PC-01 — AI Coding Workspace Preflight & Target Guard

1. **Product Concept ID:** `PC-01`
2. **Working name & classification:** AI Coding Workspace Preflight & Target Guard — *Standalone product concept (modular suite of read-only checks and target manifest)*
3. **Central problem:** Creators configuring AI coding agents with game engines face repeated environment, connector, permission-folder, workspace-path, and build-target mismatches — resulting in failed setup, agents writing to the wrong directory, or building for the wrong engine/fallback stack before work is even noticed.
4. **Proposed product purpose:** Verify local prerequisites, connector health, approved folders, editor-to-agent workspace path alignment, and the declared target engine/stack **before** an agent starts building, failing loudly with actionable diagnostics.
5. **Core capabilities (separable components):**
   - `PC-01.1` **MCP & environment onboarding check:** detect client/engine setup gaps and shell tooling (`git`, `bash`, `PATH`, Node/Python) (`OPP-01`, `OPP-03`).
   - `PC-01.2` **Connector-health & folder-permission validator:** ping MCP reachability rather than trusting UI badges, flag fallback to GUI Computer Use, and inspect approved upload-folder mappings (`OPP-501`, `OPP-06`).
   - `PC-01.3` **Workspace path match guard:** compare the editor's open project path against the agent's write target and block/warn on divergence (`OPP-1003`).
   - `PC-01.4` **Explicit tech-stack / build-target lock:** pin target engine/stack (e.g., `UE5.9`) in a project manifest to prevent unapproved WebGL/HTML prototype substitutions (`OPP-1101`).
6. **Primary opportunity IDs:** [`OPP-1003`](opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md), [`OPP-1101`](opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md), [`OPP-06`](opportunities/discovered/OPP-06-approved-upload-folders.md), [`OPP-01`](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md), [`OPP-03`](opportunities/discovered/OPP-03-windows-agent-preflight.md), [`OPP-501`](opportunities/discovered/OPP-501-mcp-fallback-preflight.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere / Part F):* `OPP-1004` (Part F `F-D1`, UE5 runtime/build recovery), `OPP-602` & `OPP-1106` (`PC-02`, security/prompt safety), `OP-003` (`PC-14`, asset upload QA/staging), `OPP-1201` (`PC-05`, skill/loop installation — `R-10`).
8. **Phase 5A cluster origins:** `C-02` (6 of 7 members; `OPP-1004` deferred).
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1003`: `69 / High / MEDIUM`
   - `OPP-1101`: `69 / High / MEDIUM`
   - `OPP-06`: `61 / Medium / MEDIUM`
   - `OPP-01`: `57 / Medium / MEDIUM`
   - `OPP-03`: `56 / Medium / MEDIUM`
   - `OPP-501`: `49 / Low / MEDIUM`
10. **Coherence rationale:** All six records share one pre-execution lifecycle moment and one low-blast-radius mechanism: read-only diagnostic checks and declarative target constraints run before agent mutations. This is a complementary suite (`C-02`) — a user could adopt only path-match (`OPP-1003`) or target-lock (`OPP-1101`) without needing MCP onboarding.
11. **Boundaries and exclusions:** Excludes delegated-code security policy and untrusted-prompt scanning (`PC-02`, different threat model), asset normalization/staging and permanent upload checks (`PC-14`), UE5 Live Coding crash recovery, headless asset reimport, and dev-firewall checks (`OPP-1004`, Part F), and map-scope budgets (`PC-08`, `R-12`). Does **not** silently alter permissions, install software, or intercept GUI clicks.
12. **Dependencies and relationships to other concepts:** Optional integration `I-2` could invoke `PC-02` safety checks from the same pre-run step without coupling engines. `OPP-06` folder-path state informs `PC-14` (`OP-003` staging path). Relies on whether target editors/clients expose open-project path, approved-folder lists, and MCP health APIs.
13. **Unresolved conceptual questions:** How much of `OPP-01`/`OPP-03` is already covered by Roblox Studio's built-in MCP Quick Connect, official setup plugin, and Claude Code remediation hints? Can clients expose open-project path (`OPP-1003`), approved upload folders (`OPP-06`), and MCP routing health (`OPP-501`)? Would agents actually obey a `target_engine` manifest (`OPP-1101`)? Are the STREAM-006 `#6:32:46` folder error and `OPP-1003` workspace divergence the same problem? Note: STREAM-009 `#12:35:00` (`OPP-1003`) and `#11:15:50` (`OPP-1101`) are unsupported window-edge/orphan citations; `OPP-1101`'s `OBS-1204` static-camera finding is a separate smoke-test concern.

---

### PC-02 — Delegated-Code Safety & Untrusted-Input Guard

1. **Product Concept ID:** `PC-02`
2. **Working name & classification:** Delegated-Code Safety & Untrusted-Input Guard — *Standalone product concept (two distinct security components)*
3. **Central problem:** Creators granting desktop/coding agents broad execution rights lack clear, scoped capability boundaries against destructive/payment/network actions and paste third-party prompts, repositories, or `SKILL.md` files into privileged agents without inspecting them for exfiltration, destructive shell commands, or suspicious MCP endpoints.
4. **Proposed product purpose:** Provide explicit least-privilege permission policy templates and pre-execution inspection of untrusted prompts/skills/repositories before privileged agent execution.
5. **Core capabilities (separable components):**
   - `PC-02.1` **Scoped permission-policy templates:** structured allow/deny profiles (e.g., workspace + Blender export allowed; payment/card, OS settings, arbitrary shell/delete blocked) (`OPP-602`).
   - `PC-02.2` **Untrusted prompt, repo & `SKILL.md` scanner:** inspect pasted content and external skill definitions for exfiltration instructions, destructive commands, or suspicious MCP endpoints before running (`OPP-1106`).
6. **Primary opportunity IDs:** [`OPP-602`](opportunities/discovered/OPP-602-scoped-agent-permission-policies.md), [`OPP-1106`](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere / Part F):* `OPP-1201` (`PC-05`, third-party skill installation surface), `OPP-01` & `OPP-06` (`PC-01`, adjacent configuration/folder surfaces), `OP-006` (Part F `F-I3`, PR-preview half — `R-14`), `OPP-702` (Part F `F-I1`, screen privacy — `R-04`).
8. **Phase 5A cluster origins:** `C-03`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1106`: `51 / Medium / LOW`
   - `OPP-602`: `47 / Low / MEDIUM`
10. **Coherence rationale:** Policy enforcement (what an agent *may* do) and untrusted-content inspection (what pasted content *asks* an agent to do) are complementary halves of delegated-code safety (`C-03`), sharing a security/threat-modeling discipline while remaining independently shippable.
11. **Boundaries and exclusions:** Strictly separated from `PC-01` ergonomics/setup preflight (different risk surface, threat model, and false-negative tolerance), from stream screen-privacy redaction (`OPP-702`, Part F, `R-04`), and from arbitrary viewer PR build sandboxing (`OP-006`, Part F, `R-14`). Does **not** claim guaranteed prompt-injection prevention.
12. **Dependencies and relationships to other concepts:** Optional pre-install hook into `PC-05`'s `OPP-1201` skill/loop launcher (scanning third-party skills before installation) and optional pre-run gate alongside `PC-01` (`I-2`). Depends on client/OS/MCP enforcement mechanisms, which remain unverified.
13. **Unresolved conceptual questions:** Neither record demonstrates an actual malicious payload, unauthorized charge, or destructive command — what real risk profile exists beyond stated fear? What do native client permission modes (`Auto mode` vs. bypass) and OS sandboxes already enforce? Can static/LLM scanners achieve usable false-positive/false-negative rates on prompts and `SKILL.md` files? How should `OPP-602` relate to `OPP-06` folder approvals?

---

### PC-03 — Parallel-Agent Observability Dashboard

1. **Product Concept ID:** `PC-03`
2. **Working name & classification:** Parallel-Agent Observability Dashboard — *Standalone product concept (read-only telemetry focus)*
3. **Central problem:** Creators running many parallel GUI and headless CLI agents cannot easily tell which workers are actively running, thinking, stalled, blocked, queued, or finished — nor see model/effort, token consumption, or live context-window composition in one place — leading to ad-hoc custom `localhost` walls.
4. **Proposed product purpose:** Aggregate read-only live status, heartbeats, active/done/blocked/queued counts, context-budget composition, and headless CLI run logs across concurrent coding-agent sessions.
5. **Core capabilities (separable components):**
   - `PC-03.1` **Live agent wall & job-status previews:** display active/done/blocked/queued worker cards, previews, failure counts, and activity feed (`OPP-901`).
   - `PC-03.2` **Headless CLI & subagent log tracker:** surface model version, effort level, and token/run visibility for CLI agents invisible in desktop UIs (`OPP-802`).
   - `PC-03.3` **Heartbeat & context-budget breakdown:** distinguish working vs. stalled states, break down system/tools/MCP/memory context usage, and show concurrency-limit status (`OPP-1001`, composite).
   - `PC-03.4` **Spatial lot-ownership view *(optional, unverified supporting scope)*:** map agent progress to spatial regions (`OPP-10`, `N/A`); mutating rollback remains out of core scope until write sets are verifiable.
6. **Primary opportunity IDs:** [`OPP-901`](opportunities/discovered/OPP-901-live-agent-wall-telemetry-dashboard.md), [`OPP-802`](opportunities/discovered/OPP-802-headless-cli-usage-visibility.md), [`OPP-1001`](opportunities/discovered/OPP-1001-unified-agent-heartbeat-context-budget.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, `N/A` / optional)* [`OPP-10`](opportunities/discovered/OPP-10-spatial-agent-dashboard.md) — spatial progress overlay; its inferred pause/rollback controls are unverified.
   - *(cross-links; primary elsewhere)* `OPP-302` & `OPP-1002` (`PC-04`, routing/hierarchy control plane), `OPP-08` & `OPP-404` (`PC-05`, context handoff triggered by budget readings), `OPP-701` (`PC-04`, `OBS-1305` queued-feedback note cited on `OPP-1001` is solution-reference only, not observability evidence).
8. **Phase 5A cluster origins:** `F-02`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-901`: `59 / Medium / MEDIUM`
   - `OPP-802`: `59 / Medium / MEDIUM`
   - `OPP-1001`: `51 / Medium / LOW`
   - `OPP-10`: `N/A / Needs further evidence / INSUFFICIENT`
10. **Coherence rationale:** All four records share a functional-overlap telemetry surface (`F-02`): reading and displaying agent activity/state that is otherwise scattered or obscured. Keeping `PC-03` read-only separates safe observability from mutating control planes (`PC-04`) and billing monitors (`PC-06`).
11. **Boundaries and exclusions:** Excludes provider billing/invoices/credits (`PC-06`), host CPU/RAM/disk governance (`PC-07`), task dispatching/work-stealing queues/write locking (`PC-04`), and persistent context-file writing (`PC-05`). Does **not** assume vendor desktop apps expose private internal status APIs, or that spatial lot-level rollback (`OPP-10`) is feasible.
12. **Dependencies and relationships to other concepts:** Optional integration `I-1` could pair `PC-03` read-only state with `PC-04` routing/hierarchy IDs and `PC-05` handoff thresholds. `OPP-1001`'s context-budget bar could feed `PC-05` threshold triggers (`OPP-08`/`OPP-404`) if exposed.
13. **Unresolved conceptual questions:** Which vendors (Claude Desktop/Code, Codex desktop/CLI) actually expose stable status, token, subagent, and context-breakdown telemetry (compare Claude Code `/context` and OpenTelemetry docs)? Should `OPP-1001`'s three bundled issues (idle/stalled UI, context composition, concurrency hot-reload restart, plus `OBS-1203` standalone-chat selector) be split? Does `OPP-901` require `Review reel` / asset-preview cards (domain-specific to game/video work) or generic worker telemetry? Note: `OPP-901` Video 11 `#11:32:55` has no observation block, and `OBS-1501` draft-loss reference on `OPP-1001` is unverified.

---

### PC-04 — Multi-Agent Routing & Coordination Plane

1. **Product Concept ID:** `PC-04`
2. **Working name & classification:** Multi-Agent Routing & Coordination Plane — *Potential integrated product (modular control-plane components; not a mandatory monolith)*
3. **Central problem:** Creators driving multiple parallel chats/providers against one project lose track of which chat owns which domain, misroute prompts, lack hierarchy/scheduling visibility when workers go idle or stall, face uncoordinated edits across concurrent sessions, and rely on fragile ad-hoc mailbox files to hand work between providers.
4. **Proposed product purpose:** Provide modular control-plane primitives to label and route work to the right session, visualize coordinator→department→worker hierarchy, guard shared workspaces against conflicting concurrent writes, and (optionally) pass structured tasks across providers.
5. **Core capabilities (separable components):**
   - `PC-04.1` **Color-coded session routing & ownership cues:** persistent labels, owned folder/domain bindings, and mismatch warnings before sending prompts to the wrong chat (`OPP-302`).
   - `PC-04.2` **Hierarchical coordinator tree & scheduling queue:** `HQ → Department → Worker` UI grouping plus optional work-stealing/straggler timeout queue (`OPP-1002`, composite).
   - `PC-04.3` **Concurrent-edit conflict guards:** write-lease/ownership manifests (`locks.json`, `OPP-201`) and JSON/YAML spatial bounding-box contract checks (`OPP-301`) blocking conflicting mutations (`F-10`).
   - `PC-04.4` **Cross-provider task bus *(weakest anchor, optional)*:** structured claim/lock/release queue, persistent mailbox with acknowledgments/retries/dead-letter handling, and checkpoint-queued feedback (`OPP-701`).
6. **Primary opportunity IDs:** [`OPP-302`](opportunities/discovered/OPP-302-multi-agent-session-router.md), [`OPP-1002`](opportunities/discovered/OPP-1002-hierarchical-studio-coordinator-tree.md), [`OPP-201`](opportunities/discovered/OPP-201-mcp-session-lock-coordinator.md), [`OPP-301`](opportunities/discovered/OPP-301-spatial-contract-validator.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, optional / weakest anchor)* [`OPP-701`](opportunities/discovered/OPP-701-multi-provider-agent-task-bus.md) — `39 / Low / LOW`; composite of cross-provider mailbox/task bus and missing-chat delivery.
   - *(cross-links; primary elsewhere)* `OPP-901` & `OPP-10` (`PC-03`, shared session/agent identity for telemetry), `OPP-04` & `OPP-07` (`PC-08`, spatial contract source schemas consumed by `OPP-301`).
8. **Phase 5A cluster origins:** `C-04`, `F-10`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-302`: `61 / Medium / MEDIUM`
   - `OPP-301`: `54 / Medium / MEDIUM`
   - `OPP-1002`: `51 / Medium / LOW`
   - `OPP-201`: `48 / Low / MEDIUM`
   - `OPP-701`: `39 / Low / LOW`
10. **Coherence rationale:** Routing (`C-04`) and concurrent-write conflict prevention (`F-10`) both operate as **state-mutating coordination controls** over parallel agents — distinct from read-only observability (`PC-03`). However, each component uses very different mechanics (UI send interception vs. scheduler vs. write lease vs. spatial bounding-box check vs. cross-vendor message bus), so they remain modular rather than merged into one required runtime.
11. **Boundaries and exclusions:** Excludes read-only agent telemetry (`PC-03`), context/memory handoff files (`PC-05`), provider billing (explicitly stripped out of `OPP-701` → `PC-06`), Studio Play-mode contention (`PC-10`, `F-09`), and direct desktop UI automation. No overwrite loss is actually documented in any record; `PC-04` must not claim guaranteed lock enforcement across manual editor edits.
12. **Dependencies and relationships to other concepts:** Optional integration `I-1` connects `PC-04` session/owner IDs with `PC-03` telemetry and `PC-05` handoff artifacts. `OPP-301` could consume zone definitions exported from `PC-08` (`OPP-04`) if standardized. Depends on client interception hooks, MCP write-path coverage, and vendor task APIs — none verified.
13. **Unresolved conceptual questions:** Can any desktop client safely intercept misrouted sends (`OPP-302`)? Are hierarchy display and work-stealing scheduling (`OPP-1002`) distinct products? Does `OPP-701` warrant inclusion given its `39 / Low` score and composite structure? **Conflicts preserved:** `OBS-1102` (`OPP-701` vs. `OPP-1002`), `STREAM-004 #4:48:15` (Part 3 `OPP-301` vs. Part 2 `OBS-401`/`OBS-407`), and `OPP-201`/`OPP-301` slash-pairing. Also check `OPP-302`'s `OBS-506` Part 2-only navigation reference.

---

### PC-05 — Cross-Session Context Handoff & Project Memory Kit

1. **Product Concept ID:** `PC-05`
2. **Working name & classification:** Cross-Session Context Handoff & Project Memory Kit — *Standalone product concept (modular toolkit / CLI + skill workflow)*
3. **Central problem:** Across long or fresh AI coding sessions, users report uncertainty about context buildup and compaction, fear losing durable decisions, repeatedly re-explain personal shorthand commands, see rejected art/models linger in context, and struggle to install or invoke reusable builder-vs-critic loop skills.
4. **Proposed product purpose:** Manage the durable cross-session knowledge lifecycle — create reusable aliases, hand off clean state/decision files at context thresholds, prune rejected assets while pinning approved state, capture confirmed corrections into persistent rules, and optionally launch reusable loop/skill templates.
5. **Core capabilities (separable components):**
   - `PC-05.1` **Threshold-triggered durable-state handoff (`S-01`):** write versioned `STATE.md` / `DECISIONS.md` / memory graph and initiate clean session handoff near a configurable context threshold (`OPP-08`, `OPP-404` — unmerged).
   - `PC-05.2` **Portable prompt-alias bundle:** shareable shorthand commands (`swarm`, `checkpoint`, `verify`) across projects/threads (`OP-001`).
   - `PC-05.3` **Selective context reset & asset pinning:** retire rejected assets from active prompt context while preserving approved map geometry and gameplay code (`OPP-1105`).
   - `PC-05.4` **Correction-to-Game-Bible capture *(supporting, `N/A`)*:** draft diffs from detected corrections into `PROJECT_BIBLE.md` / `skills/` for one-click approval (`OPP-1205`).
   - `PC-05.5` **Reusable agent-loop & skill launcher *(supporting, optional separable component)*:** discover, configure, and run builder-vs-critic loop templates (e.g., `gauntlet-loop` style) with round/pass criteria (`OPP-1201`).
6. **Primary opportunity IDs:** [`OPP-08`](opportunities/discovered/OPP-08-context-and-handoff.md), [`OPP-404`](opportunities/discovered/OPP-404-context-threshold-decision-log-handoff.md), [`OP-001`](opportunities/discovered/OP-001-cross-session-prompt-aliases.md), [`OPP-1105`](opportunities/discovered/OPP-1105-selective-context-reset-asset-pinning.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, `N/A`)* [`OPP-1205`](opportunities/discovered/OPP-1205-learn-from-correction-game-bible-compiler.md) — no lost correction is documented; weakest evidence link in `PC-05`.
   - *(primary here, optional separable)* [`OPP-1201`](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md) — bundles skill discovery/install with loop-progress UI; could split out standalone if catalogue/runner scope grows.
   - *(cross-links; primary elsewhere)* `OPP-1001` (`PC-03`, context-budget meter), `OPP-1106` (`PC-02`, scanning third-party skills before `OPP-1201` installs them), `OPP-01` (`PC-01`, onboarding analogy — `R-10`), `OPP-1502` (`PC-14`, base-mesh lock — uncertain link to `OPP-1105`), `OPP-804` (`PC-09`, STT phonetic aliases — `R-01`, **different mechanism**).
8. **Phase 5A cluster origins:** `S-01`, `C-01`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1201`: `59 / Medium / MEDIUM`
   - `OPP-404`: `56 / Medium / LOW`
   - `OPP-08`: `53 / Medium / LOW`
   - `OP-001`: `52 / Medium / MEDIUM`
   - `OPP-1105`: `46 / Low / LOW`
   - `OPP-1205`: `N/A / Needs further evidence / INSUFFICIENT`
10. **Coherence rationale:** `S-01` and `C-01` span the lifecycle of durable instructions and context across agent sessions (author → invoke → hand off → persist → prune). Keeping every sub-component modular preserves `OP-001` aliases, `S-01` handoff, `OPP-1105` pruning, and `OPP-1201` loop launching as independently usable pieces.
11. **Boundaries and exclusions:** Excludes STT phonetic correction (`OPP-804`, `PC-09`, `R-01`), live telemetry walls (`PC-03`), task routing/locks (`PC-04`), and security scanning (`PC-02`). Must **not** treat `OBS-1309` (`OP-007` version gallery) as evidence for `OPP-1201`/`OPP-1205`. Must **not** claim built-in client features (`CLAUDE.md`, `skills/`, `/context`, `/compact`, session resume) are absent without testing.
12. **Dependencies and relationships to other concepts:** Optional integration `I-1` connects `PC-05` handoff triggers to `PC-03` context meters (`OPP-1001`). `OPP-1201` should pass third-party skills through `PC-02` (`OPP-1106`) if both are ever pursued; `robonuggets/gauntlet-loop` metadata shows **CC-BY-4.0** licensing (attribution required if redistributed) and existing community installers (`install.sh`). `OPP-1105` optionally references asset versions managed in `PC-13` (`OP-007`).
13. **Unresolved conceptual questions:** Should `OPP-08` and `OPP-404` (`S-01`) be merged or kept distinct ("visibility" vs. "threshold handoff")? Do native `CLAUDE.md`, Cursor rules, `skills/`, `/compact`, and auto-memory already satisfy `OP-001`, `S-01`, and `OPP-1205`? How is a "correction" detected accurately (`OPP-1205`)? Does `OPP-1201` belong in `PC-05` or as its own skill-catalogue/runner concept? Note: `OP-001` preserves non-canonical source ID `OPP-604` (and `OBS-503` — no `OPP-503`); `OBS-1008` colloquial-term mismatch stays unmerged; `OBS-1309` mapping conflict preserved.

---

### PC-06 — AI Spend Visibility & Pre-Execution Cost Guard

1. **Product Concept ID:** `PC-06`
2. **Working name & classification:** AI Spend Visibility & Pre-Execution Cost Guard — *Standalone product concept*
3. **Central problem:** Creators spending credits across multiple AI providers, MCP connectors, and asynchronous media-render APIs report confusion over billing mode/balance, fast-burning spend totals, unverified job costs before execution, and remote render jobs that continue consuming credits after a stop command.
4. **Proposed product purpose:** Surface traceable session/provider spend and live balances, warn or enforce configurable thresholds during work, require pre-execution cost/model confirmation before paid MCP or async jobs submit, and track/cancel remote job IDs where provider APIs support it.
5. **Core capabilities (separable components):**
   - `PC-06.1` **Session spend monitor & threshold alerts:** track provider/account mode (subscription vs. API), active session spend, alerts, and configurable stop/circuit-breaker hooks (`OPP-02`).
   - `PC-06.2` **MCP live balance & job-cost estimator:** display current balance and estimated job cost before executing paid MCP tool calls, with threshold approval (`OPP-1703`).
   - `PC-06.3` **Async render job preflight & remote-cancel guard:** confirm model version, resolution, duration, and cost before remote submission; record returned `job_id`s and invoke provider cancel APIs where available (`OPP-1401`).
6. **Primary opportunity IDs:** [`OPP-02`](opportunities/discovered/OPP-02-ai-session-cost-monitor.md), [`OPP-1703`](opportunities/discovered/OPP-1703-mcp-live-balance-preflight-cost-estimator.md), [`OPP-1401`](opportunities/discovered/OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere / Part F):* `OPP-1402` (`PC-15`, async video workflow consuming `OPP-1401`), `OPP-801` (`PC-13`, reducing wasted 3D generation spend via blind comparison — not spend telemetry), `OPP-1501` (Part F `F-I2`, provider concurrency/rate caps — `R-06`, different layer).
8. **Phase 5A cluster origins:** `F-01`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-02`: `57 / Medium / MEDIUM`
   - `OPP-1401`: `51 / Medium / LOW`
   - `OPP-1703`: `44 / Low / LOW`
10. **Coherence rationale:** All three records share the financial-spend data domain (`F-01`): balances, credits/USD estimates, thresholds, and execution gates — differing cleanly by *timing* (during session vs. before MCP call vs. async remote render lifecycle). `OPP-02` is also the strongest cross-stream same-opportunity recurrence in the register (still single-creator, unverified billing).
11. **Boundaries and exclusions:** Strictly separated from **local host resource management** (`PC-07`: CPU/RAM/disk are unlike measures from dollars/credits), from **provider concurrency/session-cap batching** (`OPP-1501`, Part F, `R-06`), from **blind 3D generator comparison** (`OPP-801`, `PC-13`), and from **video storyboard/editing** (`PC-15`). Does **not** treat reported overlay totals or spoken figures (`$8,708`, `$8,249`, `1,680 credits`) as verified invoices, and does **not** guarantee atomic "kill switch" cancellation for in-flight requests.
12. **Dependencies and relationships to other concepts:** Loose handoff/cross-link to `PC-15` (pre-flight gate before `OPP-1402` shot renders). Optional link to `PC-03` telemetry only as separate panels (never summed). Depends on provider billing/job/cancel APIs, OpenTelemetry export, and existing client tools (`/usage`, `--max-budget-usd`).
13. **Unresolved conceptual questions:** What provider billing modes (subscription vs. Console API vs. third-party connectors like Tripo/Kling) expose accurate real-time balance, per-session attribution, and cancellation/refund semantics? How much of `OPP-02` is already covered by Claude Code `/usage`, OpenTelemetry, org spend limits, and `--max-budget-usd`? Do the reconciled overlay anomalies (`$60` STREAM-008 delta, `$8,708` vs. `$8,249` STREAM-009 delta, unsupported `#12:49:31`) reflect billing windows or display bugs? Note: do **not** confuse `OPP-1703` (`OBS-1707`) with `OBS-1703` (mapped to `OPP-601`). Also note `OPP-02`'s bundled model-tier routing and retry-queue sub-controls from `OBS-504`.

---

### PC-07 — Local Machine Resource & Storage Manager

1. **Product Concept ID:** `PC-07`
2. **Working name & classification:** Local Machine Resource & Storage Manager — *Standalone product concept (two distinct host layers)*
3. **Central problem:** Running many concurrent game-engine instances, AI agents, and OBS on one workstation is reported alongside freezes, low memory, peripheral dropouts, critically low disk space (`6 GB` free on `2 TB`), and risky natural-language cleanup requests that nearly touch Git history or wrong projects.
4. **Proposed product purpose:** Monitor local workstation CPU/RAM/GPU/thermal/OBS headroom and disk usage, throttle or warn before spawning extra heavy processes, and offer dry-run, classification-tagged, confirmation-gated cleanup of caches/unpinned build artifacts.
5. **Core capabilities (separable components):**
   - `PC-07.1` **Runtime load & multi-instance governor:** observe CPU/RAM/GPU/thermals, Studio/engine instance counts, and OBS encoder headroom; support staggered startup and user-confirmed pause/limit alerts (`OPP-601`).
   - `PC-07.2` **Disk-usage auditor:** inspect storage consumption, warn on low free space, and optionally flag relocation candidates (`OPP-1602`).
   - `PC-07.3` **Dry-run repo & build cleaner:** classify caches, unpinned builds, and Git-tracked sources in dry-run mode and require explicit confirmation before deleting or moving anything (`OPP-1701`, post-audit score `59 / Medium / MEDIUM`).
6. **Primary opportunity IDs:** [`OPP-601`](opportunities/discovered/OPP-601-local-resource-governor.md), [`OPP-1602`](opportunities/discovered/OPP-1602-build-artifact-disk-usage-auditor.md), [`OPP-1701`](opportunities/discovered/OPP-1701-safe-dry-run-repo-build-cleaner.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere / Part F):* `OPP-1702` (draw calls), `OPP-1603` (CCTV render targets), `OPP-703` (network replication) — all Part F isolated (`R-02`, different layers); `OPP-1206` (`PC-13`, sequential variant runner's VRAM concern borrowed from `OPP-601`).
8. **Phase 5A cluster origins:** `C-11`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-601`: `68 / High / MEDIUM`
   - `OPP-1701`: `59 / Medium / MEDIUM` *(post-audit revision retained: severity 4→3, score 63→59)*
   - `OPP-1602`: `59 / Medium / LOW`
10. **Coherence rationale:** Cohesive workstation-level measure-and-control loop (`C-11`), anchored by a direct `OPP-1602` → `OPP-1701` measure-then-clean handoff plus `OPP-601` runtime load governance. Both layers stay explicitly distinct (runtime compute/memory vs. persistent storage/deletion safety) with no shared root-cause claim.
11. **Boundaries and exclusions:** Strictly separated from **provider spend/credits** (`PC-06`) and from **in-engine performance profilers** (`OPP-1702` draw calls, `OPP-1603` CCTV capture, `OPP-703` network replication, all Part F, `R-02`). **Never** performs silent/automatic file deletion, cache relocation, or forced process termination without explicit user confirmation.
12. **Dependencies and relationships to other concepts:** Optional navigation link only (no merged metric) if displayed beside `PC-06` panels. Could emit a "safe to spawn" local-headroom signal consumed optionally by `PC-04` (`OPP-1002`) or `PC-13` (`OPP-1206`) if validated.
13. **Unresolved conceptual questions:** What actually caused the reported freezes/crashes/dropouts (`OPP-601`) — Studio instances, agent count, hardware, or OBS? No OS/OBS telemetry exists. What actually filled the `2 TB` drive (`OPP-1602`) — build artifacts are unverified. How do existing OS monitors, WizTree/WinDirStat, `git clean -n`, and engine cache tools compare? Note: `STREAM-009 #12:35:15–36:55` and `STREAM-010 #13:45:20` (`OBS-1305`) are **not** resource evidence for `OPP-601`; `OBS-1703` maps to `OPP-601` while `OPP-1703` is a different record (`OBS-1707`).

---

### PC-08 — Game Design Brief & Spatial Layout Workspace

1. **Product Concept ID:** `PC-08`
2. **Working name & classification:** Game Design Brief & Spatial Layout Workspace — *Potential integrated product (modular design suite; anchors + optional `N/A` modules)*
3. **Central problem:** Game creators repeatedly improvise map layouts in MS Paint, verbally re-explain colored marks, shift world scale and building counts mid-build, or deliver long rambling voice pitches/brainstorms without a stable, reviewable design brief and spatial constraint specification.
4. **Proposed product purpose:** Turn rough sketches, map screenshots, and (optionally) loose briefs/voice descriptions into structured, reviewable spatial specs, world-budget guardrails, and scoped MVP design documents that agents and humans can reference.
5. **Core capabilities (separable components):**
   - `PC-08.1` **Spatial map annotation & layout export:** draw labeled zone/road/ring/river polygons on map screenshots and export structured layout JSON + coordinates/prompt payload (`OPP-04`); optional 2.75D concept-layer annotator (`OPP-1705`, `N/A`).
   - `PC-08.2` **World-scale & scope-budget guardrails:** record explicit district budgets, scale assumptions, density targets, and generation milestones (`OPP-07`).
   - `PC-08.3` **Loose-input → structured game spec *(supporting, `N/A`)*:** multiple-choice MVP GDD wizard (`GAME_SPEC.md` + `NON_GOALS.md`, `OPP-502`) and long voice-transcript scene/door/key dependency extractor (`OPP-1604`).
6. **Primary opportunity IDs:** [`OPP-04`](opportunities/discovered/OPP-04-map-annotation-bridge.md), [`OPP-07`](opportunities/discovered/OPP-07-map-scope-guardrails.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, `N/A` / optional)* [`OPP-502`](opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md), [`OPP-1604`](opportunities/discovered/OPP-1604-long-voice-prompt-game-spec.md), [`OPP-1705`](opportunities/discovered/OPP-1705-sketch-to-layer-game-concept-annotator.md) — all three lack demonstrated failure/rework and use distinct artifacts/UX; none is required for `OPP-04`/`OPP-07`.
   - *(cross-links; primary elsewhere / Part F)* `OPP-301` (`PC-04`, spatial contract validator consuming zone specs), `OPP-204` & `OPP-1005` (Part F `F-D3`, economy/balance math — deferred, optional future worksheet), `OPP-1104` & `OPP-1202` (`PC-09`, visual terminology/prompt translation — `R-08`).
8. **Phase 5A cluster origins:** `H-01`, `F-08`, `F-11`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-04`: `64 / Medium / MEDIUM`
   - `OPP-07`: `61 / Medium / MEDIUM`
   - `OPP-502`: `N/A / Needs further evidence / INSUFFICIENT`
   - `OPP-1604`: `N/A / Needs further evidence / INSUFFICIENT`
   - `OPP-1705`: `N/A / Needs further evidence / INSUFFICIENT`
10. **Coherence rationale:** Two strong Roblox map-planning anchors (`OPP-04`, `OPP-07`) share a clear pre-build design artifact flow (sketch layout + explicit scope constraints). `F-08` (`OPP-1705`) and `F-11` (`OPP-502`, `OPP-1604`) align thematically as optional brief-authoring inputs (`H-01`), though Phase 3 and Phase 5A both caution they may remain separate tools.
11. **Boundaries and exclusions:** Excludes **economy/wave-balance modeling** (`F-05`: `OPP-204`, `OPP-1005` — deferred to Part F; no shared spatial data model), **prompt translation & art-term glossaries** (`PC-09`, `R-08`), **engine build-target locks** (`PC-01`, `R-12`), and **live spatial conflict enforcement** (`PC-04` `OPP-301`). Must **not** present STREAM-003's `"studs per player"` idea as a validated formula or infer product demand from exploratory brainstorming.
12. **Dependencies and relationships to other concepts:** Structured layout JSON from `PC-08.1` could optionally seed `PC-04` (`OPP-301` spatial contract validator). Optional handoff to `PC-09` for visual-style language. Dependent on unresolved coordinate/unit/elevation semantics and engine portability.
13. **Unresolved conceptual questions:** Does the designer want annotation alone, structured JSON export, traversal-time calculators (STREAM-003 `OPP-04` expansion), or agent prompt payloads? Are `OPP-07`'s revisions ordinary exploration rather than a missing guardrail? Should `OPP-502`, `OPP-1604`, and `OPP-1705` stay in `PC-08` or split into independent utilities if validated? What existing diagramming/level-design/GDD tools already solve parts of `PC-08`?

---

### PC-09 — Creator Prompt & Art-Direction Assistant

1. **Product Concept ID:** `PC-09`
2. **Working name & classification:** Creator Prompt & Art-Direction Assistant — *Standalone product concept (modular language/prompt layer)*
3. **Central problem:** Non-technical creators struggle to name graphics/engine concepts, translate casual rants or reference images into engine-usable prompts, filter fake/obsolete rendering buzzwords supplied by chat, and prevent STT dictation from mangling codenames and injecting filler phrases.
4. **Proposed product purpose:** Help creators turn rough intent (reference images, spoken descriptions, casual drafts) into clear, engine-accurate terminology and prompts, flagging questionable buzzwords and cleaning voice-input artifacts before sending to an agent.
5. **Core capabilities (separable components):**
   - `PC-09.1` **Casual-to-pro prompt translator & visual art-term glossary (`S-02`):** side-by-side visual term board + rant-to-prompt translator (`OPP-1202`), plus reference-screenshot → structured lighting/material/palette/asset-query prompt compiler (`OPP-1104`). Both IDs remain distinct and unmerged.
   - `PC-09.2` **Engine-aware buzzword & reality-check linter *(supporting)*:** flag nonexistent, obsolete, or FPS-trap rendering jargon and suggest verified engine/DCC equivalents (`OPP-1301`).
   - `PC-09.3` **Voice-alias phonetic dictionary & filler filter *(supporting, optional upstream input hygiene)*:** map mangled STT codenames (e.g., `Astra`→`Astrid`) and strip spoken filler phrases (`OPP-804`).
6. **Primary opportunity IDs:** [`OPP-1202`](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md), [`OPP-1104`](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, optional)* [`OPP-1301`](opportunities/discovered/OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md) — explicitly framed in its record as an extension of `OPP-1202`.
   - *(primary here, optional upstream STT module)* [`OPP-804`](opportunities/discovered/OPP-804-voice-alias-phonetic-dictionary.md) — bridges Concept H's streaming/dictation context with prompt cleanup; **could ship standalone** as an STT preset.
   - *(cross-links; primary elsewhere / Part F)* `OP-001` (`PC-05`, prompt shorthand aliases — `R-01`, **different mechanism**), `OPP-1403` (`PC-15`, typed video-reference slots — `R-07`), `OPP-205` (Part F `F-D4`, lighting preset application — `R-11`), `OPP-1303` (Part F `F-D6`, legal/IP de-branding — excluded).
8. **Phase 5A cluster origins:** `S-02`, `C-12` (2 of 3 members; `OPP-1303` deferred).
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1202`: `51 / Medium / MEDIUM`
   - `OPP-804`: `51 / Medium / LOW`
   - `OPP-1104`: `47 / Low / LOW`
   - `OPP-1301`: `41 / Low / LOW`
10. **Coherence rationale:** `S-02` gives a cohesive core (casual/visual intent → accurate engine prompt), directly extended by `OPP-1301`'s buzzword linter (`C-12`), with `OPP-804` serving as an optional upstream dictation cleaner. All operate *before* an agent receives a prompt, with zero mutation of game/engine files.
11. **Boundaries and exclusions:** Excludes **IP/DMCA de-branding & logo/palette legal audit** (`OPP-1303`, deferred to Part F — legal/rights risk surface, not prompt translation), **portable command aliases** (`OP-001`, `PC-05`, `R-01`), **video multi-reference assembly** (`OPP-1403`, `PC-15`, `R-07`), **long voice-to-GDD dependency extraction** (`OPP-1604`, `PC-08`, `R-08`), and **lighting preset kits** (`OPP-205`, Part F, `R-11`). Does **not** license or bundle third-party reference imagery automatically.
12. **Dependencies and relationships to other concepts:** Outputs copy-ready prompts usable with any downstream agent workspace (`PC-01`–`PC-05`, `PC-08`). `OPP-1104` overlaps superficially with `PC-02` (`OPP-1106`) only in timing (pasting external prompts safely), not function. Relies on versioned engine/DCC documentation (UE5/Blender/Roblox) for `OPP-1301`, plus image-licensing review for `OPP-1202`.
13. **Unresolved conceptual questions:** **`S-02` duplicate question (highest-priority ambiguity in Phase 5A):** merge `OPP-1104` and `OPP-1202` or keep image-to-config compilation separate from rant-to-prompt + glossary? What does the reported `in-your-own-words` skill at `33:57` already do? Which `OPP-1301` buzzwords are truly invalid vs. version-dependent? Is `OPP-804`'s `OBS-1008` colloquial-action mismatch (`"live server"`) a separate concern from STT transcription? Do structured prompts actually improve outcomes over plain prompts + reference images?

---

### PC-10 — Playtest Session Control & QA Workbench

1. **Product Concept ID:** `PC-10`
2. **Working name & classification:** Playtest Session Control & QA Workbench — *Potential integrated product (explicitly modular components; engine-specific implementations required)*
3. **Central problem:** Creators testing AI-built games report unsaved places before destructive AI runs, Play-mode conflicts between human testing and agent edits, blocked/contended playtests, multiplayer spawn issues, tedious walking/restarting to test items or physics feel, lingering audio/pause-state bugs, and out-of-context UI banners.
4. **Proposed product purpose:** Provide modular runtime-testing and play-session controls — safe checkpoints, human/agent Play-mode ownership and edit staging, playtest queueing/smoke tests, in-game QA/tuning panels, private test access, and post-playtest state checklists.
5. **Core capabilities (separable component tracks):**
   - `PC-10.1` **Play-mode contention & safe-edit track (`F-09`):** `AI QA` vs. `Human` viewport ownership banner/lock (`OP-002`) and queued/staged edits applied safely around Play mode (`OPP-202`).
   - `PC-10.2` **Checkpoints, queue & access track:** pre-run `.rbxl` snapshot/checkpoint hook + walkability QA script (`OPP-05`, composite), playtest FIFO queue + multiplayer plot/spawn smoke tests (`OPP-303`, composite), and optional private test-build collaborator publishing (`OPP-206`, supporting).
   - `PC-10.3` **In-game QA & live tuning track:** owner-gated spawn/teleport panel (`OPP-803`) and drop-in `F5` live physics/gameplay slider overlay exporting tuned JSON (`OPP-1203`, supporting — note cross-engine complexity understated as Low in source).
   - `PC-10.4` **State checklists & UI-visibility track:** post-playtest audio/pause-state QA checklist (`OP-004`) and `ScreenGui` zone/state visibility matrix linter (`OPP-402`).
6. **Primary opportunity IDs:** [`OPP-05`](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md), [`OPP-202`](opportunities/discovered/OPP-202-playtest-safe-ai-edits.md), [`OP-002`](opportunities/discovered/OP-002-studio-play-mode-handoff.md), [`OPP-303`](opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md), [`OPP-803`](opportunities/discovered/OPP-803-roblox-qa-teleport-spawn-panel.md), [`OP-004`](opportunities/discovered/OP-004-post-playtest-audio-state-qa-checklist.md), [`OPP-402`](opportunities/discovered/OPP-402-ui-zone-state-visibility-matrix.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, optional / separable)* [`OPP-206`](opportunities/discovered/OPP-206-private-playtest-collaboration.md) (publishing/invites — distinct from Play-mode editing), [`OPP-1203`](opportunities/discovered/OPP-1203-f5-live-physics-gameplay-tuner.md) (live parameter tuning — also cross-engine UE5/Unity/Roblox; bundles `OPP-1304` link in report).
   - *(cross-links; primary elsewhere / Part F)* `OPP-401` & `OPP-1204` (`PC-11`, narrated feedback capture), `OPP-1304` (Part F `F-D4`, lighting/foley test-strip template), `OPP-1004` (Part F `F-D1`, UE5 build/crash recovery — `R-09`).
8. **Phase 5A cluster origins:** `C-05`, `F-09`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-05`: `57 / Medium / LOW`
   - `OPP-202`: `56 / Medium / MEDIUM`
   - `OPP-803`: `54 / Medium / LOW`
   - `OP-004`: `54 / Medium / MEDIUM`
   - `OPP-303`: `53 / Medium / LOW`
   - `OPP-402`: `51 / Medium / LOW`
   - `OPP-1203`: `49 / Low / LOW`
   - `OP-002`: `46 / Low / LOW`
   - `OPP-206`: `46 / Low / LOW`
10. **Coherence rationale:** All nine records target the **active playtest-session lifecycle** (prepare checkpoint → control Play mode / coordinate testers → jump/tune in-game → verify pause/audio/UI state). Feedback recording (`PC-11`) and static scene linting (`PC-12`) are split out to prevent reproducing Phase 3 Concept D's 22-record sprawl, while `PC-10` itself explicitly stays modular (four independent component tracks).
11. **Boundaries and exclusions:** Excludes narrated clip/voice bug reporting (`PC-11`), static scene/geometry/biome QA (`PC-12`), lighting presets/scope/test corridors (`C-10`, Part F), mobile-first UI design standards (`OPP-704`, Part F, `R-05`), draw-call/network/CCTV profilers (Part F), audio soundboard auditioning (`OPP-1503`, Part F, `R-03`), and UE5 Live Coding crashes (`OPP-1004`, Part F, `R-09`). Engine-specific: Roblox Luau/Studio plugins cannot be assumed portable to UE5 (`OP-004`, `OPP-1203`).
12. **Dependencies and relationships to other concepts:** Optional integration `I-3` attaches `PC-11` capture sessions and `PC-12` scene checks via a shared playtest/build record. Depends on Studio MCP `save_place`/playtest APIs, `StudioTestService`, Version History, Team Create, and bindable game constants (`OPP-1203`).
13. **Unresolved conceptual questions:** How should composites `OPP-05` (unsaved place vs. `Lighting.Technology` vs. walkability QA) and `OPP-303` (multiplayer plot/spawn smoke test vs. FIFO contention vs. multiple Studio copies) be split? Does Roblox MCP already cover `stop_playtest` (`OPP-202`) and `save_place`? Can `OPP-1203`'s `"reset all"` claim (`OBS-1306`) be reproduced, and does engine-native tuning suffice? Is `OPP-206` solved by existing Team Create docs?

---

### PC-11 — Narrated Playtest Feedback Reporter

1. **Product Concept ID:** `PC-11`
2. **Working name & classification:** Narrated Playtest Feedback Reporter — *Standalone product concept (lightweight companion app / optional plugin)*
3. **Central problem:** Verbal-only walkthrough feedback during playtests is proposed to lose spatial and temporal precision (which exact animation frame, bounce, cliff, or object the tester meant) and requires manual agent relaying into task lists.
4. **Proposed product purpose:** Capture narrated playtest feedback — either via hotkeyed live spatial telemetry or short recorded video clips with speech-aligned keyframes — and export structured, annotated, agent-ready bug tickets.
5. **Core capabilities (separable components):**
   - `PC-11.1` **Clip-based "Point-to-Prompt" recorder & annotator:** record 15–60 s narrated playtest clip, extract keyframes near spoken complaints, generate annotated contact sheet + fix prompt (`OPP-1204`).
   - `PC-11.2` **Live hotkey spatial bug reporter:** bind a hotkey capturing voice transcript, timestamp, screenshot, player `Position`/`CFrame`, look-vector, raycast `InstancePath`, and zone state into routed tickets (`OPP-401`).
6. **Primary opportunity IDs:** [`OPP-1204`](opportunities/discovered/OPP-1204-visual-playtest-recorder-annotator.md), [`OPP-401`](opportunities/discovered/OPP-401-voice-to-spatial-playtest-bug-reporting.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere):* `OPP-05` & `OPP-303` (`PC-10`, playtest session/build metadata), `OPP-09` & `OPP-1302` (`PC-12`, linking human-reported visual issues with automated defect checks), `OPP-302` (`PC-04`, routing tickets to owning chats).
8. **Phase 5A cluster origins:** `F-03`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1204`: `52 / Medium / MEDIUM`
   - `OPP-401`: `44 / Low / LOW`
10. **Coherence rationale:** Clean two-record functional-overlap cluster (`F-03`) sharing one input→output workflow (narrated tester observation → structured, visually/spatially grounded agent ticket). Separating `PC-11` from `PC-10` highlights that a clip/screen-capture companion can stay **engine-agnostic**, whereas `PC-10` is deeply engine-coupled.
11. **Boundaries and exclusions:** Excludes automated static/runtime defect detection (`PC-12`), Play-mode locks/queues/checkpoints (`PC-10`), and in-game physics tuning (`PC-10.3`). Must **not** assume speech-to-complaint frame alignment works reliably or ignore consent/privacy for microphone and screen capture.
12. **Dependencies and relationships to other concepts:** Optional integration `I-3` shares build/session IDs with `PC-10` and routes tickets to `PC-04` domain owners (`OPP-302`). Existing bespoke tools shown in STREAM-009 (Thariq's animation editor and storyboard feedback board) demonstrate the *workflow* is already achievable without a new generic product — productisation gap remains unverified.
13. **Unresolved conceptual questions:** Are live hotkey spatial capture (`OPP-401`) and post-hoc clip annotation (`OPP-1204`) one product with two modes, or different user workflows? What would a generic product add over existing screen recorders + vision-capable agents or Thariq's bespoke tools? Can spoken complaint timestamps align reliably with extracted frames? Note: STREAM-010's Part 3 `#13:01:18:00` citation on `OPP-1204` is a documented mismatch (`OBS-1304` z-fighting) and **not** corroboration.

---

### PC-12 — Scene Geometry & Placement QA Suite

1. **Product Concept ID:** `PC-12`
2. **Working name & classification:** Scene Geometry & Placement QA Suite — *Component-based concept (explicitly engine-split validator modules)*
3. **Central problem:** AI-assembled 3D levels are reported to suffer recurring scene defects caught only during manual playtests — overlapping/coplanar z-fighting panels, terrain/road clipping, interior clearance/collision issues, biome-inconsistent vegetation with exposed obstructing roots, and heavy un-LOD'd procedural foliage.
4. **Proposed product purpose:** Run repeatable, targeted static and placement checks on generated scenes to flag geometry overlaps/z-fighting, clipping/clearance defects, biome-rule violations, and vegetation-density/LOD concerns before manual playtesting.
5. **Core capabilities (engine-split validator modules):**
   - `PC-12.1` **Overlap / z-fighting defect detection (`F-06`):** Roblox multi-defect scene linter covering clipping, z-fighting, clearance, and palette checks (`OPP-09`, composite) alongside Blender/UE5 near-coplanar `<1 mm` overlapping-face preflight (`OPP-1302`).
   - `PC-12.2` **Biome placement & vegetation perf/LOD gate:** allowed-asset biome rules, ground/root-clearance checks, and procedural vegetation LOD/budget checks (`OPP-304`, composite, Roblox).
6. **Primary opportunity IDs:** [`OPP-09`](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md), [`OPP-1302`](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md), [`OPP-304`](opportunities/discovered/OPP-304-studio-performance-biome-validator.md).
7. **Supporting / complementary opportunity IDs:** None primary-here. *Cross-links (primary elsewhere / Part F):* `OPP-05` & `OPP-402` (`PC-10`, runtime QA checks), `OPP-902` & `OPP-1103` (`PC-14`, per-asset pre-import validators vs. whole-scene checks), `OPP-1504` (Part F `F-D4`, lighting scope guard), `OPP-1702` (Part F `F-I1`, UE5 draw-call auditor — `R-02`, different telemetry layer). *(Note: Phase 5A Part H erroneously lists `OPP-09`/`OPP-1302` as secondary in `C-06`; Parts B and E omit them — only a loose pipeline-stage adjacency exists with `PC-14`.)*
8. **Phase 5A cluster origins:** `F-06`, `H-02`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-09`: `56 / Medium / LOW`
   - `OPP-304`: `54 / Medium / LOW`
   - `OPP-1302`: `50 / Medium / LOW`
10. **Coherence rationale:** All three records inspect assembled world/scene geometry and placement (`F-06` + `H-02`) rather than individual asset files pre-import (`PC-14`) or live playtest session control (`PC-10`). However, **engine split is real**: `OPP-09` and `OPP-304` target Roblox Studio/Luau, while `OPP-1302` targets Blender/UE5.
11. **Boundaries and exclusions:** Excludes **per-asset pre-import/upload validators** (`PC-14`), **host CPU/RAM governance** (`PC-07`), **draw-call/CCTV/network-replication profilers** (`OPP-1702`, `OPP-1603`, `OPP-703`, Part F, `R-02`), and **lighting presets/scope guards/test strips** (`C-10`, Part F). Does **not** assume one cross-engine binary or that `<1 mm` thresholds transfer across scales/engines.
12. **Dependencies and relationships to other concepts:** Optional integration `I-3` triggers `PC-12` checks between generation and `PC-10` playtests. Shares conceptual QA terminology with `PC-14` (asset-level vs. scene-level) without merging schemas.
13. **Unresolved conceptual questions:** Are the cited `OPP-09` and `OPP-1302` z-fighting claims reproducible in saved scenes (most timestamps are audio-only or outside visual windows)? Should `OPP-304` split into two distinct records (performance/LOD profiling vs. biome/root placement)? Which defect classes in `OPP-09` are even detectable deterministically vs. requiring visual/render analysis? Does the Roblox vs. Blender/UE5 split mean two separate engine plugins sharing only rule documentation?

---

### PC-13 — 3D Asset Review, Comparison & Version Gallery

1. **Product Concept ID:** `PC-13`
2. **Working name & classification:** 3D Asset Review, Comparison & Version Gallery — *Standalone product concept (human visual judgment & asset-history surface)*
3. **Central problem:** Creators iterating on AI-generated 3D assets and style directions report no fair blind comparison between generators before spending credits, jarring 2D→3D style-cohesion regressions on asset swaps, incomplete in-world showcase areas, difficulty viewing earlier intermediate character iterations (`v1`/`v2`/`v3`) side by side, and ad-hoc requests to generate multiple sequential style variants.
4. **Proposed product purpose:** Give creators one visual workspace to compare 3D candidates and style swaps fairly, display categorized assets for visual QA, retain versioned snapshots for side-by-side comparison and rollback, and (optionally) queue sequential style-variant snapshots for comparison.
5. **Core capabilities (separable components):**
   - `PC-13.1` **Side-by-side visual comparison & approval gate (`F-12`):** blind A/B 3D model evaluator for generator fairness (`OPP-801`) and 2D/3D before-and-after style-cohesion swap gate with approval/rollback (`OPP-1704`).
   - `PC-13.2` **Categorized asset showroom gallery:** in-engine/preview grid displaying completed asset categories and relative sizes (`OPP-603`).
   - `PC-13.3` **Model version gallery & rollback:** preserve intermediate iterations (`v1`…`vN`) for side-by-side inspection and rollback (`OP-007`).
   - `PC-13.4` **Sequential style-variant batch runner *(supporting, `N/A`)*:** apply N art-style presets sequentially against a locked gameplay branch and feed standardized screenshots into `OPP-801` (`OPP-1206`).
6. **Primary opportunity IDs:** [`OPP-801`](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md), [`OPP-1704`](opportunities/discovered/OPP-1704-2d-3d-art-style-cohesion-gate.md), [`OPP-603`](opportunities/discovered/OPP-603-roblox-asset-showroom-generator.md), [`OP-007`](opportunities/discovered/OP-007-model-version-gallery-and-rollback.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, `N/A` / optional)* [`OPP-1206`](opportunities/discovered/OPP-1206-sequential-style-variant-batch-runner.md) — request-only evidence (video ended before execution); VRAM-exhaustion framing is borrowed from `OPP-601`, not observed.
   - *(cross-links; primary elsewhere / Part F)* `OPP-904` & `OP-003` (`PC-14`, hash manifests & upload staging linked to `OP-007`/`OPP-603`), `OPP-1105` (`PC-05`, pinning/archiving rejected versions from context), `OPP-11` & `OPP-203` (Part F `F-D5`, upstream asset discovery/generation APIs).
8. **Phase 5A cluster origins:** `F-12`, `C-06` (3 of 7 members).
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-801`: `62 / Medium / MEDIUM`
   - `OPP-1704`: `56 / Medium / MEDIUM`
   - `OPP-603`: `54 / Medium / LOW`
   - `OP-007`: `49 / Low / LOW`
   - `OPP-1206`: `N/A / Needs further evidence / INSUFFICIENT`
10. **Coherence rationale:** Every member revolves around **human visual judgment, comparison, and version history** over 3D assets (`F-12` + review/version slice of `C-06`). Splitting visual review (`PC-13`) from automated technical validators/upload integrity (`PC-14`) and upstream sourcing (`OPP-11`/`OPP-203`, Part F) yields a clean, testable UX boundary.
11. **Boundaries and exclusions:** Excludes deterministic geometry/rig/upload-hash checks (`PC-14`), marketplace catalog indexing (`OPP-11`, Part F), image-to-3D API generation brokerage (`OPP-203`, Part F), spend telemetry (`PC-06` — `OPP-801` is *comparison*, not billing), and context-window purging (`PC-05` `OPP-1105`). Does **not** imply a unified asset ID/data model exists across Blender, UE5, Roblox, and web Three.js viewers.
12. **Dependencies and relationships to other concepts:** Optional integration `I-4` links `PC-13` visual approval outputs to `PC-14` upload/preflight pipelines (and shares `OPP-904` content hashes with `OP-007` version snapshots). `OPP-1206` links optionally to `PC-07` host VRAM headroom and `PC-06` credit cost if batch variants invoke paid generators.
13. **Unresolved conceptual questions:** Can one asset-identity schema span GLB/Three.js web previews (`OPP-801`), Blender/UE5 (`OPP-1704`, `OPP-1206`), and Roblox Studio (`OPP-603`)? Was any intermediate model actually overwritten (`OP-007`), or was it a comparison preference only? **Conflict preserved:** `OBS-1309` maps to `OP-007` in STREAM-010 Part 2 vs. `OPP-1201`/`OPP-1205` in Part 3. Also check `OPP-1206` outcome in any later video beyond STREAM-009.

---

### PC-14 — Asset Preflight, Upload Integrity & Sanity Pipeline

1. **Product Concept ID:** `PC-14`
2. **Working name & classification:** Asset Preflight, Upload Integrity & Sanity Pipeline — *Standalone product concept (modular CLI / script / pre-import validator pipeline)*
3. **Central problem:** Assets moving through Blender, AI generators, UE5/MetaHuman, and Roblox uploads are reported to face duplicate/unconfirmed/diverged uploads, permanent-upload and scale/color drift warnings, flat "cardboard/slab" 3D geometry defects that pass front previews, mismatched character textures/rig exports, smoothing/normal issues, and unintended geometry changes during material-only requests.
4. **Proposed product purpose:** Run deterministic, automated pre-export, pre-import, pre-upload, and mutation-diff checks over 3D asset files — normalizing scale/normals where safe, validating 4-angle depth and character textures/rigs, comparing base-mesh identity, and guarding uploads with content-hash manifests.
5. **Core capabilities (separable pipeline gates):**
   - `PC-14.1` **Upload idempotency & content-hash manifest guard:** track `sha256` hashes, upload confirmation status, and local-vs-uploaded reconciliation to stop duplicate uploads (`OPP-904`).
   - `PC-14.2` **Pre-upload/pre-export normalization & staging (`F-07`):** bounding-box/scale/color checks and canonical staging directory (`OP-003`, composite — Roblox upload), plus optional Blender auto-smooth/normals/face-orientation script (`OPP-403`, `N/A`, supporting).
   - `PC-14.3` **Pre-import 3D sanity validators (`C-07`):** 4-angle orthographic turntable + `Z/X` thickness ratio gate (`OPP-902`), plus modular character skin-tone/rigging check & Epic OAuth pre-flag (`OPP-1103`, composite, supporting).
   - `PC-14.4` **Base-mesh vs. material-skin lock *(supporting, `N/A`)*:** geometry constraint and mesh-change comparison for material-only variant requests (`OPP-1502`).
6. **Primary opportunity IDs:** [`OPP-904`](opportunities/discovered/OPP-904-roblox-upload-idempotency-guard.md), [`OP-003`](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md), [`OPP-902`](opportunities/discovered/OPP-902-multi-angle-3d-depth-checker.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, composite)* [`OPP-1103`](opportunities/discovered/OPP-1103-modular-character-rigging-sanity-checker.md) — bundles Epic unattended OAuth rejection, MetaHuman animated-skin export error, and skin-tone/tongue defects.
   - *(primary here, `N/A` / optional)* [`OPP-403`](opportunities/discovered/OPP-403-blender-hard-edge-smoothing-export.md) (one relayed tip, no defective asset shown), [`OPP-1502`](opportunities/discovered/OPP-1502-base-mesh-material-skin-lock.md) (different silhouettes do not prove mesh mutation).
   - *(cross-links; primary elsewhere / Part F)* `OPP-06` (`PC-01`, approved upload-folder path configuration linked to `OP-003`), `OPP-801` & `OP-007` (`PC-13`, human visual review + version gallery paired with `OPP-904`), `OPP-09` & `OPP-1302` (`PC-12`, whole-scene checks), `OPP-1601` (Part F `F-I2`, webcam hand mocap — `R-13`).
8. **Phase 5A cluster origins:** `C-06` (2 of 7 members), `F-07`, `C-07`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-904`: `56 / Medium / LOW`
   - `OP-003`: `54 / Medium / LOW`
   - `OPP-902`: `51 / Medium / LOW`
   - `OPP-1103`: `48 / Low / LOW`
   - `OPP-403`: `N/A / Needs further evidence / INSUFFICIENT`
   - `OPP-1502`: `N/A / Needs further evidence / INSUFFICIENT`
10. **Coherence rationale:** All six records perform **deterministic, automated file/asset validation and integrity gating** before export, import, swap, or permanent upload — cleanly separated from interactive human review galleries (`PC-13`), whole-scene layout checks (`PC-12`), and setup preflight (`PC-01`). Notice **every single member carries `LOW` or `INSUFFICIENT` confidence**, keeping `PC-14`'s evidence framing appropriately cautious.
11. **Boundaries and exclusions:** Excludes human visual A/B comparison & version galleries (`PC-13`), workspace setup & approved-folder permission UI (`PC-01` — `OP-003`'s wrong-folder/OBS-focus fragments stay separated), whole-scene z-fighting/biome checks (`PC-12`), webcam hand capture (`OPP-1601`, Part F, `R-13`), and external asset marketplaces/3D generators (`OPP-11`/`OPP-203`, Part F). Does **not** verify licensing, permanence policies, or legal compliance.
12. **Dependencies and relationships to other concepts:** Optional integration `I-4` runs `PC-14` gates before uploading assets approved in `PC-13`, and reuses `OPP-904` SHA-256 hashes for `OP-007` snapshots. `OP-003` consumes approved staging paths related to `PC-01` (`OPP-06`). Depends on engine/platform upload APIs (Roblox Open Cloud, asset deletion/archive rules) and MetaHuman/Epic OAuth policies — none checked.
13. **Unresolved conceptual questions:** How should `OP-003` (permanent-upload claim, import drift, stale folder, OBS-blocked file dialog) and `OPP-1103` (Epic OAuth, MetaHuman export, skin-tone mismatch) be split? **Conflict preserved:** `OBS-1310` maps to `OPP-902` in STREAM-010 Part 2 vs. malformed `OPP-1103 + OBS-1310` in Part 3. Can Roblox Open Cloud provide dry-run import checks and idempotent upload semantics? Does `OPP-1502`'s topology/vertex check hold across rig/export transforms? Note: `OPP-1103`'s STREAM-009 visual skin-tone claim rests on one compressed frame at `48:20` (weak evidence).

---

### PC-15 — AI Video Storyboard, Reference & Finishing Suite

1. **Product Concept ID:** `PC-15`
2. **Working name & classification:** AI Video Storyboard, Reference & Finishing Suite — *Potential integrated product (single-source modular workflow; NOT a validated suite requirement)*
3. **Central problem:** A single stream report describes end-to-end friction producing short AI-generated anime episodes: long monolithic prompts yielding stitched 5-second hallucinations, mixed/forgotten typed references with manual `yt-dlp` frame clipping, fullscreen preview issues, script-logic slips, and complaints about generated SFX, missing music, English dub quality, and bulky subtitles.
4. **Proposed product purpose:** Organize script-to-final-cut AI video production into independent, chainable modules: break long scripts into per-shot storyboards with draft/re-roll/stitch control, manage typed reference slots with timestamp clips, and optionally run post-mix audio ducking and styled ASS subtitle formatting.
5. **Core capabilities (separable components):**
   - `PC-15.1` **Storyboard splitter & shot-by-shot re-roll studio:** decompose 1–5 min scripts into 5–15 s shots, preview cheap drafts (`480p`), selectively re-roll broken shots, stitch final cut (`1080p`/FFmpeg), with optional preview modal and domain sanity check (`OPP-1402`, incl. source components `OBS-1406`/`OBS-1407`).
   - `PC-15.2` **Multi-reference video prompt builder:** typed drag-and-drop slots (Style, Character, Action Clip Start–End, Camera/Environment) + required-slot checks and timestamp clipping (`OPP-1403`).
   - `PC-15.3` **Post-mix audio & styled subtitle tool *(supporting, composite)*:** separate FFmpeg audio mixing (music ducking, SFX mute/replace) and styled bottom-margin ASS subtitles (`OPP-1404`).
6. **Primary opportunity IDs:** [`OPP-1402`](opportunities/discovered/OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md), [`OPP-1403`](opportunities/discovered/OPP-1403-multi-reference-video-prompt-builder.md).
7. **Supporting / complementary opportunity IDs:**
   - *(primary here, composite)* [`OPP-1404`](opportunities/discovered/OPP-1404-ai-anime-post-mix-styled-subtitle-tool.md) — audio stem mixing and subtitle formatting are distinct sub-problems bundled under one source ID.
   - *(cross-links; primary elsewhere)* `OPP-1401` (`PC-06`, async video-render preflight cost confirmation & remote cancellation — primary in spend/cost gates, essential adjacent stage here), `OPP-1104` & `OPP-1202` (`PC-09`, visual prompt translation — `R-07`, distinct domain).
8. **Phase 5A cluster origins:** `C-09`.
9. **Existing Phase 4B scores / bands / confidence (context only):**
   - `OPP-1402`: `59 / Medium / LOW`
   - `OPP-1403`: `52 / Medium / LOW`
   - `OPP-1404`: `46 / Low / LOW`
   - *(cross-linked only, primary in `PC-06`)* `OPP-1401`: `51 / Medium / LOW`
10. **Coherence rationale:** Narratively cohesive script → references → shots → finishing pipeline (`C-09`), where `OPP-1403`'s record explicitly cites pairing with `OPP-1402`. **Evidence caveat:** all records come from **one single video** (`STREAM-010` Video 14), with **all `LOW` confidence** and substantial transcript-only coverage gaps — Phase 3 and Phase 5A both emphasize this does not require one integrated product.
11. **Boundaries and exclusions:** Excludes **async spend/cancellation controls** (`PC-06` `OPP-1401`, cross-linked only), **game scene/style prompt translation** (`PC-09`, `R-07`), and **game audio/chime/soundboard tools** (`OP-004` `PC-10`, `OPP-903`/`OPP-1503` Part F, `R-03`). Must **not** assume provider APIs support shot continuity, clean audio stems, or lawful automated YouTube frame clipping (`yt-dlp` terms/rights unreviewed).
12. **Dependencies and relationships to other concepts:** Direct optional handoff to `PC-06` (`OPP-1401`) prior to submitting paid async video-render batches. Could leverage generic FFmpeg/ASS primitives, but provider APIs (e.g., Kling) and rights/terms constraints are untested.
13. **Unresolved conceptual questions:** Are `OPP-1402`, `OPP-1403`, and `OPP-1404` better as standalone micro-tools rather than one suite? Should `OPP-1404` split into audio post-mix vs. styled subtitles, and are clean stems even available? In `OPP-1403`, should *Environment* and *Camera* be separate slots, and what copyright/ToS rules govern timestamp clipping? How do existing storyboard/NLE/AI-video editors compare? Most `OBS-1403`/`OBS-1404`/`OBS-1405` timestamps fall outside visual windows (with `25:45` vs. `25:55` discrepancy on `OPP-1403`).

---

## Part D — Relationship Between Proposed Products

This map describes structural relationships between `PC-01`–`PC-15` (and key Part F records) **without prescribing a mandatory architecture, monolith, or build sequence**.

### D1. Optional Integrated-Product Hypotheses (Not Mandatory Architectures)

| Hypothesis ID | Possible Integrated Product | Participating Concepts | Shared Identifier / Boundary (If Validated) | Why Integration Is Optional Only |
|---|---|---|---|---|
| **I-1** | Agent Workspace Operations Console *(narrowed Phase 3 Concept A)* | `PC-03` + `PC-04` + `PC-05` | Project/session ID, owner domain, context-budget state | Read-only observability (`PC-03`) is far lower-risk and easier to expose than mutating coordination (`PC-04`) or durable memory writers (`PC-05`); each works independently. |
| **I-2** | Safe AI Dev Preflight & Guardrails *(narrowed Phase 3 Concept B)* | `PC-01` + `PC-02` | Pre-run hook before agent execution | Setup diagnostics (`PC-01`) and security/supply-chain enforcement (`PC-02`) carry different threat models, UX friction tolerances, and ownership. |
| **I-3** | Playtest & Scene QA Loop *(narrowed Phase 3 Concept D)* | `PC-10` + `PC-11` + `PC-12` | Build/session metadata & ticket schema | Engine-agnostic narrated capture (`PC-11`), interactive session control (`PC-10`), and engine-split static checks (`PC-12`) have different runtimes and can ship separately. |
| **I-4** | 3D Asset Pipeline *(narrowed Phase 3 Concept E)* | `PC-13` + `PC-14` | Asset ID + `sha256` content hash (`OPP-904` / `OP-007`) | Human visual review/comparison (`PC-13`) and deterministic CLI/upload/rig checks (`PC-14`) serve different personas/moments and lack an established cross-engine asset schema. |

### D2. Separate but Complementary Pairs (Loose Handoffs / Exports Only)

| Pair | Relationship | Handoff / Shared Artifact (Optional) |
|---|---|---|
| `PC-08` ↔ `PC-04` (`OPP-301`) | Complementary | Layout/zone polygon JSON exported by `PC-08.1` could seed `OPP-301` spatial bounding-box contracts in `PC-04.3`. |
| `PC-08` ↔ `PC-09` | Complementary | Structured briefs (`PC-08`) can consume engine-accurate prompts/terminology produced by `PC-09`. |
| `PC-01` (`OPP-06`) ↔ `PC-14` (`OP-003`) | Complementary | Approved upload-folder paths checked by `PC-01.2` relate to canonical staging directories used by `PC-14.2`. |
| `PC-05` (`OPP-1201`) ↔ `PC-02` (`OPP-1106`) | Complementary | Third-party skills/loops launched by `PC-05.5` could pass through `PC-02.2` scanning before install. |
| `PC-05` (`OPP-1105`) ↔ `PC-13` (`OP-007`) | Complementary | Version snapshots tracked in `PC-13.3` could inform which rejected versions `PC-05.3` prunes from agent context. |
| `PC-06` (`OPP-1401`) ↔ `PC-15` (`OPP-1402`) | Complementary | `PC-06.3` gates/cancels paid async video render jobs initiated by `PC-15.1`. |
| `PC-11` ↔ `PC-04` (`OPP-302`) | Complementary | Structured bug tickets from `PC-11` can route to domain-owning chats labeled by `PC-04.1`. |
| `PC-13` (`OPP-1206`) ↔ `PC-07` (`OPP-601`) | Complementary | Local GPU/VRAM headroom reported by `PC-07.1` could optionally inform sequential batching in `PC-13.4`. |
| `PC-13` (`OPP-801`) ↔ `PC-06` | Complementary | Better generator selection (`PC-13.1`) may indirectly avoid wasted credits monitored by `PC-06`, without sharing data models. |

### D3. Potentially Independent Concepts

- **`PC-06`** (AI Spend Visibility & Pre-Execution Cost Guard) — independent financial/billing/API domain; useful with or without any other concept.
- **`PC-07`** (Local Machine Resource & Storage Manager) — independent OS/hardware/filesystem utility.
- **`PC-09`** (Creator Prompt & Art-Direction Assistant) — independent web/prompt tool usable outside any agent console or game engine.
- **`PC-11`** (Narrated Playtest Feedback Reporter) — independent companion tool usable with ordinary screen/issue workflows.
- **`PC-15`** (AI Video Storyboard, Reference & Finishing Suite) — independent non-game media-production workflow (only `OPP-1401` touches `PC-06`).
- Standalone Part F candidates (`OPP-1702`, `OPP-704`, `OPP-903`, `OPP-702`) — independent point utilities if ever pursued.

### D4. Shared Underlying Capabilities (Conceptual Primitives Only — Not Shared Code Mandate)

| Shared Primitive | Appears Across | Caution |
|---|---|---|
| **Pre-action confirmation / dry-run gate** | `PC-01` (target lock), `PC-06` (cost gate), `PC-07` (`OPP-1701` cleanup), `PC-14` (upload/preflight) | Similar *UX pattern* ("confirm before irreversible action"), **different** risk/API/undo semantics — do not force into one universal framework. |
| **Content hashing & snapshot metadata** | `PC-14` (`OPP-904`), `PC-13` (`OP-007`), `PC-10` (`OPP-05`), `PC-05` (`OPP-1105`) | Hash manifests differ across binary 3D files, `.rbxl` places, and text context graphs. |
| **Structured JSON / Markdown spec export** | `PC-08`, `PC-09`, `PC-11`, `PC-15` | Same *artifact format*, completely different schemas and downstream consumers. |
| **Speech/transcript input handling** | `PC-09` (`OPP-804`/`OPP-1202`), `PC-08` (`OPP-1604`), `PC-11` (`OPP-401`/`OPP-1204`) | Same *input modality*, distinct accuracy needs (phonetic alias vs. dependency extraction vs. frame-aligned bug capture). |
| **Session/project identity** | `PC-01`, `PC-03`, `PC-04`, `PC-05`, `PC-10` | Shared naming convention could reduce friction across `I-1`/`I-2`/`I-3`, if clients expose stable IDs. |

### D5. Concepts and Domains That **Must Stay Separate**

| Must Stay Separate | Reason |
|---|---|
| `PC-06` (AI spend / credits) **vs.** `PC-07` (local CPU/RAM/disk) | Unlike measurement units, data sources, APIs, and failure modes; combining them invites false causal links and bogus "unified totals" (Phase 4B Concept F). |
| `PC-01` (setup preflight) **vs.** `PC-02` (delegated-code security) | Read-only ergonomics vs. adversarial threat modeling, injection risk, and capability sandboxing. |
| `PC-03` (read-only observability) **vs.** `PC-04` (mutating coordination/locks) | Read-only dashboards are lower risk and client-portable; write leases/routing/task buses require interception and recovery semantics. |
| `PC-05` `OP-001` (prompt aliases) **vs.** `PC-09` `OPP-804` (STT phonetic aliases) | Reusable shorthand definitions vs. speech-to-text transcription error correction (`R-01`). |
| `PC-06` (spend gates) **vs.** Part F `OPP-1501` (concurrency/rate caps) | Billing/credit layer vs. API rate-limit/queue layer (`R-06`). |
| `PC-07` (host resources) **vs.** Part F `OPP-1702`, `OPP-1603`, `OPP-703` (in-engine profilers) | OS process/disk layer vs. GPU draw calls, render-target captures, and network packet replication (`R-02`). |
| `PC-02` (code/prompt safety) **vs.** Part F `OPP-702` (streamer screen privacy) | Command/supply-chain safety vs. live-broadcast PII masking (`R-04`). |
| `PC-09` (prompt translation) **vs.** Part F `OPP-1303` (IP/DMCA de-branding) | Art vocabulary & syntax vs. legal/rights review and asset substitution. |
| `PC-08` (spatial design & briefs) **vs.** Part F `F-05` (`OPP-204`, `OPP-1005` economy math) | Geometry/scope specs vs. numerical economy/progression tables; no shared data model. |
| `PC-15` (AI video finishing) **vs.** `PC-10` / Part F audio items (`OP-004`, `OPP-903`, `OPP-1503`, `OPP-1304`) | Media post-production vs. game runtime QA, OS alert chimes, and soundboard audition (`R-03`). |
| `PC-13` (human visual review) **vs.** `PC-14` (automated deterministic asset gates) | Subjective A/B/cohesion/gallery review vs. headless geometry/hash/rig checks. |
| `PC-14` (per-asset pre-import checks) **vs.** `PC-12` (whole-scene geometry/biome checks) | Individual file sanity vs. assembled world/scene relationships (plus Roblox vs. Blender/UE5 split). |

### D6. Parent / Component Relationships Summary

- **Parent concept → separable internal components:** `PC-01` (`PC-01.1`–`01.4`), `PC-02` (`PC-02.1`–`02.2`), `PC-03` (`PC-03.1`–`03.4`), `PC-04` (`PC-04.1`–`04.4`), `PC-05` (`PC-05.1`–`05.5`), `PC-06` (`PC-06.1`–`06.3`), `PC-07` (`PC-07.1`–`07.3`), `PC-08` (`PC-08.1`–`08.3`), `PC-09` (`PC-09.1`–`09.3`), `PC-10` (`PC-10.1`–`10.4`), `PC-11` (`PC-11.1`–`11.2`), `PC-12` (`PC-12.1`–`12.2`), `PC-13` (`PC-13.1`–`13.4`), `PC-14` (`PC-14.1`–`14.4`), `PC-15` (`PC-15.1`–`15.3`).
- **Optional higher-level parents (not commitments):** `I-1` (`PC-03` + `PC-04` + `PC-05`), `I-2` (`PC-01` + `PC-02`), `I-3` (`PC-10` + `PC-11` + `PC-12`), `I-4` (`PC-13` + `PC-14`).

---

## Part E — Reconciliation with the Eight Phase 3 Directions (A–H)

| Phase 3 Direction | Decision | Phase 5B Mapping | Justification |
|---|---|---|---|
| **A — Agent Workspace Operations Console** | **Split into 3 distinct concepts** (+ optional integration `I-1`) | `PC-03` (observability), `PC-04` (routing/coordination + `F-10` guards), `PC-05` (context handoff/memory + optional `OPP-1201`) | Phase 3 lumped read-only visibility, mutating coordination/locks, cross-provider buses, and durable memory under one console. Splitting preserves distinct permissions, state models, and failure boundaries (Phase 4B Concept A caution). `I-1` retains the optional console view. |
| **B — Project Setup and Safe Execution Assistant** | **Split into 2 concepts + 1 deferral + 1 re-route** (+ optional integration `I-2`) | `PC-01` (6 preflight checks), `PC-02` (`OPP-602`, `OPP-1106`), `OPP-1004` → Part F (`F-D1`), `OP-003` → `PC-14` | Setup diagnostics (`PC-01`) and security/prompt-injection guards (`PC-02`) carry distinct risk models and must not merge silently. `OPP-1004` is UE5 build/crash/firewall runtime recovery, not preflight. `OP-003` belongs with asset-pipeline staging (`PC-14`), not coding-agent setup. |
| **C — Game Design Brief and Spatial Authoring Workspace** | **Narrow & retain modular + split terminology + defer economy** | `PC-08` (`OPP-04`, `OPP-07` core + optional `N/A` `OPP-502`, `OPP-1604`, `OPP-1705`); `OPP-1104`/`OPP-1202` → `PC-09`; `F-05` (`OPP-204`, `OPP-1005`) → Part F (`F-D3`) | Anchored cleanly on `OPP-04`/`OPP-07` spatial planning; Phase 3 itself warned map canvas, economy simulation, and long-prompt parsing lack a shared data model. Terminology translation forms a stronger standalone concept in `PC-09`; economy sheets are deferred pending evidence. |
| **D — Playtest Feedback and QA Workbench** | **Split into 3 concepts + defer lighting & isolated analyzers + re-route asset checks** | `PC-10` (9 session-control/QA modules), `PC-11` (`OPP-1204`, `OPP-401`), `PC-12` (`OPP-09`, `OPP-1302`, `OPP-304`); `C-10` (`OPP-205`, `OPP-1504`, `OPP-1304`) → Part F (`F-D4`); `OPP-902`/`OPP-1103` → `PC-14`; `OPP-703`/`OPP-1601`/`OPP-1603`/`OPP-1702`/`OPP-704` → Part F | Phase 3's 22-record umbrella mixed engine-coupled runtime control, engine-agnostic capture, static scene linting, per-asset validators, lighting, profiling, mocap, and UI standards. Splitting yields three coherent, modular concepts (`PC-10`–`PC-12`) while refusing to bundle unrelated analyzers (Phase 4B Concept D warning). |
| **E — Asset Lifecycle and Review Pipeline** | **Split into 2 concepts + defer upstream sourcing + cross-link context/scene** (+ optional integration `I-4`) | `PC-13` (`OPP-801`, `OPP-1704`, `OPP-603`, `OP-007`, `OPP-1206`); `PC-14` (`OPP-904`, `OP-003`, `OPP-902`, `OPP-1103`, `OPP-403`, `OPP-1502`); `OPP-11`, `OPP-203` → Part F (`F-D5`); `OPP-1105` → `PC-05`; `OPP-1302` → `PC-12` | Separates subjective human visual review/versioning (`PC-13`) from deterministic CLI/file/upload/rig checks (`PC-14`), avoiding a monolith across tools lacking a shared asset schema. Upstream marketplace curation (`OPP-11`) and 3D-generator API brokerage (`OPP-203`) are deferred; `OPP-1105` belongs to context management and `OPP-1302` to whole-scene QA. |
| **F — Provider Spend and Local Resource Observability** | **Split into 2 completely separate concepts + re-route misfit records + defer distinct layers** | `PC-06` (`OPP-02`, `OPP-1703`, `OPP-1401`); `PC-07` (`OPP-601`, `OPP-1602`, `OPP-1701`); `OPP-801` → `PC-13`; `OPP-1402` → `PC-15`; `OPP-1501`, `OPP-1702`, `OPP-1603`, `OPP-703` → Part F | Directly enforces Phase 4B Concept F's rule: provider spend/credits and local CPU/RAM/disk are unlike domains and must **not** combine. `OPP-801` is visual comparison (not spend telemetry) and `OPP-1402` is video storyboarding. Rate caps, draw calls, capture cost, and network packets stay isolated/deferred. |
| **G — AI Video Creation and Finishing Workflow** | **Retain as separate modular workflow concept** | `PC-15` (`OPP-1402`, `OPP-1403`, `OPP-1404`); cross-link `OPP-1401` (primary in `PC-06`) | Narrative coherence supports keeping the workflow grouped as a modular suite, while relocating `OPP-1401`'s async spend/cancel gate to `PC-06` (primary) and flagging single-stream `LOW`-confidence provenance and `OPP-1404`'s composite split. |
| **H — Live-Stream Creator Companion** | **Defer / dissolve as a product concept** | `F-04` (`OPP-12`, `OP-005`) → Part F (`F-D2`); `OPP-702`, `OPP-903`, `OPP-1503`, `OP-006` → Part F; `OPP-602`, `OPP-1106` → `PC-02`; `OPP-804` → `PC-09` (optional STT module) | No common task owner, data model, risk model, or failure lifecycle binds chat triage, privacy redaction, chime loudness, soundboards, PR sandboxing, and permission policies (Phase 4B Concept H finding). Dissolving prevents inventing a forced "streamer mega-companion" while preserving every individual record. |

---

## Part F — Unassigned and Deferred Opportunities (21 Records)

No isolated, composite-unsplit, cross-domain, or evidence-insufficient opportunity was forced into `PC-01`–`PC-15` for coverage. **Deferral is NOT rejection or deletion** — all 21 records keep their canonical IDs, Phase 4B ratings, and `DISCOVERED / UNVALIDATED` status.

### F-I1. Isolated Single-Record Standalone Candidates (4 Records — Evaluate Individually, Not Grouped)

| ID | Title | Phase 4B (Score / Band / Confidence) | Why Unassigned from Product Groups | Phase 5C Handling Note |
|---|---|---|---|---|
| [`OPP-1702`](opportunities/discovered/OPP-1702-ue5-draw-call-performance-target-auditor.md) | UE5 Draw-Call & Performance Target Auditor | `61 / Medium / MEDIUM` | Rendering draw-call diagnosis (`stat unit` / RenderDoc) is a distinct measurement/remedy layer from host resources (`PC-07`) and scene geometry QA (`PC-12`); Phase 5A isolated (`R-02`). | Standalone single-record candidate; evaluate alongside `PC-01`–`PC-15` in Phase 5C using existing Phase 4B ratings (`61 / Medium / MEDIUM`). Caveat: draw-call attribution and overlap with existing UE5/RenderDoc tools have not been checked in current research. |
| [`OPP-704`](opportunities/discovered/OPP-704-roblox-mobile-first-ui-standards.md) | Roblox mobile-first UI standards pack | `54 / Medium / LOW` | Design-standards/usability pack (`ProximityPrompt`, safe areas), not a UI-state visibility linter (`PC-10` `OPP-402`, `R-05`); Phase 5A isolated. | Standalone single-record candidate; evaluate alongside `PC-01`–`PC-15` in Phase 5C using existing Phase 4B ratings (`54 / Medium / LOW`). Caveat: overlap with official Roblox UI guidelines has not been checked in current research. |
| [`OPP-903`](opportunities/discovered/OPP-903-normalized-custom-chime-generator.md) | Normalized Custom Chime Generator & Per-Channel Audio Spec | `54 / Medium / LOW` | Desktop-app alert-chime normalization is unrelated to game-audio QA, soundboards, or anime post-mix (`R-03`); Phase 5A isolated. | Standalone single-record candidate; evaluate alongside `PC-01`–`PC-15` in Phase 5C using existing Phase 4B ratings (`54 / Medium / LOW`). Caveat: overlap with existing OS/app per-channel volume controls has not been checked in current research. |
| [`OPP-702`](opportunities/discovered/OPP-702-streamer-privacy-curtain.md) | Streamer privacy curtain for sensitive windows | `46 / Low / LOW` | Live-broadcast PII masking is a separate risk surface from delegated-code security (`PC-02`, `R-04`); Phase 5A isolated. | Standalone single-record candidate; evaluate alongside `PC-01`–`PC-15` in Phase 5C using existing Phase 4B ratings (`46 / Low / LOW`). Caveat: overlap with existing OBS window-capture/filter workflows has not been checked in current research. |

### F-I2. Isolated Niche, Low-Evidence, or `N/A` Candidates (5 Records — Deferred)

| ID | Title | Phase 4B (Score / Band / Confidence) | Why Deferred |
|---|---|---|---|
| [`OPP-703`](opportunities/discovered/OPP-703-roblox-network-replication-profiler.md) | Roblox network replication and animation profiler | `41 / Low / LOW` | Network packets/s diagnostics differ in layer, engine, and remedy from `PC-07` and `PC-12` (`R-02`); single unverified diagnostic claim (`58.9`→`10.9` pkt/s). |
| [`OPP-1601`](opportunities/discovered/OPP-1601-markerless-webcam-hand-mocap.md) | Markerless webcam hand-motion capture | `41 / Low / LOW` | Unique webcam-capture/export workflow with no functional counterpart (`R-13`); quality, mirroring, and existing-tool gaps untested. |
| [`OPP-1603`](opportunities/discovered/OPP-1603-cctv-capture-performance-profiler.md) | CCTV capture performance profiler | `41 / Low / LOW` | Speculative `SceneCapture2D`/`RenderTarget` mechanism with no profiler telemetry; isolated technical surface (`R-02`). |
| [`OPP-1501`](opportunities/discovered/OPP-1501-api-concurrency-session-cap-batcher.md) | API concurrency and session-cap batcher | `N/A / Needs further evidence / INSUFFICIENT` | Provider rate-limit/concurrency layer distinct from spend visibility (`PC-06`, `R-06`); cap type and missing outputs unestablished. |
| [`OPP-1503`](opportunities/discovered/OPP-1503-audio-soundboard-variant-picker.md) | Audio soundboard variant picker | `N/A / Needs further evidence / INSUFFICIENT` | In-game sound-take audition panel with no counterpart (`R-03`); prototype observed without demonstrated failure or rebuild burden. |

### F-I3. Isolated Unsplit Composite (1 Record — Deferred, Unsplit Composite)

| ID | Title | Phase 4B (Score / Band / Confidence) | Why Deferred |
|---|---|---|---|
| [`OP-006`](opportunities/discovered/OP-006-community-pr-preview-sandbox-and-provider-capability-matrix.md) | Community PR preview sandbox & provider capability matrix | `N/A / Needs further evidence / INSUFFICIENT` | Bundles two unrelated, unobserved `INFERRED` problems pointing toward different domains (`PC-02` safety vs. provider GPU reference, `R-14`). Caveat: composite scope remains unsplit and provider cloud-VM GPU documentation has not been checked in current research. |

### F-D1 through F-D6. Deferred from Phase 5A Multi-Record Clusters (11 Records — Not Forced into Weak Fits)

| Group | ID | Title | Phase 5A Origin | Phase 4B (Score / Band / Confidence) | Specific Reason for Deferral |
|---|---|---|---|---|---|
| **F-D1** | [`OPP-1004`](opportunities/discovered/OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) | UE5 build, auto-import & crash-recovery wrapper | `C-02` | `48 / Low / LOW` | Engine-specific runtime build/crash recovery (`Saved/Crashes`), manual asset-reimport prompt, UE5 `r.Substrate`/`r.MegaLights` settings toast, and Windows Defender Firewall popup (`OBS-1306`) — 4+ bundled concerns sitting outside `PC-01`'s pre-run preflight boundary. Retained here as an unsplit composite caveat (not a prerequisite for a separate validation phase). |
| **F-D2** | [`OPP-12`](opportunities/discovered/OPP-12-stream-chat-suggestion-filter.md) | Stream chat technical-suggestion filtering | `F-04` | `N/A / Needs further evidence / INSUFFICIENT` | Weakest multi-member cluster in Phase 5A: neither record establishes a consequential problem, failure, or gap over existing chat/moderation tools. Do not form a concept on two `N/A` records. |
| **F-D2** | [`OP-005`](opportunities/discovered/OP-005-viewer-suggestion-intake-triage.md) | Viewer suggestion intake & triage | `F-04` | `N/A / Needs further evidence / INSUFFICIENT` | Same as above: manual `"heckler alert"` convention worked without demonstrated failure or delay. |
| **F-D3** | [`OPP-204`](opportunities/discovered/OPP-204-game-economy-wave-balance.md) | Game-economy and wave-balance modeling | `F-05` | `N/A / Needs further evidence / INSUFFICIENT` | Tabular/mathematical economy modeling lacks a shared data model with `PC-08` spatial authoring; `INFERRED` with no failed design outcome or spreadsheet comparison. Cross-linked as optional future worksheet from `PC-08`. |
| **F-D3** | [`OPP-1005`](opportunities/discovered/OPP-1005-game-economy-progression-simulator.md) | Game economy & progression curve simulator | `F-05` | `49 / Low / LOW` | Single remark about an earlier game's upgrade math; paired with `N/A` `OPP-204`, insufficient to form a standalone product concept yet. (Register retains conservative related-only link.) |
| **F-D4** | [`OPP-205`](opportunities/discovered/OPP-205-lighting-atmosphere-presets.md) | Roblox lighting and atmosphere presets | `C-10` | `48 / Low / LOW` | Cross-engine, all-`LOW`-confidence tentative cluster (`C-10`): Roblox preset pack (`OPP-205`) vs. unverified global-vs-zone diff guard (`OPP-1504`) vs. UE5 audio-foley/lighting test corridor (`OPP-1304`, composite). Mechanisms do not justify a standalone product concept yet. |
| **F-D4** | [`OPP-1504`](opportunities/discovered/OPP-1504-global-zone-lighting-scope-guard.md) | Global versus zone lighting scope guard | `C-10` | `46 / Low / LOW` | Same as above; causal chain unverified (`00:29:35` outside header); originally isolated in Phase 3. Cross-link to `PC-12`. |
| **F-D4** | [`OPP-1304`](opportunities/discovered/OPP-1304-ue5-audio-foley-lighting-test-strip-template.md) | UE5 audio foley & lighting test-strip template | `C-10` | `51 / Medium / LOW` | Same as above; **composite** bundling an audio foley corridor (`R-03`) and a lighting gallery; cross-linked to `PC-10` (`OPP-1203`) with its composite scope retained as a caveat. |
| **F-D5** | [`OPP-11`](opportunities/discovered/OPP-11-3d-asset-catalog.md) | 3D asset discovery and curation | `C-06` | `46 / Low / LOW` | Upstream marketplace/local-pack catalog & licensing domain — distinct from `PC-13` visual review and `PC-14` deterministic file checks; Roblox MCP already exposes `search_asset` / `insert_asset` (unassessed for gaps). |
| **F-D5** | [`OPP-203`](opportunities/discovered/OPP-203-image-to-3d-asset-bridge.md) | Image/catalog reference to 3D asset workflow | `C-06` | `44 / Low / LOW` | External 3D-generation API brokerage (Meshy/Tripo; High complexity, licensing/cost/API risk) — distinct upstream sourcing stage from `PC-13`/`PC-14`. Cross-reference `OBS-602` remains mapping-only. |
| **F-D6** | [`OPP-1303`](opportunities/discovered/OPP-1303-game-asset-de-branding-palette-shift-audit-tool.md) | Game asset de-branding & palette-shift audit tool | `C-12` | `41 / Low / LOW` | IP/DMCA legal compliance, logo/texture recognition, and character renaming — a **legal/rights risk surface**, not prompt translation (`PC-09`). Single *Severance* anecdote with unresolved `Annex` discrepancy and no legal review. |

*(Part F check: 4 + 5 + 1 + 1 + 2 + 2 + 3 + 2 + 1 = **21 records**; `66` in `PC-01`–`PC-15` + `21` in Part F = **87 total**.)*

---

## Part G — Phase 5B Findings

### G1. Structural Counts

| Metric | Count | Detail |
|---|---|---|
| Canonical opportunities accounted for | **87** | 100% single primary placement (`66` in `PC-01`–`PC-15` + `21` in Part F); zero missing, zero duplicated primary roles, zero altered IDs or statuses. |
| Proposed product concepts (`PC-01`–`PC-15`) | **15** | **10** standalone product concepts (`PC-01`, `PC-02`, `PC-03`, `PC-05`, `PC-06`, `PC-07`, `PC-09`, `PC-11`, `PC-13`, `PC-14`); **1** component-based engine-split concept (`PC-12`); **4** potential integrated products / modular suites (`PC-04`, `PC-08`, `PC-10`, `PC-15`). |
| Named internal separable components (`PC-xx.y`) | **50** | Distinct modular capabilities inside `PC-01`–`PC-15` (4+2+4+4+5+3+3+3+3+4+2+2+4+4+3 = 50). |
| Optional cross-concept integration hypotheses (`I-1`–`I-4`) | **4** | Non-mandatory higher-level groupings (narrowed Phase 3 A, B, D, E). |
| Core primary vs. supporting primary-here in `PC-01`–`PC-15` | **50 / 16** | `50` core primary anchors + `16` supporting/optional/`N/A`/composite primary-here members = `66`. |
| Unassigned / deferred opportunities (Part F) | **21** | `4` isolated standalone candidates + `5` isolated niche/`N/A` + `1` isolated composite + `11` deferred from Phase 5A clusters (`C-02`, `F-04`, `F-05`, `C-10`, `C-06`, `C-12`). |
| `N/A / Needs further evidence / INSUFFICIENT` distribution | **14** | `8` placed explicitly as supporting/optional inside concepts (`PC-03`: 1, `PC-05`: 1, `PC-08`: 3, `PC-13`: 1, `PC-14`: 2) + `6` deferred in Part F (`OP-006`, `OPP-1501`, `OPP-1503`, `OPP-12`, `OP-005`, `OPP-204`). |
| Phase 4B `High`-band record locations *(context only)* | **3** | `OPP-1003` (`69`) & `OPP-1101` (`69`) in `PC-01`; `OPP-601` (`68`) in `PC-07`. *(Factual distribution only — **not** a concept ranking.)* |
| Phase 5A items dispositioned | **All** | `2` `S` clusters, `12` `F` clusters, `11` `C` clusters, `2` `H` hypotheses, `10` isolated records, `14` `R` entries. |
| Phase 3 directions reconciled | **8 of 8** | A–H individually reconciled with explicit split/narrow/retain/dissolve decisions. |

### G2. Key Distinctions Established

1. **Coherent, narrower concepts replaced broad Phase 3 umbrellas.** Concepts A, B, D, E, and F each mixed incompatible trust boundaries, engines, runtimes, or data types. Splitting them exposed sharper standalone candidates (e.g., `PC-01` vs. `PC-02`, `PC-03` vs. `PC-04` vs. `PC-05`, `PC-06` vs. `PC-07`, `PC-10` vs. `PC-11` vs. `PC-12`, `PC-13` vs. `PC-14`).
2. **Evidence-backed refusal to invent weak concepts.** Dissolving Phase 3 Concept H and deferring `F-04`, `F-05`, `C-10`, `OPP-1004`, `OPP-11`/`OPP-203`, `OPP-1303`, and all 10 isolated records avoided turning speculative or legally/technically mismatched ideas into inflated product proposals.
3. **High-scoring isolated records were preserved visibly.** `OPP-1702` (`61 / Medium / MEDIUM`), `OPP-704` (`54 / Medium / LOW`), `OPP-903` (`54 / Medium / LOW`), and `OPP-702` (`46 / Low / LOW`) remain explicitly flagged as standalone single-record candidates in Part F (`F-I1`) rather than being buried or forced into ill-fitting groups.
4. **Evidence strength differs sharply inside concepts (without averaging).** For example, `PC-01` contains six `MEDIUM`-confidence scored records including two `High`-band entries (`OPP-1003`, `OPP-1101`), while `PC-14` rests solely on `LOW` and `INSUFFICIENT` records and `PC-15` comes entirely from a single video (`STREAM-010` Video 14, all `LOW`). `PC-08`'s two `MEDIUM`-confidence anchors (`OPP-04`, `OPP-07`) sit alongside three `N/A` optional modules. Those differences are **qualitative context** for Phase 5C — not concept scores.

### G3. Considerations for Phase 5C (Inputs Only — No Prioritisation Performed)

Phase 5C is **Product Prioritisation**, not validation. When authorized, it will prioritise the proposed product concepts using the **existing Phase 4B opportunity scores, priority bands, confidence labels, and supporting Phase 5B product-group analysis** — without creating new weighted product scores or averaging opportunity scores into invented group scores, and without requiring new market research, source verification, technical validation, user studies, or existing-alternative investigations beforehand. Existing evidence limitations are carried forward transparently as caveats and do not automatically disqualify any product concept; original opportunity lifecycle statuses (`DISCOVERED / UNVALIDATED`) remain unchanged.

Phase 5C may consider:
- Explicit qualitative criteria for comparing **multi-opportunity concepts (`PC-01`–`PC-15`)** alongside **standalone single-record candidates (`F-I1`, e.g., `OPP-1702`, `OPP-704`, `OPP-903`, `OPP-702`)** without double-counting concept size or same-creator repetition.
- How to note **duplicate-risk pairs (`S-01`, `S-02`)** and **internal composite splits** transparently during prioritisation so duplicate risk is not double-counted.
- Whether `PC-10`, `PC-12`, and `PC-14` should be evaluated per **engine track** (Roblox vs. UE5/Blender) rather than as cross-engine concepts.
- Whether any optional integration (`I-1`–`I-4`) adds genuine user value beyond its constituent standalone concepts.

---

## Part H — Phase 5C Readiness Assessment

**Assessment: READY FOR PROJECT DIRECTOR REVIEW AND SUBSEQUENT PHASE 5C PRODUCT PRIORITISATION AUTHORISATION (no separate validation phase required; existing evidence caveats are documented transparently below).**

### Readiness Checklist

- [x] Every Phase 5A cluster (`S-01`–`S-02`, `F-01`–`F-12`, `C-01`–`C-07`, `C-09`–`C-12`), hypothesis (`H-01`–`H-02`), isolated opportunity (10), and related-only entry (`R-01`–`R-14`) is explicitly accounted for.
- [x] All 87 canonical IDs are preserved unchanged, each with exactly one primary placement (`PC-01`–`PC-15` or Part F), and no canonical record, score, band, confidence label, or status (`DISCOVERED / UNVALIDATED`) was modified.
- [x] All 8 Phase 3 directions (A–H) are reconciled with explicit split/narrow/retain/dissolve decisions.
- [x] No weighted concept score, averaged score, ranking formula, or Phase 5C prioritisation was created.
- [x] No optional integration is presented as a mandatory architecture decision.
- [x] All upstream discrepancies, composite records, and mapping conflicts are preserved transparently.

### Carried-Forward Evidence Limitations (Caveats Only — Not Selection Gates)

The limitations below document the current research base transparently for Phase 5C **Product Prioritisation**. They are **caveats only — not mandatory validation tasks, prerequisites, or selection gates**. An unresolved limitation does not automatically disqualify a product concept. No new market research, source verification, technical validation, user studies, or existing-alternative scans are required prior to Phase 5C, and no original opportunity lifecycle status (`DISCOVERED / UNVALIDATED`) is changed.

1. **Report-only, single-creator evidence base:** every underlying observation derives from archived Gemini reports over one creator's stream series (`STREAM-001`–`STREAM-013`), and all records remain `DISCOVERED / UNVALIDATED`. Retained as a provenance caveat only — no separate validation phase is required prior to Phase 5C prioritisation.
2. **Evidence-coverage gaps:** 14 records remain `N/A / Needs further evidence / INSUFFICIENT`, and 47 of the 73 scored records carry `LOW` confidence (`0 HIGH`). These existing Phase 4B labels provide transparent context during prioritisation and are not selection prerequisites or automatic disqualifiers.
3. **Composite records:** `OP-003`, `OP-006`, `OPP-05`, `OPP-303`, `OPP-304`, `OPP-804`, `OPP-1001`, `OPP-1002`, `OPP-1004`, `OPP-1103`, `OPP-1304`, and `OPP-1404` (plus bundled proposals in `OPP-1201`, `OPP-701`, and `OPP-02`/`OBS-504`) bundle distinct sub-problems inside single canonical IDs. Noted as a scope caveat for Phase 5C; no separate validation exercise is required prior to prioritisation.
4. **Unresolved duplicate-risk & mapping conflicts:** `S-01` (`OPP-08`/`OPP-404`), `S-02` (`OPP-1104`/`OPP-1202`), `OBS-1102` (`OPP-701` vs. `OPP-1002`), `OBS-1309` (`OP-007` vs. `OPP-1201`/`OPP-1205`), `OBS-1310` (`OPP-902` vs. `OPP-1103`), `STREAM-004 #4:48:15` (`OPP-301` vs. `OBS-401`/`OBS-407`), and `OBS-1703`/`OPP-1703` distinction remain open caveats — noted so Phase 5C can avoid double-counting, not as selection gates.
5. **Reconstructed Phase 2 provenance:** [`evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) remains a documentary reconstruction, not the original Phase 2 file. Retained as a provenance caveat only.
6. **Existing-alternatives coverage:** current research does not include a comprehensive market, open-source, or current-version vendor documentation scan across all 15 concepts; conceptual coherence alone does not establish product novelty or technical feasibility. Retained as a caveat only — not a mandatory research or verification task before Phase 5C prioritisation.

---

*Phase 5B complete. This artifact forms conceptual product groups only: it does not prioritise, rank, validate, select, or approve any product, nor authorize Phase 5C or any implementation. When authorized, Phase 5C proceeds directly to Product Prioritisation using the existing Phase 4B ratings and Phase 5B analysis — with no separate validation phase. Awaiting Project Director review.*
