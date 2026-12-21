# Phase 5D — Product Classification

**Status:** Classification analysis for Project Director review only. No product concept is validated, approved, rejected, selected for development, rescoped, or moved out of `DISCOVERED / UNVALIDATED`. No implementation, repository, skill, prototype, deployment, or desktop application is created by this document. Every one of the 15 Phase 5B/5C product concepts (`PC-01`–`PC-15`) receives exactly one primary category — **Skill**, **Vercel Web App**, or **Full Desktop Application** — with a secondary component recorded only where a preserved Phase 5B component genuinely requires a different delivery environment. Phase 5C priority positions are preserved unchanged; no new prioritisation, scoring, or weighting is introduced.

---

## Part A — Scope and Methodology

### A1. Preflight and Repository State

| Preflight item | Result |
|---|---|
| PR #21 merged into `main` | **Confirmed.** PR #21 (`Phase 5C: Product Prioritisation (15 concepts, 87 records)`) is `MERGED` into `main` at `2026-12-21T19:10:26Z`; merge commit `e86a4f9eaac4c79cd6e3d201358571276d7a0943`. |
| Merged Phase 5C document present on latest `main` | **Confirmed.** [`research/phase-5c-product-prioritisation.md`](phase-5c-product-prioritisation.md) is present at the base commit; it is the authoritative source for concept names and priority positions used here. |
| PR #20 and corrected Phase 5B document merged and available | **Confirmed.** PR #20 is `MERGED` (merge commit `8364ac194e5fa179144b8591bf7b01f4af239d55`); [`research/phase-5b-product-group-formation.md`](phase-5b-product-group-formation.md) is the merged artifact, including the 15 concepts, their `PC-xx.y` components, and the 21-record Part F. |
| Phase 5A clustering document available | **Confirmed.** [`research/phase-5a-opportunity-clustering.md`](phase-5a-opportunity-clustering.md) present. |
| Phase 4B ranking and ranking framework available | **Confirmed.** [`research/phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) and [`research/opportunity-ranking-framework.md`](opportunity-ranking-framework.md) present, unchanged. |
| Working tree and branch state | Arena-assigned branch `arena/40c2e6e2-xqc-tool-discovery`, based on `e86a4f9eaac4c79cd6e3d201358571276d7a0943` (the PR #21 merge commit on `main`). Working tree clean at preflight. No manual branch switch was made. |

Had PR #21 not been merged, this phase would have stopped at preflight. It was merged, so Phase 5D proceeded.

### A2. Purpose and Scope Boundary

Phase 5D answers one question: **into which delivery category does each of the 15 prioritised concepts most appropriately fall — Skill, Vercel Web App, or Full Desktop Application — based on its actual functional requirements?**

In scope:

- Classifying `PC-01`–`PC-15` into exactly one primary category each, with component-level analysis.
- Documenting, per concept, the essential capabilities that drive the category, the important technical/operational requirements, why the other two categories are less suitable, any genuinely separable components, and architectural implications.
- Summarising category distribution and producing three category inventories that preserve Phase 5C priority order.
- Recording classification ambiguities and close calls as caveats for Phase 5E.

Out of scope / explicitly not performed:

- Product implementation or coding; creating GitHub repositories, Skills, prototypes, Vercel deployments, or desktop scaffolding.
- Market research, competitor analysis, user studies, or technical validation.
- Repeating Phase 4B ranking or reprioritising the 15 concepts.
- Creating, splitting, merging, renaming, or rescoping product concepts.
- Changing opportunity lifecycle statuses, assignments, or the 21 deferred/unassigned dispositions.
- Starting Phase 5E, or introducing a separate validation phase.
- Merging the pull request for this document.

**This is a classification exercise only.** Unresolved technical questions from Phases 5B/5C (for example, whether a client exposes a needed API) are carried forward as caveats. They inform the reasoning where a capability's location matters, but they are not turned into validation gates, and no concept's scope is altered to make a category fit.

### A3. Source Documents Used

1. [`research/phase-5c-product-prioritisation.md`](phase-5c-product-prioritisation.md) — **authoritative** for concept IDs, names, and the single priority order (Part C). Used unchanged; no reprioritisation is performed.
2. [`research/phase-5b-product-group-formation.md`](phase-5b-product-group-formation.md) — concept boundaries, the 50 named `PC-xx.y` components, memberships, integration hypotheses `I-1`–`I-4`, and Part F deferrals. Component splits documented here are preserved.
3. [`research/phase-5a-opportunity-clustering.md`](phase-5a-opportunity-clustering.md) — same-idea (`S-01`, `S-02`), functional-overlap and complementary clusters behind the concepts.
4. [`research/phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) — individual scores, bands, and confidence labels. These were **not** recomputed, averaged, or used as classification criteria; they remain Phase 5C context only and are not reproduced as product-level values anywhere in this document.
5. [`research/opportunity-ranking-framework.md`](opportunity-ranking-framework.md) — the approved Phase 4A framework (context for what Phase 4B values mean; not modified).
6. [`research/cross-stream-opportunity-analysis.md`](cross-stream-opportunity-analysis.md) — Phase 3 themes and the eight conceptual directions reconciled in Phase 5B.
7. [`research/evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) — reconstructed Phase 2 provenance and its limitations, carried forward as caveats.
8. [`research/phase-5c-product-prioritisation.md`](phase-5c-product-prioritisation.md) Part F and [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md) — the canonical 87-record index. (Documentary path note, carried forward from Phases 5B/5C: the task brief references `research/opportunity-register.md`; the canonical register lives at `research/opportunities/opportunity-register.md` and was reviewed there.)
9. Canonical opportunity records in [`research/opportunities/discovered/`](opportunities/discovered/), inspected where a concept's delivery substrate was ambiguous — in particular the records behind `PC-02`, `PC-03`, `PC-05`, `PC-06`, `PC-09`, `PC-11`, `PC-12`, `PC-13`, and `PC-15`. Capability and boundary facts are taken from Phases 5B/5C, which document the full record review; no record was modified.

### A4. The Three Permitted Categories

| Category | Decisive characteristics applied in this phase |
|---|---|
| **Skill** | The core purpose is delivered by reusable instructions, structured workflows, prompt logic, procedural guidance, or an agent-executable capability operating inside an existing AI agent/tool environment. No dedicated application state, hosted backend, or bespoke user interface is essential, and no direct local-system or specialised-runtime capability is required beyond what the host agent already provides. AI involvement alone does not make a product a Skill. |
| **Vercel Web App** | The core functionality is delivered through a browser-based application with web-accessible services: browser workspaces, dashboards, forms, visual editors, reports, persistent hosted state/accounts, and server-side or client-side web APIs. Browser limitations must not prevent essential functionality. Having a user interface alone does not make a product a Vercel Web App. |
| **Full Desktop Application** | Essential functionality requires a locally installed application: direct local filesystem access, local machine/resource monitoring or system operations, integration with installed software or local development environments, background/persistent local processes, local execution or hardware/OS integration, or complex workflows over local projects/assets. Being technically possible to draw a desktop interface does not by itself make a product a desktop application. |

### A5. How Primary and Secondary Categories Were Determined

No weighted scoring system is introduced. Each concept was assessed qualitatively against the criteria in the brief, using two explicit tests:

1. **Substrate test (determines the primary category).** *Without which environment does the core purpose fail?* The primary category is the delivery environment that hosts the concept's essential substrate — the data it must read or write, the process that must run, and the actor who must execute it — not merely the environment that renders pixels or the one that consumes the output downstream. A dashboard UI, a downstream agent consumer, or an exported file does not by itself make a concept a web app or a Skill.
2. **Secondary-component test (applied sparingly).** A secondary component in a different category is recorded only when **all** of the following hold: (a) the component is explicitly separable in Phase 5B (`PC-xx.y` boundaries preserved); (b) its documented purpose cannot be fulfilled effectively in the primary environment — another environment merely being *able* to deliver it is not enough; and (c) it is part of the preserved concept scope, not new scope invented for this classification.

Consequences applied consistently throughout Part B:

- Primary-category totals count each concept once; secondary components never create a second primary classification.
- Where a component is separable in Phase 5B but deliverable in the primary environment, that is stated explicitly and **no** secondary is assigned — hybrid architectures are not created to appear comprehensive.
- "Desktop" is used in the brief's sense (locally installed/executed application or editor-integrated tooling). It does not imply a large monolithic suite; a small local guard utility or engine plugin still belongs to this category if its substrate is local.
- Close calls are named as such, with the trade-off stated. A close call does not change the concept's scope, priority, or boundaries.

### A6. Preservation Confirmation

- All 15 product concept IDs and names are unchanged from Phase 5C Part C.
- All Phase 5C priority positions (1–15) are preserved and shown for every concept. Ordering in Part B follows numeric `PC` order for reference stability; priority is carried in its own column and governs Part D.
- No Phase 4B score, rank, band, or confidence label is reproduced, altered, averaged, or summed. No canonical opportunity ID, assignment, lifecycle status, or Phase 5A/5B/5C conclusion is changed. The 21 Phase 5B Part F dispositions are untouched and are not classified here (they are not product concepts).
- Phase 5B component boundaries (`PC-xx.y`), the engine split in `PC-12`, the composite splits in `PC-10`/`PC-15`, and the optional integration hypotheses `I-1`–`I-4` are preserved. Where a preserved boundary creates classification difficulty, the difficulty is documented rather than the boundary being redrawn.

---

## Part B — Individual Product Classifications

### B0. Summary Table

| Concept | Phase 5C priority position | Primary category | Secondary component (only where justified) |
|---|---:|---|---|
| `PC-01` — AI Coding Workspace Preflight & Target Guard | 1 | Full Desktop Application | None justified |
| `PC-02` — Delegated-Code Safety & Untrusted-Input Guard | 11 | Full Desktop Application | None justified |
| `PC-03` — Parallel-Agent Observability Dashboard | 4 | Full Desktop Application | None justified |
| `PC-04` — Multi-Agent Routing & Coordination Plane | 7 | Full Desktop Application | None justified |
| `PC-05` — Cross-Session Context Handoff & Project Memory Kit | 5 | Skill | None justified |
| `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard | 6 | Vercel Web App | Skill — `PC-06.2` agent-side pre-call cost-confirmation workflow |
| `PC-07` — Local Machine Resource & Storage Manager | 2 | Full Desktop Application | None justified |
| `PC-08` — Game Design Brief & Spatial Layout Workspace | 3 | Vercel Web App | None justified |
| `PC-09` — Creator Prompt & Art-Direction Assistant | 10 | Vercel Web App | None justified |
| `PC-10` — Playtest Session Control & QA Workbench | 8 | Full Desktop Application | None justified |
| `PC-11` — Narrated Playtest Feedback Reporter | 13 | Full Desktop Application | None justified |
| `PC-12` — Scene Geometry & Placement QA Suite | 12 | Full Desktop Application | None justified |
| `PC-13` — 3D Asset Review, Comparison & Version Gallery | 9 | Vercel Web App | Full Desktop Application — `PC-13.2` in-engine showroom generation |
| `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline | 14 | Full Desktop Application | None justified |
| `PC-15` — AI Video Storyboard, Reference & Finishing Suite | 15 | Vercel Web App | None justified |

### B1. PC-01 — AI Coding Workspace Preflight & Target Guard

- **Phase 5C priority position:** 1
- **Primary category: Full Desktop Application.** No secondary component is justified (`PC-01.4` is an internal configuration component; see separable components).
- **Classification rationale:** The concept's substrate is the creator's local workstation at the moment before an agent acts: shell/tooling state (`PC-01.1`), connector reachability and approved-folder mappings (`PC-01.2`), and the editor's open project path compared against the agent's write target (`PC-01.3`). These are local facts held by local software. The checks must run independently of the agent being checked and must be able to fail loudly before any mutation. A locally installed preflight utility — the brief's desktop category, whether realised as a small guard tool rather than a large suite — is the environment that can read those facts deterministically.
- **Essential capabilities that determine the category:** detecting missing shell/tooling prerequisites; pinging MCP reachability instead of trusting UI badges and flagging silent fallback; enumerating approved upload folders; comparing editor-open path with agent write target. `PC-01.4`'s tech-stack/build-target lock is a declarative project manifest (a configuration artefact) that the desktop checker reads and verifies at preflight against the declared target.
- **Important technical or operational requirements:** read-only diagnostics by default, with no silent permission changes or installs (Phase 5B boundary); per-client/editor variation in what path, folder, and health information is exposed — whether clients expose these at all is unresolved in Phases 5B/5C and is carried as a caveat, not a gate; Windows/macOS path semantics.
- **Why the other categories are less suitable:**
  - *Skill (as primary):* a close call. A preflight checklist executed by the agent's own tools is conceivable. But as the primary delivery model it is circular for the two lead failures: an agent writing to the wrong directory, or targeting the wrong engine, would be graded against its own context. Instructional compliance is also not a deterministic gate. The independent local check is the substrate; the checklist alone is not. The `PC-01.4` manifest does not change this: it is a declarative configuration file pinned in the project (Phase 5B: "pin target engine/stack in a project manifest"), read and verified by the desktop checker — an agent later consuming that project configuration is downstream use of a config artefact, not a separate reusable agent-executable workflow with its own triggers, steps, and outputs beyond the manifest's contents.
  - *Vercel Web App:* a hosted service has no access to the local editor, shell environment, approved folders, or local MCP servers. It could display a report after upload, but it cannot perform or gate the checks.
- **Separable components:** `PC-01.4` is an **internal configuration component** of the desktop primary, not a secondary Skill. On review against its Phase 5B definition, it is manifest/configuration interpretation performed by the primary application: the checker reads the pinned target from the project manifest, compares it with the declared/editor target, and fails loudly on divergence. That an agent may also read the same project manifest during the build is consumption of a configuration artefact, not execution of a distinct reusable Skill workflow. `PC-01.1`–`PC-01.4` remain one modular desktop suite; Phase 5B's "adopt path-match alone" separability is preserved inside the category, not split into separate products.
- **Architectural implications:** a local pre-run hook point before agent mutation; the project manifest file is configuration data read and verified by the checker (downstream agent consumption does not create a separate delivery component). Optional `I-2` pairing with `PC-02` is a shared hook only and does not merge the concepts. No cloud state is required.

### B2. PC-02 — Delegated-Code Safety & Untrusted-Input Guard

- **Phase 5C priority position:** 11
- **Primary category: Full Desktop Application.** No secondary component is justified (`PC-02.1` is an internal policy/configuration component; see separable components).
- **Classification rationale:** Both components operate at the trust boundary *outside* the privileged agent, on the creator's machine, before delegated execution: scanning pasted prompts, repositories, and `SKILL.md` files for exfiltration instructions, destructive commands, or suspicious MCP endpoints (`PC-02.2`), and managing scoped allow/deny permission profiles (`PC-02.1`). The scanner must parse untrusted text/code and, for cloned repositories, local files — deterministic local tooling. Its source proposal (a lightweight CLI or browser-side inspection tool) is likewise a local client-side tool, not a hosted service.
- **Essential capabilities that determine the category:** pre-execution inspection of untrusted content before it reaches a privileged agent; structured permission profiles (e.g., workspace and Blender export allowed; payment, arbitrary shell/delete, OS settings blocked); a safety-grade tolerance for false results, since false assurance from a guard is worse than none.
- **Important technical or operational requirements:** code/text/URL/endpoint analysis over potentially large inputs; enforcement ultimately depends on client/OS/MCP mechanisms that are unverified (carried caveat); the concept must not claim guaranteed prompt-injection prevention (Phase 5B boundary); neither record demonstrates an actual malicious payload, so the risk profile itself remains undemonstrated.
- **Why the other categories are less suitable:**
  - *Skill (as primary):* an in-agent scanning checklist places the judge inside the very context the untrusted content is trying to hijack, and instructions to a privileged agent do not enforce a permission boundary. Deterministic scanning outside the agent is the substrate. The `PC-02.1` templates do not change this: they are structured allow/deny configuration profiles (Phase 5B; e.g., a JSON profile) managed and installed by the desktop guard, whose semantics are parsed by the enforcing client's permission engine — configuration consumption, not a reusable agent-executed workflow distinct from the profile's own contents.
  - *Vercel Web App:* pasting text into a hosted scanner is possible for the smallest component, but scanning local repositories/`SKILL.md` installs at the pre-install moment is local work, and routing private prompts/repos through a hosted service enlarges exactly the trust surface a safety tool exists to shrink. No persistent multi-user state justifies hosting.
- **Separable components:** `PC-02.1` is an **internal policy/configuration component** of the desktop primary, not a secondary Skill. On review against its Phase 5B definition ("structured allow/deny profiles"), its actual responsibility is configuration/policy semantics handled by the primary product: the desktop guard manages and installs the profile, and the enforcing client/OS permission engine parses that profile when evaluating actions. Parsing a configuration profile is the client consuming configuration, not an agent executing a separate reusable workflow with its own triggers, steps, and outputs beyond the profile contents; that the desktop product cannot itself grant/deny OS-level actions is an enforcement-boundary caveat (preserved below), not evidence of a Skill component. `PC-02.1`/`PC-02.2` remain independently shippable as documented in Phase 5B; both sit inside the desktop primary.
- **Architectural implications:** a pre-run/pre-install guard point alongside `PC-01` (optional `I-2`) and before third-party skill installation via `PC-05` (`PC-05.5`). The scanner's defining architectural property is that it runs outside the target agent's trusting context.

### B3. PC-03 — Parallel-Agent Observability Dashboard

- **Phase 5C priority position:** 4
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** This is the phase's clearest illustration that a dashboard interface does not decide the category. The essential substrate is local telemetry: live status of parallel GUI agents (`PC-03.1`), headless CLI/subagent logs including model, effort, and tokens (`PC-03.2`), and heartbeat plus context-budget composition from desktop agent apps (`PC-03.3`). The documented workarounds are themselves local `localhost` dashboards reading local state. A locally running collector/viewer can poll those sources continuously; a hosted server cannot read local CLI logs or desktop-app state at all without a local collector — which would then be the essential substrate and would invert the primary category.
- **Essential capabilities that determine the category:** continuous read-only polling/aggregation of local agent state and log files; working-vs-stalled discrimination from external heartbeats; live refresh over many concurrent sessions (`PC-03.4`'s optional spatial view is `N/A`/unverified and does not drive the category).
- **Important technical or operational requirements:** vendor telemetry/status/context-breakdown exposure is unverified — this is the concept's main integration unknown and is carried as a caveat; session content (prompts, paths, code context) is sensitive, favouring local retention; the Phase 5B core is read-only, so mutating controls (e.g., retry/rollback) are out of scope unless separately validated.
- **Why the other categories are less suitable:**
  - *Vercel Web App:* a close call on interface grounds — the wall-of-cards display is browser-shaped. It fails the substrate test: the data originates in local processes and files. A hosted read-only mirror is conceivable only on top of a local collector and would require uploading local session data; it is not essential to the documented purpose.
  - *Skill:* continuous external observation is the opposite of an agent grading itself; a stalled agent cannot report its own stall. Aggregation and display are application functions, not instructions.
- **Separable components:** none requiring a different category. `PC-03.4` (optional spatial lot view; mutating rollback unverified) would share the desktop substrate if pursued. No web secondary is assigned under the necessity test in A5.
- **Architectural implications:** a local collector feeding a local viewer — the same local/cloud boundary the documented `localhost` hacks already imply. Optional `I-1` links to `PC-04` session IDs and `PC-05` threshold triggers are handoffs only; the read-only boundary against `PC-04`'s mutating controls is preserved.

### B4. PC-04 — Multi-Agent Routing & Coordination Plane

- **Phase 5C priority position:** 7
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** Every component is a state-mutating control applied to local parallel agents and local projects: routing/ownership cues with mismatch warnings before a prompt is sent to the wrong chat (`PC-04.1`), hierarchy/scheduling state (`PC-04.2`), write leases and spatial-contract checks that block conflicting mutations (`PC-04.3`), and a claim/lock/release task bus (`PC-04.4`). Enforcing any of these requires interception inside the local client/MCP write path and persistent local lock/queue state.
- **Essential capabilities that determine the category:** send-time interception or labelling in desktop clients; deterministic lease/contract checks against local files (`locks.json`, JSON/YAML bounding boxes); recovery semantics for locks and queues.
- **Important technical or operational requirements:** client interception hooks, MCP write-path coverage, and vendor task APIs are all unverified (carried caveat); no overwrite/data-loss event is documented, so no guaranteed lock enforcement across manual editor edits may be claimed; `PC-04.4` is the weakest, optional anchor and is composite.
- **Why the other categories are less suitable:**
  - *Vercel Web App:* a hosted queue or dashboard observes coordination but cannot intercept a desktop chat send or block a local MCP write. The enforcement point is local by definition.
  - *Skill:* instructing agents to label sessions or respect leases is the failure mode being guarded against; routing errors and racy writes need deterministic middleware, not guidance addressed to the actor that may misroute.
- **Separable components:** `PC-04.4`'s cross-provider messaging is the most cloud-compatible component in the concept, but its participants are local agents that must claim/release work against local project state; within the preserved Phase 5B boundary it is a module of the local plane, and the necessity test for a web secondary is not met. The five components remain modular (Phase 5B: "not a mandatory monolith") inside one category.
- **Architectural implications:** a local coordination service sitting in the agent write/send path, sharing session identity with `PC-03`/`PC-05` only via optional `I-1` handoffs. Read-only observability (`PC-03`) and mutating coordination (`PC-04`) must stay separate, as Phase 5B requires.

### B5. PC-05 — Cross-Session Context Handoff & Project Memory Kit

- **Phase 5C priority position:** 5
- **Primary category: Skill.** No secondary component is justified.
- **Classification rationale:** The concept's actor is the coding agent inside its own session, and its state deliberately lives in portable project files (`STATE.md`, `DECISIONS.md`, alias bundles, `PROJECT_BIBLE.md`) rather than in an application database. Writing a threshold-triggered handoff (`PC-05.1`, the `S-01` pair), reusing shorthand across sessions (`PC-05.2`), pruning rejected assets while pinning approved ones (`PC-05.3`), and drafting correction diffs for user approval (`PC-05.4`) are repeatable agent workflows over files the agent already accesses. This is the portfolio's clearest Skill substrate: no dedicated UI, hosted backend, or local-system capability beyond the host agent is essential.
- **Essential capabilities that determine the category:** durable-state writing at a context threshold or on demand; portable alias/command definitions; selective context reset with asset pinning; correction capture with an explicit user-approval step before anything is persisted as a rule.
- **Important technical or operational requirements:** threshold and correction detection depend on host-agent context commands (`/context`, `/compact`, session resume) whose sufficiency is unverified — a caveat carried from Phase 5B, not a category changer; overlap with native memory features (`CLAUDE.md`, `skills/`) is unresolved; third-party loop licensing (CC-BY-4.0 attribution if redistributed) applies to `PC-05.5`; `PC-05.4` is `N/A` supporting scope.
- **Why the other categories are less suitable:**
  - *Vercel Web App:* hosting would move project memory out of the project files that make it portable across sessions and tools, and would interpose a dashboard between the agent and its own context. No multi-user state or hosted computation is essential.
  - *Full Desktop Application:* a standalone app would need the agent to export its context to it, duplicating state the agent already holds in-session. The one component with a GUI-flavoured source proposal (`PC-05.5`'s catalogue/sliders) is addressed under separable components; it does not make the whole kit a desktop application.
- **Separable components:** `PC-05.5` (loop/skill launcher) is explicitly separable in Phase 5B and could grow into a standalone catalogue/runner. Its essential function — discover, configure, and invoke builder-vs-critic loop templates — remains agent-procedural; a richer catalogue UI would be additional scope beyond the preserved component purpose, so no secondary category is assigned now. `PC-05.4`'s confirmation step is a conversational approval inside the agent workflow, not a dedicated-UI requirement of the preserved scope. `OP-001` aliases (`PC-05.2`) remain distinct from `PC-09`'s STT aliases (`R-01` preserved).
- **Architectural implications:** versioned Markdown artefacts inside the project are the entire persistent substrate; optional budget readings from `PC-03` may trigger `PC-05.1`, and installs via `PC-05.5` should pass `PC-02` scanning. These are loose handoffs (`I-1`), not a merged console.

### B6. PC-06 — AI Spend Visibility & Pre-Execution Cost Guard

- **Phase 5C priority position:** 6
- **Primary category: Vercel Web App**, with a justified secondary Skill component (`PC-06.2`, below).
- **Classification rationale:** The essential data and actions are provider-side: balances, session/provider spend, per-job estimates, job IDs, and cancellation all live behind provider billing/usage/job APIs (cloud records), differing only by timing — during a session (`PC-06.1`), before a paid MCP call (`PC-06.2`), and around an async render job (`PC-06.3`). Aggregating several providers and account modes into one threshold/alert history, and mediating confirmation/cancellation server-side, is a hosted-backend function. The one part a hosted service cannot reach is the in-flight local MCP call, which is why a narrow secondary is justified.
- **Essential capabilities that determine the category:** provider API integration for balance/usage/job/cancel; persistent threshold, alert, and job-tracking state; server-side credential handling; confirmation gates that return a decision before spend is committed.
- **Important technical or operational requirements:** provider exposes of real-time balance, per-session attribution, and cancel/refund semantics are unverified (carried caveat); no atomic kill-switch for in-flight requests may be claimed (Phase 5B boundary); reported spend figures in the evidence are unverified and are not treated as invoices; provider credentials are sensitive and concentrated server-side.
- **Why the other categories are less suitable:**
  - *Full Desktop Application:* a local tray/monitor was a source-proposal form, not a substrate requirement — it would still have to call the same cloud APIs, while sprawling per-machine credentials and losing multi-provider/multi-account aggregation. Locality adds nothing essential here because neither the money records nor the jobs are local.
  - *Skill (as primary):* instruction-only guidance cannot hold billing history, poll provider APIs continuously, or track/cancel remote jobs. It supplies only the in-session gate component.
- **Separable components:** `PC-06.2` **(secondary Skill — retained on review)**. Unlike a manifest or policy profile, this component is a genuinely separate, reusable, agent-executable workflow, not a configuration artefact and not internal functionality of the hosted application. Its Phase 5B purpose — live balance and job-cost estimation *before executing paid MCP tool calls*, with threshold approval — can only happen at the call moment inside the agent session, as a repeatable sequence the agent executes for any paid MCP tool/provider: (i) assemble the pending call and cost query; (ii) obtain the live balance/estimate (from the hosted estimator, `PC-06` primary); (iii) compare it against the configured threshold; (iv) surface the result and obtain threshold approval; (v) proceed or abort the call. The workflow carries a live, per-call decision, has its own trigger (a pending paid MCP call), steps, and outputs (proceed/abort with an approval record), and is reusable across tools and providers — the defining marks of a Skill under A4. The hosted service alone cannot fulfil it because it is not in the local MCP call path unless the MCP endpoint itself is server-mediated, which is unverified. **Client-hook dependency preserved:** enforcement strength depends on the client supporting a pre-call hook/interception point; where no such hook exists, an agent could skip the workflow, so this Skill is a procedural gate, not deterministic enforcement, and no guarantee is claimed. That dependency limits the workflow's reliability, but does not negate its agent-executable nature — the workflow itself is what the agent executes, and the hook is execution support within the host client, exactly the environment a Skill operates in. `PC-06.3` stays web-primary because async job submission/cancellation can be server-mediated through the provider API.
- **Architectural implications:** a hosted integration layer over provider APIs, with a thin agent-side client for the MCP gate. Strictly separate from `PC-07` (local CPU/RAM/disk are unlike units — preserved boundary), and from provider concurrency caps (`OPP-1501`, Part F). Optional links to `PC-03` panels and the `PC-15` render gate are handoffs only.

### B7. PC-07 — Local Machine Resource & Storage Manager

- **Phase 5C priority position:** 2
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** The substrate is the workstation itself: process/CPU/RAM/GPU/thermal and OBS headroom under many concurrent engine/agent instances (`PC-07.1`), disk-consumption auditing (`PC-07.2`), and confirmation-gated deletion/relocation of local caches and build artefacts (`PC-07.3`). Every essential operation reads or acts on local OS state and local files, continuously or at cleanup time.
- **Essential capabilities that determine the category:** OS-level process/resource attribution; full-disk traversal and classification; dry-run reporting with explicit confirmation before any delete/move; a persistent background governor for the runtime layer.
- **Important technical or operational requirements:** the governor's causal model (what caused reported freezes) is unproven with no telemetry — carried caveat; deletion safety interlocks are the concept's defining constraint: never silently delete, relocate, or force-terminate (Phase 5B boundary); overlap with existing OS monitors and disk tools is unassessed.
- **Why the other categories are less suitable:**
  - *Vercel Web App:* a browser service cannot monitor local processes, scan a local disk, or delete local files reliably; those are precisely the essential operations.
  - *Skill:* an agent checklist can run a one-off command, but a continuous governor plus a safe-cleaner needs a persistent local service and deterministic interlocks independent of the agents creating the load.
- **Separable components:** the two Phase 5B layers — runtime governance (`PC-07.1`) and the storage measure-then-clean pair (`PC-07.2` → `PC-07.3`) — remain modular/detachable inside the desktop category; they share a substrate, so no secondary category arises. The optional "safe to spawn" signal toward `PC-04`/`PC-13` is a data output of the desktop tool, not a separate Skill product.
- **Architectural implications:** a local background service plus an on-demand audit/clean workflow, with no provider APIs involved — the lowest external-dependency profile in the portfolio. A displayed-near-`PC-06` panel link must not merge unlike metrics.

### B8. PC-08 — Game Design Brief & Spatial Layout Workspace

- **Phase 5C priority position:** 3
- **Primary category: Vercel Web App.** No secondary component is justified.
- **Classification rationale:** The core moment is a human authoring artefact in a browser-shaped workspace: drawing labelled zones/roads/rings on an uploaded map screenshot and exporting structured layout JSON plus a prompt payload (`PC-08.1`), recording district budgets and scale assumptions (`PC-08.2`). Canvas annotation, image upload, form-based constraints, and persistent brief documents are all native browser capabilities, and hosted project storage adds review/share value the concept's "stable, reviewable brief" purpose implies.
- **Essential capabilities that determine the category:** faithful canvas annotation over user-supplied images; structured export schemas (coordinates, units, elevation) consumed downstream; persistent editable design documents.
- **Important technical or operational requirements:** coordinate/unit/elevation semantics and engine portability are unresolved (carried caveat); `PC-08.3`'s modules (MVP wizard, voice-to-spec, sketch-layer annotator) are `N/A` optional scope with distinct input modes, preserved as such; the "studs per player" idea must not be treated as a validated formula.
- **Why the other categories are less suitable:**
  - *Full Desktop Application:* no local engine project or filesystem access is essential — screenshots are uploaded and specs are exported files. In-editor annotation would tie the workspace to one engine for no essential gain; desktop delivery is possible but not required (the brief's explicit non-criterion).
  - *Skill:* a persistent visual canvas with revisable artefacts is application UI plus state, not procedural instructions. An agent consuming the exported JSON is a downstream consumer, not the delivery vehicle.
- **Separable components:** none requiring a different category. `PC-08.3`'s differing inputs (multiple-choice wizard, long-voice extraction, layered sketch) are all browser-deliverable (forms, microphone capture with transcription service, canvas); splitting the voice module into a Skill would be a possible form, not an essential-environment necessity, so no secondary is assigned. The three `N/A` modules neither drive the category nor are dropped by it.
- **Architectural implications:** hosted project/artefact store with file exports as the integration surface — layout JSON may optionally seed `PC-04`'s spatial contracts, and terminology may be consumed from `PC-09`. Both are loose handoffs; economy modelling remains deferred in Part F.

### B9. PC-09 — Creator Prompt & Art-Direction Assistant

- **Phase 5C priority position:** 10
- **Primary category: Vercel Web App.** No secondary component is justified.
- **Classification rationale:** The user moment precedes the agent session: a non-technical creator browses a visual art-term board, supplies a rough rant or 1–5 reference screenshots, checks suggested buzzwords against engine reality, and copies out a prompt or prompt pack (`PC-09.1`, `PC-09.2`). The `S-02` core is defined by visual legibility — the recorded request is literally for a board showing what terms look like — and by inspecting chosen reference images. That is a browser workspace over uploaded media and hosted, versioned terminology content.
- **Essential capabilities that determine the category:** side-by-side visual glossary; image-reference intake and structured spec/palette/query extraction outputs; a versioned engine/DCC terminology knowledge base for the linter; copy-ready text export.
- **Important technical or operational requirements:** the terminology base must be maintained per engine version (the concept's main ongoing operational burden); image licensing for glossary/reference examples is unresolved; whether structured prompts beat plain prompts is unproven (carried caveat). The `S-02` duplicate question (`OPP-1104`/`OPP-1202`) is preserved unmerged and does not affect the category.
- **Why the other categories are less suitable:**
  - *Skill (close call):* rant-to-prompt translation and buzzword linting are agent-procedural in isolation, and an `in-your-own-words` skill already exists in the evidence. But a chat-internal skill collapses the visual board — the core `S-02` capability — into text, and cannot host the screenshot-compiler workspace where the creator inspects references before any prompt exists. The human-facing visual workspace is the substrate; the transformation alone is not the whole concept.
  - *Full Desktop Application:* no local files or engine integration are essential; references are uploaded and prompts exported. A desktop app would add install friction to a copy-out utility.
- **Separable components:** `PC-09.3` (STT phonetic dictionary/filler preset) is an exportable configuration artefact applied in the user's dictation tool; its editing/persistence home is the web workspace, so under the necessity test it does not justify a Skill secondary. The mechanism distinction from `PC-05`'s `OP-001` aliases (`R-01`) is preserved.
- **Architectural implications:** a hosted, curated content service (glossaries and engine rules) in front of copy-ready outputs consumed by any downstream agent workspace. No game files are mutated at any point.

### B10. PC-10 — Playtest Session Control & QA Workbench

- **Phase 5C priority position:** 8
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** The workbench's substrate is the running editor/game session on the workstation: Play-mode ownership and staged edits (`PC-10.1`), pre-run place checkpoints and playtest queueing/smoke tests (`PC-10.2`), in-game QA teleport/spawn panels and a live `F5` physics tuner (`PC-10.3`), and UI/audio state checks tied to the live session (`PC-10.4`). Controlling `Studio` Play mode, snapshotting a local place, and injecting in-game panels are editor-runtime operations.
- **Essential capabilities that determine the category:** Studio MCP `save_place`/playtest surfaces, `StudioTestService`, Version History and Team Create (as applicable per module); Luau plugin/runtime hooks; bindable game constants for live tuning; timing/contention semantics around Play mode.
- **Important technical or operational requirements:** engine-specific implementations are required — Roblox Luau/Studio modules do not port to the UE5/Unity variant (`OPP-1203`); composites `OPP-05`/`OPP-303` retain their internal splits; whether native MCP `stop_playtest`/`save_place` already covers parts is unresolved (carried caveat).
- **Why the other categories are less suitable:**
  - *Vercel Web App:* a browser cannot snapshot a local place, own the Play-mode viewport, or render an in-game tuner overlay. A hosted session log would be a reporting shadow of the essential controls.
  - *Skill:* the `PC-10.4` checklist is guidance-like in isolation, but the workbench core is deterministic runtime control of an editor session — hooks, queues, and live parameter binding are not instructions an agent recites.
- **Separable components:** the four Phase 5B tracks remain modular inside the desktop category, and the engine split (`PC-10.1`–`PC-10.4` Roblox-first, `OPP-1203` cross-engine) is an implementation split, not a category split. No secondary is assigned: the checklist/UI-matrix artefacts execute against live session/engine state in the preserved scope, and `PC-11` (capture) / `PC-12` (scene QA) remain separate concepts as documented.
- **Architectural implications:** editor-integrated components plus a workstation control surface over one playtest/build record. Optional `I-3` metadata links to `PC-11`/`PC-12` are handoffs only. Phase 5B's warning against reproducing the old 22-record umbrella is preserved.

### B11. PC-11 — Narrated Playtest Feedback Reporter

- **Phase 5C priority position:** 13
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** The capture moment is live, on the workstation, while a game runs: a hotkey pressed during play must grab microphone audio, a screenshot, timestamp, and — for the live mode — player `Position`/`CFrame`, look vector, raycast path, and zone state (`PC-11.2`); the clip mode records narrated screen capture and aligns speech to extracted keyframes (`PC-11.1`). Global hotkeys, microphone/screen capture, and live game-state telemetry are local-companion capabilities (the live record's own proposal is a plugin plus local companion app).
- **Essential capabilities that determine the category:** OS-level capture with consent handling; speech-to-frame alignment; structured ticket export; optional engine telemetry for spatial grounding.
- **Important technical or operational requirements:** microphone/screen-capture consent and privacy handling are first-order constraints; speech-alignment reliability is unverified; existing bespoke tools and ordinary screen recorders already achieve parts of this workflow (productisation gap unproven — carried caveat).
- **Why the other categories are less suitable:**
  - *Vercel Web App (close call for one mode):* post-hoc clip annotation (`PC-11.1`) in isolation is uploadable to a browser annotator. But the concept's shared purpose spans the live mode, where a browser tab cannot hold a global hotkey over a running game or read its spatial state. The substrate common to the concept is the local companion.
  - *Skill:* capture, media extraction, and alignment are processing-pipeline functions, not agent instructions; the agent is the downstream ticket consumer (optionally via `PC-04` routing).
- **Separable components:** `PC-11.1` and `PC-11.2` are distinct capture modes (Phase 5B leaves open whether they are one product with two modes), and `PC-11.1` alone is web-deliverable. However, the desktop companion can import existing clips and annotate them identically, and no cloud persistence or collaboration requirement is documented — so under the A5 necessity test a web secondary is **not** assigned. This is the closest secondary-component judgement in this document and is flagged for Phase 5E awareness.
- **Architectural implications:** a lightweight local companion (with an optional engine plugin for spatial telemetry in the live mode) emitting structured tickets. Engine-agnosticism relative to `PC-10` is preserved; optional `I-3` session metadata is a handoff.

### B12. PC-12 — Scene Geometry & Placement QA Suite

- **Phase 5C priority position:** 12
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** The suite inspects assembled world geometry inside specific engines: a Roblox Studio multi-defect linter (clipping, z-fighting, clearance, palette) and biome/LOD placement gate (`PC-12.1` Roblox half, `PC-12.2`), and a Blender/UE5 near-coplanar-face preflight (`PC-12.1` Blender/UE5 half). Scene-graph queries, mesh-geometry algorithms, and placement rules all execute against engine-local scene data.
- **Essential capabilities that determine the category:** engine API access to placed instances/meshes; deterministic geometry computation (e.g., coplanar overlap detection); per-engine rule sets (biome allowed-assets, clearance, vegetation budgets).
- **Important technical or operational requirements:** the engine split is real and preserved — realistically two validator modules sharing rule documentation, not one cross-engine binary; `<1 mm` thresholds and their transfer across scales/engines are untested; `OPP-09`/`OPP-304` are composites; defect reproducibility in saved scenes is unresolved (carried caveats).
- **Why the other categories are less suitable:**
  - *Vercel Web App:* an isolated Blender mesh upload could be checked in a browser, but the suite's Roblox half needs the live Studio place and its assembled-object relationships. Uploading whole places is not the documented purpose, and per-asset upload validation already belongs to `PC-14`.
  - *Skill:* computing coplanar faces or clearance violations is deterministic geometry code over engine data. An agent visually inspecting the scene is exactly the manual-playtest failure mode the concept exists to replace.
- **Separable components:** the `PC-12.1`/`PC-12.2` engine-split modules are preserved; they are two desktop/editor implementations, not two categories. Shared rule documentation is the modules' specification, not a Skill product, so no secondary is assigned.
- **Architectural implications:** per-engine validators triggerable between generation and playtest (optional `I-3`). The whole-scene vs per-asset boundary against `PC-14`, and against in-engine profilers in Part F, is preserved.

### B13. PC-13 — 3D Asset Review, Comparison & Version Gallery

- **Phase 5C priority position:** 9
- **Primary category: Vercel Web App**, with a justified secondary Full Desktop Application component (`PC-13.2`, below).
- **Classification rationale:** The core is a human visual-judgment workspace over portable asset files: blind A/B generator comparison and a 2D→3D style-cohesion gate (`PC-13.1`), plus a versioned gallery of intermediate iterations (`PC-13.3`). Browser 3D viewing (WebGL/Three.js over GLB and images) is native to this task, and a hosted asset/version store supplies the persistence, fairness controls (blinding), and side-by-side history the concept requires. No local engine file is essential merely to view, compare, and decide.
- **Essential capabilities that determine the category:** faithful in-browser rendering of models/images at comparable scale/colour; blinded, randomised presentation; versioned object storage with side-by-side retrieval; approval outputs exported to the pipeline.
- **Important technical or operational requirements:** a single asset-identity schema spanning GLB/Three.js, Blender/UE5, and Roblox remains unresolved — the concept's central caveat; rendering fidelity (colour, scale, materials) bounds judgement validity; `PC-13.4` is `N/A` request-only scope and touches paid generators.
- **Why the other categories are less suitable:**
  - *Full Desktop Application (as primary):* a local viewer could display files, but blinding, shared version history, and generator-fairness workflows gain nothing essential from locality, and the assets in scope are already portable/generated files. Locality is required only by the `PC-13.2` showroom component (hence the secondary).
  - *Skill:* rendered comparison and human judgement over media are application functions; an agent executing a textual checklist cannot produce a fair blind visual trial.
- **Separable components:** `PC-13.2` **(secondary Full Desktop Application)** — as documented, the Roblox showroom generator places approved models on an in-engine labelled grid; in-world scale and context are its purpose and cannot be fulfilled by a web preview gallery. The secondary is narrow: only the showroom-generation component, not `PC-13.1`/`PC-13.3`. `PC-13.4` (sequential variant runner) is **not** assigned a secondary: its evidence is request-only, its local-VRAM framing is borrowed and unverified, and its documented output is standardised screenshots feeding the web evaluator (`PC-13.1`).
- **Architectural implications:** a hosted asset/version store whose approval outputs and content hashes hand off optionally to `PC-14` gates (`I-4`). Rollback is delivered as an exported asset version returned to the creator's toolchain; the human-review vs deterministic-check boundary against `PC-14` is preserved.

### B14. PC-14 — Asset Preflight, Upload Integrity & Sanity Pipeline

- **Phase 5C priority position:** 14
- **Primary category: Full Desktop Application.** No secondary component is justified.
- **Classification rationale:** The pipeline's substrate is local asset files moving through local toolchains at export/import/upload moments: content-hash manifests reconciling local vs uploaded state (`PC-14.1`), scale/normalisation and canonical staging directories (`PC-14.2`), multi-angle depth and character rig/texture sanity checks (`PC-14.3`), and base-mesh identity locks (`PC-14.4`). Phase 5B's own shape for the concept — a modular CLI/script validator pipeline — matches the desktop category's local-execution definition.
- **Essential capabilities that determine the category:** deterministic file computation (hashing, bounding-box/scale checks, turntable rendering, geometry diffing); local staging-folder management; integration with Blender, UE5/MetaHuman, Roblox upload surfaces, and AI-generator outputs.
- **Important technical or operational requirements:** Roblox Open Cloud dry-run/idempotency semantics and Epic/MetaHuman OAuth policies are unverified (carried caveats); composites `OP-003`/`OPP-1103` retain internal splits; four-toolchain breadth is the concept's main integration burden.
- **Why the other categories are less suitable:**
  - *Vercel Web App:* isolated file checks could run on uploaded assets, but the pipeline's purpose is gating at local export/import/upload moments over private, often large local files, with local-vs-uploaded reconciliation. Hosting would move the gate away from the moment it must intervene.
  - *Skill:* hashing, rendering turntables, and diffing meshes are deterministic code, not guidance. Instructing an agent to "check the depth" does not compute thickness ratios; an agent may invoke the pipeline, but the pipeline is the product.
- **Separable components:** none requiring a different category. The gates remain modular stages of one local pipeline; human visual review is already split out as `PC-13`, and whole-scene checks as `PC-12` — both boundaries preserved, neither absorbed as a secondary.
- **Architectural implications:** a local pipeline invoked before export/import/upload, consuming approved staging paths related to `PC-01` (`OPP-06`) and emitting hash manifests reusable by `PC-13` versioning (`I-4` handoff only).

### B15. PC-15 — AI Video Storyboard, Reference & Finishing Suite

- **Phase 5C priority position:** 15
- **Primary category: Vercel Web App.** No secondary component is justified.
- **Classification rationale:** Heavy generation work is provider-side: the storyboard studio decomposes scripts into shots, previews cheap drafts, re-rolls individual shots, and stitches a final cut (`PC-15.1`); typed reference slots assemble the inputs (`PC-15.2`). The creator-facing substrate is a hosted media project — shot lists, reference media, previews, job state, and versioned re-rolls — reached through a browser, with paid render jobs submitted to remote provider APIs and finished media exported as files. No local workstation, engine, or hardware capability is essential.
- **Essential capabilities that determine the category:** persistent shot/reference project state; media upload, streaming preview, and timeline/shot management; server-mediated provider job submission and status; exportable prompt/JSON and final media files.
- **Important technical or operational requirements:** provider support for shot continuity, model/version controls, and clean audio stems is unverified; `yt-dlp` frame clipping raises unresolved terms/rights questions; `PC-15.3` is a composite (audio post-mix vs styled subtitles) whose internal split is preserved; the `OPP-1401` cost/cancel gate remains primary in `PC-06` and is only cross-linked here.
- **Why the other categories are less suitable:**
  - *Full Desktop Application:* a local FFmpeg wrapper was one source-proposal form for `PC-15.3`, but short-form media processing (mixing, subtitle rendering, stitching) is deliverable in browser/server media workflows, and the expensive/rendering substrate is remote regardless. Large-file locality is an operational caveat for very large intermediates, not an essential-environment difference under the A5 test. Contrast `PC-10`/`PC-12`, where the editor runtime itself is the substrate.
  - *Skill:* prompt/reference assembly (`PC-15.2`) alone is guidance-like, but its documented purpose is feeding the storyboard studio (`PC-15.1`) within a persistent visual project; preview/reroll management is application state, not instructions.
- **Separable components:** the three modules are chainable and Phase 5C preserves the caveat that they may be better as standalone micro-tools — classification here applies to the concept as grouped and does not mandate a monolith. Within the grouping, all three share the web media substrate; `PC-15.3`'s internal audio/subtitle split is a scope split, not a category split, so no secondary is assigned.
- **Architectural implications:** a hosted project/job/media store mediating provider APIs, with the `PC-06.3` cost gate as an optional pre-submission handoff. This concept sits outside the game-creation toolchain of the other 14 — a domain boundary Phase 5E should keep visible.

---

## Part C — Category Distribution

### C1. Primary-Category Totals

| Primary category | Count | Concepts |
|---|---:|---|
| Skills | **1** | `PC-05` |
| Vercel Web Apps | **5** | `PC-08`, `PC-06`, `PC-13`, `PC-09`, `PC-15` |
| Full Desktop Applications | **9** | `PC-01`, `PC-07`, `PC-03`, `PC-04`, `PC-10`, `PC-02`, `PC-12`, `PC-11`, `PC-14` |
| **Total** | **15** | `PC-01`–`PC-15`, each with exactly one primary category |

The skew toward desktop applications is a finding about this evidence base, not a quota: the underlying workflow is a single-workstation, local-toolchain practice (local editors, local agents, local asset files), so most concepts' essential substrates are local. Only `PC-05`'s core purpose is wholly agent-procedural with no substrate beyond the host agent's project files. No concept was moved between categories to balance the distribution.

### C2. Justified Secondary Components

Two concepts carry a secondary component. Each satisfies the A5 necessity test (explicitly separable in Phase 5B; purpose not fulfilable in the primary environment; a genuinely distinct execution environment/actor). Secondaries do not affect the primary totals above.

| Concept (primary) | Secondary component | Secondary category | Why the primary environment cannot fulfil it |
|---|---|---|---|
| `PC-06` (Web) | `PC-06.2` agent-side pre-call cost-confirmation workflow | Skill | A reusable agent-executable workflow (query live estimate → threshold check → obtain approval → proceed/abort) executed inside the agent session at each paid MCP call. The hosted estimator is not in the local call path; no static configuration artefact carries this live per-call decision. Enforcement strength depends on client hook support (unverified) — a reliability caveat, not a negation of the workflow's agent-executable character. |
| `PC-13` (Web) | `PC-13.2` in-engine Roblox showroom generation | Full Desktop Application | Placing approved models in the live Studio world (in-world scale/context) is the component's purpose; a web preview grid cannot fulfil it. |

All other concepts were assessed for separable components (Part B, per concept) and carry **no** secondary: in each case the component is either deliverable in the primary environment, an exportable artefact, an unverified/`N/A` optional module, a specification for the primary tool, or — for `PC-01.4` (target-lock manifest) and `PC-02.1` (permission-policy profiles) — an internal configuration/policy mechanism of its desktop primary, whose reading by an agent/client is configuration consumption rather than a separate reusable Skill workflow (see Parts B1/B2). No secondary is assigned merely because a component is "also buildable elsewhere" or because an agent interacts with it.

---

## Part D — Category-Specific Product Inventory

Within each inventory, Phase 5C priority order is preserved. Descriptions summarise the Phase 5B product purpose; they do not alter scope.

### D1. Skills (1 concept)

| Priority position | Concept | Concise description |
|---:|---|---|
| 5 | `PC-05` — Cross-Session Context Handoff & Project Memory Kit | Threshold-triggered durable-state handoff files, portable prompt aliases, selective context reset with asset pinning, correction-to-bible capture, and loop/skill invocation — all executed by the agent inside its own session over project files. |

### D2. Vercel Web Apps (5 concepts, priority order)

| Priority position | Concept | Concise description |
|---:|---|---|
| 3 | `PC-08` — Game Design Brief & Spatial Layout Workspace | Browser canvas for annotating map screenshots into structured layout JSON, world-budget/scope records, and optional brief/spec authoring modules, with hosted persistent design documents. |
| 6 | `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard | Hosted spend/balance visibility and alerts over provider APIs, pre-submission cost confirmation for paid jobs, and remote job tracking/cancellation. *(Secondary Skill component: `PC-06.2` agent-side MCP pre-call workflow.)* |
| 9 | `PC-13` — 3D Asset Review, Comparison & Version Gallery | Browser-based blind A/B and style-cohesion comparison of 3D candidates with a versioned asset gallery and approval outputs. *(Secondary Desktop component: `PC-13.2` in-engine showroom generation.)* |
| 10 | `PC-09` — Creator Prompt & Art-Direction Assistant | Visual art-term glossary board, casual-to-pro prompt translator, reference-screenshot prompt compiler, and engine-buzzword linter producing copy-ready prompts. |
| 15 | `PC-15` — AI Video Storyboard, Reference & Finishing Suite | Hosted storyboard/shot re-roll studio with typed reference assembly and post-mix/subtitle finishing modules, mediated through async video provider APIs. |

### D3. Full Desktop Applications (9 concepts, priority order)

| Priority position | Concept | Concise description |
|---:|---|---|
| 1 | `PC-01` — AI Coding Workspace Preflight & Target Guard | Local read-only preflight checks (environment, connector health, approved folders, editor/agent path match) plus a build-target lock manifest, run before an agent mutates anything. |
| 2 | `PC-07` — Local Machine Resource & Storage Manager | Local runtime resource governor plus disk-usage audit and confirmation-gated dry-run cleaner for the creator's workstation. |
| 4 | `PC-03` — Parallel-Agent Observability Dashboard | Local read-only telemetry wall over parallel GUI/headless agents: live status, CLI logs, heartbeat, and context-budget composition. |
| 7 | `PC-04` — Multi-Agent Routing & Coordination Plane | Local state-mutating coordination: session routing/ownership cues, hierarchy/scheduling, write leases, spatial contracts, and a cross-provider task bus. |
| 8 | `PC-10` — Playtest Session Control & QA Workbench | Editor-integrated playtest controls: checkpoints, Play-mode contention handling, in-game QA/tuning panels, and session state checklists (engine-specific modules). |
| 11 | `PC-02` — Delegated-Code Safety & Untrusted-Input Guard | Local pre-execution scanner for untrusted prompts/repos/skills plus scoped permission-policy profiles for delegated agents. |
| 12 | `PC-12` — Scene Geometry & Placement QA Suite | Engine-split deterministic scene validators (Roblox linter and biome/LOD gate; Blender/UE5 coplanar detector) for assembled-world defects. |
| 13 | `PC-11` — Narrated Playtest Feedback Reporter | Local companion capturing narrated playtest feedback — live hotkey spatial reports and post-hoc clip annotation — into structured agent tickets. |
| 14 | `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline | Local deterministic pipeline gates over asset files: upload-idempotency hash manifests, staging/normalisation, pre-import depth and rig sanity checks, and mesh-lock diffs. |

---

## Part E — Architectural Observations

These observations record consequences of the classification for later phases. They are not implementation plans, and none authorises any build.

### E1. Local/Cloud Boundary by Concept

| Boundary pattern | Concepts | Observation |
|---|---|---|
| Desktop-primary local substrate | `PC-01`, `PC-02`, `PC-03`, `PC-04`, `PC-07`, `PC-10`, `PC-11`, `PC-12`, `PC-14` (all Desktop primaries; none carries a secondary component) | Data, execution, and enforcement all sit on the creator's workstation. Cloud hosting would add a round-trip away from the moment and place each concept must act, and in several cases (`PC-03`, `PC-07`) would require uploading sensitive local session/machine data for no essential gain. |
| Wholly web substrate | `PC-08`, `PC-09`, `PC-15` (Web primaries without secondaries) | Inputs are uploaded files/text; heavy or persistent work is hosted or provider-side; outputs are exported files/prompts. No local runtime is essential. |
| Web substrate with an agent-side complement | `PC-06` | Money/job records are provider-cloud facts, but the MCP pre-call gate must occur inside the local agent session — the portfolio's one web concept whose enforcement point is partly off-host. |
| Web substrate with an editor-side complement | `PC-13` (Vercel Web App primary) | Comparison/versioning is hosted, but its secondary desktop component — the in-engine showroom (`PC-13.2`) — executes inside Roblox Studio. `PC-13` therefore sits in this row, not in the wholly-web row above. |
| Agent-procedural substrate | `PC-05` | State lives in project Markdown files; there is no server and no local application — the host agent's file/context tools are the entire runtime. |

### E2. Products Requiring Local Execution or System Access

- **Continuous local processes:** `PC-07.1` (resource governor), `PC-03` (telemetry polling), `PC-04` (lock/queue state) — these need background persistence on the workstation, the strongest form of the desktop requirement.
- **Editor-runtime integration:** `PC-10` (Play-mode/checkpoint/in-game panels), `PC-12` (scene validators), `PC-11.2` (live spatial telemetry), `PC-13.2` (showroom generation, secondary). These are inseparable from a running editor/game process.
- **Local-toolchain file operations:** `PC-14` (hashing, staging, turntable/diff computations over local assets), `PC-07.2`/`PC-07.3` (disk audit and gated deletion), `PC-01` (shell, folder, and editor-path inspection), `PC-02.2` (repo/prompt scanning before install).
- **Local capture:** `PC-11` (microphone, screen, global hotkey), and optionally `PC-08.3`'s voice module (solved in-browser; not a driver).

### E3. Products Operable Entirely Through Web Interfaces

`PC-08` (canvas annotation, forms, hosted briefs), `PC-09` (visual glossary, image intake, hosted terminology), `PC-13` core (WebGL comparison, hosted version store), `PC-15` (hosted media project over provider APIs), and the visibility/gate core of `PC-06` (provider APIs + hosted state). Common traits: inputs are portable files or text, outputs are portable files or decisions, and persistence/multi-provider aggregation is an asset rather than a liability.

### E4. Products Whose Core Is Agent-Procedural

Only `PC-05` is wholly agent-procedural. One further concept contains a genuinely agent-procedural secondary component: `PC-06.2` (the pre-call cost-confirmation workflow the agent executes inside its session at each paid MCP call, while the estimator substrate sits in the hosted primary). By contrast, `PC-01.4` (target-lock manifest) and `PC-02.1` (permission-policy profiles) are internal configuration/policy mechanisms of their desktop primaries — artefacts read or parsed as configuration by the checker/client permission engine — and are not treated as agent-procedural components merely because an agent or client consumes them. This asymmetry is deliberate: instructions or configuration addressed to an agent/client are not, by that fact alone, a Skill, and are never treated as enforcement, observation, or computation.

### E5. Concepts With Genuinely Separable Components

- **Category-separable (secondary assigned):** `PC-06.2` (Skill, inside `PC-06`), `PC-13.2` (Full Desktop Application, inside `PC-13`) — see Part C2.
- **Separable within one category (no secondary):** `PC-01.4`'s target-lock manifest and `PC-02.1`'s permission-policy profiles (internal configuration/policy mechanisms of their desktop primaries, not Skill components), `PC-04`'s five coordination modules, `PC-05`'s five kit components (including the explicitly separable `PC-05.5` launcher, whose essential function remains agent-procedural), `PC-07`'s two layers, `PC-10`'s four tracks and engine split, `PC-11`'s two capture modes (closest no-secondary judgement), `PC-12`'s engine-split validators, `PC-13.4`'s batch runner (unverified scope), `PC-14`'s pipeline gates, `PC-15`'s three chainable modules and `PC-15.3`'s internal composite split, and `PC-08.3`'s optional input modes. Phase 5B modularity is preserved throughout; classification does not convert any modular concept into a mandated monolith.

### E6. Effect on the Optional Integration Hypotheses (`I-1`–`I-4`)

Classification neither confirms nor rejects these Phase 5B hypotheses; it only records what their boundaries would cross:

- **`I-1`** (Console: `PC-03` + `PC-04` + `PC-05`) would span Desktop (`PC-03`, `PC-04`) and Skill (`PC-05`) substrates — consistent with Phase 5B's insistence that each part works independently.
- **`I-2`** (Safe preflight: `PC-01` + `PC-02`) is category-coherent: both are Desktop-primary local guards whose declarative artefacts (`PC-01.4` manifest, `PC-02.1` policy profiles) are internal configuration components of those primaries, sharing a pre-run hook without merging threat models.
- **`I-3`** (Playtest loop: `PC-10` + `PC-11` + `PC-12`) is uniformly Desktop/editor-local, which fits its shared build/session-record handoff.
- **`I-4`** (Asset pipeline: `PC-13` + `PC-14`) crosses the web/local boundary (hosted review → local deterministic gates), with asset ID/hash handoff as the only implied coupling — exactly the loose handoff Phase 5B described.

### E7. Cross-Cutting Caveats Specific to Classification

- **Unverified exposure surfaces decide nothing alone.** Several desktop classifications rest on capabilities clients/editors may not expose (editor path in `PC-01`, telemetry in `PC-03`, interception in `PC-04`, enforcement in `PC-02`). If exposure proves impossible, the affected concept's scope — not merely its category — would need Project Director reconsideration in a later phase. This document records the dependency; it does not resolve it.
- **Credential concentration differs by category.** Web primaries (`PC-06`, `PC-15`, `PC-13`) intrinsically require hosted handling of provider credentials or private media/assets; desktop primaries keep credentials and session content local. This is an architectural implication for Phase 5E, not a ranking input.
- **Engine-split concepts** (`PC-10`, `PC-12`, `PC-14`, and secondary `PC-13.2`) require per-engine implementations inside the desktop category; the category assignment does not imply cross-engine portability.

---

## Part F — Phase 5E Readiness

### F1. Classification Results Summary

- All 15 concepts classified with exactly one primary category: **1 Skill** (`PC-05`), **5 Vercel Web Apps** (`PC-08`, `PC-06`, `PC-13`, `PC-09`, `PC-15`), **9 Full Desktop Applications** (`PC-01`, `PC-07`, `PC-03`, `PC-04`, `PC-10`, `PC-02`, `PC-12`, `PC-11`, `PC-14`). Totals sum to 15.
- Two justified secondary components: a Skill component inside `PC-06` (`PC-06.2` pre-call workflow) and a Desktop component inside `PC-13` (`PC-13.2` in-engine showroom). `PC-01.4` and `PC-02.1` are internal configuration/policy components of their desktop primaries, not secondary Skills.
- Phase 5C priority order is preserved in every table and inventory; no concept was reprioritised, rescoped, split, merged, or renamed.

### F2. Information Now Available for Phase 5E — Final Product Portfolio

Phase 5E can now work from a complete, stable classification layer on top of the Phase 5C order:

1. **A category per concept, with rationale** (Part B) — including the substrate reasoning, so Phase 5E can distinguish "hosted product," "local tool/editor integration," and "agent skill kit" without re-deriving delivery assumptions from titles or UIs.
2. **Category inventories in priority order** (Part D) — ready to be composed into a final portfolio view (e.g., how many concepts of each delivery type the portfolio contains, and in what priority sequence they appear).
3. **Secondary-component map** (Part C2) — the only places where a single concept legitimately touches a second delivery environment, each tied to a preserved Phase 5B component. Phase 5E can decide whether to retain, defer, or separately scope those components; it does not need to invent hybrid boundaries.
4. **Local/cloud boundary and trust observations** (Part E) — including credential concentration for web primaries, local-only data retention for desktop primaries, and the category span of hypotheses `I-1`–`I-4`.
5. **Named close calls and ambiguities** (below) — the specific judgements Phase 5E (or the Project Director) may wish to revisit, with the trade-offs already stated.

### F3. Classification Ambiguities Carried Forward (Not Resolved Here)

These do not block Phase 5E; they are recorded so the final portfolio does not silently inherit them:

1. **`PC-03` Desktop vs Web** — resolved here to Desktop on the documented local-telemetry substrate. If vendors expose sufficient cloud telemetry APIs, a web-primary reshaping would become arguable; that is an evidence change, not a scope change available to this phase.
2. **`PC-09` Web vs Skill** — the closest primary-category call in the document. The visual-board/screenshot-compiler workspace decided it for Web; a future, narrower "prompt-translation skill" would be a different (split) concept, which Phase 5D does not create.
3. **`PC-11` secondary judgement** — the clip-annotation mode alone is web-deliverable, but no web secondary was assigned because the desktop companion fulfils it and no hosted-state need is documented.
4. **`PC-01`/`PC-02` checker-vs-skill trust argument (primary categories)** — both Desktop primaries rest on the premise that verification/scanning of an agent must sit outside that agent. If the Project Director prefers agent-executed checklists as the primary model, both primaries would invert together; the reasoning is stated so the decision is visible. Separately, their declarative components (`PC-01.4` manifest, `PC-02.1` policy profiles) are classified here as internal configuration mechanisms of those primaries — not secondary Skills — because on review they are configuration artefacts read/parsed as configuration, with no agent-executed workflow distinct from their contents.
5. **`PC-06` gate enforcement** — the secondary Skill workflow's strength depends on unverified client hook support; the web primary does not depend on it.
6. **`PC-15.3` media-processing location** — browser/server vs local FFmpeg is an operational choice inside the web classification, affected by file sizes and provider stem availability, both unverified.
7. **`PC-13.4` execution site** — request-only (`N/A`) scope; its local-branch/VRAM framing is unverified and was not allowed to drive a secondary classification.

### F4. Readiness Statement

**This document is ready for Project Director review.** It completes the required Phase 5D scope: all 15 concepts classified into exactly one primary category each with full rationale, component-level separations preserved and sparingly applied, category distribution and inventories reconciled to the Phase 5C order, and architectural observations recorded without implementation planning. No classification in this document validates, selects, or authorises any product. **Phase 5E must not begin until the Project Director reviews this document and explicitly authorises it.**

---

*Phase 5D complete. This artifact classifies only: it does not validate, approve, reject, select for development, rescope, or authorise implementation of any product or opportunity. All 87 opportunities remain `DISCOVERED / UNVALIDATED`; all Phase 4B values, Phase 5B boundaries, and Phase 5C positions are unchanged. Awaiting Project Director review.*
