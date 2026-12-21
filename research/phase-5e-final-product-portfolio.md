# Phase 5E — Final Product Portfolio

**Status:** Final consolidation and ordered roadmap for Project Director review. This document consolidates the authorised results of Phases 5A–5D; it does not validate, approve, reject, select for development or authorise implementation of any product or opportunity. All 87 canonical opportunities remain `DISCOVERED / UNVALIDATED`.

---

## Part A — Purpose, scope and source basis

### A1. Purpose and consolidation boundary

Phase 5E produces the final consolidated product portfolio and ordered product roadmap from the existing research and decisions. It answers two documentation questions only:

1. What are the 15 product concepts, in the approved Phase 5C order, with their Phase 5D primary categories, opportunity references, record-level Phase 4B evidence, capabilities, boundaries and caveats?
2. How can that exact order be presented as practical implementation-planning stages without creating a new ranking or inventing dependencies?

The portfolio is based on existing research and decisions, **not new market or technical validation**. Phase 5E introduces no new scoring, validation methodology, opportunity relationship, product concept, lifecycle decision or implementation commitment. It does not average, sum, reweight or otherwise calculate product-level values from opportunity scores, and it does not use opportunity counts as a proxy for product importance.

The roadmap is a planning presentation, not approval to begin implementation. A separate Project Director decision is required before any implementation, repository, deployment or Phase 6 work.

### A2. How the research stages relate

| Research stage | What it established | What Phase 5E preserves |
|---|---|---|
| Opportunity discovery | Canonical problem records and their IDs, evidence and `DISCOVERED / UNVALIDATED` lifecycle/validation statuses. | All 87 IDs and records; no merge, deletion, renumbering or status change. |
| Phase 3 cross-stream analysis | Themes, relationships and eight broad conceptual directions. | Relationships as hypotheses and traceability context, not validation or merge instructions. |
| Reconstructed Phase 2 inventory | Documentary reconstruction of source locators, record coverage and relationship references. | Its provenance limitation and distinction between locator existence and event verification. |
| Phase 4A/4B ranking | The approved individual-opportunity framework and actual per-record scores, competition ranks, bands and confidence labels. | Every value unchanged; no product-level score, average, sum, band or confidence grade. |
| Phase 5A clustering | Same-idea, functional-overlap and complementary clusters, product-family hypotheses, isolated records and related-only boundaries. | Cluster results and dispositions without treating relatedness as duplication or product membership. |
| Phase 5B product formation | Fifteen boundary-defined concepts, 50 internal components, primary/supporting/cross-link roles, optional integration hypotheses and 21 Part F dispositions. | Concept names, boundaries, assignments, components, `I-1`–`I-4` and all 21 deferrals. |
| Phase 5C prioritisation | One qualitative ordinal order for the 15 concepts and review of the deferred records. | The exact relative order; no reprioritisation or new weighted product ranking. |
| Phase 5D classification | One primary delivery category per concept, two justified secondary components and architectural boundaries. | Primary categories, `PC-06.2` and `PC-13.2`, and the local/cloud/agent-procedural distinctions. |
| Phase 5E consolidation | The authoritative portfolio, category inventory, staged roadmap, disposition inventory and final decision register. | Consolidation only; no new evaluation or implementation authorisation. |

### A3. Source documents and traceability

| Source | Use in this portfolio |
|---|---|
| [Phase 4B opportunity ranking](phase-4b-opportunity-ranking.md) and [opportunity ranking framework](opportunity-ranking-framework.md) | Authoritative individual scores, competition ranks, priority bands and confidence labels; context for what those values mean. |
| [Phase 5A opportunity clustering](phase-5a-opportunity-clustering.md) | Cluster relationships, same-idea duplicate-risk pairs and related-only boundaries. |
| [Phase 5B product group formation](phase-5b-product-group-formation.md) | Product names and shapes, primary/supporting/cross-link roles, internal components, optional integrations and the 21 Part F dispositions. |
| [Phase 5C product prioritisation](phase-5c-product-prioritisation.md) | The exact 1–15 portfolio order, qualitative priority rationale and deferred-record handling. |
| [Phase 5D product classification](phase-5d-product-classification.md) | Primary categories, the two approved secondary components, category totals and architectural considerations. |
| [Phase 3 cross-stream opportunity analysis](cross-stream-opportunity-analysis.md) | Earlier themes and conceptual directions used for traceability, not reopened as products. |
| [Reconstructed evidence reconciliation inventory](evidence-reconciliation-inventory-reconstructed.md) | Documentary provenance and its explicit limitations. |
| [Canonical opportunity register](opportunities/opportunity-register.md) and [87 canonical opportunity records](opportunities/discovered/) | Canonical IDs, record links and lifecycle/validation status checks. |

**Preflight confirmed for this consolidation:** PR #22 is `MERGED` into `main` (merged at `2026-12-21T19:24:42Z`; merge commit `9b6b297fbf96d993b808bf3ed1aa9e696f94ab6c`). The fetched `origin/main` matched that commit when preflight began, and the Phase 5D, 5C, 5B, 5A, Phase 4B and ranking-framework artifacts were all present. The assigned branch started at that same `main` commit with a clean working tree.

### A4. Reconstructed Phase 2 provenance limitation

The original corrected Phase 2 evidence-reconciliation inventory was **not recovered**. The available [reconstructed inventory](evidence-reconciliation-inventory-reconstructed.md) is a controlled documentary reconstruction, not the original Phase 2 artifact. Its audit checked **98 primary locators across 87 opportunities** in archived reports, and its record/register coverage reconciles. Those checks establish referenced OBS headings and documentary coverage only; they do not verify the underlying events, quotes, causes or needs, and do not constitute source-footage, transcript, billing, provider-account, hardware-telemetry or technical validation. Its pair and relationship counts are documentary-reference audits only—not duplicate counts, independent corroboration, evidence of common causes or ranking inputs.

Accordingly, this portfolio inherits report-level provenance and mapping caveats rather than upgrading them. Same-creator repetition is not independent-user recurrence, and no claim of market demand, adoption, willingness to pay, commercial viability, novelty or proven technical feasibility is made.

---

## Part B — Final ordered product portfolio

The sections below follow the Phase 5C order exactly. **Primary anchors** are the Phase 5B core primary records. **Supporting/optional records marked “primary here”** retain their single primary placement inside that product but are not essential anchors. **Cross-links only** have their primary placement in another product or in Part F; they are not supporting assignments and are not counted again.

Each product’s ranking table covers its core and supporting/primary-here records. Cross-link ranking evidence remains in the owning product’s table or in [Part E](#part-e--deferred-and-unassigned-opportunities), so the 66 product-placed records and 21 Part F records reconcile to all 87 canonical IDs without double-counting. Score rank is the Phase 4B competition rank among 73 comparable scores. `N/A` is not zero. No product-level score, rank, band or confidence label is created.

### B1. Position 1 — PC-01 — AI Coding Workspace Preflight & Target Guard

- **Portfolio position:** 1 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-01` — AI Coding Workspace Preflight & Target Guard.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — a modular suite of read-only checks and a target manifest.
- **Approved secondary component:** None justified. `PC-01.4` is an internal configuration component of the desktop primary, not a secondary Skill.

**Problem.** Creators configuring AI coding agents with game engines face environment, connector, permission-folder, workspace-path and build-target mismatches that can cause failed setup, writes to the wrong directory, or builds for the wrong engine or fallback stack.

**Product purpose.** Verify local prerequisites, connector health, approved folders, editor-to-agent workspace-path alignment and the declared target engine/stack before an agent starts building, failing loudly with actionable diagnostics.

- **Primary opportunity IDs:** [OPP-1003](opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md), [OPP-1101](opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md), [OPP-06](opportunities/discovered/OPP-06-approved-upload-folders.md), [OPP-01](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md), [OPP-03](opportunities/discovered/OPP-03-windows-agent-preflight.md), [OPP-501](opportunities/discovered/OPP-501-mcp-fallback-preflight.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1004](opportunities/discovered/OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) — Part F `F-D1`; UE5 runtime/build recovery; [OPP-602](opportunities/discovered/OPP-602-scoped-agent-permission-policies.md) — `PC-02`; security policy; [OPP-1106](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) — `PC-02`; untrusted-input safety; [OP-003](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md) — `PC-14`; asset upload QA/staging; [OPP-1201](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md) — `PC-05`; skill/loop installation, `R-10`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-01.1 | [OPP-01](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) | Primary anchor | 16 | 57/100 | Medium | MEDIUM |
| PC-01.1 | [OPP-03](opportunities/discovered/OPP-03-windows-agent-preflight.md) | Primary anchor | 19 | 56/100 | Medium | MEDIUM |
| PC-01.2 | [OPP-501](opportunities/discovered/OPP-501-mcp-fallback-preflight.md) | Primary anchor | 48 | 49/100 | Low | MEDIUM |
| PC-01.2 | [OPP-06](opportunities/discovered/OPP-06-approved-upload-folders.md) | Primary anchor | 6 | 61/100 | Medium | MEDIUM |
| PC-01.3 | [OPP-1003](opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md) | Primary anchor | 1 | 69/100 | High | MEDIUM |
| PC-01.4 | [OPP-1101](opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md) | Primary anchor | 1 | 69/100 | High | MEDIUM |

#### Core intended capabilities

- `PC-01.1` **MCP & environment onboarding check:** detect client/engine setup gaps and shell tooling (`git`, `bash`, `PATH`, Node/Python) (`OPP-01`, `OPP-03`).
- `PC-01.2` **Connector-health & folder-permission validator:** ping MCP reachability rather than trusting UI badges, flag fallback to GUI Computer Use and inspect approved upload-folder mappings (`OPP-501`, `OPP-06`).
- `PC-01.3` **Workspace path match guard:** compare the editor-open project path with the agent write target and warn or block on divergence (`OPP-1003`).
- `PC-01.4` **Explicit tech-stack / build-target lock:** pin the target engine/stack, such as `UE5.9`, in a project manifest to prevent unapproved WebGL/HTML prototype substitution (`OPP-1101`).

**Boundaries and exclusions.** Preflight is read-only by default. It does not silently alter permissions, install software or intercept GUI clicks. It excludes delegated-code security (`PC-02`), asset normalization/staging and permanent upload checks (`PC-14`), UE5 runtime crash recovery (`OPP-1004`, deferred) and map-scope budgets (`PC-08`, `R-12`).

**Architectural and integration considerations.** The documented substrate is the creator’s local workstation: shell/tooling state, connector reachability, approved-folder mappings and the editor-open path must be checked independently of the agent being checked. A local pre-run hook and project manifest are sufficient conceptual boundaries; no cloud state is required. Optional `I-2` pairing with `PC-02` is only a shared pre-run hook, and `OPP-06` folder-path state may inform `PC-14` staging. Windows/macOS path semantics and client-specific information exposure remain architectural considerations, not dependencies newly imposed here.

**Material caveats carried forward (not mandatory validation gates):**

- Whether clients expose the open-project path, approved-folder lists and MCP routing health is unresolved; whether an agent would honour a target manifest is untested. These are carried-forward caveats, not new validation gates.
- The two lead observations are single-episode, report-only records with recurrence 1/5; their high scores reflect severity/workflow ratings, not breadth. Unsupported STREAM-009 window-edge/orphan citations are not corroboration.
- Roblox Quick Connect, the official setup plugin and client remediation hints may overlap `OPP-01`/`OPP-03`. The STREAM-006 folder error and `OPP-1003` workspace divergence are not established as the same problem.
- Phase 5D records a close Skill-versus-Desktop call: an agent grading its own path/target context would be circular for the lead failures, whereas the independent local check is the essential substrate.

---

### B2. Position 2 — PC-07 — Local Machine Resource & Storage Manager

- **Portfolio position:** 2 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-07` — Local Machine Resource & Storage Manager.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — two distinct host layers: runtime governance and storage measure-then-clean.
- **Approved secondary component:** None justified.

**Problem.** Running many concurrent game-engine instances, AI agents and OBS on one workstation is reported alongside freezes, low memory, peripheral dropouts, critically low disk space and risky natural-language cleanup requests that could touch Git history or the wrong projects.

**Product purpose.** Monitor local workstation CPU/RAM/GPU/thermal/OBS headroom and disk usage, warn before spawning extra heavy processes, and offer dry-run, classification-tagged, confirmation-gated cleanup of caches and unpinned build artefacts.

- **Primary opportunity IDs:** [OPP-601](opportunities/discovered/OPP-601-local-resource-governor.md), [OPP-1602](opportunities/discovered/OPP-1602-build-artifact-disk-usage-auditor.md), [OPP-1701](opportunities/discovered/OPP-1701-safe-dry-run-repo-build-cleaner.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1702](opportunities/discovered/OPP-1702-ue5-draw-call-performance-target-auditor.md) — Part F `F-I1`; draw calls; [OPP-1603](opportunities/discovered/OPP-1603-cctv-capture-performance-profiler.md) — Part F `F-I2`; CCTV capture profiler; [OPP-703](opportunities/discovered/OPP-703-roblox-network-replication-profiler.md) — Part F `F-I2`; network replication, `R-02`; [OPP-1206](opportunities/discovered/OPP-1206-sequential-style-variant-batch-runner.md) — `PC-13`; sequential variant runner

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-07.1 | [OPP-601](opportunities/discovered/OPP-601-local-resource-governor.md) | Primary anchor | 3 | 68/100 | High | MEDIUM |
| PC-07.2 | [OPP-1602](opportunities/discovered/OPP-1602-build-artifact-disk-usage-auditor.md) | Primary anchor | 10 | 59/100 | Medium | LOW |
| PC-07.3 | [OPP-1701](opportunities/discovered/OPP-1701-safe-dry-run-repo-build-cleaner.md) | Primary anchor | 10 | 59/100 | Medium | MEDIUM |

#### Core intended capabilities

- `PC-07.1` **Runtime load & multi-instance governor:** observe CPU/RAM/GPU/thermals, Studio/engine instance counts and OBS encoder headroom; support staggered startup and user-confirmed pause/limit alerts (`OPP-601`).
- `PC-07.2` **Disk-usage auditor:** inspect storage consumption, warn on low free space and optionally flag relocation candidates (`OPP-1602`).
- `PC-07.3` **Dry-run repo & build cleaner:** classify caches, unpinned builds and Git-tracked sources in dry-run mode and require explicit confirmation before deleting or moving anything (`OPP-1701`).

**Boundaries and exclusions.** Never silently delete, relocate or force-terminate without explicit user confirmation. Provider spend/credits (`PC-06`) and in-engine profilers (`OPP-1702`, `OPP-1603`, `OPP-703`, all Part F) remain separate.

**Architectural and integration considerations.** The substrate is the workstation itself. The documented shape is a local background service for runtime governance plus an on-demand storage audit/clean workflow, with no provider APIs. `PC-07.2` → `PC-07.3` is the approved internal measure-then-clean handoff, not a cross-product dependency. A possible “safe to spawn” signal to `PC-04` or `PC-13` remains an optional Phase 5B hypothesis, not a dependency or validation gate; a displayed-near-`PC-06` panel must not merge unlike metrics.

**Material caveats carried forward (not mandatory validation gates):**

- No OS/OBS telemetry establishes what caused the reported freezes, dropouts or disk consumption; build artefacts and common resource causes remain hypotheses.
- Overlap with existing OS monitors, WizTree/WinDirStat, `git clean -n` and engine cache tools is unassessed.
- `OPP-1701` retains its approved post-audit ranking evidence: the overbroad deletion request was retracted before deletion and no loss occurred.

---

### B3. Position 3 — PC-08 — Game Design Brief & Spatial Layout Workspace

- **Portfolio position:** 3 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-08` — Game Design Brief & Spatial Layout Workspace.
- **Primary product category (Phase 5D):** Vercel Web App.
- **Phase 5B concept shape:** Potential integrated product — a modular design suite with two anchors and optional `N/A` modules.
- **Approved secondary component:** None justified.

**Problem.** Game creators repeatedly improvise map layouts in MS Paint, verbally re-explain coloured marks, shift world scale and building counts mid-build, or deliver long rambling voice pitches without a stable, reviewable design brief and spatial constraint specification.

**Product purpose.** Turn rough sketches, map screenshots and optionally loose briefs or voice descriptions into structured, reviewable spatial specs, world-budget guardrails and scoped MVP design documents for humans and agents.

- **Primary opportunity IDs:** [OPP-04](opportunities/discovered/OPP-04-map-annotation-bridge.md), [OPP-07](opportunities/discovered/OPP-07-map-scope-guardrails.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-502](opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md), [OPP-1604](opportunities/discovered/OPP-1604-long-voice-prompt-game-spec.md), [OPP-1705](opportunities/discovered/OPP-1705-sketch-to-layer-game-concept-annotator.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-301](opportunities/discovered/OPP-301-spatial-contract-validator.md) — `PC-04`; spatial contract validator; [OPP-204](opportunities/discovered/OPP-204-game-economy-wave-balance.md) — Part F `F-D3`; optional future worksheet only; [OPP-1005](opportunities/discovered/OPP-1005-game-economy-progression-simulator.md) — Part F `F-D3`; optional future worksheet only; [OPP-1104](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md) — `PC-09`; visual style and engine-prompt compilation; [OPP-1202](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md) — `PC-09`; visual terminology/prompt translation; `R-08` relates this record to `OPP-1604` within this product

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-08.1 | [OPP-04](opportunities/discovered/OPP-04-map-annotation-bridge.md) | Primary anchor | 4 | 64/100 | Medium | MEDIUM |
| PC-08.1 | [OPP-1705](opportunities/discovered/OPP-1705-sketch-to-layer-game-concept-annotator.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |
| PC-08.2 | [OPP-07](opportunities/discovered/OPP-07-map-scope-guardrails.md) | Primary anchor | 6 | 61/100 | Medium | MEDIUM |
| PC-08.3 | [OPP-502](opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |
| PC-08.3 | [OPP-1604](opportunities/discovered/OPP-1604-long-voice-prompt-game-spec.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |

#### Core intended capabilities

- `PC-08.1` **Spatial map annotation & layout export:** draw labelled zone/road/ring/river polygons on map screenshots and export structured layout JSON, coordinates and a prompt payload (`OPP-04`); optional 2.75D concept-layer annotation (`OPP-1705`, `N/A`).
- `PC-08.2` **World-scale & scope-budget guardrails:** record district budgets, scale assumptions, density targets and generation milestones (`OPP-07`).
- `PC-08.3` **Loose-input → structured game spec (supporting, `N/A`):** a multiple-choice MVP GDD wizard exporting `GAME_SPEC.md` and `NON_GOALS.md` (`OPP-502`), and a long voice-transcript scene/door/key dependency extractor (`OPP-1604`).

**Boundaries and exclusions.** Economy/wave-balance modelling (`OPP-204`, `OPP-1005`; `F-D3`) is deferred and has no shared spatial data model. Prompt translation (`PC-09`), engine build-target locks (`PC-01`) and live spatial conflict enforcement (`PC-04`) remain separate. STREAM-003’s “studs per player” idea is not a validated formula.

**Architectural and integration considerations.** The essential substrate is a browser workspace: canvas annotation over uploaded images, forms and persistent editable design documents, with structured exports as the integration surface. Hosted project storage supports a stable, reviewable brief. Layout JSON may optionally seed `PC-04` spatial contracts, and terminology may be consumed from `PC-09`; both are loose handoffs, not mandatory dependencies.

**Material caveats carried forward (not mandatory validation gates):**

- Coordinate, unit and elevation semantics and engine portability are unresolved.
- The three supporting modules are `N/A`, use different input modes and do not establish a failure or rework burden; they are not required for the two anchors.
- The desired output—annotation alone, structured JSON, traversal-time calculation or agent prompt payload—and overlap with existing diagramming/level-design/GDD tools remain unspecified in the approved research.

---

### B4. Position 4 — PC-03 — Parallel-Agent Observability Dashboard

- **Portfolio position:** 4 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-03` — Parallel-Agent Observability Dashboard.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — a read-only telemetry focus.
- **Approved secondary component:** None justified.

**Problem.** Creators running many parallel GUI and headless CLI agents cannot easily tell which workers are active, thinking, stalled, blocked, queued or finished, nor see model/effort, token consumption and live context-window composition in one place.

**Product purpose.** Aggregate read-only live status, heartbeats, active/done/blocked/queued counts, context-budget composition and headless CLI run logs across concurrent coding-agent sessions.

- **Primary opportunity IDs:** [OPP-901](opportunities/discovered/OPP-901-live-agent-wall-telemetry-dashboard.md), [OPP-802](opportunities/discovered/OPP-802-headless-cli-usage-visibility.md), [OPP-1001](opportunities/discovered/OPP-1001-unified-agent-heartbeat-context-budget.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-10](opportunities/discovered/OPP-10-spatial-agent-dashboard.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-302](opportunities/discovered/OPP-302-multi-agent-session-router.md) — `PC-04`; routing/ownership; [OPP-1002](opportunities/discovered/OPP-1002-hierarchical-studio-coordinator-tree.md) — `PC-04`; hierarchy/scheduling; [OPP-08](opportunities/discovered/OPP-08-context-and-handoff.md) — `PC-05`; context handoff; [OPP-404](opportunities/discovered/OPP-404-context-threshold-decision-log-handoff.md) — `PC-05`; context handoff; [OPP-701](opportunities/discovered/OPP-701-multi-provider-agent-task-bus.md) — `PC-04`; queued-feedback reference is not observability evidence

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-03.1 | [OPP-901](opportunities/discovered/OPP-901-live-agent-wall-telemetry-dashboard.md) | Primary anchor | 10 | 59/100 | Medium | MEDIUM |
| PC-03.2 | [OPP-802](opportunities/discovered/OPP-802-headless-cli-usage-visibility.md) | Primary anchor | 10 | 59/100 | Medium | MEDIUM |
| PC-03.3 | [OPP-1001](opportunities/discovered/OPP-1001-unified-agent-heartbeat-context-budget.md) | Primary anchor | 38 | 51/100 | Medium | LOW |
| PC-03.4 | [OPP-10](opportunities/discovered/OPP-10-spatial-agent-dashboard.md) | Supporting / optional (primary here; `N/A`; unverified spatial/rollback scope) | — | N/A | Needs further evidence | INSUFFICIENT |

#### Core intended capabilities

- `PC-03.1` **Live agent wall & job-status previews:** display active/done/blocked/queued worker cards, previews, failure counts and an activity feed (`OPP-901`).
- `PC-03.2` **Headless CLI & subagent log tracker:** surface model version, effort level and token/run visibility for CLI agents invisible in desktop UIs (`OPP-802`).
- `PC-03.3` **Heartbeat & context-budget breakdown:** distinguish working from stalled states, break down system/tools/MCP/memory context usage and show concurrency-limit status (`OPP-1001`, composite).
- `PC-03.4` **Spatial lot-ownership view (optional, unverified supporting scope):** map agent progress to spatial regions (`OPP-10`, `N/A`); mutating rollback remains outside the read-only core.

**Boundaries and exclusions.** The core is read-only. It excludes provider billing (`PC-06`), host CPU/RAM/disk governance (`PC-07`), task dispatch/work-stealing/write locking (`PC-04`) and persistent context-file writing (`PC-05`). It does not assume private vendor status APIs or spatial rollback feasibility.

**Architectural and integration considerations.** A local collector/viewer can poll local agent state, logs and external heartbeats continuously. A hosted mirror would require uploading local session data through a local collector and is not essential. Session content is sensitive, favouring local retention. Optional `I-1` links session/owner IDs to `PC-04` and context-budget readings to `PC-05` threshold triggers; these are handoffs, not merged control planes.

**Material caveats carried forward (not mandatory validation gates):**

- Vendor telemetry, status, token, subagent and context-breakdown exposure is unverified; this is the main integration unknown.
- `OPP-10` spatial controls and rollback are inferred; `OPP-1001` retains its composite-scope caveat.
- Phase 5D resolves the Web-versus-Desktop close call on substrate, not on the dashboard UI: the essential data originates in local processes and files.

---

### B5. Position 5 — PC-05 — Cross-Session Context Handoff & Project Memory Kit

- **Portfolio position:** 5 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-05` — Cross-Session Context Handoff & Project Memory Kit.
- **Primary product category (Phase 5D):** Skill.
- **Phase 5B concept shape:** Standalone product concept — a modular toolkit of agent-executed workflows over portable project files.
- **Approved secondary component:** None justified. `PC-05.5` is separable but remains agent-procedural; a richer catalogue UI would be additional scope.

**Problem.** Across long or fresh AI coding sessions, users report uncertainty about context buildup and compaction, fear losing durable decisions, repeatedly re-explain personal shorthand, see rejected art/models linger in context and struggle to install or invoke reusable builder-versus-critic loop skills.

**Product purpose.** Manage durable cross-session knowledge: reusable aliases, clean state/decision handoffs at context thresholds, selective pruning with approved-state pinning, confirmed correction capture and optional loop/skill invocation.

- **Primary opportunity IDs:** [OPP-08](opportunities/discovered/OPP-08-context-and-handoff.md), [OPP-404](opportunities/discovered/OPP-404-context-threshold-decision-log-handoff.md), [OP-001](opportunities/discovered/OP-001-cross-session-prompt-aliases.md), [OPP-1105](opportunities/discovered/OPP-1105-selective-context-reset-asset-pinning.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-1205](opportunities/discovered/OPP-1205-learn-from-correction-game-bible-compiler.md), [OPP-1201](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1001](opportunities/discovered/OPP-1001-unified-agent-heartbeat-context-budget.md) — `PC-03`; context-budget meter; [OPP-1106](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) — `PC-02`; scan third-party skills before installation; [OPP-01](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) — `PC-01`; onboarding analogy, `R-10`; [OPP-1502](opportunities/discovered/OPP-1502-base-mesh-material-skin-lock.md) — `PC-14`; uncertain relationship to `OPP-1105`; [OPP-804](opportunities/discovered/OPP-804-voice-alias-phonetic-dictionary.md) — `PC-09`; STT phonetic aliases, `R-01`, a different mechanism

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-05.1 | [OPP-08](opportunities/discovered/OPP-08-context-and-handoff.md) | Primary anchor | 33 | 53/100 | Medium | LOW |
| PC-05.1 | [OPP-404](opportunities/discovered/OPP-404-context-threshold-decision-log-handoff.md) | Primary anchor | 19 | 56/100 | Medium | LOW |
| PC-05.2 | [OP-001](opportunities/discovered/OP-001-cross-session-prompt-aliases.md) | Primary anchor | 35 | 52/100 | Medium | MEDIUM |
| PC-05.3 | [OPP-1105](opportunities/discovered/OPP-1105-selective-context-reset-asset-pinning.md) | Primary anchor | 58 | 46/100 | Low | LOW |
| PC-05.4 | [OPP-1205](opportunities/discovered/OPP-1205-learn-from-correction-game-bible-compiler.md) | Supporting (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |
| PC-05.5 | [OPP-1201](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md) | Supporting / optional separable component (primary here) | 10 | 59/100 | Medium | MEDIUM |

#### Core intended capabilities

- `PC-05.1` **Threshold-triggered durable-state handoff (`S-01`):** write versioned `STATE.md` / `DECISIONS.md` / memory-graph artefacts and initiate a clean session handoff near a configurable threshold (`OPP-08`, `OPP-404`; unmerged).
- `PC-05.2` **Portable prompt-alias bundle:** share shorthand commands such as `swarm`, `checkpoint` and `verify` across projects/threads (`OP-001`).
- `PC-05.3` **Selective context reset & asset pinning:** retire rejected assets from active context while preserving approved map geometry and gameplay code (`OPP-1105`).
- `PC-05.4` **Correction-to-Game-Bible capture (supporting, `N/A`):** draft diffs from detected corrections into `PROJECT_BIBLE.md` / `skills/` for explicit user approval (`OPP-1205`).
- `PC-05.5` **Reusable agent-loop & skill launcher (supporting, optional separable):** discover, configure and run builder-versus-critic loop templates with round/pass criteria (`OPP-1201`).

**Boundaries and exclusions.** STT phonetic correction (`PC-09`, `R-01`), live telemetry (`PC-03`), task routing/locks (`PC-04`) and security scanning (`PC-02`) are excluded. Do not claim that native `CLAUDE.md`, `skills/`, `/context`, `/compact` or session-resume features are absent, and do not use `OBS-1309` as evidence for `OPP-1201` or `OPP-1205`.

**Architectural and integration considerations.** The primary substrate is versioned Markdown in the project, not an application database. The host agent writes and reads those artefacts; no dedicated UI, hosted backend or additional local-system capability is essential. Optional `I-1` readings from `PC-03` may trigger `PC-05.1`; installs through `PC-05.5` should pass `PC-02` scanning, and `PC-13` versions may inform `PC-05.3` pruning. These remain loose handoffs. The `robonuggets/gauntlet-loop` metadata records CC-BY-4.0 attribution if redistributed.

**Material caveats carried forward (not mandatory validation gates):**

- The `S-01` pair remains LOW confidence, duplicate-risk and unmerged; native memory features overlap is unresolved.
- The strongest scored member, `OPP-1201`, is an optional side component; `OPP-1205` is `N/A` and documents no lost correction.
- Threshold and correction detection depend on host-agent context commands whose sufficiency is unverified; correction persistence requires user approval.

---

### B6. Position 6 — PC-06 — AI Spend Visibility & Pre-Execution Cost Guard

- **Portfolio position:** 6 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard.
- **Primary product category (Phase 5D):** Vercel Web App.
- **Phase 5B concept shape:** Standalone product concept with one approved secondary Skill component.
- **Approved secondary component:** `PC-06.2` — **secondary Skill** within the Vercel Web App primary: the agent-side pre-call cost-confirmation workflow for paid MCP calls.

**Problem.** Creators spending credits across multiple AI providers, MCP connectors and asynchronous media-render APIs report confusion over billing mode/balance, fast-burning spend totals, unverified job costs and remote jobs that continue consuming credits after a stop command.

**Product purpose.** Surface traceable session/provider spend and live balances, warn or enforce configurable thresholds during work, require pre-execution cost/model confirmation before paid MCP or asynchronous jobs submit, and track/cancel remote job IDs where provider APIs support it.

- **Primary opportunity IDs:** [OPP-02](opportunities/discovered/OPP-02-ai-session-cost-monitor.md), [OPP-1703](opportunities/discovered/OPP-1703-mcp-live-balance-preflight-cost-estimator.md), [OPP-1401](opportunities/discovered/OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1402](opportunities/discovered/OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) — `PC-15`; async video workflow; [OPP-801](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md) — `PC-13`; comparison may reduce wasted spend, but is not telemetry; [OPP-1501](opportunities/discovered/OPP-1501-api-concurrency-session-cap-batcher.md) — Part F `F-I2`; provider concurrency/rate caps, `R-06`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-06.1 | [OPP-02](opportunities/discovered/OPP-02-ai-session-cost-monitor.md) | Primary anchor | 16 | 57/100 | Medium | MEDIUM |
| PC-06.2 | [OPP-1703](opportunities/discovered/OPP-1703-mcp-live-balance-preflight-cost-estimator.md) | Primary anchor | 65 | 44/100 | Low | LOW |
| PC-06.3 | [OPP-1401](opportunities/discovered/OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md) | Primary anchor | 38 | 51/100 | Medium | LOW |

#### Core intended capabilities

- `PC-06.1` **Session spend monitor & threshold alerts:** track provider/account mode (subscription versus API), active session spend, alerts and configurable stop/circuit-breaker hooks (`OPP-02`).
- `PC-06.2` **MCP live balance & job-cost estimator:** display current balance and estimated job cost before paid MCP calls, with threshold approval (`OPP-1703`). Its approved secondary Skill workflow assembles the pending call/cost query, obtains the hosted estimate, checks the threshold, obtains approval and proceeds or aborts.
- `PC-06.3` **Async render job preflight & remote-cancel guard:** confirm model version, resolution, duration and cost before submission; record returned `job_id`s and invoke provider cancellation APIs where available (`OPP-1401`).

**Boundaries and exclusions.** Strictly separate from local host resources (`PC-07`), provider concurrency/session-cap batching (`OPP-1501`, Part F), blind 3D comparison (`PC-13`) and video storyboard/editing (`PC-15`). Reported overlay totals and spoken figures are not verified invoices, and an atomic kill switch for in-flight requests is not guaranteed.

**Architectural and integration considerations.** The hosted primary integrates provider billing/usage/job/cancel APIs, holds persistent threshold/alert/job state and concentrates provider credentials server-side. `PC-06.2` is the portfolio’s justified agent-side complement: enforcement strength depends on an unverified client pre-call hook, so it is a procedural gate rather than deterministic enforcement. Optional links to `PC-03` panels and `PC-15` render gates are handoffs only; metrics are never summed.

**Material caveats carried forward (not mandatory validation gates):**

- Real-time balance, per-session attribution and cancellation/refund semantics differ by provider and are unverified.
- Reported spend amounts are not invoices; the `OPP-1703` (`OBS-1707`) and `OBS-1703` (`OPP-601`) identities must not be conflated.
- Phase 5C records uniformly weak feasibility/effort ratings for the three components; those existing record-level ratings are not a new product score.

---

### B7. Position 7 — PC-04 — Multi-Agent Routing & Coordination Plane

- **Portfolio position:** 7 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-04` — Multi-Agent Routing & Coordination Plane.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Potential integrated product — modular control-plane components, not a mandatory monolith.
- **Approved secondary component:** None justified.

**Problem.** Creators driving multiple parallel chats/providers against one project lose track of session ownership, misroute prompts, lack hierarchy/scheduling visibility, face uncoordinated edits and rely on fragile ad-hoc mailbox files.

**Product purpose.** Provide modular primitives to label and route work, visualize coordinator→department→worker hierarchy, guard shared workspaces against conflicting writes and optionally pass structured tasks across providers.

- **Primary opportunity IDs:** [OPP-302](opportunities/discovered/OPP-302-multi-agent-session-router.md), [OPP-1002](opportunities/discovered/OPP-1002-hierarchical-studio-coordinator-tree.md), [OPP-201](opportunities/discovered/OPP-201-mcp-session-lock-coordinator.md), [OPP-301](opportunities/discovered/OPP-301-spatial-contract-validator.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-701](opportunities/discovered/OPP-701-multi-provider-agent-task-bus.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-901](opportunities/discovered/OPP-901-live-agent-wall-telemetry-dashboard.md) — `PC-03`; telemetry; [OPP-10](opportunities/discovered/OPP-10-spatial-agent-dashboard.md) — `PC-03`; spatial status; [OPP-04](opportunities/discovered/OPP-04-map-annotation-bridge.md) — `PC-08`; layout/zone source schema; [OPP-07](opportunities/discovered/OPP-07-map-scope-guardrails.md) — `PC-08`; world-budget context

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-04.1 | [OPP-302](opportunities/discovered/OPP-302-multi-agent-session-router.md) | Primary anchor | 6 | 61/100 | Medium | MEDIUM |
| PC-04.2 | [OPP-1002](opportunities/discovered/OPP-1002-hierarchical-studio-coordinator-tree.md) | Primary anchor | 38 | 51/100 | Medium | LOW |
| PC-04.3 | [OPP-201](opportunities/discovered/OPP-201-mcp-session-lock-coordinator.md) | Primary anchor | 52 | 48/100 | Low | MEDIUM |
| PC-04.3 | [OPP-301](opportunities/discovered/OPP-301-spatial-contract-validator.md) | Primary anchor | 25 | 54/100 | Medium | MEDIUM |
| PC-04.4 | [OPP-701](opportunities/discovered/OPP-701-multi-provider-agent-task-bus.md) | Supporting / optional weakest anchor (primary here; composite) | 73 | 39/100 | Low | LOW |

#### Core intended capabilities

- `PC-04.1` **Colour-coded session routing & ownership cues:** persistent labels, owned folder/domain bindings and mismatch warnings before sending to the wrong chat (`OPP-302`).
- `PC-04.2` **Hierarchical coordinator tree & scheduling queue:** `HQ → Department → Worker` grouping plus optional work-stealing/straggler-timeout queue (`OPP-1002`, composite).
- `PC-04.3` **Concurrent-edit conflict guards:** write-lease/ownership manifests such as `locks.json` (`OPP-201`) and JSON/YAML spatial bounding-box contract checks (`OPP-301`) to block conflicting mutations.
- `PC-04.4` **Cross-provider task bus (weakest anchor, optional):** structured claim/lock/release queue, persistent mailbox with acknowledgements/retries/dead-letter handling and checkpoint-queued feedback (`OPP-701`).

**Boundaries and exclusions.** Read-only observability (`PC-03`), context/memory handoff (`PC-05`), provider billing (`PC-06`), Studio Play-mode contention (`PC-10`) and direct desktop UI automation are excluded. No overwrite/data-loss event is documented, so guaranteed lock enforcement across manual editor edits must not be claimed.

**Architectural and integration considerations.** The enforcement point is local: send-time interception/labelling and persistent lock/queue state in the agent client/MCP write path. Client hooks, MCP write-path coverage and vendor task APIs are unverified. Optional `I-1` shares session/owner identity with `PC-03` and `PC-05`; `OPP-301` could consume standardized zone definitions from `PC-08`. Read-only observability and mutating coordination remain separate.

**Material caveats carried forward (not mandatory validation gates):**

- The components use different mechanics—UI interception, scheduling, write leases, spatial contracts and a message bus—and remain modular rather than a required runtime.
- `OPP-701` is the weakest, optional composite anchor.
- The `OBS-1102` (`OPP-701` versus `OPP-1002`) and STREAM-004 `#4:48:15` (`OPP-301` versus `OBS-401`/`OBS-407`) mapping conflicts remain preserved.

---

### B8. Position 8 — PC-10 — Playtest Session Control & QA Workbench

- **Portfolio position:** 8 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-10` — Playtest Session Control & QA Workbench.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Potential integrated product — explicitly modular, engine-specific component tracks.
- **Approved secondary component:** None justified.

**Problem.** Creators testing AI-built games report unsaved places before destructive AI runs, Play-mode conflicts, blocked or contended playtests, multiplayer spawn issues, tedious test navigation, lingering audio/pause-state bugs and out-of-context UI banners.

**Product purpose.** Provide modular runtime-testing and play-session controls: safe checkpoints, human/agent Play-mode ownership and edit staging, playtest queueing/smoke tests, in-game QA/tuning panels, private test access and post-playtest checklists.

- **Primary opportunity IDs:** [OPP-05](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md), [OPP-202](opportunities/discovered/OPP-202-playtest-safe-ai-edits.md), [OP-002](opportunities/discovered/OP-002-studio-play-mode-handoff.md), [OPP-303](opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md), [OPP-803](opportunities/discovered/OPP-803-roblox-qa-teleport-spawn-panel.md), [OP-004](opportunities/discovered/OP-004-post-playtest-audio-state-qa-checklist.md), [OPP-402](opportunities/discovered/OPP-402-ui-zone-state-visibility-matrix.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-206](opportunities/discovered/OPP-206-private-playtest-collaboration.md), [OPP-1203](opportunities/discovered/OPP-1203-f5-live-physics-gameplay-tuner.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-401](opportunities/discovered/OPP-401-voice-to-spatial-playtest-bug-reporting.md) — `PC-11`; narrated feedback; [OPP-1204](opportunities/discovered/OPP-1204-visual-playtest-recorder-annotator.md) — `PC-11`; clip feedback; [OPP-1304](opportunities/discovered/OPP-1304-ue5-audio-foley-lighting-test-strip-template.md) — Part F `F-D4`; lighting/foley test strip; [OPP-1004](opportunities/discovered/OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) — Part F `F-D1`; UE5 build/crash recovery, `R-09`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-10.1 | [OP-002](opportunities/discovered/OP-002-studio-play-mode-handoff.md) | Primary anchor | 58 | 46/100 | Low | LOW |
| PC-10.1 | [OPP-202](opportunities/discovered/OPP-202-playtest-safe-ai-edits.md) | Primary anchor | 19 | 56/100 | Medium | MEDIUM |
| PC-10.2 | [OPP-05](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md) | Primary anchor | 16 | 57/100 | Medium | LOW |
| PC-10.2 | [OPP-303](opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md) | Primary anchor | 33 | 53/100 | Medium | LOW |
| PC-10.2 | [OPP-206](opportunities/discovered/OPP-206-private-playtest-collaboration.md) | Supporting / optional separable (primary here) | 58 | 46/100 | Low | LOW |
| PC-10.3 | [OPP-803](opportunities/discovered/OPP-803-roblox-qa-teleport-spawn-panel.md) | Primary anchor | 25 | 54/100 | Medium | LOW |
| PC-10.3 | [OPP-1203](opportunities/discovered/OPP-1203-f5-live-physics-gameplay-tuner.md) | Supporting / optional separable (primary here) | 48 | 49/100 | Low | LOW |
| PC-10.4 | [OP-004](opportunities/discovered/OP-004-post-playtest-audio-state-qa-checklist.md) | Primary anchor | 25 | 54/100 | Medium | MEDIUM |
| PC-10.4 | [OPP-402](opportunities/discovered/OPP-402-ui-zone-state-visibility-matrix.md) | Primary anchor | 38 | 51/100 | Medium | LOW |

#### Core intended capabilities

- `PC-10.1` **Play-mode contention & safe-edit track (`F-09`):** `AI QA` versus `Human` viewport ownership banner/lock (`OP-002`) and queued/staged edits applied safely around Play mode (`OPP-202`).
- `PC-10.2` **Checkpoints, queue & access track:** pre-run `.rbxl` snapshot/checkpoint and walkability QA (`OPP-05`, composite), playtest FIFO queue and multiplayer plot/spawn smoke tests (`OPP-303`, composite), plus optional private test-build collaborator publishing (`OPP-206`).
- `PC-10.3` **In-game QA & live tuning track:** owner-gated spawn/teleport panel (`OPP-803`) and a drop-in `F5` physics/gameplay slider overlay exporting tuned JSON (`OPP-1203`).
- `PC-10.4` **State checklists & UI-visibility track:** post-playtest audio/pause-state checklist (`OP-004`) and `ScreenGui` zone/state visibility matrix linter (`OPP-402`).

**Boundaries and exclusions.** Narrated capture (`PC-11`), static scene/geometry/biome QA (`PC-12`), lighting presets/scope/test corridors (`F-D4`), mobile-first UI standards (`OPP-704`), draw-call/network/CCTV profilers, soundboard auditioning (`OPP-1503`) and UE5 crash recovery (`OPP-1004`) remain separate. Roblox Luau/Studio modules are not assumed to port to UE5/Unity.

**Architectural and integration considerations.** The workbench operates against the running editor/game session. Documented integration surfaces are Studio MCP `save_place`/playtest surfaces, `StudioTestService`, Version History and Team Create as applicable, Luau plugin/runtime hooks and bindable game constants. Optional `I-3` attaches `PC-11` capture sessions and `PC-12` scene checks through a shared playtest/build record. The four tracks remain modular; the workbench is not a mandate to reproduce the old 22-record umbrella.

**Material caveats carried forward (not mandatory validation gates):**

- Composites `OPP-05` and `OPP-303` retain internal splits; native MCP `stop_playtest`/`save_place` overlap is unresolved.
- `OPP-1203` is cross-engine, its source complexity framing is understated, and its reset claim and engine-native alternative are unverified.
- Phase 5C notes nine scoreable records but no member above 57 and a LOW-dominated confidence profile; breadth does not create a product score.

---

### B9. Position 9 — PC-13 — 3D Asset Review, Comparison & Version Gallery

- **Portfolio position:** 9 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-13` — 3D Asset Review, Comparison & Version Gallery.
- **Primary product category (Phase 5D):** Vercel Web App.
- **Phase 5B concept shape:** Standalone product concept — human visual judgement and asset history, with one approved secondary Desktop component.
- **Approved secondary component:** `PC-13.2` — **secondary Full Desktop Application** within the Vercel Web App primary: in-engine Roblox showroom generation for in-world scale and context.

**Problem.** Creators iterating on AI-generated 3D assets and style directions report no fair blind comparison before spending credits, style-cohesion regressions on asset swaps, incomplete in-world showcases, difficulty viewing intermediate character iterations and ad-hoc requests for sequential style variants.

**Product purpose.** Provide one visual workspace to compare 3D candidates and style swaps fairly, display categorized assets for visual QA, retain versioned snapshots for side-by-side comparison and rollback, and optionally queue sequential style-variant snapshots for comparison.

- **Primary opportunity IDs:** [OPP-801](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md), [OPP-1704](opportunities/discovered/OPP-1704-2d-3d-art-style-cohesion-gate.md), [OPP-603](opportunities/discovered/OPP-603-roblox-asset-showroom-generator.md), [OP-007](opportunities/discovered/OP-007-model-version-gallery-and-rollback.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-1206](opportunities/discovered/OPP-1206-sequential-style-variant-batch-runner.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-904](opportunities/discovered/OPP-904-roblox-upload-idempotency-guard.md) — `PC-14`; content-hash manifests; [OP-003](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md) — `PC-14`; upload staging; [OPP-1105](opportunities/discovered/OPP-1105-selective-context-reset-asset-pinning.md) — `PC-05`; pinning/archiving rejected versions; [OPP-11](opportunities/discovered/OPP-11-3d-asset-catalog.md) — Part F `F-D5`; upstream asset discovery; [OPP-203](opportunities/discovered/OPP-203-image-to-3d-asset-bridge.md) — Part F `F-D5`; upstream generation APIs

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-13.1 | [OPP-801](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md) | Primary anchor | 5 | 62/100 | Medium | MEDIUM |
| PC-13.1 | [OPP-1704](opportunities/discovered/OPP-1704-2d-3d-art-style-cohesion-gate.md) | Primary anchor | 19 | 56/100 | Medium | MEDIUM |
| PC-13.2 | [OPP-603](opportunities/discovered/OPP-603-roblox-asset-showroom-generator.md) | Primary anchor | 25 | 54/100 | Medium | LOW |
| PC-13.3 | [OP-007](opportunities/discovered/OP-007-model-version-gallery-and-rollback.md) | Primary anchor | 48 | 49/100 | Low | LOW |
| PC-13.4 | [OPP-1206](opportunities/discovered/OPP-1206-sequential-style-variant-batch-runner.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |

#### Core intended capabilities

- `PC-13.1` **Side-by-side visual comparison & approval gate (`F-12`):** blind A/B 3D model evaluation for generator fairness (`OPP-801`) and a 2D/3D before-and-after style-cohesion gate with approval/rollback (`OPP-1704`).
- `PC-13.2` **Categorized asset showroom gallery:** in-engine/preview grid displaying completed asset categories and relative sizes (`OPP-603`). The approved secondary is narrow: only the in-engine Roblox showroom-generation component.
- `PC-13.3` **Model version gallery & rollback:** preserve intermediate iterations (`v1`…`vN`) for side-by-side inspection and rollback (`OP-007`).
- `PC-13.4` **Sequential style-variant batch runner (supporting, `N/A`):** apply art-style presets sequentially against a locked gameplay branch and feed standardized screenshots into `OPP-801` (`OPP-1206`).

**Boundaries and exclusions.** Deterministic geometry/rig/upload-hash checks (`PC-14`), marketplace cataloguing (`OPP-11`) and image-to-3D generation brokerage (`OPP-203`) remain outside. Spend telemetry (`PC-06`) and context-window purging (`PC-05`) are not absorbed. No unified asset ID/data model across GLB/Three.js, Blender/UE5 and Roblox is assumed; `PC-13.4` receives no secondary classification.

**Architectural and integration considerations.** The hosted core uses browser 3D viewing, blinding/randomised presentation and a versioned asset store with side-by-side history and approval outputs. Optional `I-4` hands approved assets and content hashes to `PC-14`; rollback is an exported asset version returned to the creator’s toolchain. `PC-13.2` executes inside Roblox Studio because in-world scale and context cannot be fulfilled by a web preview grid. Human visual review and deterministic checks remain separate.

**Material caveats carried forward (not mandatory validation gates):**

- A single asset-identity schema across web, Blender/UE5 and Roblox remains unresolved; rendering fidelity for colour, scale and materials bounds judgement validity.
- `OPP-1206` is request-only—the video ended before execution—and its VRAM-exhaustion framing is borrowed and unverified.
- The `OBS-1309` mapping conflict (`OP-007` versus `OPP-1201`/`OPP-1205`) remains open; an actual intermediate-model overwrite is not established.

---

### B10. Position 10 — PC-09 — Creator Prompt & Art-Direction Assistant

- **Portfolio position:** 10 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-09` — Creator Prompt & Art-Direction Assistant.
- **Primary product category (Phase 5D):** Vercel Web App.
- **Phase 5B concept shape:** Standalone product concept — a modular language/prompt layer with a visual workspace.
- **Approved secondary component:** None justified.

**Problem.** Non-technical creators struggle to name graphics/engine concepts, translate casual rants or reference images into engine-usable prompts, filter fake or obsolete rendering buzzwords and prevent speech-to-text dictation from mangling codenames or injecting filler phrases.

**Product purpose.** Turn rough intent—reference images, spoken descriptions or casual drafts—into clear, engine-accurate terminology and prompts, flag questionable buzzwords and clean voice-input artefacts before sending to an agent.

- **Primary opportunity IDs:** [OPP-1202](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md), [OPP-1104](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-1301](opportunities/discovered/OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md), [OPP-804](opportunities/discovered/OPP-804-voice-alias-phonetic-dictionary.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OP-001](opportunities/discovered/OP-001-cross-session-prompt-aliases.md) — `PC-05`; prompt shorthand aliases, `R-01`, a different mechanism; [OPP-1403](opportunities/discovered/OPP-1403-multi-reference-video-prompt-builder.md) — `PC-15`; typed video-reference slots, `R-07`; [OPP-205](opportunities/discovered/OPP-205-lighting-atmosphere-presets.md) — Part F `F-D4`; lighting presets, `R-11`; [OPP-1303](opportunities/discovered/OPP-1303-game-asset-de-branding-palette-shift-audit-tool.md) — Part F `F-D6`; legal/IP de-branding excluded

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-09.1 | [OPP-1202](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md) | Primary anchor | 38 | 51/100 | Medium | MEDIUM |
| PC-09.1 | [OPP-1104](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md) | Primary anchor | 56 | 47/100 | Low | LOW |
| PC-09.2 | [OPP-1301](opportunities/discovered/OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md) | Supporting (primary here) | 68 | 41/100 | Low | LOW |
| PC-09.3 | [OPP-804](opportunities/discovered/OPP-804-voice-alias-phonetic-dictionary.md) | Supporting / optional upstream STT module (primary here) | 38 | 51/100 | Medium | LOW |

#### Core intended capabilities

- `PC-09.1` **Casual-to-pro prompt translator & visual art-term glossary (`S-02`):** a side-by-side visual term board and rant-to-prompt translator (`OPP-1202`), plus reference-screenshot → structured lighting/material/palette/asset-query prompt compiler (`OPP-1104`). Both IDs remain distinct and unmerged.
- `PC-09.2` **Engine-aware buzzword & reality-check linter (supporting):** flag nonexistent, obsolete or FPS-trap rendering jargon and suggest verified engine/DCC equivalents (`OPP-1301`).
- `PC-09.3` **Voice-alias phonetic dictionary & filler filter (supporting, optional upstream input hygiene):** map mangled STT codenames and strip spoken filler phrases (`OPP-804`).

**Boundaries and exclusions.** IP/DMCA de-branding (`OPP-1303`, deferred), portable command aliases (`OP-001`, `PC-05`), video multi-reference assembly (`OPP-1403`, `PC-15`), long voice-to-GDD extraction (`OPP-1604`, `PC-08`) and lighting preset kits (`OPP-205`) remain separate. The product does not automatically license or bundle third-party reference imagery or mutate game/engine files.

**Architectural and integration considerations.** The essential substrate is a hosted, visual workspace: a visual glossary, uploaded reference inspection, a versioned engine/DCC terminology knowledge base and copy-ready structured prompt/spec/palette/query exports. `PC-09.3` is an exportable configuration artefact whose editing/persistence home is the web workspace; it does not justify a secondary category. Outputs may be consumed by downstream agent workspaces, and `PC-08` may optionally consume its terminology.

**Material caveats carried forward (not mandatory validation gates):**

- The `S-02` duplicate question (`OPP-1104`/`OPP-1202`) remains unresolved and unmerged.
- Whether structured prompts outperform plain prompts, which buzzwords are version-dependent and whether image examples can be licensed remain unresolved; engine-version maintenance is an ongoing burden.
- An existing “in-your-own-words” skill may overlap. Phase 5D’s Web-versus-Skill close call is decided by the visual board and screenshot-compiler workspace, not translation alone.
- `OP-001` shorthand aliases and `OPP-804` STT phonetic correction are different mechanisms (`R-01`).

---

### B11. Position 11 — PC-02 — Delegated-Code Safety & Untrusted-Input Guard

- **Portfolio position:** 11 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-02` — Delegated-Code Safety & Untrusted-Input Guard.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — two distinct, independently shippable security components.
- **Approved secondary component:** None justified. `PC-02.1` is an internal policy/configuration component of the desktop primary, not a secondary Skill.

**Problem.** Creators granting desktop/coding agents broad execution rights lack clear scoped boundaries against destructive, payment and network actions, and may paste third-party prompts, repositories or `SKILL.md` files into privileged agents without inspecting them for exfiltration instructions, destructive commands or suspicious MCP endpoints.

**Product purpose.** Provide explicit least-privilege permission policy templates and pre-execution inspection of untrusted prompts, skills and repositories before privileged agent execution.

- **Primary opportunity IDs:** [OPP-602](opportunities/discovered/OPP-602-scoped-agent-permission-policies.md), [OPP-1106](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1201](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md) — `PC-05`; third-party skill installation surface; [OPP-01](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) — `PC-01`; adjacent configuration surface; [OPP-06](opportunities/discovered/OPP-06-approved-upload-folders.md) — `PC-01`; approved-folder surface; [OP-006](opportunities/discovered/OP-006-community-pr-preview-sandbox-and-provider-capability-matrix.md) — Part F `F-I3`; PR-preview half, `R-14`; [OPP-702](opportunities/discovered/OPP-702-streamer-privacy-curtain.md) — Part F `F-I1`; screen privacy, `R-04`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-02.1 | [OPP-602](opportunities/discovered/OPP-602-scoped-agent-permission-policies.md) | Primary anchor | 56 | 47/100 | Low | MEDIUM |
| PC-02.2 | [OPP-1106](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) | Primary anchor | 38 | 51/100 | Medium | LOW |

#### Core intended capabilities

- `PC-02.1` **Scoped permission-policy templates:** structured allow/deny profiles—for example, workspace and Blender export allowed, while payment/card, OS settings and arbitrary shell/delete are blocked (`OPP-602`). The desktop guard manages and installs the profile; the enforcing client/OS/MCP permission engine parses it.
- `PC-02.2` **Untrusted prompt, repo & `SKILL.md` scanner:** inspect pasted content and external skill definitions for exfiltration instructions, destructive commands or suspicious MCP endpoints before running (`OPP-1106`).

**Boundaries and exclusions.** Strictly separate from `PC-01` setup ergonomics, stream screen-privacy redaction (`OPP-702`) and arbitrary viewer PR build sandboxing (`OP-006`). The two components share threat-model discipline but remain independently shippable. The product does not claim guaranteed prompt-injection prevention.

**Architectural and integration considerations.** Deterministic scanning must run outside the target agent’s trusting context. The scanner analyses local text, code, URLs and endpoints before installation/execution; policy profiles are configuration consumed by the enforcing client/OS permission mechanism. Optional `I-2` provides a shared pre-run point with `PC-01`, and `PC-05.5` third-party skills could pass through this scanner before installation. These are optional hooks, not merged threat models.

**Material caveats carried forward (not mandatory validation gates):**

- Neither record demonstrates an actual malicious payload, unauthorised charge, destructive command or verified boundary failure; the risk profile itself remains undemonstrated.
- Client/OS/MCP enforcement, native permission modes, OS sandboxes and scanner false-positive/false-negative rates are unverified.
- Phase 5D records the checker-versus-Skill trust close call: false assurance from an in-agent guard would be worse than none, so the scanning substrate sits outside the privileged agent.

---

### B12. Position 12 — PC-12 — Scene Geometry & Placement QA Suite

- **Portfolio position:** 12 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-12` — Scene Geometry & Placement QA Suite.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Component-based concept — explicitly engine-split deterministic validator modules.
- **Approved secondary component:** None justified. Shared rule documentation is a specification for the validators, not a secondary Skill.

**Problem.** AI-assembled 3D levels are reported to suffer scene defects caught only during manual playtests: overlapping/coplanar z-fighting panels, terrain/road clipping, interior clearance/collision issues, biome-inconsistent vegetation and heavy un-LOD’d procedural foliage.

**Product purpose.** Run repeatable, targeted static and placement checks on generated scenes to flag geometry overlaps/z-fighting, clipping/clearance defects, biome-rule violations and vegetation-density/LOD concerns before manual playtesting.

- **Primary opportunity IDs:** [OPP-09](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md), [OPP-1302](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md), [OPP-304](opportunities/discovered/OPP-304-studio-performance-biome-validator.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-05](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md) — `PC-10`; runtime QA; [OPP-402](opportunities/discovered/OPP-402-ui-zone-state-visibility-matrix.md) — `PC-10`; UI-state QA; [OPP-902](opportunities/discovered/OPP-902-multi-angle-3d-depth-checker.md) — `PC-14`; per-asset depth checks; [OPP-1103](opportunities/discovered/OPP-1103-modular-character-rigging-sanity-checker.md) — `PC-14`; per-asset character checks; [OPP-1504](opportunities/discovered/OPP-1504-global-zone-lighting-scope-guard.md) — Part F `F-D4`; lighting scope guard; [OPP-1702](opportunities/discovered/OPP-1702-ue5-draw-call-performance-target-auditor.md) — Part F `F-I1`; draw-call profiler, `R-02`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-12.1 | [OPP-09](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md) | Primary anchor | 19 | 56/100 | Medium | LOW |
| PC-12.1 | [OPP-1302](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md) | Primary anchor | 47 | 50/100 | Medium | LOW |
| PC-12.2 | [OPP-304](opportunities/discovered/OPP-304-studio-performance-biome-validator.md) | Primary anchor | 25 | 54/100 | Medium | LOW |

#### Core intended capabilities

- `PC-12.1` **Overlap / z-fighting defect detection (`F-06`):** a Roblox multi-defect scene linter covering clipping, z-fighting, clearance and palette checks (`OPP-09`, composite), alongside a Blender/UE5 near-coplanar `<1 mm` overlapping-face preflight (`OPP-1302`).
- `PC-12.2` **Biome placement & vegetation perf/LOD gate:** allowed-asset biome rules, ground/root-clearance checks and procedural vegetation LOD/budget checks (`OPP-304`, composite, Roblox).

**Boundaries and exclusions.** Per-asset pre-import/upload validators (`PC-14`), host CPU/RAM governance (`PC-07`), draw-call/CCTV/network profilers and lighting presets/scope guards/test strips (`F-D4`) remain separate. Do not assume one cross-engine binary or that `<1 mm` thresholds transfer across scales and engines.

**Architectural and integration considerations.** The checks execute against engine-local scene data and scene-graph/mesh geometry. Realistically, the engine split means separate Roblox and Blender/UE5 validator modules sharing rule documentation. Optional `I-3` triggers checks between generation and `PC-10` playtests, optionally with `PC-11`; the whole-scene boundary against per-asset `PC-14` remains intact.

**Material caveats carried forward (not mandatory validation gates):**

- All three members are LOW confidence; defect reproducibility in saved scenes and which `OPP-09` classes are deterministically detectable remain unresolved.
- `OPP-09` and `OPP-304` are composites; the `<1 mm` threshold is untested across scales and engines.
- The engine split is real and is preserved as separate validator implementations, not a new category or product split.

---

### B13. Position 13 — PC-11 — Narrated Playtest Feedback Reporter

- **Portfolio position:** 13 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-11` — Narrated Playtest Feedback Reporter.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — a lightweight companion app with an optional plugin.
- **Approved secondary component:** None justified. Although `PC-11.1` alone is web-deliverable, the desktop companion can import clips and no hosted-state need is documented.

**Problem.** Verbal-only walkthrough feedback during playtests is proposed to lose spatial and temporal precision—which exact animation frame, bounce, cliff or object the tester meant—and requires manual relaying into task lists.

**Product purpose.** Capture narrated playtest feedback through either hotkeyed live spatial telemetry or short recorded clips with speech-aligned keyframes, and export structured, annotated, agent-ready bug tickets.

- **Primary opportunity IDs:** [OPP-1204](opportunities/discovered/OPP-1204-visual-playtest-recorder-annotator.md), [OPP-401](opportunities/discovered/OPP-401-voice-to-spatial-playtest-bug-reporting.md).
- **Supporting/optional opportunity IDs (primary here):** None.
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-05](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md) — `PC-10`; playtest/build metadata; [OPP-303](opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md) — `PC-10`; playtest/build metadata; [OPP-09](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md) — `PC-12`; link human reports with automated defect checks; [OPP-1302](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md) — `PC-12`; link human reports with automated defect checks; [OPP-302](opportunities/discovered/OPP-302-multi-agent-session-router.md) — `PC-04`; route tickets to owning chats

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-11.1 | [OPP-1204](opportunities/discovered/OPP-1204-visual-playtest-recorder-annotator.md) | Primary anchor | 35 | 52/100 | Medium | MEDIUM |
| PC-11.2 | [OPP-401](opportunities/discovered/OPP-401-voice-to-spatial-playtest-bug-reporting.md) | Primary anchor | 65 | 44/100 | Low | LOW |

#### Core intended capabilities

- `PC-11.1` **Clip-based “Point-to-Prompt” recorder & annotator:** record a 15–60 second narrated playtest clip, extract keyframes near spoken complaints and generate an annotated contact sheet and fix prompt (`OPP-1204`).
- `PC-11.2` **Live hotkey spatial bug reporter:** bind a hotkey capturing voice transcript, timestamp, screenshot, player `Position`/`CFrame`, look vector, raycast `InstancePath` and zone state into routed tickets (`OPP-401`).

**Boundaries and exclusions.** Automated static/runtime defect detection (`PC-12`), Play-mode locks/queues/checkpoints and in-game physics tuning (`PC-10`) are excluded. The concept does not assume reliable speech-to-frame alignment or disregard microphone/screen-capture consent and privacy.

**Architectural and integration considerations.** A lightweight local companion, with an optional engine plugin for live spatial telemetry, performs OS-level capture and emits structured tickets. It remains engine-agnostic relative to `PC-10`. Optional `I-3` shares build/session metadata with `PC-10` and `PC-12`, and tickets may route to `PC-04` domain owners. The desktop companion can also import existing clips; therefore no web secondary is assigned.

**Material caveats carried forward (not mandatory validation gates):**

- The productisation gap against ordinary screen recorders, vision-capable agents and the bespoke tools shown in STREAM-009 is unproven.
- Whether live capture and clip annotation are one product with two modes or distinct workflows remains open.
- The `OPP-401` relay falls outside its observation header, and the STREAM-010 citation on `OPP-1204` is a documented mismatch; neither is corroboration.

---

### B14. Position 14 — PC-14 — Asset Preflight, Upload Integrity & Sanity Pipeline

- **Portfolio position:** 14 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline.
- **Primary product category (Phase 5D):** Full Desktop Application.
- **Phase 5B concept shape:** Standalone product concept — a modular CLI/script/pre-import validator pipeline.
- **Approved secondary component:** None justified.

**Problem.** Assets moving through Blender, AI generators, UE5/MetaHuman and Roblox uploads are reported to face duplicate or unconfirmed uploads, import drift, flat “cardboard/slab” geometry, mismatched character textures/rigs, smoothing/normal issues and unintended geometry changes during material-only requests.

**Product purpose.** Run deterministic pre-export, pre-import, pre-upload and mutation-diff checks over asset files—normalizing scale/normals where safe, validating depth and character textures/rigs, comparing base-mesh identity and guarding uploads with content-hash manifests.

- **Primary opportunity IDs:** [OPP-904](opportunities/discovered/OPP-904-roblox-upload-idempotency-guard.md), [OP-003](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md), [OPP-902](opportunities/discovered/OPP-902-multi-angle-3d-depth-checker.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-1103](opportunities/discovered/OPP-1103-modular-character-rigging-sanity-checker.md), [OPP-403](opportunities/discovered/OPP-403-blender-hard-edge-smoothing-export.md), [OPP-1502](opportunities/discovered/OPP-1502-base-mesh-material-skin-lock.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-06](opportunities/discovered/OPP-06-approved-upload-folders.md) — `PC-01`; approved upload-folder paths; [OPP-801](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md) — `PC-13`; human visual review; [OP-007](opportunities/discovered/OP-007-model-version-gallery-and-rollback.md) — `PC-13`; version gallery; [OPP-09](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md) — `PC-12`; whole-scene checks; [OPP-1302](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md) — `PC-12`; whole-scene checks; [OPP-1601](opportunities/discovered/OPP-1601-markerless-webcam-hand-mocap.md) — Part F `F-I2`; webcam hand capture, `R-13`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-14.1 | [OPP-904](opportunities/discovered/OPP-904-roblox-upload-idempotency-guard.md) | Primary anchor | 19 | 56/100 | Medium | LOW |
| PC-14.2 | [OP-003](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md) | Primary anchor | 25 | 54/100 | Medium | LOW |
| PC-14.2 | [OPP-403](opportunities/discovered/OPP-403-blender-hard-edge-smoothing-export.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |
| PC-14.3 | [OPP-902](opportunities/discovered/OPP-902-multi-angle-3d-depth-checker.md) | Primary anchor | 38 | 51/100 | Medium | LOW |
| PC-14.3 | [OPP-1103](opportunities/discovered/OPP-1103-modular-character-rigging-sanity-checker.md) | Supporting / composite (primary here) | 52 | 48/100 | Low | LOW |
| PC-14.4 | [OPP-1502](opportunities/discovered/OPP-1502-base-mesh-material-skin-lock.md) | Supporting / optional (primary here; `N/A`) | — | N/A | Needs further evidence | INSUFFICIENT |

#### Core intended capabilities

- `PC-14.1` **Upload idempotency & content-hash manifest guard:** track SHA-256 hashes, upload confirmation status and local-versus-uploaded reconciliation to stop duplicate uploads (`OPP-904`).
- `PC-14.2` **Pre-upload/pre-export normalization & staging (`F-07`):** bounding-box/scale/colour checks and a canonical staging directory (`OP-003`, composite), plus an optional Blender auto-smooth/normals/face-orientation script (`OPP-403`, `N/A`).
- `PC-14.3` **Pre-import 3D sanity validators (`C-07`):** a four-angle orthographic turntable and `Z/X` thickness-ratio gate (`OPP-902`), plus modular character skin-tone/rigging checks and an Epic OAuth pre-flag (`OPP-1103`, composite, supporting).
- `PC-14.4` **Base-mesh vs. material-skin lock (supporting, `N/A`):** geometry constraint and mesh-change comparison for material-only variant requests (`OPP-1502`).

**Boundaries and exclusions.** Human visual comparison/version galleries (`PC-13`), workspace setup and approved-folder UI (`PC-01`), whole-scene checks (`PC-12`), webcam hand capture (`OPP-1601`) and external marketplaces/3D generators (`OPP-11`/`OPP-203`) remain separate. Licensing, permanence policies and legal compliance are not verified.

**Architectural and integration considerations.** A local deterministic pipeline performs hashing, staging, turntable rendering and mesh diffs at export/import/upload moments. Its documented breadth spans Blender, UE5/MetaHuman, Roblox and AI generators. Optional `I-4` runs gates after `PC-13` approval and reuses `OPP-904` hashes for `OP-007` snapshots; `OP-003` consumes approved staging paths related to `PC-01`. Roblox Open Cloud dry-run/idempotency semantics and Epic/MetaHuman OAuth policies are unverified.

**Material caveats carried forward (not mandatory validation gates):**

- Every member carries LOW or INSUFFICIENT confidence; `OP-003` and `OPP-1103` retain composite-scope caveats.
- The `OBS-1310` mapping conflict (`OPP-902` versus `OPP-1103`) remains open; different silhouettes do not prove mesh mutation in `OPP-1502`.
- Four-toolchain breadth is the main integration burden. Phase 5C calls this the weakest-evidenced concept of any size, but that is not rejection or a new validation gate.

---

### B15. Position 15 — PC-15 — AI Video Storyboard, Reference & Finishing Suite

- **Portfolio position:** 15 of 15 (Phase 5C).
- **Product ID and exact approved name:** `PC-15` — AI Video Storyboard, Reference & Finishing Suite.
- **Primary product category (Phase 5D):** Vercel Web App.
- **Phase 5B concept shape:** Potential integrated product — a single-source modular workflow, not a validated suite requirement.
- **Approved secondary component:** None justified.

**Problem.** A single stream report describes friction producing short AI-generated anime episodes: long monolithic prompts yielding stitched short hallucinations, mixed or forgotten typed references with manual `yt-dlp` frame clipping, preview issues, script-logic slips and complaints about generated SFX, missing music, dub quality and bulky subtitles.

**Product purpose.** Organize script-to-final-cut AI video production into independent, chainable modules: per-shot storyboards with draft/re-roll/stitch control, typed reference slots with timestamp clips, and optional post-mix audio ducking and styled ASS subtitles.

- **Primary opportunity IDs:** [OPP-1402](opportunities/discovered/OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md), [OPP-1403](opportunities/discovered/OPP-1403-multi-reference-video-prompt-builder.md).
- **Supporting/optional opportunity IDs (primary here):** [OPP-1404](opportunities/discovered/OPP-1404-ai-anime-post-mix-styled-subtitle-tool.md).
- **Cross-links only (primary elsewhere or Part F; not supporting assignments):** [OPP-1401](opportunities/discovered/OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md) — `PC-06`; async video-render cost/cancel gate; [OPP-1104](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md) — `PC-09`; visual prompt translation, `R-07`; [OPP-1202](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md) — `PC-09`; visual prompt translation, `R-07`

#### Phase 4B ranking evidence for primary and supporting/primary-here records

| Component | Opportunity | Approved role | Phase 4B score rank | Score | Phase 4B band | Confidence |
| --- | --- | --- | --- | --- | --- | --- |
| PC-15.1 | [OPP-1402](opportunities/discovered/OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) | Primary anchor | 10 | 59/100 | Medium | LOW |
| PC-15.2 | [OPP-1403](opportunities/discovered/OPP-1403-multi-reference-video-prompt-builder.md) | Primary anchor | 35 | 52/100 | Medium | LOW |
| PC-15.3 | [OPP-1404](opportunities/discovered/OPP-1404-ai-anime-post-mix-styled-subtitle-tool.md) | Supporting / composite (primary here) | 58 | 46/100 | Low | LOW |

#### Core intended capabilities

- `PC-15.1` **Storyboard splitter & shot-by-shot re-roll studio:** decompose 1–5 minute scripts into 5–15 second shots, preview cheap 480p drafts, selectively re-roll broken shots and stitch a 1080p/FFmpeg final cut, with optional preview modal and domain sanity check (`OPP-1402`, including source components `OBS-1406`/`OBS-1407`).
- `PC-15.2` **Multi-reference video prompt builder:** typed drag-and-drop slots for Style, Character, Action Clip Start–End and Camera/Environment, required-slot checks and timestamp clipping (`OPP-1403`).
- `PC-15.3` **Post-mix audio & styled subtitle tool (supporting, composite):** separate FFmpeg audio mixing—music ducking and SFX mute/replace—and styled bottom-margin ASS subtitles (`OPP-1404`); the internal audio/subtitle split is preserved.

**Boundaries and exclusions.** Async spend/cancellation controls (`PC-06`, `OPP-1401`), game scene/style prompt translation (`PC-09`) and game audio/chime/soundboard tools (`PC-10` and Part F, `R-03`) remain separate. The three modules are chainable but may be better as standalone micro-tools; a monolith is not required.

**Architectural and integration considerations.** The hosted substrate is a persistent media project containing shot lists, reference media, previews, timeline/shot state and versioned re-rolls. Server-mediated provider APIs submit/status paid render jobs, while prompt/JSON and final media are exported as files. `PC-06.3` is an optional pre-submission cost gate. This concept sits outside the game-creation toolchain of the other 14.

**Material caveats carried forward (not mandatory validation gates):**

- The entire evidence base is one video (STREAM-010 Video 14), all LOW confidence; `OPP-1404` bundles audio and subtitle sub-problems.
- Provider support for shot continuity, model/version controls and clean audio stems is unverified; `yt-dlp` frame-clipping terms/rights are unreviewed.
- `OBS-1403` header/evidence/window ranges and the `OPP-1403` 25:45 versus 25:55 discrepancy remain preserved. Large-file locality is an operational caveat, not a reason to change the approved category.

---

## Part C — Portfolio category inventory

Primary classifications count each product once. Secondary components do not create additional primary products and are not included in these totals.

| Primary category | Phase 5C position | Product |
| --- | --- | --- |
| Skill | 5 | `PC-05` — Cross-Session Context Handoff & Project Memory Kit |
| Vercel Web App | 3 | `PC-08` — Game Design Brief & Spatial Layout Workspace |
| Vercel Web App | 6 | `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard |
| Vercel Web App | 9 | `PC-13` — 3D Asset Review, Comparison & Version Gallery |
| Vercel Web App | 10 | `PC-09` — Creator Prompt & Art-Direction Assistant |
| Vercel Web App | 15 | `PC-15` — AI Video Storyboard, Reference & Finishing Suite |
| Full Desktop Application | 1 | `PC-01` — AI Coding Workspace Preflight & Target Guard |
| Full Desktop Application | 2 | `PC-07` — Local Machine Resource & Storage Manager |
| Full Desktop Application | 4 | `PC-03` — Parallel-Agent Observability Dashboard |
| Full Desktop Application | 7 | `PC-04` — Multi-Agent Routing & Coordination Plane |
| Full Desktop Application | 8 | `PC-10` — Playtest Session Control & QA Workbench |
| Full Desktop Application | 11 | `PC-02` — Delegated-Code Safety & Untrusted-Input Guard |
| Full Desktop Application | 12 | `PC-12` — Scene Geometry & Placement QA Suite |
| Full Desktop Application | 13 | `PC-11` — Narrated Playtest Feedback Reporter |
| Full Desktop Application | 14 | `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline |


| Primary category | Count |
|---|---:|
| Skills | **1** |
| Vercel Web Apps | **5** |
| Full Desktop Applications | **9** |
| **Total** | **15** |

### C1. Approved secondary components only

| Parent product and primary category | Approved secondary component | Secondary category | Preserved purpose |
|---|---|---|---|
| `PC-06` — Vercel Web App | `PC-06.2` agent-side pre-call cost-confirmation workflow | Skill | Reusable agent-executed query-estimate → threshold check → approval → proceed/abort workflow at each paid MCP call. Enforcement depends on unverified client-hook support. |
| `PC-13` — Vercel Web App | `PC-13.2` in-engine Roblox showroom generation | Full Desktop Application | Placing approved models in the live Studio world for in-world scale and context; a web preview grid cannot fulfil that purpose. |

`PC-01.4` (target-lock manifest) and `PC-02.1` (permission-policy profiles) are **internal configuration/policy components**, not secondary Skills. No other secondary component is approved. Modular or separable components within a product do not become additional primary products.

---

## Part D — Product roadmap and sequencing

### D1. Planning stages, not a new ranking

The three stages below use the qualitative tier boundaries already documented in Phase 5C Part C3: **top tier (1–4), upper-middle tier (5–9) and lower tier (10–15)**. Stage grouping is a planning presentation only. It does not calculate a score, change any position or make a lower position rejection.

| Roadmap stage | Products in exact Phase 5C relative order | Reason for the stage boundary |
|---|---|---|
| **Stage 1 — positions 1–4** | 1. `PC-01` — AI Coding Workspace Preflight & Target Guard; 2. `PC-07` — Local Machine Resource & Storage Manager; 3. `PC-08` — Game Design Brief & Spatial Layout Workspace; 4. `PC-03` — Parallel-Agent Observability Dashboard | Phase 5C’s top tier separates these on evidence strength plus coherence plus tractability combined, not on opportunity counts or a computed product score. |
| **Stage 2 — positions 5–9** | 5. `PC-05` — Cross-Session Context Handoff & Project Memory Kit; 6. `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard; 7. `PC-04` — Multi-Agent Routing & Coordination Plane; 8. `PC-10` — Playtest Session Control & QA Workbench; 9. `PC-13` — 3D Asset Review, Comparison & Version Gallery | Phase 5C’s upper-middle tier retains concepts with credible anchors but distinct limiting factors: optional or LOW-confidence members, provider/API dependence, interception/lock complexity, engine-specific breadth and unresolved asset identity. |
| **Stage 3 — positions 10–15** | 10. `PC-09` — Creator Prompt & Art-Direction Assistant; 11. `PC-02` — Delegated-Code Safety & Untrusted-Input Guard; 12. `PC-12` — Scene Geometry & Placement QA Suite; 13. `PC-11` — Narrated Playtest Feedback Reporter; 14. `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline; 15. `PC-15` — AI Video Storyboard, Reference & Finishing Suite | Phase 5C’s lower tier reflects thinner evidence, integration burdens or narrow provenance. It is not a rejection list and does not authorise or schedule work. |

No timelines, staffing estimates, delivery dates, budgets or technical commitments are specified. Stage boundaries do not require completion of an earlier stage before attention turns to a later one.

### D2. Prioritisation order versus implementation dependencies

The Phase 5C order is an ordinal attention sequence. It is **not** a build sequence or a dependency graph. No mandatory cross-product implementation dependency is established by the approved research. For any dependency not explicitly named below, the dependency is **unspecified**; none is inferred.

- **Documented internal sequences:** `PC-07.2` disk measurement precedes `PC-07.3` confirmation-gated cleaning. `PC-15`’s modules are chainable but need not be delivered as one monolith. `PC-06.2` uses the hosted estimator from the `PC-06` primary as part of its secondary Skill workflow; this is within one concept, not a cross-product dependency. `PC-13.2` is a separable secondary component within `PC-13`, not a prerequisite product.
- **Optional integration hypotheses only:** `I-1`–`I-4` below are hypotheses with shared identifiers or handoff boundaries, not mandatory architectures. Additional loose handoffs documented in Phases 5B/5C—such as `PC-08` layout JSON to `PC-04`, `PC-05.5` skill installation through `PC-02` scanning, and `PC-11` tickets to `PC-04`—are optional and do not create dependencies.
- **Standalone value:** the approved research does not require one product to be completed before another can deliver value. In particular, `PC-06`, `PC-07`, `PC-09`, `PC-11` and `PC-15` are identified as potentially independent concepts.

| Optional hypothesis | Participating products | Shared identifier / boundary if ever pursued | Why it remains optional |
|---|---|---|---|
| `I-1` — Agent Workspace Operations Console | `PC-03` + `PC-04` + `PC-05` | Project/session ID, owner domain and context-budget state | Read-only observation, mutating coordination and durable memory writers have different risk and state boundaries; each works independently. |
| `I-2` — Safe AI Dev Preflight & Guardrails | `PC-01` + `PC-02` | Pre-run hook before agent execution | Setup diagnostics and adversarial security controls have different threat models, UX tolerances and ownership. |
| `I-3` — Playtest & Scene QA Loop | `PC-10` + `PC-11` + `PC-12` | Build/session metadata and ticket schema | Engine-agnostic capture, interactive session control and engine-split static checks have different runtimes and can ship separately. |
| `I-4` — 3D Asset Pipeline | `PC-13` + `PC-14` | Asset ID and SHA-256 content hash | Human visual review and deterministic file checks serve different moments; no established cross-engine asset schema is documented. |

---

## Part E — Deferred and unassigned opportunities

All 21 records retain their Phase 5B Part F primary disposition. **Deferred or unassigned does not mean rejected or deleted.** No record below was forced into a product, reassigned or given a new product concept. Every record remains `DISCOVERED / UNVALIDATED`.

“Supporting scope” below means a primary-here supporting/optional assignment inside a final product. A cross-link, related-only reference, future worksheet idea or boundary exclusion is **not** supporting scope. Phase 4B values are reproduced unchanged; ranks are competition ranks, and `N/A` is not zero.

| Opportunity | Phase 5B group | Existing disposition / reason | Record form | Included in final product supporting scope? | Phase 4B evidence |
| --- | --- | --- | --- | --- | --- |
| [OPP-1702](opportunities/discovered/OPP-1702-ue5-draw-call-performance-target-auditor.md) — UE5 Draw-Call & Performance Target Auditor | F-I1 | Rendering draw-call diagnosis (`stat unit` / RenderDoc) is a distinct measurement/remedy layer from host resources (`PC-07`) and scene QA (`PC-12`); Phase 5A isolated (`R-02`). | Standalone single-record candidate; unassigned and not grouped. | No. Cross-linked only as a distinct layer to `PC-07` and `PC-12`; remains `F-I1` standalone. | Rank 6; 61/100; Medium; MEDIUM |
| [OPP-704](opportunities/discovered/OPP-704-roblox-mobile-first-ui-standards.md) — Roblox mobile-first UI standards pack | F-I1 | A design-standards/usability pack (`ProximityPrompt`, safe areas), not the `PC-10` UI-state visibility linter (`OPP-402`, `R-05`); Phase 5A isolated. | Standalone single-record candidate; unassigned and not grouped. | No. Related/boundary reference to `PC-10` only; not a supporting member. | Rank 25; 54/100; Medium; LOW |
| [OPP-903](opportunities/discovered/OPP-903-normalized-custom-chime-generator.md) — Normalized Custom Chime Generator & Per-Channel Audio Spec | F-I1 | Desktop alert-chime normalization is unrelated to game-audio QA, soundboards or anime post-mix (`R-03`); Phase 5A isolated. | Standalone single-record candidate; unassigned and not grouped. | No. Kept as a distinct audio surface under `R-03`; not included in `PC-10` or `PC-15`. | Rank 25; 54/100; Medium; LOW |
| [OPP-702](opportunities/discovered/OPP-702-streamer-privacy-curtain.md) — Streamer privacy curtain for sensitive windows | F-I1 | Live-broadcast PII masking is a separate risk surface from delegated-code security (`PC-02`, `R-04`); Phase 5A isolated. | Standalone single-record candidate; unassigned and not grouped. | No. Explicit `PC-02` cross-link/exclusion (`R-04`) only. | Rank 58; 46/100; Low; LOW |
| [OPP-703](opportunities/discovered/OPP-703-roblox-network-replication-profiler.md) — Roblox network replication and animation profiler | F-I2 | Network packets/s diagnostics differ in layer, engine and remedy from `PC-07` and `PC-12` (`R-02`); one unverified diagnostic claim. | Deferred isolated niche/low-evidence candidate. | No. `PC-07`/`PC-12` related-layer references only (`R-02`). | Rank 68; 41/100; Low; LOW |
| [OPP-1601](opportunities/discovered/OPP-1601-markerless-webcam-hand-mocap.md) — Markerless webcam hand-motion capture | F-I2 | A unique webcam-capture/export workflow with no functional counterpart (`R-13`); quality, mirroring and existing-tool gaps are untested. | Deferred isolated niche/low-evidence candidate. | No. `PC-14` cross-link/exclusion (`R-13`) only. | Rank 68; 41/100; Low; LOW |
| [OPP-1603](opportunities/discovered/OPP-1603-cctv-capture-performance-profiler.md) — CCTV capture performance profiler | F-I2 | A speculative `SceneCapture2D`/`RenderTarget` mechanism with no profiler telemetry; an isolated technical surface (`R-02`). | Deferred isolated niche/low-evidence candidate. | No. `PC-07` cross-link and `PC-12` boundary reference only; a distinct capture profiler (`R-02`). | Rank 68; 41/100; Low; LOW |
| [OPP-1501](opportunities/discovered/OPP-1501-api-concurrency-session-cap-batcher.md) — API concurrency and session-cap batcher | F-I2 | Provider rate-limit/concurrency is distinct from spend visibility (`PC-06`, `R-06`); cap type and missing outputs are unestablished. | Deferred isolated `N/A` candidate. | No. `PC-06` cross-link as a separate rate/concurrency layer (`R-06`). | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OPP-1503](opportunities/discovered/OPP-1503-audio-soundboard-variant-picker.md) — Audio soundboard variant picker | F-I2 | An in-game sound-take audition panel with no counterpart (`R-03`); a prototype was observed without demonstrated failure or rebuild burden. | Deferred isolated `N/A` candidate. | No. Kept separate from `PC-10`/`PC-15` audio workflows (`R-03`). | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OP-006](opportunities/discovered/OP-006-community-pr-preview-sandbox-and-provider-capability-matrix.md) — Community PR preview sandbox & provider capability matrix | F-I3 | Bundles two unrelated, unobserved `INFERRED` problems pointing toward different domains (`PC-02` safety versus provider GPU reference, `R-14`). | Deferred isolated incoherent composite; remains unsplit. | No primary/supporting assignment. Phase 5B lists an adjacent `PC-02` cross-link, and `R-14` also preserves the separate `PC-06` relationship; neither assigns the composite to a product. | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OPP-1004](opportunities/discovered/OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) — UE5 build, auto-import & crash-recovery wrapper | F-D1 | Engine-specific runtime build/crash recovery, manual asset reimport, settings toast and firewall popup are bundled outside `PC-01` preflight; retained as an unsplit composite caveat. | Deferred from `C-02` multi-record cluster; unsplit composite caveat. | No. Adjacent cross-links to `PC-01` and `PC-10` only; not preflight or supporting scope. | Rank 52; 48/100; Low; LOW |
| [OPP-12](opportunities/discovered/OPP-12-stream-chat-suggestion-filter.md) — Stream chat technical-suggestion filtering | F-D2 | Weakest multi-member cluster in Phase 5A: neither record establishes a consequential problem, failure or gap over existing chat/moderation tools. | Deferred from `F-04` multi-record cluster; both members `N/A`. | No. Remains deferred from `F-04`; no final product supporting scope. | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OP-005](opportunities/discovered/OP-005-viewer-suggestion-intake-triage.md) — Viewer suggestion intake & triage | F-D2 | The manual “heckler alert” convention worked without demonstrated failure or delay; the same `F-04` evidence weakness applies. | Deferred from `F-04` multi-record cluster; both members `N/A`. | No. Remains deferred from `F-04`; no final product supporting scope. | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OPP-204](opportunities/discovered/OPP-204-game-economy-wave-balance.md) — Game-economy and wave-balance modeling | F-D3 | Tabular/mathematical economy modelling lacks a shared data model with `PC-08` and has no failed design outcome or spreadsheet comparison. | Deferred from `F-05` multi-record cluster; optional future worksheet cross-link only. | No. Optional future worksheet cross-link from `PC-08` only; not `PC-08` supporting scope. | Rank —; N/A; Needs further evidence; INSUFFICIENT |
| [OPP-1005](opportunities/discovered/OPP-1005-game-economy-progression-simulator.md) — Game economy & progression curve simulator | F-D3 | A single remark about an earlier game’s upgrade math, paired with `N/A` `OPP-204`, is insufficient to form a concept; the register retains a related-only link. | Deferred from `F-05` multi-record cluster; optional future worksheet cross-link only. | No. Optional future worksheet cross-link from `PC-08` only; not `PC-08` supporting scope. | Rank 48; 49/100; Low; LOW |
| [OPP-205](opportunities/discovered/OPP-205-lighting-atmosphere-presets.md) — Roblox lighting and atmosphere presets | F-D4 | In the cross-engine, all-LOW `C-10` cluster, a Roblox preset pack differs from the unverified scope guard and UE5 test corridor. | Deferred from `C-10` multi-record cluster. | No. `PC-09` cross-link (`R-11`) and `PC-12` boundary reference only. | Rank 52; 48/100; Low; LOW |
| [OPP-1504](opportunities/discovered/OPP-1504-global-zone-lighting-scope-guard.md) — Global versus zone lighting scope guard | F-D4 | The same tentative `C-10` cluster has incompatible mechanisms; the causal chain is unverified (`00:29:35` outside header). | Deferred from `C-10` multi-record cluster. | No. `PC-12` cross-link/boundary reference only. | Rank 58; 46/100; Low; LOW |
| [OPP-1304](opportunities/discovered/OPP-1304-ue5-audio-foley-lighting-test-strip-template.md) — UE5 audio foley & lighting test-strip template | F-D4 | A composite bundling an audio-foley corridor and lighting gallery; three separate audio ranges are presented as continuous evidence. | Deferred from `C-10` multi-record cluster; composite scope retained. | No. `PC-10` cross-link and `PC-15` audio-domain separation (`R-03`) only. | Rank 38; 51/100; Medium; LOW |
| [OPP-11](opportunities/discovered/OPP-11-3d-asset-catalog.md) — 3D asset discovery and curation | F-D5 | Upstream marketplace/local-pack cataloguing and licensing differ from `PC-13` visual review and `PC-14` file checks; existing Roblox search/insert surfaces are unassessed. | Deferred from `C-06` multi-record cluster; upstream sourcing domain. | No. Upstream discovery cross-link to `PC-13` and `PC-14` exclusion only. | Rank 58; 46/100; Low; LOW |
| [OPP-203](opportunities/discovered/OPP-203-image-to-3d-asset-bridge.md) — Image/catalog reference to 3D asset workflow | F-D5 | External 3D-generation API brokerage (Meshy/Tripo) has distinct licensing, cost and API risk from `PC-13`/`PC-14`; `OBS-602` remains mapping-only. | Deferred from `C-06` multi-record cluster; upstream sourcing domain. | No. Upstream generation cross-link to `PC-13` and `PC-14` exclusion only. | Rank 65; 44/100; Low; LOW |
| [OPP-1303](opportunities/discovered/OPP-1303-game-asset-de-branding-palette-shift-audit-tool.md) — Game asset de-branding & palette-shift audit tool | F-D6 | IP/DMCA legal compliance, logo/texture recognition and character renaming are a legal/rights risk surface, not prompt translation; one anecdote with an unresolved `Annex` discrepancy and no legal review. | Deferred from `C-12` multi-record cluster; legal/rights risk surface. | No. Explicitly excluded from `PC-09`; remains `F-D6`, not supporting scope. | Rank 68; 41/100; Low; LOW |


Phase 5C flagged `OPP-1702` as the only Part F record worth separate prioritisation attention **if** a future phase chose to evaluate standalone single-record candidates. That observation does not promote it, create a product or alter its `F-I1` disposition. `OPP-704`, `OPP-903` and `OPP-1304` remain in their existing groups; the other records retain the Phase 5C handling observations recorded in the source. No further prioritisation phase is started here.

---

## Part F — Portfolio-level observations and boundaries

### F1. Major product families represented

- **Agent workspace, memory and delegated safety:** `PC-01`, `PC-02`, `PC-03`, `PC-04` and `PC-05` cover preflight, untrusted-input/permission safety, read-only telemetry, coordination and cross-session project memory.
- **Game design, playtest and asset production:** `PC-08`, `PC-10`, `PC-11`, `PC-12`, `PC-13` and `PC-14` cover spatial briefs, session control, narrated feedback, scene QA, visual asset review and deterministic asset gates.
- **Workstation, provider and creator/media utilities:** `PC-07` covers local machine resources and storage; `PC-06` covers provider spend and pre-execution cost gates; `PC-09` covers prompt/art direction; `PC-15` covers AI video production. These have distinct data domains even when they share a creator workflow.

### F2. Where standalone products are preferable to forced integration

The approved research explicitly preserves these distinctions:

- `PC-06` provider spend/credits versus `PC-07` local CPU/RAM/disk: unlike units, APIs and failure modes.
- `PC-01` setup ergonomics versus `PC-02` adversarial delegated-code security.
- `PC-03` read-only observability versus `PC-04` mutating coordination, locks and task buses.
- `PC-05` portable shorthand aliases versus `PC-09` STT phonetic correction (`R-01`).
- `PC-10` engine-coupled session control, `PC-11` engine-agnostic narrated capture and `PC-12` static scene QA.
- `PC-13` subjective human visual review versus `PC-14` deterministic file/upload gates; `PC-14` per-asset checks versus `PC-12` assembled-scene checks.
- `PC-08` spatial design versus deferred economy mathematics (`F-D3`), and `PC-09` prompt translation versus deferred legal/IP de-branding (`OPP-1303`).
- `PC-15` non-game media finishing versus game-runtime QA and the separate Part F audio records.

`PC-06`, `PC-07`, `PC-09`, `PC-11` and `PC-15` are specifically identified as potentially independent. The 21 Part F candidates remain outside product scope rather than being forced into these families.

### F3. Architectural distinctions to preserve

- **Primary product versus component:** only `PC-06.2` and `PC-13.2` are approved secondary components. `PC-01.4` and `PC-02.1` are internal configuration/policy mechanisms; all other `PC-xx.y` boundaries remain modular scope inside their parent, not extra products.
- **Local, hosted and agent-procedural substrates:** the nine Desktop primaries require local execution/system/editor/toolchain access; the five Web primaries have browser-hosted or provider-side substrates; only `PC-05` is wholly agent-procedural over project files. `PC-06` adds an agent-side secondary, and `PC-13` adds an editor-side secondary.
- **Read-only versus mutating:** `PC-03` observation must not merge with `PC-04` routing, leases and task buses. `PC-01` is read-only diagnostics by default; `PC-07` and `PC-14` require explicit confirmation for destructive or upload-affecting actions.
- **Human judgement versus deterministic checks:** `PC-13` visual comparison does not become `PC-14` geometry/hash/rig validation, and `PC-12` whole-scene checks do not become per-asset checks.
- **Engine and platform boundaries:** `PC-10`, `PC-12`, `PC-14` and secondary `PC-13.2` require per-engine implementations where documented. Category assignment does not imply cross-engine portability.
- **Credential/data location:** hosted primaries concentrate provider credentials or private media/assets; Desktop primaries keep session content and local data on the workstation. These are architectural observations, not ranking inputs.

The optional integration hypotheses remain exactly `I-1`–`I-4` in Part D. No additional integration is made mandatory by this portfolio.

### F4. Evidence and provenance limitations

- All underlying observations derive from archived Gemini reports over one creator’s stream series (`STREAM-001`–`STREAM-013`). No source footage, underlying transcript, invoice, provider account, hardware telemetry or implementation was independently inspected for this consolidation. Same-creator repetition is not independent-user evidence.
- Phase 4B contains 73 scored records and 14 `N/A / Needs further evidence / INSUFFICIENT` records. The inherited comparable-set distribution is **High 3 / Medium 44 / Low 26** (Very high 0 / Very low 0), with numeric confidence **MEDIUM 26 / LOW 47 / HIGH 0**. `OPP-1003` and `OPP-1101` tie at **69, competition rank 1**; `OPP-601` is **68, rank 3**. These are existing record-level values, not newly calculated product ratings.
- Composite records retain internal scope splits. Duplicate-risk pairs such as `S-01` (`OPP-08`/`OPP-404`) and `S-02` (`OPP-1104`/`OPP-1202`) remain unmerged. Mapping conflicts including `OBS-1102`, `OBS-1309`, `OBS-1310`, STREAM-004 `#4:48:15`, and the `OBS-1703`/`OPP-1703` distinction remain unresolved rather than silently reconciled.
- The reconstructed Phase 2 inventory is not the recovered original. Locator and pair-count checks prove documentary traceability only, not event truth, duplication, independent corroboration or common cause.
- Existing-alternatives coverage is not a comprehensive market, open-source or current-vendor scan. Conceptual coherence does not establish novelty, market demand, independent-user recurrence, commercial viability, adoption or proven technical feasibility.

These limitations are carried as caveats, **not converted into mandatory validation gates or a new validation phase**.

---

## Part G — Final decision register and Phase 5 completion

### G1. Final product decision register

“Primary references” below are core primary anchors; “supporting/primary-here references” are optional, composite or separable records whose single primary placement is inside the same product. Cross-links are documented in Part B and do not appear as duplicate primary assignments here.

| Position | Product | Final primary category | Primary references | Supporting/primary-here references | Approved secondary component |
| --- | --- | --- | --- | --- | --- |
| 1 | `PC-01` — AI Coding Workspace Preflight & Target Guard | Full Desktop Application | `OPP-1003`, `OPP-1101`, `OPP-06`, `OPP-01`, `OPP-03`, `OPP-501` | None | None; `PC-01.4` internal configuration |
| 2 | `PC-07` — Local Machine Resource & Storage Manager | Full Desktop Application | `OPP-601`, `OPP-1602`, `OPP-1701` | None | None |
| 3 | `PC-08` — Game Design Brief & Spatial Layout Workspace | Vercel Web App | `OPP-04`, `OPP-07` | `OPP-502`, `OPP-1604`, `OPP-1705` | None |
| 4 | `PC-03` — Parallel-Agent Observability Dashboard | Full Desktop Application | `OPP-901`, `OPP-802`, `OPP-1001` | `OPP-10` | None |
| 5 | `PC-05` — Cross-Session Context Handoff & Project Memory Kit | Skill | `OPP-08`, `OPP-404`, `OP-001`, `OPP-1105` | `OPP-1205`, `OPP-1201` | None |
| 6 | `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard | Vercel Web App | `OPP-02`, `OPP-1703`, `OPP-1401` | None | `PC-06.2` — Skill |
| 7 | `PC-04` — Multi-Agent Routing & Coordination Plane | Full Desktop Application | `OPP-302`, `OPP-1002`, `OPP-201`, `OPP-301` | `OPP-701` | None |
| 8 | `PC-10` — Playtest Session Control & QA Workbench | Full Desktop Application | `OPP-05`, `OPP-202`, `OP-002`, `OPP-303`, `OPP-803`, `OP-004`, `OPP-402` | `OPP-206`, `OPP-1203` | None |
| 9 | `PC-13` — 3D Asset Review, Comparison & Version Gallery | Vercel Web App | `OPP-801`, `OPP-1704`, `OPP-603`, `OP-007` | `OPP-1206` | `PC-13.2` — Full Desktop Application |
| 10 | `PC-09` — Creator Prompt & Art-Direction Assistant | Vercel Web App | `OPP-1202`, `OPP-1104` | `OPP-1301`, `OPP-804` | None |
| 11 | `PC-02` — Delegated-Code Safety & Untrusted-Input Guard | Full Desktop Application | `OPP-602`, `OPP-1106` | None | None; `PC-02.1` internal policy/configuration |
| 12 | `PC-12` — Scene Geometry & Placement QA Suite | Full Desktop Application | `OPP-09`, `OPP-1302`, `OPP-304` | None | None |
| 13 | `PC-11` — Narrated Playtest Feedback Reporter | Full Desktop Application | `OPP-1204`, `OPP-401` | None | None |
| 14 | `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline | Full Desktop Application | `OPP-904`, `OP-003`, `OPP-902` | `OPP-1103`, `OPP-403`, `OPP-1502` | None |
| 15 | `PC-15` — AI Video Storyboard, Reference & Finishing Suite | Vercel Web App | `OPP-1402`, `OPP-1403` | `OPP-1404` | None |


### G2. Deferred/unassigned decision register

The following groups account for all 21 records exactly once. Part E provides each record’s full reason, record form, supporting-scope determination and unchanged Phase 4B evidence.

| Disposition | Opportunity IDs | Decision |
| --- | --- | --- |
| F-I1 — Isolated single-record standalone candidates | `OPP-1702`, `OPP-704`, `OPP-903`, `OPP-702` | Remains F-I1; not rejected, reassigned or added to product supporting scope. |
| F-I2 — Isolated niche, low-evidence or `N/A` candidates | `OPP-703`, `OPP-1601`, `OPP-1603`, `OPP-1501`, `OPP-1503` | Remains F-I2; not rejected, reassigned or added to product supporting scope. |
| F-I3 — Isolated unsplit composite | `OP-006` | Remains F-I3; not rejected, reassigned or added to product supporting scope. |
| F-D1 — Deferred from `C-02` | `OPP-1004` | Remains F-D1; not rejected, reassigned or added to product supporting scope. |
| F-D2 — Deferred from `F-04` | `OPP-12`, `OP-005` | Remains F-D2; not rejected, reassigned or added to product supporting scope. |
| F-D3 — Deferred from `F-05` | `OPP-204`, `OPP-1005` | Remains F-D3; not rejected, reassigned or added to product supporting scope. |
| F-D4 — Deferred from `C-10` | `OPP-205`, `OPP-1504`, `OPP-1304` | Remains F-D4; not rejected, reassigned or added to product supporting scope. |
| F-D5 — Deferred from `C-06` | `OPP-11`, `OPP-203` | Remains F-D5; not rejected, reassigned or added to product supporting scope. |
| F-D6 — Deferred from `C-12` | `OPP-1303` | Remains F-D6; not rejected, reassigned or added to product supporting scope. |


### G3. Phase 5 completion statement

Phases 5A–5E have now established a traceable research consolidation:

- **Phase 5A** preserved all 87 opportunity records and dispositioned the same-idea, functional-overlap, complementary, product-family, isolated and related-only relationships without merging them.
- **Phase 5B** formed 15 boundary-defined product concepts with 50 internal components and 66 primary placements (50 core primary plus 16 supporting/primary-here), and retained 21 deferred/unassigned records in explicit Part F dispositions.
- **Phase 5C** ordered those 15 concepts qualitatively using existing individual opportunity evidence, without creating a product score or average and without changing any Phase 4B value.
- **Phase 5D** assigned exactly one primary category to each concept—1 Skill, 5 Vercel Web Apps and 9 Full Desktop Applications—and preserved only `PC-06.2` and `PC-13.2` as approved secondary components.
- **Phase 5E** consolidates those results into this final portfolio, category inventory, staged planning roadmap, deferred-record inventory and decision register while preserving every approved ID, score, rank, band, confidence label, status and assignment.

Outside the scope of Phase 5 remain source or footage verification, market/competitor research, user studies, technical validation, lifecycle changes, record merges, new scoring, implementation selection and all implementation work. **Completion of Phase 5 is not approval to begin implementation. Implementation requires a separate Project Director decision.** No Phase 6 is started.

**Phase 5E complete — ready for Project Director review. No product or opportunity is validated, approved for implementation, rejected or reclassified by this document.**
