# Phase 5A — Complete Opportunity Clustering Analysis

**Status:** Analytical clustering only. No opportunity is merged, renamed, deleted, rescored, re-banded, re-validated, or selected for development. Every canonical record remains `DISCOVERED / UNVALIDATED` with its Phase 4B score, priority band, and confidence unchanged. This artifact does not select products, approve development, or recommend implementation.

## Part A — Methodology and source limitations

### A1. Preflight

- **Branch:** `arena/1a7031dd-xqc-tool-discovery` (Arena-assigned; used for all work).
- **PR #18 (Phase 4B ranking):** `MERGED` into `main` (GitHub reports merged 2026-12-21 06:06:28 UTC): [PR #18](https://github.com/elizatowinston-dev/xqc-tool-discovery/pull/18).
- **Base check:** fetched `origin/main`; the working branch head and fetched `origin/main` are both `10bbec47560310dcb35b8fd3090f86c3c97fa9d2`, the PR #18 merge commit. The Phase 4B artifact is present on `main` at that commit.
- **Required source artifacts present:** [Phase 4B ranking](phase-4b-opportunity-ranking.md), [Phase 4A approved framework](opportunity-ranking-framework.md), [Phase 3 cross-stream analysis](cross-stream-opportunity-analysis.md), [reconstructed Phase 2 evidence inventory](evidence-reconciliation-inventory-reconstructed.md), and the [canonical opportunity register](opportunities/opportunity-register.md).
- **Canonical set:** exactly 87 Markdown records in `research/opportunities/discovered/`, matching the register's stated 87 canonical records. The register additionally references three non-canonical source IDs (`OPP-503`, `OPP-604`, `OPP-1102`) that are mappings/carry-forwards, not records; they are not treated as opportunities here.

### A2. Review method

All 87 canonical records were read beyond their titles: problem description, proposed solution, reported workflow and evidence timestamps, stream attribution, related-opportunity references, evidence limitations and outstanding questions, and existing Phase 4B score/band/confidence (from the Phase 4B Part A5 reconciliation table and Part B entries). The following were also consulted:

- [research/phase-4b-opportunity-ranking.md](phase-4b-opportunity-ranking.md) — scores, bands, confidence, per-ID audit dispositions (context only).
- [research/cross-stream-opportunity-analysis.md](cross-stream-opportunity-analysis.md) — Phase 3 thematic index (Part 2), recurring-problem analysis (Part 3), relationship matrix (Part 4), solution concepts (Part 5), and isolated list (Part 7).
- [research/evidence-reconciliation-inventory-reconstructed.md](evidence-reconciliation-inventory-reconstructed.md) — record-level locators and relationship annotations.
- [research/opportunities/opportunity-register.md](opportunities/opportunity-register.md) — canonical status, composite/duplicate flags, and recorded related-only links.
- Where a relationship was ambiguous, the relevant record's own "related opportunity" and "outstanding research questions" sections were used in preference to any summary annotation.

Phase 3 relationship annotations were treated as leads for comparison, not as findings: a Phase 3 "related" or "conceptual group" label was never sufficient on its own to place two records in one cluster, and Phase 3's own guardrails (Part 1: hypotheses, not validation; not a merge plan) are retained. Where this analysis differs from Phase 3's isolated list or relationship matrix, the difference is stated explicitly in Parts F and G.

### A3. Clustering definitions used

| Category | Definition applied here |
|---|---|
| **A. SAME IDEA** | Two or more opportunities describe essentially the same underlying capability or product function, even where wording, context, or specific inputs/outputs differ. |
| **B. FUNCTIONAL OVERLAP** | Distinct functions that share substantial functionality, technical responsibilities, or workflow components. |
| **C. COMPLEMENTARY** | Different tasks that could logically work together as modules or features within a broader product, while remaining individually useful. |
| **D. RELATED ONLY** | Shared general subject or theme without enough functional similarity to treat as one product cluster. |
| **ISOLATED** | No meaningful same-idea, functional-overlap, or complementary counterpart in the canonical set. |

A **product-family hypothesis** (labelled `H-xx`) is a cross-linked grouping whose anchor record is primarily assigned to it while every other participant keeps its single primary assignment elsewhere. It is recorded for later evaluation, is not a cluster, and is not counted in the cluster totals.

Additional rules applied: every canonical ID is preserved and appears exactly once in the Part B primary inventory; membership in a multi-record cluster is never evidence of duplication; appearing in the same stream or the same Phase 3 theme is never sufficient for grouping; shared domain is distinguished from shared functionality, and shared functionality from shared underlying problem; uncertain relationships are labelled uncertain; no functionality was invented beyond what the records state; repeated reports from the same creator are never treated as independent-user corroboration.

### A4. Source limitations

- **Evidence base:** all records derive from archived Gemini reports over one creator's stream series. Nothing was independently verified: no footage, transcript, billing record, telemetry, or implementation was examined for this clustering. Cluster membership does not upgrade any record's evidence, score, band, confidence, or lifecycle status.
- **Reconstructed inventory:** [evidence-reconciliation-inventory-reconstructed.md](evidence-reconciliation-inventory-reconstructed.md) is a controlled documentary **reconstruction**, not the recovered original Phase 2 evidence-reconciliation inventory. Its locator checks establish that a referenced OBS heading exists in an archive; they do not verify the underlying event. Its relationship/pair counts are documentary-reference audits only, and are not duplicate findings or corroboration.
- **Composite records:** several canonical records bundle multiple sub-problems (e.g., `OP-003`, `OP-005`-era composites, `OPP-05`, `OPP-303`, `OPP-304`, `OPP-1001`, `OPP-1002`, `OPP-1004`, `OPP-1103`, `OPP-1404`, `OP-006`). Clustering operates at record level; a record-level assignment may mask internal splits that validation would need to separate.
- **Unresolved mapping conflicts** documented in the repository (e.g., `OBS-1309`, `OBS-1310`, `OBS-1102`, `OBS-1309`/`OP-007`, carry-forward citations) remain unresolved and were not used to strengthen any cluster.
- **Scores:** Phase 4B scores/bands/confidence appear only as side-by-side context. No group score was invented, no member scores were averaged or modified, no bands, confidence labels, or lifecycle statuses were changed.

## Part B — Complete opportunity coverage

Every canonical ID appears exactly once. **Phase 4B** column: score / band / confidence (all records `DISCOVERED / UNVALIDATED`). **Primary** = primary cluster assignment (or `H-01`/`H-02` for a product-family hypothesis anchor, or `—` for isolated). **Rel.** = relationship classification of that primary assignment (SAME IDEA / FUNCTIONAL OVERLAP / COMPLEMENTARY / FAMILY HYPOTHESIS / ISOLATED). **Secondary** = additional cluster relationships where applicable.

| ID | Title | Phase 4B (score / band / confidence) | Primary | Rel. | Secondary | Assignment rationale (brief) |
|---|---|---|---|---|---|---|
| `OP-001` | Portable cross-session prompt aliases | 52 / Medium / MEDIUM | C-01 | COMPLEMENTARY | — | Alias bundle persists reusable shorthand across sessions; complements reset/launcher/correction-memory modules. Related-only to `OPP-804` (STT correction ≠ shorthand reuse). |
| `OP-002` | Studio Play Mode human/agent handoff | 46 / Low / LOW | F-09 | FUNCTIONAL OVERLAP | C-05 | Shares the human/agent Play-mode contention workflow with `OPP-202` (ownership banner vs edit staging). |
| `OP-003` | Roblox asset upload preflight and staging | 54 / Medium / LOW | F-07 | FUNCTIONAL OVERLAP | C-06 | Pre-upload normalization/validation (scale, geometry checks) overlaps `OPP-403`'s pre-export normalization; stage differs (upload vs Blender export) — uncertain. |
| `OP-004` | Post-playtest audio & pause-state QA checklist | 54 / Medium / MEDIUM | C-05 | COMPLEMENTARY | — | Post-test checklist is a QA module of a playtest workbench; distinct from feedback capture (F-03). |
| `OP-005` | Viewer suggestion intake & triage | N/A / Needs further evidence / INSUFFICIENT | F-04 | FUNCTIONAL OVERLAP | — | Intake/de-dupe/approve pipeline shares chat-suggestion processing with `OPP-12`'s clustering/filtering; outputs differ (JSON specs vs moderation). Register flags possible overlap, not merged. |
| `OP-006` | Community PR preview sandbox & provider capability matrix | N/A / Needs further evidence / INSUFFICIENT | — | ISOLATED | — | Composite of a hypothetical viewer-PR sandbox and a cloud-GPU capability question; no matching workflow elsewhere (adjacent-only to C-03, F-01). |
| `OP-007` | Model version gallery and rollback | 49 / Low / LOW | C-06 | COMPLEMENTARY | — | Version snapshots are an asset-lifecycle stage alongside discovery, showroom, and upload integrity. |
| `OPP-01` | Roblox Studio MCP onboarding | 57 / Medium / MEDIUM | C-02 | COMPLEMENTARY | — | Setup wizard is one preflight/onboarding module alongside shell, path, folder, and build-target checks. |
| `OPP-02` | AI session cost visibility and controls | 57 / Medium / MEDIUM | F-01 | FUNCTIONAL OVERLAP | — | Core spend-visibility capability shared with pre-execution cost gates (`OPP-1703`, `OPP-1401`); controls differ by moment (during vs before spend). |
| `OPP-03` | Windows agent environment preflight | 56 / Medium / MEDIUM | C-02 | COMPLEMENTARY | — | Shell/tooling prerequisite check; distinct check, same preflight suite. |
| `OPP-04` | Map annotation workflow | 64 / Medium / MEDIUM | F-08 | FUNCTIONAL OVERLAP | H-01 | Image annotation → structured export workflow shared with `OPP-1705`; artifacts differ (zone layout vs concept layers). |
| `OPP-05` | Roblox place checkpoints and playtest QA | 57 / Medium / LOW | C-05 | COMPLEMENTARY | — | Checkpointing + playtest QA script are workbench modules; composite record retains internal splits. |
| `OPP-06` | Studio MCP approved upload folders | 61 / Medium / MEDIUM | C-02 | COMPLEMENTARY | — | Folder-permission preflight check; distinct from path/shell checks. |
| `OPP-07` | Map scope and world-budget guardrails | 61 / Medium / MEDIUM | H-01 | FAMILY HYPOTHESIS | — | Anchor of the H-01 design-workspace family hypothesis (cross-linked grouping, not a cluster); all other participants keep their single primary assignments in F-clusters. |
| `OPP-08` | Context visibility and project handoff | 53 / Medium / LOW | S-01 | SAME IDEA | C-01 | Threshold-triggered durable-state handoff essentially identical to `OPP-404`. |
| `OPP-09` | Roblox scene quality checks | 56 / Medium / LOW | F-06 | FUNCTIONAL OVERLAP | H-02 | Z-fighting/overlap detection component shared with `OPP-1302`; `OPP-09` bundles further defect classes — uncertain. |
| `OPP-10` | Spatial status for parallel agents | N/A / Needs further evidence / INSUFFICIENT | F-02 | FUNCTIONAL OVERLAP | C-04 | Agent-status dashboard functionality shared with `OPP-901`/`OPP-1001`/`OPP-802`; adds spatial ownership controls. |
| `OPP-11` | 3D asset discovery and curation | 46 / Low / LOW | C-06 | COMPLEMENTARY | — | Catalog/index is the entry stage of the asset pipeline. |
| `OPP-12` | Stream chat technical-suggestion filtering | N/A / Needs further evidence / INSUFFICIENT | F-04 | FUNCTIONAL OVERLAP | — | Clustering/flagging of chat suggestions shares processing with `OP-005`'s intake triage. |
| `OPP-201` | MCP coordination for concurrent Studio sessions | 48 / Low / MEDIUM | F-10 | FUNCTIONAL OVERLAP | C-04 | Write-lease conflict prevention shares the concurrent-edit guard responsibility with `OPP-301`'s spatial validation; mechanisms differ. Register: slash-paired records remain distinct. |
| `OPP-202` | Playtest-safe application of AI edits | 56 / Medium / MEDIUM | F-09 | FUNCTIONAL OVERLAP | C-05 | Staging/queueing edits around Play mode shares the Play-mode contention workflow with `OP-002`. |
| `OPP-203` | Image/catalog reference to 3D asset workflow | 44 / Low / LOW | C-06 | COMPLEMENTARY | — | Generation/import adapter is a pipeline stage between discovery and showroom. |
| `OPP-204` | Game-economy and wave-balance modeling | N/A / Needs further evidence / INSUFFICIENT | F-05 | FUNCTIONAL OVERLAP | H-01 | Economy modeling/computation capability shared with `OPP-1005`'s balance-table checks; authoring vs audit differ — uncertain. |
| `OPP-205` | Roblox lighting and atmosphere presets | 48 / Low / LOW | C-10 | COMPLEMENTARY | — | Preset authoring is one lighting module alongside scope guard and test strip. |
| `OPP-206` | Private playtest and collaborator publishing workflow | 46 / Low / LOW | C-05 | COMPLEMENTARY | — | Test-build publishing/invite is an access stage of the playtest workbench. |
| `OPP-301` | Spatial contract validation across AI sessions | 54 / Medium / MEDIUM | F-10 | FUNCTIONAL OVERLAP | C-04 | Spatial-overlap validation shares concurrent-edit conflict prevention with `OPP-201`; mechanism differs (contract vs lease). |
| `OPP-302` | Multi-agent session routing and ownership cues | 61 / Medium / MEDIUM | C-04 | COMPLEMENTARY | — | Routing/ownership cues are a coordination module alongside hierarchy and task bus. |
| `OPP-303` | Playtest coordination and multiplayer smoke tests | 53 / Medium / LOW | C-05 | COMPLEMENTARY | — | FIFO queue + spawn smoke tester are workbench test-execution modules; composite record retains internal splits. |
| `OPP-304` | Studio performance and biome placement checks | 54 / Medium / LOW | H-02 | FAMILY HYPOTHESIS | — | Anchor of the H-02 scene-QA family hypothesis (cross-linked grouping, not a cluster); `OPP-09` and `OPP-1302` keep their primary assignment in F-06. |
| `OPP-401` | Voice-to-spatial playtest bug reporting | 44 / Low / LOW | F-03 | FUNCTIONAL OVERLAP | C-05 | Captures narrated playtest feedback into structured, located agent input — same function family as `OPP-1204` (live vs clip capture). |
| `OPP-402` | UI zone/state visibility matrix | 51 / Medium / LOW | C-05 | COMPLEMENTARY | — | UI state linting during play is a workbench check; distinct from mobile standards (`OPP-704`, related only). |
| `OPP-403` | Blender hard-edge smoothing export processing | N/A / Needs further evidence / INSUFFICIENT | F-07 | FUNCTIONAL OVERLAP | — | Pre-export normalization/validation overlaps `OP-003`'s pre-upload checks (scale/geometry); stage and engine differ — uncertain. |
| `OPP-404` | Context-threshold decision-log handoff | 56 / Medium / LOW | S-01 | SAME IDEA | C-01 | Threshold-triggered durable-state handoff essentially identical to `OPP-08`; source assigned both IDs, both preserved. |
| `OPP-501` | MCP routing mismatch and pre-flight diagnostics | 49 / Low / MEDIUM | C-02 | COMPLEMENTARY | — | Connector-health ping is a preflight check distinct from shell/path checks. |
| `OPP-502` | Scoped MVP game-design brief | N/A / Needs further evidence / INSUFFICIENT | F-11 | FUNCTIONAL OVERLAP | H-01, C-12 | Question-led brief exports `GAME_SPEC.md` — same output function as `OPP-1604`; input mechanisms differ (multiple-choice vs long voice) — uncertain. |
| `OPP-601` | Local multi-instance resource governor | 68 / High / MEDIUM | C-11 | COMPLEMENTARY | — | Process-load governor is one local-resource module alongside disk audit and safe cleanup; resource layers differ (related-only to draw-call/network/capture diagnostics). |
| `OPP-602` | Scoped permissions for desktop and coding agents | 47 / Low / MEDIUM | C-03 | COMPLEMENTARY | — | Permission policy defines what delegated code may do; complements content scanning (`OPP-1106`). |
| `OPP-603` | Roblox asset showroom for visual QA | 54 / Medium / LOW | C-06 | COMPLEMENTARY | — | In-engine display stage of the asset pipeline; not a metadata catalogue (`OPP-11`). |
| `OPP-701` | Multi-provider agent task bus | 39 / Low / LOW | C-04 | COMPLEMENTARY | — | Cross-provider queue/event bus is a coordination module; complements routing and hierarchy views. |
| `OPP-702` | Streamer privacy curtain for sensitive windows | 46 / Low / LOW | — | ISOLATED | — | Screen-privacy masking is a distinct risk surface; safety/permission records (C-03) are adjacent only. |
| `OPP-703` | Roblox network replication and animation profiler | 41 / Low / LOW | — | ISOLATED | — | Network-replication diagnostics share only a broad performance theme with C-11/H-02/`OPP-1702`; different layer, engine, and remedy — related only. |
| `OPP-704` | Roblox mobile-first UI standards pack | 54 / Medium / LOW | — | ISOLATED | — | Design-standards pack; `OPP-402` is a state-visibility linter, not a standards/usability system (Phase 3 agrees). |
| `OPP-801` | Blind A/B 3D Model Evaluator | 62 / Medium / MEDIUM | F-12 | FUNCTIONAL OVERLAP | C-06 | Side-by-side comparison with fairness controls shares visual-comparison functionality with `OPP-1704`'s before/after gate; purposes differ (generator fairness vs style cohesion). |
| `OPP-802` | Headless CLI Usage & Subagent Visibility Tracker | 59 / Medium / MEDIUM | F-02 | FUNCTIONAL OVERLAP | — | Surfaces otherwise-invisible agent activity — same observability function as `OPP-10`/`OPP-901`/`OPP-1001` in different clients. |
| `OPP-803` | In-Game QA / Admin Spawn & Teleport Test Panel | 54 / Medium / LOW | C-05 | COMPLEMENTARY | — | Owner-gated test panel is a workbench navigation/QA module. |
| `OPP-804` | Voice-Alias Phonetic Dictionary & Banned-Filler-Phrase Preset | 51 / Medium / LOW | C-12 | COMPLEMENTARY | — | STT alias correction is a prompt-assistance module; related-only to `OP-001` (different mechanism). |
| `OPP-901` | Live Agent Wall / Telemetry Dashboard | 59 / Medium / MEDIUM | F-02 | FUNCTIONAL OVERLAP | — | Live telemetry wall is the same agent-observability function; visibility-only scope vs `OPP-10`'s controls. |
| `OPP-902` | Multi-Angle 3D Orthographic Depth Checker | 51 / Medium / LOW | C-07 | COMPLEMENTARY | — | Pre-import geometry validator complements the rig/texture validator (`OPP-1103`). |
| `OPP-903` | Normalized Custom Chime Generator & Per-Channel Audio Spec | 54 / Medium / LOW | — | ISOLATED | — | Alert-chime generation/normalization has no functional counterpart; audio neighbours (`OPP-1503`, `OPP-1304`, `OPP-1404`) perform different tasks (related only). |
| `OPP-904` | Upload Idempotency & Content-Hash Manifest Guard | 56 / Medium / LOW | C-06 | COMPLEMENTARY | — | Upload-integrity stage of the asset pipeline; complements staging (`OP-003`) and showroom. |
| `OPP-1001` | Unified agent heartbeat & context budget panel | 51 / Medium / LOW | F-02 | FUNCTIONAL OVERLAP | — | Heartbeat/context-budget telemetry is the shared agent-observability surface; adds concurrency-limit display. |
| `OPP-1002` | Hierarchical studio coordinator tree & work-stealing queue | 51 / Medium / LOW | C-04 | COMPLEMENTARY | — | Hierarchy view + scheduling queue are coordination modules; bundle retains two sub-problems. |
| `OPP-1003` | Editor-to-agent workspace path preflight | 69 / High / MEDIUM | C-02 | COMPLEMENTARY | — | Path-match preflight check; distinct check, same preflight suite. |
| `OPP-1004` | UE5 build, auto-import & crash-recovery wrapper | 48 / Low / LOW | C-02 | COMPLEMENTARY | — | Execution guard wrapper in the safe-execution suite; related-only to `OPP-1203` (different dev-loop task). |
| `OPP-1005` | Game economy & progression curve simulator | 49 / Low / LOW | F-05 | FUNCTIONAL OVERLAP | H-01 | Economy curve computation/checking shares modeling functionality with `OPP-204`; register recorded this pair as related-only — reclassified here as functional overlap with uncertainty. |
| `OPP-1101` | Explicit tech-stack contract & build-target lock | 69 / High / MEDIUM | C-02 | COMPLEMENTARY | — | Build-target manifest is a contract/preflight guard; related-only to `OPP-07` (different scope domain). |
| `OPP-1103` | Modular character texture & rigging sanity checker | 48 / Low / LOW | C-07 | COMPLEMENTARY | — | Pre-import character validator complements depth checking (`OPP-902`); composite of three sub-problems. |
| `OPP-1104` | Visual style extractor & engine prompt compiler | 47 / Low / LOW | S-02 | SAME IDEA | C-12 | Casual-to-pro prompt translation with visual terminology guidance; register flags `OPP-1202` as possible duplicate of this record (not merged). |
| `OPP-1105` | Selective context reset & asset archive pinning | 46 / Low / LOW | C-01 | COMPLEMENTARY | — | Purge-approved-state module of cross-session knowledge management; complements handoff (S-01) and correction memory. |
| `OPP-1106` | Untrusted prompt & skill sandbox scanner | 51 / Medium / LOW | C-03 | COMPLEMENTARY | — | Content scanning complements permission policies (`OPP-602`); distinct from privacy curtain (related only). |
| `OPP-1201` | One-click agent loop & skill launcher | 59 / Medium / MEDIUM | C-01 | COMPLEMENTARY | — | Skill/loop invocation module alongside alias authoring and correction learning; related-only to `OPP-01` (different setup target). |
| `OPP-1202` | Casual-to-pro prompt translator & visual art-term glossary | 51 / Medium / MEDIUM | S-02 | SAME IDEA | C-12 | Same underlying casual-to-pro translation capability as `OPP-1104`; input differs (spoken rant vs reference images) — uncertainty retained. |
| `OPP-1203` | Drop-in `F5` live physics & gameplay tuner overlay | 49 / Low / LOW | C-05 | COMPLEMENTARY | C-10 | In-play tuning is a playtest-workbench module; its record bundles `OPP-1304`'s test-strip template (lighting/audio side). |
| `OPP-1204` | Visual playtest recorder & annotator ("Point-to-Prompt") | 52 / Medium / MEDIUM | F-03 | FUNCTIONAL OVERLAP | C-05 | Clip-based capture of narrated feedback into structured agent input — same function as `OPP-401`'s live capture. |
| `OPP-1205` | Auto-"learn-from-correction" skill & Game Bible compiler | N/A / Needs further evidence / INSUFFICIENT | C-01 | COMPLEMENTARY | S-01 | Persists corrections as durable project knowledge; complements threshold handoff files (cross-linked to S-01). |
| `OPP-1206` | Sequential style-variant batch runner | N/A / Needs further evidence / INSUFFICIENT | C-06 | COMPLEMENTARY | F-12 (feeds `OPP-801`) | Batch variant generation is an asset-iteration stage feeding the comparison evaluator; complementary link to F-12 members. |
| `OPP-1301` | Engine-aware prompt buzzword & reality-check linter | 41 / Low / LOW | C-12 | COMPLEMENTARY | — | Pre-send validation module of a prompt-assistance toolkit; complements translators (`OPP-1104`/`OPP-1202`, secondary members). |
| `OPP-1302` | Automated coplanar / Z-fighting mesh detector | 50 / Medium / LOW | F-06 | FUNCTIONAL OVERLAP | H-02 | Dedicated coplanar/z-fight detection overlaps the corresponding `OPP-09` defect class; different engine surface (Blender/UE5 vs Roblox) — uncertain. |
| `OPP-1303` | Game asset de-branding & palette-shift audit tool | 41 / Low / LOW | C-12 | COMPLEMENTARY | — | Lawful-reference rewriting is a prompt/asset language module of the assistance toolkit. |
| `OPP-1304` | UE5 audio foley & lighting test-strip template | 51 / Medium / LOW | C-10 | COMPLEMENTARY | C-05 | Lighting behaviour gallery complements presets and scope guard; record's audio half is a composite sub-problem (related to audio theme). |
| `OPP-1401` | Async video/render job pre-flight & remote-cancel guard | 51 / Medium / LOW | F-01 | FUNCTIONAL OVERLAP | C-09 | Pre-execution cost confirmation shares the spend-gate function with `OPP-1703`/`OPP-02`; also a video-suite stage (secondary C-09). |
| `OPP-1402` | AI video storyboard splitter & shot-by-shot re-roll studio | 59 / Medium / LOW | C-09 | COMPLEMENTARY | — | Shot-level iteration studio is the core of the video suite; pairs with reference builder and finishing tools. |
| `OPP-1403` | Multi-reference video prompt builder (typed slots + timestamp clipper) | 52 / Medium / LOW | C-09 | COMPLEMENTARY | — | Reference-slot builder pairs with the storyboard studio (its record states pairing); related-only to `OPP-1104`/`OPP-1202` (different problem domain). |
| `OPP-1404` | AI anime post-mix & styled subtitle tool | 46 / Low / LOW | C-09 | COMPLEMENTARY | — | Finishing stage of the video suite; composite of mixing and subtitle sub-problems. |
| `OPP-1501` | API concurrency and session-cap batcher | N/A / Needs further evidence / INSUFFICIENT | — | ISOLATED | — | Provider concurrency/rate-cap behaviour is a distinct layer from spend monitoring (F-01) — adjacent only; Phase 3 agrees. |
| `OPP-1502` | Base-mesh versus material-skin lock | N/A / Needs further evidence / INSUFFICIENT | C-06 | COMPLEMENTARY | C-01 (uncertain) | Lock preventing unintended asset mutation is a pipeline protection stage; possible link to `OPP-1105` asset pinning is uncertain. |
| `OPP-1503` | Audio soundboard variant picker | N/A / Needs further evidence / INSUFFICIENT | — | ISOLATED | — | In-game sound audition panel; no same-function counterpart (Phase 3 agrees). |
| `OPP-1504` | Global versus zone lighting scope guard | 46 / Low / LOW | C-10 | COMPLEMENTARY | — | Scope detection complements preset application and test strips; reclassified from Phase 3's isolated list — see Part G. |
| `OPP-1601` | Markerless webcam hand-motion capture | 41 / Low / LOW | — | ISOLATED | — | Webcam capture/export has no counterpart; asset validators (C-07) are adjacent only (Phase 3 agrees). |
| `OPP-1602` | Build-artifact disk-usage auditor | 59 / Medium / LOW | C-11 | COMPLEMENTARY | — | Disk-usage visibility feeds the safe cleaner (`OPP-1701`) — measure-then-clean pair. |
| `OPP-1603` | CCTV capture performance profiler | 41 / Low / LOW | — | ISOLATED | — | Render-target capture profiling is a distinct technical surface from other performance records (Phase 3 agrees). |
| `OPP-1604` | Long voice prompt to structured game spec | N/A / Needs further evidence / INSUFFICIENT | F-11 | FUNCTIONAL OVERLAP | H-01 | Exports the same structured game-spec artifact as `OPP-502`; input differs (long voice narrative vs multiple-choice) — uncertain; reclassified from Phase 3's isolated list — see Part G. |
| `OPP-1701` | Safe Dry-Run Repo & Build Cleaner | 59 / Medium / MEDIUM | C-11 | COMPLEMENTARY | — | Confirmation-gated cleanup completes the disk audit → safe clean pair with `OPP-1602`. |
| `OPP-1702` | UE5 Draw-Call & Performance Target Auditor | 61 / Medium / MEDIUM | — | ISOLATED | — | Draw-call diagnosis is a different measurement/remedy layer from C-11 host resources and H-02 scene checks — related only (Phase 3 agrees). |
| `OPP-1703` | MCP Live Balance & Pre-Flight Cost Estimator | 44 / Low / LOW | F-01 | FUNCTIONAL OVERLAP | — | Balance + pre-execution job-cost gate is a narrower spend-visibility/control variant of `OPP-02`'s capability. |
| `OPP-1704` | 2D/3D Art-Style Cohesion & Before/After Gate | 56 / Medium / MEDIUM | F-12 | FUNCTIONAL OVERLAP | C-06 | Before/after comparison with approval/rollback shares side-by-side visual-compare functionality with `OPP-801`; purpose differs (cohesion vs fair A/B). |
| `OPP-1705` | Sketch-to-Layer Game Concept Annotator | N/A / Needs further evidence / INSUFFICIENT | F-08 | FUNCTIONAL OVERLAP | H-01 | Sketch annotation → structured export shares the annotation function with `OPP-04`; layer semantics vs zone polygons differ; reclassified from Phase 3's isolated list — see Part G. |

## Part C — Same-idea clusters

### S-01 — Threshold-triggered context handoff with durable state file

- **Member IDs:** `OPP-08`, `OPP-404`
- **Shared underlying idea:** when an agent session approaches a context limit, write a durable project-state file (`STATE.md` / `DECISIONS.md` / memory graph) and trigger a clean handoff into a fresh session, instead of letting context degrade.
- **Individual differences:** `OPP-08` (STREAM-001) is framed around context-visibility confusion and proposes a `STATE.md`/memory-graph writer with a configurable threshold; it does not demonstrate that handoff support is absent. `OPP-404` (STREAM-004) is framed around fear of losing decisions and proposes versioned `DECISIONS.md` plus a fresh session at a ~50–60% threshold. The source assigned `OPP-404` as a new ID even while noting possible overlap with `OPP-08`; both records are preserved.
- **Reason for grouping:** the proposed capability — threshold-triggered durable-state handoff — is functionally the same product function in both records; only the framing, source stream, and file naming differ.
- **Existing member rankings:** `OPP-08` — 53 / Medium / LOW; `OPP-404` — 56 / Medium / LOW.
- **Uncertainties:** neither record shows an actual lost decision, failed resume, or absence of built-in compaction/resume features; validation may split "context visibility" from "handoff automation" if the underlying problems prove distinct. Cluster membership is not a merge: both IDs remain canonical.

### S-02 — Casual-to-pro prompt translation with visual terminology guidance

- **Member IDs:** `OPP-1104`, `OPP-1202`
- **Shared underlying idea:** help non-technical creators turn vague, casual, or spoken intent into professional-grade engine/art prompts by making visual and engine terminology legible (visual examples, term glossaries, structured prompt output).
- **Individual differences:** `OPP-1104` takes 1–5 reference screenshots and compiles structured UE5 settings, palette, asset-search queries, and a prompt pack. `OPP-1202` takes a rough spoken rant and outputs a polished prompt alongside a visual art-term glossary board. `OPP-1104` also emits engine configuration, which `OPP-1202` does not.
- **Reason for grouping:** the register itself flags `OPP-1202` as a **possible duplicate** of `OPP-1104` (not merged), and both solve the same underlying capability: casual/visual intent → professional prompt with terminology guidance. Different inputs do not change the shared product function under the same-idea definition.
- **Existing member rankings:** `OPP-1104` — 47 / Low / LOW; `OPP-1202` — 51 / Medium / MEDIUM.
- **Uncertainties:** Phase 3 treats them as separate mechanisms within an "intent translation" area and does not endorse equivalence; the differing inputs (images vs speech) and `OPP-1104`'s settings compiler could justify separation after validation. This cluster is the strongest duplicate candidate in the set but remains an analytical finding only — **no records were merged or altered**. Both also appear as secondary members of C-12.

## Part D — Functional-overlap clusters

Each cluster below shares substantial functionality or workflow while keeping the member functions distinct.

### F-01 — Spend visibility and pre-execution cost gates

- **Members:** `OPP-02` (57 / Medium / MEDIUM), `OPP-1703` (44 / Low / LOW), `OPP-1401` (51 / Medium / LOW)
- **Overlap:** all three surface spend/balance information and attach controls (alerts, kill switch, threshold approval, confirmation gate) around agent-triggered spending. A shared spend-data layer (balance, job cost, thresholds) is plausible.
- **Distinctions preserved:** `OPP-02` monitors session spend during work; `OPP-1703` estimates job cost before MCP execution; `OPP-1401` gates and cancels asynchronous *video* jobs specifically. Phase 3 classifies this as "shared underlying spend/credit concern; functional overlap; distinct controls" — consistent with this analysis. `OPP-1501` (concurrency caps) and `OPP-801` (credit-burning comparisons) are related only.
- **Uncertainty:** Phase 3 notes these "may share a spend-control layer, but they are not the same user problem"; provider billing data is unverified.

### F-02 — Agent observability dashboards

- **Members:** `OPP-10` (N/A / Needs further evidence / INSUFFICIENT), `OPP-901` (59 / Medium / MEDIUM), `OPP-1001` (51 / Medium / LOW), `OPP-802` (59 / Medium / MEDIUM)
- **Overlap:** each surfaces agent work that is otherwise invisible — status, progress, counts, tokens, model/effort — through a dashboard/telemetry surface. Shared telemetry collection and display responsibilities are substantial.
- **Distinctions preserved:** spatial lot-ownership map with rollback controls (`OPP-10`) vs live wall with retry (`OPP-901`) vs heartbeat/context-budget panel (`OPP-1001`) vs headless-CLI log reader (`OPP-802`) are different clients and scopes; `OPP-10` also infers missing controls that the report does not establish (hence its N/A score).
- **Uncertainty:** Phase 3 rates this "moderate for a shared observability layer; uncertain for a common feature set."

### F-03 — Structured playtest feedback capture

- **Members:** `OPP-401` (44 / Low / LOW), `OPP-1204` (52 / Medium / MEDIUM)
- **Overlap:** both convert narrated playtest feedback into structured, located input for agents (transcript/position/screenshot tickets vs recorded clip/keyframe contact sheets + fix prompts). The capture-to-structured-ticket workflow is the same function.
- **Distinctions preserved:** live hotkey capture with spatial data (`OPP-401`) vs post-hoc clip annotation (`OPP-1204`); neither record demonstrates a failed ticket.
- **Uncertainty:** moderate — different capture modes may serve different users; Phase 3 lists both in the playtest family without claiming equivalence.

### F-04 — Viewer suggestion processing

- **Members:** `OPP-12` (N/A / Needs further evidence / INSUFFICIENT), `OP-005` (N/A / Needs further evidence / INSUFFICIENT)
- **Overlap:** both listen to stream chat, group/de-duplicate suggestions, and surface high-signal items for the streamer (clustering/contradiction flagging vs tagged intake with approve/reject). The chat-processing pipeline is substantially shared.
- **Distinctions preserved:** `OPP-12` is a moderation/filtering panel; `OP-005` is an intake pipeline producing JSON specs for builds. The register records `OP-005`↔`OPP-12` as a possible overlap, not merged. Both members are N/A / INSUFFICIENT — no consequential problem is established for either.
- **Uncertainty:** high — both problems are unproven; this is the weakest multi-member cluster by evidence.

### F-05 — Game economy modeling and checking

- **Members:** `OPP-204` (N/A / Needs further evidence / INSUFFICIENT), `OPP-1005` (49 / Low / LOW)
- **Overlap:** both compute and expose game-economy math (rarity/drop/income/wave curves vs upgrade curves/softlocks/reward scaling) so balance faults surface before shipping. The core function — economy simulation/analysis from parameters or tables — is shared.
- **Distinctions preserved:** `OPP-204` authors a wave-balance model from design intent; `OPP-1005` audits existing JSON balance tables. Create vs check are different operations on the same data domain.
- **Uncertainty:** the register recorded `OPP-1005`↔`OPP-204` as a **related-only** link; this analysis reclassifies them as functional overlap on the basis of shared computation capability, with the register's more conservative reading explicitly preserved. `OPP-204`'s N/A score limits what the pair can anchor.

### F-06 — Overlap / z-fighting defect detection

- **Members:** `OPP-09` (56 / Medium / LOW), `OPP-1302` (50 / Medium / LOW)
- **Overlap:** both detect flicker/z-fighting from overlapping or near-coplanar geometry as a pre-emptive check — a substantially shared detection responsibility.
- **Distinctions preserved:** `OPP-09` is a multi-defect Roblox Studio linter (clipping, palette, clearance among others) where z-fighting is one class; `OPP-1302` is a dedicated Blender/UE5 coplanar preflight with a proposed <1 mm threshold. Engine surfaces differ.
- **Uncertainty:** moderate — if validation shows the defect classes or engines never converge, these are parallel QA tools rather than one function. Both are cross-linked participants of H-02 while keeping their primary assignments in this cluster.

### F-07 — Pre-ingest asset normalization and validation

- **Members:** `OP-003` (54 / Medium / LOW), `OPP-403` (N/A / Needs further evidence / INSUFFICIENT)
- **Overlap:** both normalize and sanity-check mesh/scale data immediately before an asset enters the Roblox pipeline (bounding-box/scale and color checks with staging vs auto-smooth normals, sharp-edge tagging, scale normalization, face orientation before export). Shared responsibility: "fix geometry before it ships."
- **Distinctions preserved:** different pipeline stages (Blender export vs Roblox upload), different check sets, and `OP-003`'s composite also covers staging, path, and GUI-focus concerns.
- **Uncertainty:** high for `OPP-403` (N/A — one relayed tip, no defective asset shown); the overlap may dissolve if the checks prove stage-specific. Secondary link: upload-integrity neighbours (`OPP-904`, `OPP-06`) in the wider pipeline.

### F-08 — Image/sketch annotation to structured specification

- **Members:** `OPP-04` (64 / Medium / MEDIUM), `OPP-1705` (N/A / Needs further evidence / INSUFFICIENT)
- **Overlap:** both take a hand-annotated image (MS Paint marks on a map screenshot / layered Paint sketch) and export structured, agent-consumable specifications (zone polygons + layout JSON + prompt payload / layer labels + image-spec). The annotate-then-export workflow is the shared function.
- **Distinctions preserved:** `OPP-04` captures level layout for a map; `OPP-1705` captures concept-art layer semantics (playable/foreground/shadow/parallax). Different artifacts for different pipeline stages.
- **Uncertainty:** Phase 3 treats `OPP-1705` as a "possible complementary sketch format" and lists it as isolated; this analysis sees substantial shared workflow and records the relationship as functional overlap while retaining Phase 3's caution — `OPP-1705`'s N/A score reflects its idea-only evidence. Both are cross-linked participants of H-01 while keeping their primary assignments in this cluster.

### F-09 — Play-mode human/agent contention management

- **Members:** `OP-002` (46 / Low / LOW), `OPP-202` (56 / Medium / MEDIUM)
- **Overlap:** both manage the same contention point — human play interaction vs agent edits in Studio Play mode — through workflow controls (ownership banner/queue vs staged edits with stop/resume). Shared workflow component: coordinating who acts while Play mode is active.
- **Distinctions preserved:** `OP-002` signals ownership of the viewport; `OPP-202` stages and applies edits. Signalling vs staging are different functions.
- **Uncertainty:** moderate — neither record shows a failed edit or lost work; Phase 3 groups both in the playtest family as complementary rather than overlapping.

### F-10 — Concurrent-edit conflict prevention

- **Members:** `OPP-201` (48 / Low / MEDIUM), `OPP-301` (54 / Medium / MEDIUM)
- **Overlap:** both sit in the MCP middleware path and prevent concurrent agent sessions from corrupting shared work: write leases/ownership manifests vs JSON/YAML spatial contracts with bounding-box overlap checks. The responsibility — block conflicting mutations before they land — is the same.
- **Distinctions preserved:** access-level locking vs content-level spatial validation; the register explicitly keeps the slash-paired `OPP-201`/`OPP-301` records distinct, and neither report shows actual data loss.
- **Uncertainty:** Phase 3 classifies them as "related but distinct coordination; potential complementary modules." Functional overlap (shared guard responsibility) and complementarity (lease + validator as two modules) are both defensible; this analysis records overlap of responsibility with distinct mechanisms, and both appear as secondary members of C-04. Not a duplicate finding.

### F-11 — Structured game-specification generation from loose input

- **Members:** `OPP-502` (N/A / Needs further evidence / INSUFFICIENT), `OPP-1604` (N/A / Needs further evidence / INSUFFICIENT)
- **Overlap:** both transform loose, unstructured creator input (verbal brainstorm / long narrative voice prompt with dependencies) into a structured game specification artifact (`GAME_SPEC.md` + `NON_GOALS.md` / dependency-aware spec). The output function is the same.
- **Distinctions preserved:** multiple-choice wizard vs long-voice dependency extraction; different input UX and parsing problems.
- **Uncertainty:** high — both are N/A / INSUFFICIENT, Phase 3 lists `OPP-1604` as isolated ("no other record documents the same long spoken dependency extraction task"), and this reclassification rests only on shared output artifact. Preserved as uncertain; both are cross-linked participants of H-01 while keeping their primary assignments in this cluster.

### F-12 — Side-by-side visual comparison with approval

- **Members:** `OPP-801` (62 / Medium / MEDIUM), `OPP-1704` (56 / Medium / MEDIUM)
- **Overlap:** both present visual candidates side by side for human judgment with controls around acceptance (blind A/B fairness controls / before-and-after gate with approval and rollback). The comparison-and-decision workflow is substantially shared.
- **Distinctions preserved:** `OPP-801` compares AI 3D generators fairly before spending credits; `OPP-1704` gates 2D→3D style swaps for cohesion. Fairness evaluation vs style-cohesion enforcement are different purposes.
- **Uncertainty:** low-to-moderate; Phase 3 places both in the asset family but does not claim equivalence. Secondary: `OPP-1206` feeds `OPP-801` (complementary link).

## Part E — Complementary opportunity clusters

Each cluster below contains different tasks that could logically work together as modules of a broader product. Members remain individually identifiable and individually useful; no member is implied to be redundant.

### C-01 — Cross-session agent knowledge management

- **Members:** `OP-001` (52 / Medium / MEDIUM), `OPP-1105` (46 / Low / LOW), `OPP-1201` (59 / Medium / MEDIUM), `OPP-1205` (N/A / Needs further evidence / INSUFFICIENT). Cross-links: S-01 members (`OPP-08`, `OPP-404`) as the threshold-handoff producers these modules consume; `OPP-1502` asset lock (uncertain).
- **Relationship:** four modules managing what an agent carries across sessions — author/portable aliases (`OP-001`), purge rejected context while pinning approved assets (`OPP-1105`), one-click launch of reusable loops/skills (`OPP-1201`), and learn corrections into a Game Bible/skills (`OPP-1205`). Together they form a knowledge lifecycle: create → invoke → persist → prune.
- **Why individually identifiable:** an alias bundle is not a context manager, a launcher is not a memory writer, and a purge action is not a learning hook; each solves a distinct reported friction and could ship alone.
- **Uncertainty:** `OPP-1205` is N/A / INSUFFICIENT; Phase 3 groups these as "complementary context, memory, and handoff functions," consistent with this cluster.

### C-02 — Setup and execution preflight suite

- **Members:** `OPP-01` (57 / Medium / MEDIUM), `OPP-03` (56 / Medium / MEDIUM), `OPP-501` (49 / Low / MEDIUM), `OPP-06` (61 / Medium / MEDIUM), `OPP-1003` (69 / High / MEDIUM), `OPP-1101` (69 / High / MEDIUM), `OPP-1004` (48 / Low / LOW)
- **Relationship:** seven distinct pre-run checks and guards — MCP onboarding wizard, shell/tooling check, connector-health ping, approved-folder permissions, workspace path match, build-target lock, and UE5 build/crash wrapper — sharing one workflow: verify the environment and intent before the agent acts, fail loudly, offer remediation.
- **Why individually identifiable:** each checks a different failure mode (shell vs connector vs folder vs path vs engine target vs build recovery); a user could adopt one without the others. Phase 3's "Project setup and safe execution assistant" concept matches, without implying a merge.
- **Strength note:** contains two of the three High-band opportunities in the ranking (`OPP-1003`, `OPP-1101`; the third is `OPP-601` in C-11).
- **Uncertainty:** `OPP-1004` is recovery rather than preflight and sits at the boundary; composite records (`OPP-1004`, `OPP-1001`-style bundling) retain internal splits.

### C-03 — Delegated-code safety

- **Members:** `OPP-602` (47 / Low / MEDIUM), `OPP-1106` (51 / Medium / LOW)
- **Relationship:** permission policy templates define what agents may do; the sandbox scanner inspects what pasted content asks agents to do. Policy enforcement and content inspection are two halves of delegated-code safety.
- **Why individually identifiable:** scanning untrusted prompts does not require shipping permission templates, and vice versa; different risk surfaces (supply-chain/prompt-injection vs blast-radius control).
- **Uncertainty:** neither record shows an actual harmful action; `OP-006`'s PR-sandbox half is adjacent but its composite scope keeps it isolated (Part G); `OPP-702` privacy is a different risk surface (Part F).

### C-04 — Multi-agent coordination and routing modules

- **Members:** `OPP-302` (61 / Medium / MEDIUM), `OPP-1002` (51 / Medium / LOW), `OPP-701` (39 / Low / LOW). Cross-links: F-10 members (`OPP-201`, `OPP-301`) and `OPP-10` as secondary participants (ownership visibility).
- **Relationship:** color-coded routing/ownership cues, hierarchical coordinator tree with work-stealing queue, and a cross-provider task bus are control-plane modules for parallel work: route correctly, schedule correctly, deliver across providers.
- **Why individually identifiable:** a chat router is not a scheduler and neither is a message bus; failure mechanisms and system boundaries differ (chat UI vs queue semantics vs provider interop).
- **Uncertainty:** Phase 3 rates the domain "moderate" with "low for any duplicate claim"; `OPP-701`'s score (39 / Low) is the cluster's weakest anchor; `OBS-1102`'s `OPP-701`/`OPP-1002` mapping conflict remains unresolved.

### C-05 — Playtest workbench modules

- **Members:** `OPP-05` (57 / Medium / LOW), `OPP-206` (46 / Low / LOW), `OPP-303` (53 / Medium / LOW), `OPP-803` (54 / Medium / LOW), `OPP-1203` (49 / Low / LOW), `OP-004` (54 / Medium / MEDIUM), `OPP-402` (51 / Medium / LOW). Cross-links: F-03 (`OPP-401`, `OPP-1204`), F-09 (`OP-002`, `OPP-202`), and `OPP-1304` (test strip) as secondary participants.
- **Relationship:** checkpoints/QA scripts, private test publishing, FIFO queue + multiplayer smoke tests, in-game QA teleport panel, live parameter tuner, post-playtest audio/state checklist, and UI zone/state matrix are staged modules around one workflow: run a playtest, control it, capture issues, verify fixes.
- **Why individually identifiable:** each covers a different stage or defect class (backup, access, execution, navigation, tuning, checklist, UI linting); Phase 3's playtest row explicitly warns functionality "should remain modular."
- **Uncertainty:** composite members (`OPP-05`, `OPP-303`) bundle sub-problems that validation may split; `OPP-1203`'s lighting/audio bundle links to C-10.

### C-06 — Asset lifecycle pipeline

- **Members:** `OPP-11` (46 / Low / LOW), `OPP-203` (44 / Low / LOW), `OPP-603` (54 / Medium / LOW), `OP-007` (49 / Low / LOW), `OPP-904` (56 / Medium / LOW), `OPP-1502` (N/A / Needs further evidence / INSUFFICIENT), `OPP-1206` (N/A / Needs further evidence / INSUFFICIENT). Cross-links: F-07 (`OP-003`, `OPP-403`), F-12 (`OPP-801`, `OPP-1704`), C-07 validators, `OPP-1105` (secondary).
- **Relationship:** catalogue discovery → generation/import → in-engine showroom → version gallery → upload idempotency → mutation lock → style-variant batch generation: sequential stages of one asset workflow.
- **Why individually identifiable:** a showroom is not a catalogue, an idempotency manifest is not a version gallery, and a batch runner is not a lock; Phase 3 states these are "stages, not duplicates."
- **Uncertainty:** two members are N/A (`OPP-1502`, `OPP-1206`); evidence bases differ widely (High-adjacent `OPP-904` at 56 vs `OPP-203` at 44).

### C-07 — Pre-import asset sanity validators

- **Members:** `OPP-902` (51 / Medium / LOW), `OPP-1103` (48 / Low / LOW)
- **Relationship:** orthographic depth/thickness checking and character texture/rigging checking are complementary validation passes over an asset before import; a validator suite could ship both.
- **Why individually identifiable:** different geometry classes (flatness/slab defects vs skin-tone/rig/OAuth issues) with different inputs and engines.
- **Uncertainty:** `OPP-1103` is a three-problem composite; `OBS-1310`'s `OPP-902`/`OPP-1103` mapping conflict remains unresolved and is not used here.

### C-09 — AI video creation and finishing suite

- **Members:** `OPP-1402` (59 / Medium / LOW), `OPP-1403` (52 / Medium / LOW), `OPP-1404` (46 / Low / LOW). Cross-link: `OPP-1401` (primary F-01) as the suite's job pre-flight/cancel stage.
- **Relationship:** storyboard/shot re-roll studio, typed multi-reference prompt builder (its record states pairing with `OPP-1402`), and post-mix/subtitle finishing are sequential stages of one video-production workflow from script to final cut.
- **Why individually identifiable:** job control, shot iteration, reference assembly, and finishing require different integrations; Phase 3 states "the source report does not require one integrated product."
- **Uncertainty:** all evidence is one stream's report-only workflow (STREAM-010 Video 14); `OPP-1404` bundles mixing and subtitle sub-problems; job/credit claims are unverified.

### C-10 — Lighting authoring, scope, and test modules

- **Members:** `OPP-205` (48 / Low / LOW), `OPP-1504` (46 / Low / LOW), `OPP-1304` (51 / Medium / LOW). Cross-link: `OPP-1203` (primary C-05) whose record bundles the test-strip template.
- **Relationship:** apply presets (`OPP-205`), guard global-vs-zone scope of lighting changes (`OPP-1504`), and run behaviour test strips (`OPP-1304`) — author, protect, and verify lighting as three modules of one lighting toolkit.
- **Why individually identifiable:** one changes defaults, one detects unintended scope, one structures test scenes; Phase 3 rates this "tentative to moderate … no duplicate finding."
- **Uncertainty:** `OPP-1304`'s audio half belongs to the audio theme (Part F); `OPP-1504`'s causal chain and `OPP-205`'s generalization are unverified; `OPP-1504` was previously listed isolated in Phase 3 (see Part G).

### C-11 — Local machine resource management

- **Members:** `OPP-601` (68 / High / MEDIUM), `OPP-1602` (59 / Medium / LOW), `OPP-1701` (59 / Medium / MEDIUM)
- **Relationship:** govern process load (`OPP-601`), audit disk usage (`OPP-1602`), and safely clean files with confirmation (`OPP-1701`) — measure-and-control modules of a local resource manager; `OPP-1602`→`OPP-1701` is a direct measure-then-clean handoff.
- **Why individually identifiable:** CPU/RAM governance, disk visibility, and deletion safety are different layers with different failure modes; Phase 3's Concept F keeps provider and local modules separable.
- **Uncertainty:** Phase 3's resource row treats these as "related resource-management outcomes; distinct layers and causes" — the complementary framing here follows its Concept F (a local module bundling telemetry, disk pressure, and cleanup) while preserving the distinct-layer caveat. No shared root cause is claimed; `OPP-601`'s cause attribution is unverified.

### C-12 — Creator prompt-assistance toolkit

- **Members:** primary: `OPP-1301` (41 / Low / LOW), `OPP-804` (51 / Medium / LOW), `OPP-1303` (41 / Low / LOW). Secondary participants: `OPP-1104`, `OPP-1202` (both primary S-02), `OPP-502` (primary F-11).
- **Relationship:** validate prompts before sending (`OPP-1301`), correct voice-to-text aliases (`OPP-804`), rewrite unlawful references (`OPP-1303`), and translate casual intent into pro prompts (S-02 members) are complementary modules of a creator-facing prompt/language assistance layer — matching Phase 3's "plausible parts of a creator-facing prompt-assistance toolkit, not a single duplicate feature."
- **Why individually identifiable:** moderation-free linter, speech correction, legal reframing, and translation have different mechanisms and risk profiles.
- **Uncertainty:** low member scores (`OPP-1301`, `OPP-1303` at 41) and mixed evidence; Phase 3 rates equivalence "low." The S-02 duplicate question (Part C) is independent of this complementarity.

### Cross-linked product-family hypotheses (not clusters)

The following two groupings were reclassified during Project Director review from complementary clusters (formerly C-08 and C-13) to **cross-linked product-family hypotheses**: each has exactly one primary member, and every other participant keeps its single primary assignment in an F-cluster. They are recorded for later evaluation, are not clusters, and are not counted in the complementary-cluster totals.

#### H-01 — Design scoping and authoring workspace (product-family hypothesis)

- **Anchor (primary assignment):** `OPP-07` (61 / Medium / MEDIUM).
- **Cross-linked participants (primary assignments elsewhere):** `OPP-04` (F-08), `OPP-502` (F-11), `OPP-1604` (F-11), `OPP-1705` (F-08); thematic cross-links `OPP-204` and `OPP-1005` (F-05).
- **Relationship basis:** scope/world-budget guardrails plus map annotation, sketch layers, MVP brief wizard, voice-spec extraction, and economy sheets could plausibly form a design-to-build workspace producing scoped, reviewable specs (Phase 3 Concept C).
- **Why members would remain individually identifiable:** the canvas, guardrail, brief wizard, and economy model produce different artifacts; Phase 3 warns "map canvas, economy simulation, long-prompt parsing, and concept-sketch layer masks may be separate products."
- **Why a hypothesis rather than a cluster:** only `OPP-07` is primarily assigned here; moving any participant would break its F-cluster or violate the one-primary-assignment rule. The strongest internal relationships (F-08, F-11) remain documented as functional-overlap clusters, and no participant is presented as a primary member here.
- **Uncertainties:** membership is cross-linked, not primary; `OPP-502`, `OPP-1604`, and `OPP-1705` are N/A-scored; no merged product is implied.

#### H-02 — Scene QA check suite (product-family hypothesis)

- **Anchor (primary assignment):** `OPP-304` (54 / Medium / LOW).
- **Cross-linked participants (primary assignments elsewhere):** `OPP-09` (F-06), `OPP-1302` (F-06).
- **Relationship basis:** a performance budget gate and biome placement validator plus a multi-defect scene linter and a coplanar detector could run as inspection passes of one scene-QA suite (Phase 3 QA family: "moderate … no common cause established").
- **Why members would remain individually identifiable:** placement rules, performance budgets, and overlap defects are separate checks with separate inputs; the engine split (Roblox vs Blender/UE5) may prevent one suite.
- **Why a hypothesis rather than a cluster:** both participants are primaries of F-06; moving either would dissolve that functional-overlap cluster or violate the one-primary-assignment rule. No participant is presented as a primary member here.
- **Uncertainties:** cross-linked membership only; `OPP-304` is a composite record; F-06's engine mismatch persists; no common cause is established.

## Part F — Related-only relationships

Broad thematic relationships that must **not** be mistaken for product equivalence or cluster membership:

| Ref | Records | Shared theme | Why related only |
|---|---|---|---|
| R-01 | `OP-001` ↔ `OPP-804` | "Aliases" | Reusable prompt shorthand vs STT phonetic correction — different mechanisms, inputs, and failure modes (Phase 3 agrees: separate mechanisms). |
| R-02 | `OPP-703`, `OPP-1603`, `OPP-1702`, `OPP-304`, `OPP-601`, `OPP-1602` | Performance/resource diagnostics | Network packets, render-target capture, draw calls, Studio FPS, host CPU/RAM, and disk are different resource layers with different remedies; no common cause established (Phase 3 resource row: "moderate for an umbrella view; low for common root cause"). |
| R-03 | `OPP-903`, `OPP-1503`, `OPP-1304`, `OP-004`, `OPP-1404` | Audio workflows | Chime normalization, sound audition, test corridors, pause-state QA, and anime post-mix/subtitles have different users, contexts, and outputs (Phase 3 audio row: "low for consolidation into one tool"). |
| R-04 | `OPP-702` ↔ C-03 (`OPP-602`, `OPP-1106`) | Safety/privacy around live work | Screen-privacy masking is a different risk surface from permission policies and prompt scanning (Phase 3 keeps them distinct). |
| R-05 | `OPP-704` ↔ `OPP-402` | Roblox UI quality | A mobile-first design-standards pack is not a zone/state visibility linter (Phase 3 isolated `OPP-704` on this basis). |
| R-06 | `OPP-1501` ↔ F-01 (`OPP-02`, `OPP-1703`, `OPP-1401`) | Spend/limits | Provider concurrency/session-cap behaviour is a rate-limit layer, not spend visibility (Phase 3 isolated `OPP-1501` on this basis). |
| R-07 | `OPP-1403` ↔ S-02 (`OPP-1104`, `OPP-1202`) | Reference-based prompt building | Video-reference slot assembly vs scene-style prompt compilation: similar UI pattern, different underlying problems and domains. |
| R-08 | `OPP-1604` ↔ `OPP-1202` | Spoken input translation | Long voice prompt → game spec vs rant → polished prompt: both start from speech but produce different artifacts; only the `OPP-502` output overlap was clustered (F-11). |
| R-09 | `OPP-1004` ↔ `OPP-1203` | UE5 development loop | Crash/build recovery vs live physics tuning — sequential dev-loop neighbours, not shared functionality. |
| R-10 | `OPP-1201` ↔ `OPP-01` | Onboarding friction | Installing a loop/skill vs wiring an MCP server: both are "get it running" friction for different subsystems. |
| R-11 | `OPP-205` ↔ S-02 (`OPP-1104`) | Visual style references | Preset application vs style extraction: shared style vocabulary, different functions. |
| R-12 | `OPP-1101` ↔ `OPP-07` | Scope contracts | Engine build-target lock vs map world-budget guardrails: same "contract" pattern, different domains. |
| R-13 | `OPP-1601` ↔ C-07 (`OPP-902`, `OPP-1103`) | Character/asset quality | Webcam mocap capture vs pre-import validation: adjacent in a character pipeline, no shared functionality. |
| R-14 | `OP-006` ↔ C-03, F-01 | Sandbox/spend adjacency | Its PR-preview half touches delegated-code safety and its GPU-matrix half touches provider capability; the composite is too incoherent to cluster (kept isolated). |

Phase 3 relationship-matrix rows were checked against these: none was adopted as a cluster solely because Phase 3 listed it, and the R-table preserves Phase 3's "not duplicates" cautions where this analysis disagreed (e.g., `OPP-1501`, `OPP-704`, `OPP-903` isolation retained).

## Part G — Isolated opportunities

Ten records have no meaningful same-idea, functional-overlap, or complementary counterpart. (Phase 3's Part 7 listed twelve stand-alones; `OPP-1604`, `OPP-1705`, and `OPP-1504` were reclassified into F-11, F-08, and C-10 respectively with reasons stated in Parts D–E, while `OPP-703` was added here because its relationships are related-only only — see R-02.)

| ID | Title | Phase 4B | Why isolated |
|---|---|---|---|
| `OP-006` | Community PR preview sandbox & provider capability matrix | N/A / Needs further evidence / INSUFFICIENT | Two unrelated hypothetical scopes (viewer PR gate + cloud-GPU capability matrix) bundled in one record; no matching workflow elsewhere; adjacent-only links to C-03/F-01 (R-14). Phase 3 agrees. |
| `OPP-702` | Streamer privacy curtain for sensitive windows | 46 / Low / LOW | Screen-privacy masking has no counterpart record; safety records are a different risk surface (R-04). Phase 3 agrees. |
| `OPP-703` | Roblox network replication and animation profiler | 41 / Low / LOW | Network-replication diagnostics differ in layer, engine, and remedy from every performance/resource record (R-02). Not in Phase 3's isolated table, but all its matrix links are related-only. |
| `OPP-704` | Roblox mobile-first UI standards pack | 54 / Medium / LOW | A design-standards/usability pack has no functional counterpart (`OPP-402` is a state linter) (R-05). Phase 3 agrees. |
| `OPP-903` | Normalized Custom Chime Generator & Per-Channel Audio Spec | 54 / Medium / LOW | Alert-chime generation/normalization is a unique audio function; audio neighbours perform different tasks (R-03). Phase 3 agrees. |
| `OPP-1501` | API concurrency and session-cap batcher | N/A / Needs further evidence / INSUFFICIENT | Provider concurrency/rate-cap behaviour is a distinct layer from spend monitoring (R-06). Phase 3 agrees. |
| `OPP-1503` | Audio soundboard variant picker | N/A / Needs further evidence / INSUFFICIENT | In-game sound-variant audition has no same-function counterpart (R-03). Phase 3 agrees. |
| `OPP-1601` | Markerless webcam hand-motion capture | 41 / Low / LOW | No other record proposes webcam capture or its export workflow (R-13). Phase 3 agrees. |
| `OPP-1603` | CCTV capture performance profiler | 41 / Low / LOW | Render-target/capture profiling is a distinct technical surface from other performance records (R-02). Phase 3 agrees. |
| `OPP-1702` | UE5 Draw-Call & Performance Target Auditor | 61 / Medium / MEDIUM | Draw-call measurement/diagnosis differs from host-resource governance and scene QA; related-only theme links only (R-02). Phase 3 agrees. |

Isolation here means no meaningful counterpart under categories A–C; it is not a judgement of importance, and several isolated records carry Medium scores (`OPP-704` 54, `OPP-903` 54, `OPP-1702` 61).

## Part H — Consolidated cluster index

| Cluster | Name | Relationship | Members (primary) | Secondary participants |
|---|---|---|---|---|
| **S-01** | Threshold-triggered context handoff with durable state file | SAME IDEA | `OPP-08`, `OPP-404` | C-01 members cross-link |
| **S-02** | Casual-to-pro prompt translation with visual terminology | SAME IDEA | `OPP-1104`, `OPP-1202` | — (also secondary in C-12) |
| **F-01** | Spend visibility and pre-execution cost gates | FUNCTIONAL OVERLAP | `OPP-02`, `OPP-1703`, `OPP-1401` | — |
| **F-02** | Agent observability dashboards | FUNCTIONAL OVERLAP | `OPP-10`, `OPP-901`, `OPP-1001`, `OPP-802` | — |
| **F-03** | Structured playtest feedback capture | FUNCTIONAL OVERLAP | `OPP-401`, `OPP-1204` | — |
| **F-04** | Viewer suggestion processing | FUNCTIONAL OVERLAP | `OPP-12`, `OP-005` | — |
| **F-05** | Game economy modeling and checking | FUNCTIONAL OVERLAP | `OPP-204`, `OPP-1005` | — |
| **F-06** | Overlap / z-fighting defect detection | FUNCTIONAL OVERLAP | `OPP-09`, `OPP-1302` | — |
| **F-07** | Pre-ingest asset normalization and validation | FUNCTIONAL OVERLAP | `OP-003`, `OPP-403` | — |
| **F-08** | Image/sketch annotation to structured specification | FUNCTIONAL OVERLAP | `OPP-04`, `OPP-1705` | — |
| **F-09** | Play-mode human/agent contention management | FUNCTIONAL OVERLAP | `OP-002`, `OPP-202` | — |
| **F-10** | Concurrent-edit conflict prevention | FUNCTIONAL OVERLAP | `OPP-201`, `OPP-301` | — |
| **F-11** | Structured game-spec generation from loose input | FUNCTIONAL OVERLAP | `OPP-502`, `OPP-1604` | — |
| **F-12** | Side-by-side visual comparison with approval | FUNCTIONAL OVERLAP | `OPP-801`, `OPP-1704` | `OPP-1206` (feeds `OPP-801`) |
| **C-01** | Cross-session agent knowledge management | COMPLEMENTARY | `OP-001`, `OPP-1105`, `OPP-1201`, `OPP-1205` | S-01 members; `OPP-1502` (uncertain) |
| **C-02** | Setup and execution preflight suite | COMPLEMENTARY | `OPP-01`, `OPP-03`, `OPP-501`, `OPP-06`, `OPP-1003`, `OPP-1101`, `OPP-1004` | — |
| **C-03** | Delegated-code safety | COMPLEMENTARY | `OPP-602`, `OPP-1106` | — |
| **C-04** | Multi-agent coordination and routing modules | COMPLEMENTARY | `OPP-302`, `OPP-1002`, `OPP-701` | `OPP-201`, `OPP-301`, `OPP-10` |
| **C-05** | Playtest workbench modules | COMPLEMENTARY | `OPP-05`, `OPP-206`, `OPP-303`, `OPP-803`, `OPP-1203`, `OP-004`, `OPP-402` | `OPP-401`, `OPP-1204`, `OP-002`, `OPP-202`, `OPP-1304` |
| **C-06** | Asset lifecycle pipeline | COMPLEMENTARY | `OPP-11`, `OPP-203`, `OPP-603`, `OP-007`, `OPP-904`, `OPP-1502`, `OPP-1206` | `OP-003`, `OPP-403`, `OPP-801`, `OPP-1704`, `OPP-902`, `OPP-1103`, `OPP-09`, `OPP-1302`, `OPP-1105` |
| **C-07** | Pre-import asset sanity validators | COMPLEMENTARY | `OPP-902`, `OPP-1103` | — |
| **H-01** | Design scoping and authoring workspace (family hypothesis) | PRODUCT-FAMILY HYPOTHESIS | `OPP-07` | `OPP-04`, `OPP-502`, `OPP-1604`, `OPP-1705`, `OPP-204`, `OPP-1005` |
| **C-09** | AI video creation and finishing suite | COMPLEMENTARY | `OPP-1402`, `OPP-1403`, `OPP-1404` | `OPP-1401` |
| **C-10** | Lighting authoring, scope, and test modules | COMPLEMENTARY | `OPP-205`, `OPP-1504`, `OPP-1304` | `OPP-1203` |
| **C-11** | Local machine resource management | COMPLEMENTARY | `OPP-601`, `OPP-1602`, `OPP-1701` | — |
| **C-12** | Creator prompt-assistance toolkit | COMPLEMENTARY | `OPP-1301`, `OPP-804`, `OPP-1303` | `OPP-1104`, `OPP-1202`, `OPP-502` |
| **H-02** | Scene QA check suite (family hypothesis) | PRODUCT-FAMILY HYPOTHESIS | `OPP-304` | `OPP-09`, `OPP-1302` |
| **ISO** | Isolated (no counterpart) | ISOLATED | `OP-006`, `OPP-702`, `OPP-703`, `OPP-704`, `OPP-903`, `OPP-1501`, `OPP-1503`, `OPP-1601`, `OPP-1603`, `OPP-1702` | — |
| **R-01…R-14** | Related-only relationships (Part F) | RELATED ONLY | see Part F | — |

**Counts:** 2 same-idea clusters (4 records), 12 functional-overlap clusters (27 records), 11 complementary clusters (44 records), 2 cross-linked product-family hypotheses (anchor records `OPP-07` and `OPP-304`; 8 cross-linked participants whose primary assignments lie elsewhere), 10 isolated records, 14 related-only relationship entries. 4 + 27 + 44 + 2 + 10 = 87.

## Part I — Findings and implications for Phase 5B

### Strongest coherent capability clusters

- **C-02 (setup/preflight suite)** is the strongest coherent family: seven records, one shared workflow (verify before acting), and **two of the three High-band opportunities in the ranking** — `OPP-1003` (69 / High / MEDIUM) and `OPP-1101` (69 / High / MEDIUM); the third High-band opportunity is `OPP-601` (68 / High / MEDIUM) in C-11 — plus `OPP-06` (61) and `OPP-01`/`OPP-03` (57/56).
- **C-11 (local resource management)** pairs the third High-band record (`OPP-601` 68 / High / MEDIUM) with two Medium 59s in a direct measure-then-clean workflow (`OPP-1602` → `OPP-1701`).
- **F-01 (spend gates)** has the clearest cross-stream evidentiary anchor (`OPP-02` is Phase 3's strongest same-opportunity multi-stream recurrence) even though member scores are Medium/Low and all evidence is same-creator.
- **F-02 (agent observability)** and **C-05 (playtest workbench)** are the broadest operational families: four and seven primary members respectively, with coherent workflows but intentionally modular functions.
- **S-01 (context handoff)** is the cleanest same-idea pair — near-identical proposed capability, both Medium band, with no conflicting mechanism.

### Opportunities that may form larger product families

- **Agent operations family:** C-01 + S-01 + F-02 + C-04 + F-10 — knowledge management, handoff, observability, coordination, and conflict prevention around parallel agents. Phase 3's "Agent Workspace Operations Console" concept matches; members remain separable modules.
- **Safe execution family:** C-02 + C-03 (+ F-07 as asset-stage checks) — preflight, permissions, scanning, and staged checks before the agent acts (Phase 3 Concept B).
- **Asset pipeline family:** C-06 + C-07 + F-07 + F-12 + F-06 + H-02 — discovery → generation → validation → comparison → upload → versioning (Phase 3 Concept E), with F-clusters marking the functions that genuinely overlap.
- **Playtest family:** C-05 + F-03 + F-09 — run, control, capture, and verify playtests (Phase 3 Concept D).
- **Design family:** H-01 + F-08 + F-11 + F-05 — annotation, scoping, spec generation, and economy modeling (Phase 3 Concept C).
- **Video suite:** C-09 with `OPP-1401` as its spend-gate stage (Phase 3 Concept G).

### Opportunities that should remain separate

- The 10 isolated records (Part G), each with a distinct technical surface — notably `OPP-1702` (61 / Medium) and `OPP-704` (54 / Medium), which score well but have no functional counterpart.
- All RELATED ONLY pairs in Part F — especially R-01 (the two "alias" records) and R-06 (`OPP-1501` vs spend), where shared vocabulary hides different mechanisms.
- Every F-cluster member remains individually identifiable: F-clusters mark shared *functionality*, not shared *problems*, and several (F-04, F-05, F-07, F-11) rest on N/A-scored records whose problems are not yet established.

### Potential gaps and ambiguous relationships

1. **S-02 duplicate question (highest-priority ambiguity):** the register's possible-duplicate flag between `OPP-1104` and `OPP-1202` is upheld as a same-idea finding but is explicitly unmerged and uncertain; Phase 3 dissents.
2. **Reclassifications from Phase 3:** `OPP-1604` (→F-11), `OPP-1705` (→F-08), `OPP-1504` (→C-10) leave Phase 3's isolated list; `OPP-703` joins isolation. Each is justified above and remains reversible if validation shows the overlaps were superficial.
3. **Register conservative readings preserved:** `OPP-1005`↔`OPP-204` (register: related-only; here: functional overlap, uncertain) and `OPP-201`/`OPP-301` (register: slash-paired distinct; here: overlap of guard responsibility with distinct mechanisms).
4. **Composite records** (`OP-006`, `OP-003`, `OPP-05`, `OPP-303`, `OPP-304`, `OPP-1001`, `OPP-1002`, `OPP-1004`, `OPP-1103`, `OPP-1404`, `OPP-1304`) bundle sub-problems; record-level cluster membership may mask splits that validation must resolve — especially `OP-006`, which stays isolated partly because its two halves point to different families.
5. **Reclassified single-primary groupings:** the former C-08 and C-13 complementary clusters each had only one primary member while their other participants were primarily assigned to F-clusters. Per review, they are now recorded as cross-linked product-family hypotheses **H-01** and **H-02** — candidate families for later evaluation, not clusters — so no secondary participant is presented as a primary member. Complementary-cluster count is therefore 11 clusters / 44 records; every canonical ID still has exactly one primary assignment.
6. **Evidence ceiling:** all 87 records are `DISCOVERED / UNVALIDATED`; 14 remain `N/A / INSUFFICIENT` in Phase 4B; nothing in this clustering upgrades any of them. Same-creator repetition throughout is not independent-user corroboration.

### How findings could inform subsequent product-group formation

- Phase 5B can treat **same-idea clusters (S-01, S-02)** as duplicate-risk candidates requiring resolution before any grouping, while preserving both canonical IDs regardless of outcome.
- **Functional-overlap clusters** indicate where one product could absorb two functions — but each F-cluster entry lists the distinctions that would have to survive product scoping.
- **Complementary clusters** are the natural building blocks for product groups: each already states why members stay individually identifiable, giving Phase 5B modular boundaries rather than merge instructions.
- **Isolated records** should be evaluated as standalone candidates or explicitly excluded — they will not gain support from cluster coherence.
- **Product-family hypotheses (H-01, H-02)** are candidate families only: their cross-linked membership must be confirmed record-by-record in Phase 5B before any grouping is treated as established.
- Member scores/bands/confidence are displayed side by side throughout so grouping strength can be judged against individual record strength; no group score exists and none should be inferred.

---

*Phase 5A complete. This artifact is analytical only: it does not select products, approve development, recommend implementation, or change any canonical record, score, band, confidence label, or lifecycle status. Awaiting Project Director review before Phase 5B.*
