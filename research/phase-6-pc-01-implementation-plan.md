# Phase 6 — Implementation Plan: PC-01 AI Coding Workspace Preflight & Target Guard

**Status:** Implementation planning for one approved portfolio entry only. This document is a plan, not an implementation. It creates no code, prototype, script, repository, build, installer, deployment or working application. It does not validate, approve, reject, rescope, reclassify, reprioritise or schedule `PC-01`, and it does not change any of the six source opportunity records, all of which remain `DISCOVERED / UNVALIDATED`.

**Planning subject:** `PC-01` — AI Coding Workspace Preflight & Target Guard, Phase 5C portfolio position **1 of 15**, Phase 5D primary category **Full Desktop Application**, Phase 5B shape **standalone product concept (modular suite of read-only checks and target manifest)**, approved secondary component **none** (`PC-01.4` is an internal configuration component).

**Scope boundary:** PC-01 only. No other portfolio product is planned, expanded, scored or started here. No Phase 7 work is performed or proposed.

**Document structure:** A. Purpose and source basis · B. Product definition and scope · C. User workflows and functional requirements · D. Non-functional and safety requirements · E. Architecture and technical design · F. MVP definition and exclusions · G. Development milestones and implementation sequence · H. Risks, uncertainties and decision register · I. Acceptance criteria and implementation readiness

---

## A. Purpose and source basis

### A1. Purpose and planning boundary

Phase 5E consolidated 15 product concepts into an ordered portfolio and stated explicitly that the portfolio "is not approval to begin implementation" and that "implementation requires a separate Project Director decision". Phase 6, for `PC-01` only, answers one question:

> If the Project Director approved implementation of `PC-01`, what exactly would be built, in what order, with what boundaries, and which decisions must be taken first?

This document therefore defines product purpose, users and workflows, functional and non-functional requirements, safety behaviour, a conceptual architecture, an initial implementation slice (Section F), milestones, risks and a decision register. It is deliberately written so that the Project Director can approve, amend or reject the plan **before** any code exists.

What this document does **not** do:

- It does not begin implementation, create a prototype, or produce runnable artefacts of any kind.
- It does not select a technology stack, runtime, framework, language or distribution channel. Where such a decision is required, it is recorded as an unresolved decision with the missing information named (Section E10) and referred to the Project Director (Section H7).
- It does not add capabilities, product concepts, opportunity IDs, scores, ranks, bands, confidence labels, lifecycle statuses or validation evidence.
- It does not create a validation phase, require validation gates, or reopen any Phase 4B or Phase 5 decision. Carried-forward caveats stay caveats (Section H8).
- It does not state or imply market demand, adoption, willingness to pay, novelty, commercial viability or proven technical feasibility. No such claim is supported by the research base.

### A2. Mandatory preflight results

All preflight conditions required before planning work were checked against the repository at the start of this phase.

| Preflight condition | Result |
|---|---|
| PR #23 (Phase 5E: Final Product Portfolio) merged into `main` | **Confirmed.** `gh pr view 23` reports `state: MERGED`, `baseRefName: main`, `mergedAt: 2026-12-21T19:39:49Z`. |
| Merged Phase 5E portfolio artifact present on latest `main` | **Confirmed.** [`research/phase-5e-final-product-portfolio.md`](phase-5e-final-product-portfolio.md) is present at the base commit. The `PC-01` entry (Part B1), category inventory (Part C), roadmap stage 1 (Part D1) and decision register row (Part G1) were all read in full. |
| Phase 5A–5E artifacts available | **Confirmed.** [`phase-5a-opportunity-clustering.md`](phase-5a-opportunity-clustering.md), [`phase-5b-product-group-formation.md`](phase-5b-product-group-formation.md), [`phase-5c-product-prioritisation.md`](phase-5c-product-prioritisation.md), [`phase-5d-product-classification.md`](phase-5d-product-classification.md) and [`phase-5e-final-product-portfolio.md`](phase-5e-final-product-portfolio.md) are all present. |
| Phase 4B ranking evidence available | **Confirmed.** [`phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) and [`opportunity-ranking-framework.md`](opportunity-ranking-framework.md) present and unchanged; the Phase 4B values used here are those reproduced in Phase 5E Part B1 and Phase 5C Part B1, not recomputed. |
| All six PC-01 opportunity records available | **Confirmed.** The canonical records for `OPP-1003`, `OPP-1101`, `OPP-06`, `OPP-01`, `OPP-03` and `OPP-501` were each read in full from [`opportunities/discovered/`](opportunities/discovered/). |
| Branch and working tree state | Arena-assigned branch `arena/485235c2-xqc-tool-discovery`, branched from `main` at commit `57ef7202e1564047cdaf68bff99486b44e7a87ff`, which is the PR #23 merge commit. Fetched `origin/main` matched that commit exactly (0 ahead, 0 behind) with a clean working tree. No manual branch switch or creation was performed. |

Had PR #23 not been merged, or had any required artifact been missing or stale, this phase would have stopped at preflight and reported the issue. It did not, so planning proceeded on the merged Phase 5E basis.

### A3. Source basis and traceability

| Source | What this plan takes from it | What this plan does not take from it |
|---|---|---|
| [Phase 5E final product portfolio](phase-5e-final-product-portfolio.md) Part B1 | Product ID and exact name, portfolio position 1, category, shape, approved secondary component decision, problem statement, purpose, the six primary opportunity IDs, the four `PC-01.y` capabilities, boundaries and exclusions, architectural considerations, and the four carried-forward material caveats. | No new capability, no changed boundary, no revised category, no reopened caveat. |
| [Phase 5E](phase-5e-final-product-portfolio.md) Parts C1, D1, D2, F2, F3, G1 | The `PC-01.4` internal-configuration ruling; stage-1 roadmap placement; `I-2` as an optional hypothesis only; the setup-ergonomics-versus-security separation; the read-only-by-default architectural distinction; the final register row. | No roadmap stage is converted into a schedule or dependency; `I-2` is not made mandatory. |
| [Phase 5B product group formation](phase-5b-product-group-formation.md) `PC-01` entry (items 1–13) | The component definitions, the single-moment coherence rationale, the exclusions, the dependency notes and the unresolved conceptual questions. | Deferrals are not revisited; `OPP-1004` stays in Part F `F-D1`. |
| [Phase 5C product prioritisation](phase-5c-product-prioritisation.md) Part B1 | The ranking profile, the essential-versus-supporting split (`OPP-1003`, `OPP-1101` essential), the "integration surface not algorithmic complexity" observation, and the statement that `PC-01.3` and `PC-01.4` are the natural first slices. | No new rating is assigned and no re-order is proposed. |
| [Phase 5D product classification](phase-5d-product-classification.md) Part B1 | Full Desktop Application category, the independent-local-check rationale, the rejected category arguments, the `PC-01.4` internal-configuration ruling, the architectural implications, and the unverified-exposure caveat. | Category is preserved, not re-argued. |
| [Phase 4B ranking](phase-4b-opportunity-ranking.md) + [ranking framework](opportunity-ranking-framework.md) | The per-record scores, ranks, bands, confidence labels and the severity/workflow and feasibility/effort sub-ratings used as context for planning risk. | No score is computed, averaged, summed or converted into a product value. |
| Six canonical opportunity records | The concrete reported failures, evidence strength, unresolved questions, existing-alternative checks and the facility limitations that constrain what a check can read. | No status change, no new evidence attribution, no merge. |
| [Opportunity register](opportunities/opportunity-register.md) | Confirmation that all six IDs are `DISCOVERED` / `UNVALIDATED` and that the composite mappings remain unmerged. | No register edit. |

### A4. Evidence status inherited from Phase 5

Every planning statement in this document inherits the following limitations and none of them is upgraded by planning:

- All six PC-01 records are `DISCOVERED / UNVALIDATED` with **MEDIUM** evidence confidence. That is the ceiling of this research base.
- The two lead records (`OPP-1003`, `OPP-1101`) are single-episode, report-only observations with recurrence 1/5 each; their High-band scores come from severity and workflow sub-ratings, not from breadth.
- STREAM-009 citations for `OPP-1003` (`#12:35:00`) and `OPP-1101` (`#11:15:50`) are unsupported window-edge/orphan references excluded from support. The `#6:32:46` folder reference is not established as the same problem as the `OPP-1003` workspace divergence.
- `OPP-501` rests on one routing episode in which the tool-selection cause is unexplained. `OPP-06`'s later wrong-folder reference is related path context, not confirmed recurrence of the earlier permission/visibility failure.
- All observations derive from archived Gemini reports over one creator's stream series. No footage, transcript, client, connector, editor, invoice or implementation was independently inspected. Same-creator repetition is not independent-user evidence.

Two consequences matter for planning and are used throughout: (a) the reported failures justify **designing checks that fail loudly**, but not asserting that any specific client exposes the facts a check needs; and (b) planning must stay viable if several capability assumptions prove false (Section F5).

### A5. Planning conventions

Every requirement, workflow and architectural element in this document carries a basis tag so that established requirements are never confused with proposed solutions or with unresolved questions.

| Tag | Meaning |
|---|---|
| **[EST]** | Established by the approved Phase 5 record (or by a canonical Phase 4B record it references). Not reopened or re-argued here. |
| **[PROP]** | Proposed by this plan as an implementation solution. A proposal only; it becomes a commitment solely through Project Director approval (Section H7). |
| **[UNRES]** | Unresolved. Requires information this research base does not contain, or a decision the Project Director has not taken. Never presented as settled. |
| **[EXCL]** | Explicitly outside `PC-01` scope, per the approved Phase 5E/5B/5D boundaries. Listed so that scope creep is visible and refused. |

Identifier prefixes used below: `WF-` workflow, `CHK-` check, `FR-` functional requirement, `NFR-` non-functional requirement, `SAF-` safety requirement, `CFG-` configuration/policy requirement, `RPT-` reporting requirement, `SEC-` security requirement, `MOD-` module, `MS-` milestone, `RK-` risk, `UD-` unresolved decision, `DD-` Project Director decision.

Prefixes already used elsewhere in the research base (`R-xx` relationship notes in Phase 5B, `OBS-`, `OPP-`, `OP-`, `PC-`) are not reused, to keep traceability unambiguous.

### A6. Planning scope coverage map

The implementation-planning scope required for this phase maps to this document as follows.

| Required planning area | Section |
|---|---|
| Product purpose and problem | B1 |
| Target users and intended usage scenarios (research-limited) | B2 |
| Core user workflows | C1–C2 |
| Functional requirements | C3–C13 |
| Non-functional requirements | D1, D5, D6 |
| Workspace and repository identification | C3 |
| Git and branch-state checks | C4 |
| Target-path and project-scope protection | C5 |
| Environment and dependency readiness checks | C6 |
| Safety checks and execution-blocking conditions | C8, D2–D3 |
| Configuration and policy boundaries | C9, E5 |
| Reporting, warnings and user-facing feedback | C10, D6, E6 |
| Error handling and recovery behaviour | C11 |
| Security and permission considerations | C12, E9 |
| Architecture and technical planning | E1–E10 |
| MVP, exclusions, milestones, dependencies, testing sequence, completion criteria | F, G |
| Risks, uncertainties, decision register | H |
| Acceptance criteria and readiness | I |

---

## B. Product definition and scope

### B1. Product purpose and the problem being addressed

**[EST]** The approved Phase 5E purpose statement is carried verbatim in substance: *verify local prerequisites, connector health, approved folders, editor-to-agent workspace-path alignment and the declared target engine/stack before an agent starts building, failing loudly with actionable diagnostics.*

**[EST]** The approved problem statement: creators configuring AI coding agents with game engines face environment, connector, permission-folder, workspace-path and build-target mismatches that can cause failed setup, writes to the wrong directory, or builds for the wrong engine or fallback stack.

The six documented failure moments that define the problem — and therefore the entire functional scope — are:

| Opportunity | Documented moment (report-only) | What was wrong | Phase 4B score / rank / band / confidence |
|---|---|---|---|
| [`OPP-1003`](opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md) | Editor open on a project in `Documents` while the agent built in `Desktop\GOTY`; the agent disclosed the mismatch only after the user objected | Editor-open path and agent write target diverged silently | 69/100 · rank 1 · High · MEDIUM |
| [`OPP-1101`](opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md) | Asked for a UE 5.9 C++ game, the agent first built a WebGL browser prototype; it later stated it chose WebGL for a fast preview | Requested engine/stack was substituted without an approved contract | 69/100 · rank 1 · High · MEDIUM |
| [`OPP-06`](opportunities/discovered/OPP-06-approved-upload-folders.md) | Upload failed on folder permission; access level changed; the client reportedly could not show which upload folders were approved | Approved-folder configuration was not verifiable by the user | 61/100 · rank 6 · Medium · MEDIUM |
| [`OPP-01`](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) | Struggled to connect Studio's local MCP server to the coding client and to locate a project folder | Multi-step client/engine onboarding and machine migration | 57/100 · rank 16 · Medium · MEDIUM |
| [`OPP-03`](opportunities/discovered/OPP-03-windows-agent-preflight.md) | Git Bash not found; PowerShell used for bash commands; a Studio Luau call failed | Local shell/tooling prerequisite gap | 56/100 · rank 19 · Medium · MEDIUM |
| [`OPP-501`](opportunities/discovered/OPP-501-mcp-fallback-preflight.md) | Connector sidebar showed connected and permissions showed full access, yet the agent wrote local scripts and used GUI automation | Displayed connector state did not reflect usable routing | 49/100 · rank 48 · Low · MEDIUM |

**[EST]** Phase 5C records the honest shape of this evidence: a high-impact but narrow-evidence tip (two single episodes) above a broad, moderate tail. Planning must not smooth that into "frequently observed across users".

**[EST]** Phase 5C also records where the difficulty actually lies: *"The significant complexity is not algorithmic but integration surface: each check depends on a different client/editor/OS capability."* This single observation drives the architecture (Section E) and the slice definition (Section F) more than any other input.

### B2. Target users and intended usage scenarios — limited to what the research supports

**[EST]** Only one creator (xQc) is observed. The Phase 5 records list "Gemini-proposed" audiences (non-developer creators, Roblox builders, Windows developers and developers general) explicitly marked as unassessed. This plan therefore separates what is observed from what is only proposed.

| User statement | Status | Consequence for planning |
|---|---|---|
| A single creator, on Windows, running an AI coding client against Roblox Studio (MCP) and Unreal Engine 5 projects, hit the six documented setup/target failures. | **Observed (one person, report-only)** | The product is designed for exactly this situation. |
| Non-developer creators, Roblox technical artists, multi-PC developers, Windows developers generally. | **Gemini proposal; not assessed** | Design must not assume technical sophistication — diagnostics must be readable by a non-developer — but no claim of demand or prevalence is made. |
| Teams, studios, CI pipelines, hosted or multi-user scenarios. | **Not in the research base at all** | Out of scope for this plan. Not designed for, not excluded as a future possibility, simply not evidenced. |
| macOS creators. | **Not evidenced.** Phase 5D records "Windows/macOS path semantics" as a technical consideration, not as an observed user base. | Platform scope is an unresolved decision (`UD-09`), with Windows as the only evidenced platform. |

Intended usage scenarios, restricted to the documented moments:

- **S-1 — First setup on a machine.** A creator installs a coding client and connects it to a game engine for the first time, then wants to know whether the prerequisites exist before the first agent session.
- **S-2 — Machine migration or reinstall.** A creator moves to a new PC and must re-establish the same client/engine configuration.
- **S-3 — Continuing an existing project.** A creator opens a project in the editor and starts an agent session, expecting the agent to work on *that* project.
- **S-4 — Requesting an engine-specific build.** A creator asks for a specific engine/stack and wants the request pinned before the agent chooses its own path.
- **S-5 — Uploading assets through an engine connector.** A creator expects an approved folder to be usable and wants to know whether it is.
- **S-6 — Verifying before rather than after.** Any of S-1…S-5 executed as a deliberate pre-run step that produces a report the creator can act on before the expensive or irreversible part happens.

**[PROP]** These scenarios imply one further planning constraint: the tool must be useful in S-1/S-2 (where nothing is configured yet) *and* S-3/S-4 (where a project already exists). That pushes configuration to be optional-with-safe-defaults rather than mandatory before first use, and pushes the report to name the specific missing item rather than a generic "setup incomplete".

### B3. In-scope capability envelope

**[EST]** The approved product consists of exactly four components. This plan adds none.

| Component | Approved capability | Opportunity basis | Phase 5C classification |
|---|---|---|---|
| `PC-01.1` | **MCP & environment onboarding check** — detect client/engine setup gaps and shell tooling (`git`, `bash`, `PATH`, Node/Python) | `OPP-01`, `OPP-03` | Supporting |
| `PC-01.2` | **Connector-health & folder-permission validator** — ping MCP reachability rather than trusting UI badges, flag fallback to GUI Computer Use, inspect approved upload-folder mappings | `OPP-501`, `OPP-06` | Supporting |
| `PC-01.3` | **Workspace path match guard** — compare the editor-open project path with the agent write target and warn or block on divergence | `OPP-1003` | Essential |
| `PC-01.4` | **Explicit tech-stack / build-target lock** — pin the target engine/stack (e.g. `UE5.9`) in a project manifest to prevent unapproved WebGL/HTML prototype substitution | `OPP-1101` | Essential |

**[EST]** `PC-01.1`–`PC-01.4` are separable: Phase 5B and 5C both state a user could adopt path-match (`OPP-1003`) or target-lock (`OPP-1101`) alone, without MCP onboarding. Phase 5D preserves that separability *inside* the desktop category. This is an architectural requirement, not merely a commercial one: the architecture must allow any single component to be present and useful while others are absent or unsupported (Section E2, `MOD-05`).

### B4. Boundaries and exclusions preserved

The following are **[EXCL]** — carried from the approved Phase 5E/5B/5D entries and the Phase 5B Part F dispositions. They are restated because every one of them is a plausible scope-creep route for an implementation team.

| Excluded | Why it is excluded | Owner if ever pursued |
|---|---|---|
| Delegated-code security: permission policy templates, untrusted prompt/repo/`SKILL.md` scanning | Different threat model (adversarial), different UX tolerance, different ownership | `PC-02` (`OPP-602`, `OPP-1106`); optional shared pre-run hook via `I-2` only |
| Asset normalization, staging, permanent-upload checks | Deterministic asset pipeline concern, not coding-workspace setup | `PC-14` (`OP-003`, `OPP-904`, …) |
| UE5 Live Coding crash recovery, headless asset reimport, UE settings toast, dev-firewall popup | Runtime recovery/launch automation bundled outside the preflight boundary | Part F `F-D1` (`OPP-1004`), unsplit composite caveat, deferred |
| Playable-camera smoke test and capability-warning-matrix extensions folded into `OPP-1101`'s STREAM-009 note | Separate smoke-test concern, explicitly noted as distinct in the record | Not part of `PC-01`; no product assigned |
| Map-scope / world-budget guardrails | Design scope, not workspace target identity | `PC-08` (`OPP-07`) |
| Silent permission changes, software installation or upgrade, GUI click interception | Explicitly forbidden by the approved boundary | Nobody; forbidden by design |
| Grading an agent's own path/target context from inside the agent | Phase 5D: circular for the two lead failures; the independent local check is the substrate | Nobody; architectural invariant |
| Cloud state, hosted reporting, account systems, telemetry | Phase 5D: no cloud state required and a hosted service cannot perform or gate the checks | Nobody in MVP; see `DD-09` |
| Merging with `PC-02` into one preflight-and-guardrails product | `I-2` remains an optional hypothesis only; different threat models | `I-2` hypothesis, unchanged |
| Branch policy enforcement, PR workflows, commit gating | Not part of any PC-01 record; would be a new concept | Nobody; not created |
| General-purpose AI coding agent behaviour (writing code, choosing engines, executing builds) | PC-01 diagnoses; it does not build | Nobody; excluded |

### B5. Product principles derived from the approved entry

These principles are **[EST]** — each is traceable to an approved statement — and they constrain every proposed solution in Sections C–F.

1. **Independent of the agent being checked.** The checks must run outside the checked agent's own context (Phase 5D). A report the agent produces about itself is not evidence.
2. **Read-only by default.** No silent permission changes, installs or GUI interception (Phase 5B boundary; Phase 5E `F3`).
3. **Fail loudly with actionable diagnostics.** The approved purpose is explicit; a silent pass or a vague warning does not satisfy it.
4. **Deterministic and repeatable.** Phase 5D's category argument rests on deterministic reading of local facts; a check whose verdict varies between identical runs breaks the product's premise.
5. **Local, single-machine, no cloud state required** (Phase 5D architectural implications).
6. **No false assurance.** A check that cannot read a fact must say so. "Could not verify" is not "verified".

**[PROP]** Principle 6 needs an operational consequence the approved documents leave implicit: the tool must publish a *three-valued* verdict vocabulary (verified-pass, warn, cannot-verify) rather than a boolean, and it must never present an unverified area as covered. This is proposed, not established, and is the basis of `SAF-03` and `RPT-02`.

### B6. What is established, proposed and unresolved at product level

| Item | Status |
|---|---|
| Four-component capability envelope, no fifth component | **[EST]** |
| Purpose, problem, category (desktop), position (1), no secondary component | **[EST]** |
| Read-only default, no installs/permission mutation/GUI interception | **[EST]** |
| Independent-of-agent substrate; no cloud state | **[EST]** |
| Separability of `PC-01.1`–`PC-01.4` inside one product | **[EST]** |
| Nowhere-to-write except a local pre-run hook and a project manifest | **[EST]** conceptual boundary only |
| A three-valued verdict vocabulary and a machine-readable report | **[PROP]** |
| A check-provider architecture with per-check isolation | **[PROP]** |
| A policy/profile layer with declarative, non-executable configuration | **[PROP]** |
| Initial implementation slice (which components/checks in, which out) and its provisional status relative to `PC-01.3` | **[PROP]** — requires `DD-01`; completion of `PC-01.3` additionally requires `DD-11` and `DD-06` |
| Whether clients/editors expose open-project path, approved-folder lists or MCP routing health | **[UNRES]** — `UD-01`, `UD-03`, `UD-04` |
| Whether an agent would honour a `target_engine` manifest | **[UNRES]** — `UD-05` |
| Platform scope (Windows only vs Windows + macOS) | **[UNRES]** — `UD-09` |
| Technology stack, packaging and distribution | **[UNRES]** — `UD-07`, `UD-08`, `UD-11` |

---

## C. User workflows and functional requirements

### C1. Core user workflows

Eight workflows cover every documented moment and every in-scope component. Each is described by trigger, steps, output and the point at which it can block. The "Substrate" row names what the workflow must be able to read; where that substrate is unverified, the workflow is explicitly conditional.

#### WF-1 — Declare the workspace and target before a session

- **Trigger:** a creator is about to start an agent session on a project, or is pinning a target for the first time.
- **Actor:** creator (primary); the tool itself (reads and validates).
- **Steps:** (1) creator supplies or confirms a workspace root; (2) tool resolves it to a canonical absolute path and verifies it exists; (3) tool identifies whether the workspace lies inside a version-control repository and, if so, the repository root; (4) creator declares the intended target engine/stack (or confirms an existing manifest); (5) tool validates the declaration against its schema and records any conflict with detected context.
- **Output:** a resolved workspace identity and a declared target, both echoed back with their canonical forms.
- **Blocking points:** unresolvable, non-existent, ambiguous or out-of-scope workspace path; malformed declaration.
- **Substrate:** filesystem metadata (**available**); git binary and a repository (**available when present**). **[EST]** for `git` presence — `OPP-03`.
- **Note [PROP]:** this workflow must work when no manifest exists (S-1 scenario) by treating "no declared target" as a reportable state rather than an error.

#### WF-2 — Run the preflight check suite

- **Trigger:** explicit invocation by the creator, or an invocation from a wrapper/hook the creator has configured (the hook mechanism is **[UNRES]** `UD-05`).
- **Actor:** creator; tool.
- **Steps:** (1) tool loads configuration in its defined precedence order (Section E5); (2) it builds a check plan from the available checks and the configuration; (3) it runs each check in isolation with a bounded timeout; (4) it classifies each result; (5) it aggregates into one overall verdict and exit status; (6) it emits a human-readable report and a machine-readable result; (7) it records a bounded local diagnostic log if enabled.
- **Output:** one preflight report with per-check verdicts, an overall verdict, and an exit status.
- **Blocking points:** any check returning a blocking classification; any tool-level failure; invalid configuration.
- **Substrate:** local process/environment inspection, filesystem metadata, configuration files. No network required (**[PROP]** offline-by-default).
- **Safety:** the run must not modify the workspace, the configuration, the client or the operating system. **[EST]** read-only default.

#### WF-3 — Workspace path match verification (`PC-01.3`)

- **Trigger:** WF-2 includes the path check, or the creator asks for it alone.
- **Actor:** tool.
- **Steps:** (1) read the workspace root from WF-1; (2) read the agent's write target from the best available source; (3) canonicalise both (case, separators, symlink/junction, trailing separators, drive-relative forms) (4) compare; (5) on divergence, report both paths in canonical form, the specific kind of divergence, and the consequence; (6) classify per policy.
- **Output:** a match verdict naming both paths, or an explicit "cannot verify" with the reason.
- **Blocking points:** divergence (default block — see `CFG-04`), or a policy-defined block threshold.
- **Substrate:** workspace root (**available**, from WF-1); agent write target (**[UNRES]** `UD-02`); editor open-project path (**[UNRES]** `UD-01`).
- **Degradation [PROP]:** if the editor path is unavailable, the check compares *declared* targets and reports the editor leg as cannot-verify. It must not silently pass, and it must not claim to have checked the editor. This degraded form is interim: it does not complete `PC-01.3` (completion criterion in F2).

#### WF-4 — Target-lock declaration and verification (`PC-01.4`)

- **Trigger:** project creation or first pin (declare), or WF-2 (verify).
- **Actor:** creator (declares/approves); tool (verifies).
- **Steps:** (1) locate the project manifest in the declared workspace (or create it on explicit user action — creating a file is a write, and **writes are outside the read-only default**; see `SAF-05`); (2) validate schema and version; (3) read the pinned target; (4) compare it against the declared session target and any detected engine/stack evidence available locally; (5) report match, mismatch, or cannot-verify per leg.
- **Output:** a target verdict stating the pinned target, what it was compared against, and the basis for each comparison.
- **Blocking points:** missing manifest where policy requires one; malformed manifest; mismatch between pin and session declaration.
- **Substrate:** the manifest file (**available, local**); detection of what the agent is actually targeting (**[UNRES]** — no documented local interface).
- **Critical honesty note [EST, Phase 5B]:** whether an agent would *honour* a manifest is untested. The check can therefore verify *declaration consistency*; it cannot, by itself, guarantee the agent builds the declared target. This must be stated in the product's own output and is `RK-T3`.

#### WF-5 — Environment and dependency readiness (`PC-01.1`)

- **Trigger:** WF-2; especially first-run (S-1) and machine migration (S-2).
- **Actor:** tool.
- **Steps:** (1) inspect `PATH` and resolve the expected commands safely; (2) check presence and version of the shell/tooling set (`git`, `bash`/shell, Node, Python — exactly the set named by `OPP-01`/`OPP-03`, no more); (3) detect whether a supported client and engine appear installed, using documented, stable locations only; (4) report missing, present or indeterminate for each item with the resolved path and version where found; (5) attach remediation text (advisory only).
- **Output:** a readiness table per prerequisite: required/optional, found/not found, version, resolved path, remediation.
- **Blocking points:** a policy-required prerequisite missing.
- **Substrate:** process table, environment, filesystem, command execution of *version queries only* (**available**, subject to `SEC-05` safe binary resolution).
- **Overlap caveat [EST]:** the research records note that Claude Code already emits a Git-for-Windows/PATH remediation hint and that Roblox's harness guide lists Git as a prerequisite. Part of this capability may duplicate first-party diagnostics; the plan therefore favours **consolidation and clearer verdicts over new detection cleverness** (`RK-U4`).

#### WF-6 — Connector health and folder-mapping inspection (`PC-01.2`)

- **Trigger:** WF-2, when the workspace uses an engine connector.
- **Actor:** tool.
- **Steps:** (1) determine which connector(s) the configuration expects; (2) attempt a read-only reachability probe if the client exposes one; (3) report reachability; (4) attempt to enumerate approved upload folders if the client/engine exposes them; (5) compare approved folders against the declared project/staging paths; (6) report any fallback indicator the client exposes.
- **Output:** a connector section with reachability, folder list (or cannot-verify), and mismatch findings.
- **Blocking points:** policy-defined (default: warn, not block, until reachability semantics are verified).
- **Substrate:** MCP health/reachability API (**[UNRES]** `UD-03`); approved-folder enumeration (**[UNRES]** `UD-04` — `OPP-06` records that the documentation reviewed did **not** establish whether a client can enumerate approved paths); fallback/tool-routing signal (**[UNRES]**).
- **Conditional status:** this is the least verifiable component. Phase 5C already flags that a check "could not distinguish unavailable MCP from intentional tool selection" and that `OPP-501` does not establish that these calls exist. The plan therefore places `PC-01.2` outside the initial slice (Section F).

#### WF-7 — Read the report and act on it

- **Trigger:** end of any check run.
- **Actor:** creator.
- **Steps:** (1) read the overall verdict; (2) read blocked items first, each naming the fact checked, the value found, the expected value and the consequence; (3) read warnings and cannot-verify items; (4) follow remediation text manually; (5) re-run (WF-8).
- **Output:** a decision by the creator: fix, override, or proceed knowingly.
- **Requirements:** stable finding identifiers so a re-run can be compared; consistent ordering; no colour-only encoding; no jargon-only phrasing (Section D6).
- **Blocking points:** none at this stage; the blocking already happened in WF-2 or will happen in WF-8.

#### WF-8 — Re-run after remediation, and handle overrides

- **Trigger:** the creator changed something, or decided to override a non-blocking or policy-overridable finding.
- **Actor:** creator; tool.
- **Steps:** (1) re-run WF-2; (2) compare against the previous run's findings by stable identifier; (3) report resolved, remaining, and newly appeared findings; (4) if an override is recorded, apply it only within its declared scope and record it in the report.
- **Output:** a delta report plus an explicit record of any override in force.
- **Blocking points:** per policy; overrides never apply to non-overridable checks (`CFG-06`).
- **Note [PROP]:** overrides must be visible in the output *every time they are in force*. An invisible override converts the product into exactly the false assurance it exists to prevent.

### C2. Requirement conventions

Each requirement below has an identifier, a single testable statement, a basis tag, a priority, and the milestone that delivers it. Priorities are:

- **Must** — required for the MVP (Section F2).
- **Should** — required for a complete product, after the MVP.
- **Could** — desirable, lowest urgency, and conditional on unresolved decisions.
- **Excluded** — deliberately not built (`[EXCL]`).

The basis column never merges an established requirement with a proposed mechanism: where a requirement is established but its mechanism is unresolved, the requirement is tagged **[EST]** and the mechanism is called out in the text or the substrate column as **[UNRES]**.

### C3. Workspace and repository identification

Identification is the foundation every other check rests on: a path comparison is meaningless unless both paths are canonical and both sides agree what "the workspace" is.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-WS-01` | Accept a workspace root from an explicit invocation argument, a configuration file, or an interactive confirmation, in that precedence order, and state which source was used. | [PROP] | Must | `MS-4` |
| `FR-WS-02` | Canonicalise every path before comparison: absolute form, separator normalisation, case handling per platform, resolution of `.`/`..`, trailing-separator removal, and recording of whether symlink/junction resolution occurred. | [PROP] | Must | `MS-4` |
| `FR-WS-03` | Reject or explicitly flag a workspace root that does not exist, is not a directory, is a device/UNC/network location the tool cannot stat reliably, or lies outside the permitted scope roots defined in policy. | [PROP] | Must | `MS-4` |
| `FR-WS-04` | Detect whether the workspace lies inside a version-control working tree and report the repository root when it does. | [PROP] | Must | `MS-4` |
| `FR-WS-05` | Report the identity of the workspace as a stable, human-recognisable value (canonical path plus, where available, repository root and project manifest identity) and reuse that same value across all findings and the report. | [PROP] | Must | `MS-4` |
| `FR-WS-06` | Detect and report when two different declared workspaces resolve to the same canonical location, or when one is a strict prefix of the other, since both are ambiguity the user must resolve. | [PROP] | Should | `MS-6` |
| `FR-WS-07` | Support a monorepo or multi-project workspace by reporting which sub-scope was treated as the check scope, rather than silently choosing one. | [PROP] | Should | `MS-6` |

**[UNRES]** `UD-14` — how much workspace topology (monorepo, nested projects, multi-root editor workspaces) the MVP must model. `FR-WS-06`/`07` are hedges that keep the MVP honest without committing to full topology support.

### C4. Git and branch-state checks

`git` is inside the approved scope only in one sense: `OPP-03` names `git` among the shell tooling whose absence caused a documented failure. **Branch-state awareness is not part of any PC-01 record.** The planning scope for this phase nonetheless requires the plan to define how git and branch state are handled, so the plan handles them in three separated tiers and flags the distinction rather than smuggling new scope in.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-GIT-01` | Detect whether `git` is available on the resolved `PATH`, report its version and resolved absolute binary path, and report "not found" as an explicit finding rather than a silent skip. | [EST] — `OPP-03` | Must | `MS-4` |
| `FR-GIT-02` | Query repository state strictly read-only (repository root, whether the workspace is inside a work tree, whether a rebase/merge/cherry-pick/bisect is in progress) using query commands only. | [PROP] | Should | `MS-4` |
| `FR-GIT-03` | Report the current branch name, or "detached HEAD", or "unborn branch", as **informational** context in the report. | [PROP] — no research basis; see note | Could | `MS-6` |
| `FR-GIT-04` | Never run a mutating git command: no checkout, switch, reset, stash, fetch, pull, push, commit, clean, branch creation, worktree creation or config write. | [EST] read-only default + [PROP] | Must | `MS-2`, `MS-4` |
| `FR-GIT-05` | Never contact a network remote, and never read credentials, `~/.git-credentials`, `.netrc` or credential-helper output. | [PROP] security | Must | `MS-2` |
| `FR-GIT-06` | Do not treat git state as a pass/fail gate, and do not add branch-policy rules, commit gating or PR workflow checks. | [EXCL] | Excluded | — |

**Why `FR-GIT-03` is only a Could and why `FR-GIT-06` is excluded.** Phase 4B/5A–5E contain no record about branch state, branch policy or commit gating. Adding a branch guard would be a new product concept, which this phase forbids. The value of reporting branch state is nonetheless real and cheap: it is part of answering "is this the workspace I think it is?" in S-3, and a creator who has just switched branches by accident is in the same class of situation as the `OPP-1003` divergence. The plan therefore allows it as *evidence in the report* (`FR-GIT-03`, Could) and refuses it as a *rule* (`FR-GIT-06`). If the Project Director wants branch state to influence the verdict, that is a scope change requiring an explicit decision (`DD-04`), not a planning default.

**[UNRES]** Working-tree dirtiness reporting: it is easy to produce and easy to misread (it says nothing about whether the agent's target is correct). It is deliberately not a requirement here; it is named in `UD-15` as a decision rather than assumed useful.

### C5. Target-path and project-scope protection

This is the essential core (`PC-01.3`). "Target-path protection" means refusing to certify a session whose declared target and actual target disagree. "Project-scope protection" has two distinct meanings in this plan, and both are required: (a) the *agent's* scope must match the declared project; (b) the *tool's own* scope must be confined to the declared project plus its own read-only configuration surface.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-TGT-01` | Obtain the agent's intended write target from every source the configuration permits, and record which source supplied it. | [EST] requirement — `OPP-1003`; [UNRES] `UD-02` for the source | Must | `MS-4` |
| `FR-TGT-02` | Compare the agent write target against the declared workspace root using canonical forms and report one of: match, mismatch, or cannot-verify — never a bare boolean. | [EST] — `OPP-1003` | Must | `MS-4` |
| `FR-TGT-03` | On mismatch, report the full canonical path of each side, which side is authoritative per configuration, and the concrete consequence (for example: "the agent would write outside the project you opened, so your editor would show no changes"). | [EST] fail loudly with actionable diagnostics | Must | `MS-4` |
| `FR-TGT-04` | Detect the editor's open-project path where a supported editor or client exposes it, and report "editor path unavailable" as cannot-verify where it does not. | [EST] requirement — `OPP-1003`; [UNRES] `UD-01` for the mechanism | Should | `MS-11` |
| `FR-TGT-05` | Report when the workspace root and the editor's open project are different projects of the same engine, or different engines, rather than only different strings. | [PROP] | Should | `MS-11` |
| `FR-TGT-06` | Confine every read the tool performs to the declared workspace root plus an explicitly declared configuration surface, and refuse to follow a path that escapes that boundary (including via symlink, junction, `..`, or a reparse point). | [PROP] safety | Must | `MS-2` |
| `FR-TGT-07` | Verify that a configured path which resolves outside the workspace is either reported as out-of-scope or blocked per policy, never silently accepted. | [PROP] | Must | `MS-6` |
| `FR-TGT-08` | Never create, modify, move or delete a file inside the workspace as part of a check. Any file creation (such as a new manifest) must be a separate, explicit, user-initiated action outside the check run. | [EST] read-only default | Must | `MS-2` |
| `FR-TGT-09` | Do not evaluate map scope, world budgets, level layout or design scope. | [EXCL] — `PC-08`/`OPP-07` | Excluded | — |

**Residual honesty requirement.** A preflight is a snapshot. Between a passing check and the agent's first write, the workspace, the branch, the editor and the client configuration can all change. The product must therefore avoid implying continuous protection; it certifies *the moment of the check*. This is recorded as `RK-A2` and is a text/labelling obligation, not a technical one.

### C6. Environment and dependency readiness

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-ENV-01` | Check presence and report the resolved absolute path of each policy-required prerequisite command; report missing required items as blocking per policy. | [EST] — `OPP-03` | Must | `MS-5` |
| `FR-ENV-02` | Report the version of each detected prerequisite where the command can report one cheaply and safely, and treat "version not determinable" as informational rather than a failure. | [PROP] | Must | `MS-5` |
| `FR-ENV-03` | Check the specific tooling set named by the approved records — `git`, `bash`/shell, `PATH` resolution, Node, Python — and add no further prerequisite set without a recorded decision. | [EST] — `OPP-01`, `OPP-03` | Must | `MS-5` |
| `FR-ENV-04` | Detect whether a supported coding client and engine appear installed, using documented stable locations only, and report indeterminate as its own state. | [EST] — `OPP-01` | Should | `MS-5` |
| `FR-ENV-05` | Attach advisory remediation text to each readiness finding, and never execute it. | [EST] fail loudly; [PROP] advisory-only | Must | `MS-5` |
| `FR-ENV-06` | Report `PATH` anomalies that plausibly explain a resolution failure (duplicate entries, relative entries, empty entries, entries that do not exist) as warnings, not errors. | [PROP] | Should | `MS-5` |
| `FR-ENV-07` | Do not install, upgrade, repair or reconfigure any dependency. | [EST] boundary; [EXCL] | Excluded | — |
| `FR-ENV-08` | Do not require administrator/root privileges, and refuse to run with elevated privileges where the platform permits detection. | [PROP] security | Must | `MS-2` |

**Overlap disclosure.** Where a client already emits a usable remediation hint (the Git-for-Windows/PATH case in `OPP-03`), this capability's value is consolidation and verdict clarity, not novel detection. The plan treats overlap with first-party diagnostics as a usability and differentiation risk (`RK-U4`), not as a technical problem to engineer around.

### C7. Connector health and folder mapping (`PC-01.2`)

All requirements in this group are **[EST]** as *intent* and **[UNRES]** as *mechanism*. They are specified so that the capability is implementable the moment a probe is proven, and so that nothing in the MVP pretends to deliver it.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-CON-01` | Determine which connector(s) the configuration expects and report the expected connector set in the report header. | [EST] — `OPP-01` | Should | `MS-9` |
| `FR-CON-02` | Perform a read-only reachability probe where the client exposes one, and report reachable / unreachable / cannot-probe distinctly. | [EST] — `OPP-501`; [UNRES] `UD-03` | Should | `MS-9` |
| `FR-CON-03` | Report that a displayed connector indicator is not evidence of usable routing, and say so explicitly instead of echoing the badge. | [EST] — `OPP-501` | Should | `MS-9` |
| `FR-CON-04` | Enumerate approved upload folders where the client/engine exposes the list, and compare them against the configured project and staging paths. | [EST] — `OPP-06`; [UNRES] `UD-04` | Should | `MS-10` |
| `FR-CON-05` | Where enumeration is unavailable, report cannot-verify and name what the user can check manually; never infer the folder list from recent activity. | [PROP] no false assurance | Should | `MS-10` |
| `FR-CON-06` | Do not attempt to change access level, approve a folder, or move/copy files to make an upload succeed. | [EST] boundary; [EXCL] | Excluded | — |
| `FR-CON-07` | Do not claim to detect or prevent "silent fallback" to GUI automation unless a distinct, verifiable signal exists; report only what is observed. | [EST] — `OPP-501` caveat | Should | `MS-9` |

### C8. Execution-blocking conditions and safety gates

The approved product both warns and blocks. Because the enforcement point is unresolved, this section separates the three things that are routinely confused: **what the tool computes**, **what the tool signals**, and **what the tool can actually stop**.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-BLK-01` | Classify every finding into exactly one of: verified-pass, warning, blocking, cannot-verify, skipped, tool-error. | [PROP] | Must | `MS-2` |
| `FR-BLK-02` | Compute one overall verdict from the findings using a documented, pure aggregation rule (most severe finding wins; cannot-verify never promotes to pass). | [PROP] | Must | `MS-2` |
| `FR-BLK-03` | Emit a deterministic exit status: success, blocking-findings, tool-error, and no-checkable-workspace as distinct values. | [PROP] | Must | `MS-2` |
| `FR-BLK-04` | Block by default on: workspace root unresolvable/nonexistent/out-of-scope; target mismatch where both sides were verifiable; malformed or invalid configuration; a policy-required prerequisite missing; a policy-required manifest missing or malformed. | [PROP] derived from [EST] severity | Must | `MS-6` |
| `FR-BLK-05` | Warn rather than block, by default, on: cannot-verify legs; optional prerequisites missing; connector unreachable until reachability semantics are proven; advisory `PATH` anomalies. | [PROP] | Must | `MS-6` |
| `FR-BLK-06` | State, in every report and in the product's documentation, that the tool blocks *its own* verdict and that whether an agent is actually prevented from proceeding depends on how the tool is invoked. No claim of enforcement beyond that point. | [EST] Phase 5D (no verified hook) | Must | `MS-7` |
| `FR-BLK-07` | Fail closed on internal error: an unexpected exception inside a check produces a tool-error or cannot-verify finding, never a pass. | [PROP] | Must | `MS-2` |
| `FR-BLK-08` | Never block on a fact the tool could not read. Cannot-verify is surfaced prominently, not converted into a block or a pass. | [PROP] no false assurance | Must | `MS-6` |
| `FR-BLK-09` | Emit all findings, not just the first blocking one, so a single run gives a complete picture. | [PROP] usability | Must | `MS-2` |

**The enforcement gap, stated plainly.** Phase 5D establishes that the desktop checker is the substrate because a check performed inside the agent would be circular. That argument secures the *independence* of the verdict. It does not secure *enforcement*: no verified mechanism exists by which a client refuses to start an agent because an external preflight failed. In the MVP the product's guaranteed behaviour is therefore: a deterministic verdict, a blocking exit status, and a report that a human or a wrapper can act on. Anything stronger is `UD-05` and must not be described as delivered.

### C9. Configuration and policy boundaries

Configuration is where a diagnostic tool most easily becomes a liability: a repository-committed file that can disable checks gives an attacker (or an unlucky user) a way to make the tool certify a bad state.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `CFG-01` | Load configuration from a documented, ordered set of locations with a stated precedence, and report the effective configuration and its sources in the report. | [PROP] | Must | `MS-6` |
| `CFG-02` | Validate configuration against a versioned schema; on invalid configuration, fail closed with a blocking finding naming the offending key and expected form. | [PROP] | Must | `MS-6` |
| `CFG-03` | Treat configuration strictly as declarative data: no expressions, no code, no shell interpolation, no evaluation of values as commands, no include/import of arbitrary files or URLs. | [PROP] security | Must | `MS-6` |
| `CFG-04` | Classify each check's default severity in policy, and permit a policy to raise severity freely. Lowering a blocking check to warning requires an explicit, recorded decision and is subject to `CFG-06`. | [PROP] | Must | `MS-7` |
| `CFG-05` | Support scoped, declared exemptions (check identifier, scope, reason, expiry) that appear in every report while in force, and expire rather than persist silently. | [PROP] | Should | Post-MVP (after `MS-6`) |
| `CFG-06` | Define a set of non-exemptible, non-overridable checks: workspace scope escape, configuration invalidity, tool-level integrity, and the read-only invariant. A project-committed file must never be able to disable these. | [PROP] security | Must | `MS-7` |
| `CFG-07` | Never allow configuration to widen the tool's filesystem scope beyond the invoking user's declared workspace roots, nor to grant the tool network, elevation or write permissions. | [PROP] security | Must | `MS-6` |
| `CFG-08` | Define and document the relationship between the project manifest (`PC-01.4`) and the tool's own policy file, including what happens when they disagree, and which one is authoritative for which decision. | [PROP]; [UNRES] `UD-06` | Must | `MS-3` |
| `CFG-09` | Refuse to read configuration from a location outside the declared scope, and report it as out-of-scope rather than loading it. | [PROP] | Must | `MS-6` |
| `CFG-10` | Version the manifest and policy formats and define behaviour when a file declares an unsupported version (block with a clear message, never guess). | [PROP] | Must | `MS-3` |

### C10. Reporting, warnings and user-facing feedback

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `RPT-01` | Produce a human-readable report ordered by severity, with a one-line summary of the overall verdict first. | [EST] actionable diagnostics | Must | `MS-2` |
| `RPT-02` | Produce a machine-readable result (stable schema, stable finding identifiers, documented vocabulary) suitable for a wrapper or later tooling. | [PROP] | Must | `MS-2` |
| `RPT-03` | Give every finding a stable identifier that survives re-runs, so before/after comparison is possible. | [PROP] | Must | `MS-2` |
| `RPT-04` | Name, for each finding: what was checked, what value was found, what was expected, why it matters, and what the user can do — without executing anything. | [EST] actionable diagnostics | Must | `MS-5` |
| `RPT-05` | Show cannot-verify areas as a distinct, prominent section. An empty blocking section must never be presented as "everything is fine" when areas were unchecked. | [PROP] no false assurance | Must | `MS-7` |
| `RPT-06` | Redact or shorten home-directory and user-identifying path prefixes in any output intended for sharing, behind an explicit option; keep full paths available locally for action. | [PROP] privacy | Should | `MS-7` |
| `RPT-07` | Never encode meaning by colour alone, and remain readable in plain text output. | [PROP] accessibility | Must | `MS-7` |
| `RPT-08` | State the scope of the certification in the report itself: the moment checked, the workspace identified, the checks that ran, and the checks that did not. | [PROP] `RK-A2` | Must | `MS-7` |
| `RPT-09` | Include, in every report, the statement that the check ran outside the agent and cannot guarantee the agent's subsequent behaviour. | [EST] Phase 5D | Must | `MS-7` |

### C11. Error handling and recovery behaviour

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `FR-ERR-01` | Isolate checks: one failing or hanging check must not prevent the others from reporting. | [PROP] | Must | `MS-2` |
| `FR-ERR-02` | Apply a bounded timeout to every check and to every external command, and report a timeout as cannot-verify with the timeout stated. | [PROP] | Must | `MS-2` |
| `FR-ERR-03` | Distinguish and separately report: finding-level results, check-level failures, and tool-level failures (unreadable config, unusable output channel, unsupported platform). | [PROP] | Must | `MS-2` |
| `FR-ERR-04` | Be safely re-runnable at any time with identical results on an unchanged system, with no state accumulated between runs that changes verdicts. | [PROP] | Must | `MS-2` |
| `FR-ERR-05` | Never leave partial state behind after failure: no temporary files inside the workspace, no half-written configuration, no lock left held. | [PROP] safety | Must | `MS-2` |
| `FR-ERR-06` | Provide a documented recovery path for each tool-level failure class, including how to obtain a diagnostic log. | [PROP] | Should | `MS-7` |
| `FR-ERR-07` | Degrade explicitly, never silently: when an optional capability (a probe, a detector, a platform feature) is unavailable, the report names it and its verdict contribution as unavailable. | [PROP] | Must | `MS-7` |
| `FR-ERR-08` | Handle a missing or unreadable manifest, policy file or workspace as a first-class, named condition with a specific message, not as a generic error. | [PROP] | Must | `MS-3` |

### C12. Security and permission requirements

These are requirements on the tool itself. Adversarial protection *of the agent* remains `PC-02` and is not built here.

| ID | Requirement | Basis | Priority | Milestone |
|---|---|---|---|---|
| `SEC-01` | Run with the invoking user's ordinary privileges and never request elevation; refuse to continue if elevated, where detectable. | [PROP] | Must | `MS-2` |
| `SEC-02` | Perform no network access in the MVP. If a later capability needs it, it must be explicit, per-check, and refuse to run offline rather than degrade silently. | [PROP] offline design; [EST] no cloud state required | Must | `MS-2` |
| `SEC-03` | Never read, prompt for, log or transmit credentials, tokens, cookies, key files or credential-helper output. | [PROP] | Must | `MS-2` |
| `SEC-04` | Treat all data obtained from external processes, editors, clients, config files and connector responses as untrusted **data**: never execute it, never interpret it as instructions, never use it to build a shell command line. | [PROP] | Must | `MS-2` |
| `SEC-05` | Resolve and invoke external binaries by absolute path from the resolved `PATH`, never from the current working directory, and never via a shell string assembled from configuration or discovered data. | [PROP] | Must | `MS-5` |
| `SEC-06` | Treat the project manifest and policy files as potentially attacker-supplied content: schema-validate, bound their power (Section C9), and never let them select which binary to run. | [PROP] | Must | `MS-6` |
| `SEC-07` | Keep all local state bounded, local, and free of workspace content beyond what the report needs; do not copy project files. | [PROP] privacy | Must | `MS-7` |
| `SEC-08` | Do not present itself as a security control, a sandbox or a guarantee against a malicious agent; the report must not use security-assurance language. | [EST] boundary vs `PC-02` | Must | `MS-9` |
| `SEC-09` | Have a documented distribution-integrity story (signing, checksums, update channel) before any build is offered to users. | [PROP]; [UNRES] `UD-11` | Must (pre-release) | `MS-12` |
| `SEC-10` | Never intercept or synthesise GUI input, and never automate a client or editor UI. | [EST] boundary | Excluded | — |

### C13. Functional requirement summary

| Group | Must | Should | Could | Excluded | Requirement IDs |
|---|---:|---:|---:|---:|---|
| Workspace and repository identification (`FR-WS`) | 5 | 2 | 0 | 0 | `FR-WS-01`…`07` |
| Git and branch state (`FR-GIT`) | 3 | 1 | 1 | 1 | `FR-GIT-01`…`06` |
| Target path and project scope (`FR-TGT`) | 6 | 2 | 0 | 1 | `FR-TGT-01`…`09` |
| Environment readiness (`FR-ENV`) | 5 | 2 | 0 | 1 | `FR-ENV-01`…`08` |
| Connector health and folders (`FR-CON`) | 0 | 6 | 0 | 1 | `FR-CON-01`…`07` |
| Blocking and verdict behaviour (`FR-BLK`) | 9 | 0 | 0 | 0 | `FR-BLK-01`…`09` |
| Configuration and policy (`CFG`) | 9 | 1 | 0 | 0 | `CFG-01`…`10` |
| Reporting (`RPT`) | 8 | 1 | 0 | 0 | `RPT-01`…`09` |
| Error handling (`FR-ERR`) | 7 | 1 | 0 | 0 | `FR-ERR-01`…`08` |
| Security of the tool (`SEC`) | 9 | 0 | 0 | 1 | `SEC-01`…`10` |

The distribution is itself a planning finding: the initial slice carries a large share of its weight in *verdict, configuration and reporting integrity* rather than in any single check. That is consistent with Phase 5C's "integration surface, not algorithmic complexity" observation, and it is why the milestone order in Section G builds the reporting and verdict spine before adding third and fourth checks.

---

## D. Non-functional and safety requirements

### D1. Non-functional requirements

| ID | Requirement | Basis | Priority |
|---|---|---|---|
| `NFR-01` | **Deterministic.** Identical inputs on an unchanged system produce identical findings, ordering and exit status. No randomness, no time-dependent verdicts, no dependence on iteration order of unordered collections. | [EST] Phase 5D determinism premise | Must |
| `NFR-02` | **Bounded.** Every check has a declared timeout; the whole run completes in a bounded time on a typical workstation without network access. Unbounded waits are defects, not slow paths. | [PROP] | Must |
| `NFR-03` | **Offline.** No network dependency for any MVP check. | [PROP]; [EST] no cloud state required | Must |
| `NFR-04` | **Idempotent and side-effect free.** Repeat runs leave the machine byte-identical (absent an explicitly enabled diagnostic log). | [EST] read-only default | Must |
| `NFR-05` | **Single invocation, no background service.** A run starts, works and exits; nothing resident, no scheduled task, no watch loop in the MVP. | [PROP] | Must |
| `NFR-06` | **Unprivileged.** No administrator/root requirement and no elevation prompt. | [PROP] | Must |
| `NFR-07` | **Low footprint.** No workspace copying, no large temporary storage, bounded log size with rotation or truncation. | [PROP] | Must |
| `NFR-08` | **Platform-semantics correct.** Path case sensitivity, separator handling, drive-letter forms, UNC paths, junctions/symlinks and long paths are handled per platform rather than by string comparison. | [EST] Phase 5D "Windows/macOS path semantics" | Must |
| `NFR-09` | **Readable by a non-developer.** Verdict, finding and remediation text must be understandable without knowledge of the tool's internals; jargon is explained once and consistently. | [EST] proposed-audience caveat | Must |
| `NFR-10` | **Plain-text compatible.** Core output remains usable without colour, GUI or terminal features. | [PROP] | Must |
| `NFR-11` | **Documented.** Every check, configuration key, finding identifier and exit status is documented in the same release as the behaviour. | [PROP] | Must |
| `NFR-12` | **Testable in isolation.** Each check can be exercised against synthetic fixtures without a licensed engine, a real editor or a live client. | [PROP] | Must |
| `NFR-13` | **Maintainable against client/engine drift.** Client- and engine-specific knowledge is isolated so a version change touches one adapter, not the core. | [PROP] `RK-C1` | Must |
| `NFR-14` | **Localisable later without redesign.** User-facing strings are not embedded in check logic. | [PROP] | Could |

### D2. Safety requirements

Safety here means: the tool must not make things worse, must not overstate what it checked, and must not create a false sense of protection.

| ID | Requirement | Basis |
|---|---|---|
| `SAF-01` | **Read-only by default** for every check. The only writes the product may ever perform are (a) an optional bounded local log outside the workspace, and (b) an explicit, user-initiated manifest creation outside a check run. | [EST] |
| `SAF-02` | **No remediation by action.** No installs, upgrades, permission changes, folder approvals, file moves, or configuration rewrites. Remediation is text. | [EST] |
| `SAF-03` | **No false pass.** Any fact the tool could not read is reported as cannot-verify, and cannot-verify never aggregates into a pass. | [PROP] |
| `SAF-04` | **No implied enforcement.** No output may state or imply that an agent was prevented from acting, unless a verified enforcement point actually did so. | [EST] Phase 5D |
| `SAF-05` | **Explicit write boundary.** If any future feature writes, it must be a separately invoked, clearly labelled action with a stated target path, never inside a check run. | [PROP] |
| `SAF-06` | **Scope confinement.** All reads are confined to declared workspace roots plus a declared configuration surface; escapes are blocked, not warned. | [PROP] |
| `SAF-07` | **Snapshot honesty.** Every report states the moment of the check and that later changes are not covered. | [PROP] |
| `SAF-08` | **Failure is visible.** A crashing, timed-out or unavailable check produces a visible finding; a silently missing section is a defect. | [PROP] |
| `SAF-09` | **User authority preserved.** The tool advises; the creator decides. Overrides exist where policy allows, are recorded, and are shown while in force. | [PROP] |

### D3. Result and severity model

The vocabulary below is **[PROP]** but is constrained by **[EST]** requirements: read-only, fail-loudly, no false assurance, and the impossibility of claiming enforcement.

| Class | Meaning | Aggregation contribution | Typical default |
|---|---|---|---|
| `VERIFIED_PASS` | The fact was read and matched the expectation. | neutral | — |
| `WARNING` | The fact was read and differs in a way that is not immediately harmful, or a non-required item is missing. | non-blocking | optional prerequisite missing |
| `BLOCKING` | The fact was read and the session cannot be certified: the declared target and the actual target disagree, or a required prerequisite is absent, or configuration is invalid. | blocks | target mismatch |
| `CANNOT_VERIFY` | The tool could not read the fact, for a stated reason. | non-blocking but always displayed; never a pass | editor path unavailable |
| `SKIPPED` | The check was not applicable or was not enabled, with the reason stated. | non-blocking; always displayed | connector check with no connector |
| `TOOL_ERROR` | The tool itself failed, in a way that is not about the workspace. | blocks with a distinct exit status | unreadable configuration |

Aggregation rule (`FR-BLK-02`): `TOOL_ERROR` outranks `BLOCKING`, which outranks `WARNING`, which outranks `VERIFIED_PASS`. `CANNOT_VERIFY` and `SKIPPED` never promote the overall verdict to a pass on their own; a run consisting only of `VERIFIED_PASS`, `SKIPPED` and `CANNOT_VERIFY` is reported as **"pass on the checks that ran; areas not verified are listed"**, never as unconditional success.

### D4. Privacy and data handling

| Aspect | Requirement | Basis |
|---|---|---|
| Data collected | Paths, executable names and versions, configuration values, and the results of read-only probes. No file contents beyond configuration the tool must parse. | [PROP] |
| Data stored | Nothing persistent by default beyond an optional bounded diagnostic log outside the workspace. | [PROP] |
| Data transmitted | Nothing. No telemetry, no crash reporting upload, no licence check, no update ping in the MVP. | [PROP]; `DD-09` |
| Sensitive content | Paths may reveal a username, project names or client structure. Sharing output requires an explicit redaction option (`RPT-06`). | [PROP] |
| Credentials | Never read, logged or transmitted, including git credential storage. | [PROP] |
| Retention | Diagnostic log retention bounded and configurable; deletions are the user's action. | [PROP] |

### D5. Platform support

**[EST]** The only evidenced platform is Windows: `OPP-01` (Windows MCP setup), `OPP-03` (Windows preflight, Git Bash), and Phase 5D's "Windows/macOS path semantics" note. **[UNRES]** macOS and Linux support: no observation covers them, and path semantics differ enough that "it should mostly work" is not a plan.

**[PROP]** The MVP targets Windows as the primary platform, with the platform abstraction layer (`MOD-10`) kept thin so a second platform is an adapter rather than a rewrite. Whether macOS is in the first release is `DD-03`.

### D6. User-facing feedback quality

Requirements in Section C10 are behavioural. This section states the quality bar they must meet:

- A blocked finding must answer four questions in order: what was checked, what was found, what was expected, what happens if you proceed.
- A cannot-verify finding must say why, and what the user could check manually.
- No finding may use the words "verified", "safe", "secure" or "protected" in a way that implies coverage the run did not have.
- The same underlying problem must always produce the same finding identifier and the same wording, so users learn it once.
- The report must be readable top-to-bottom in under a minute when nothing is blocked.

---

## E. Architecture and technical design

### E1. Architectural constraints inherited from Phase 5D

Six constraints are **[EST]** and are treated as fixed inputs rather than design choices.

1. **Delivery category is Full Desktop Application.** A hosted service cannot read local editor state, shell environment, approved folders or local MCP servers, and a Skill executed by the agent is circular for the two lead failures. Every module below therefore runs locally, on the creator's workstation.
2. **The checker runs outside the checked agent.** No check may depend on the agent's self-report as authoritative evidence.
3. **No cloud state is required.** No accounts, no sync, no server component.
4. **The conceptual boundary is a local pre-run hook plus a project manifest.** Nothing broader is established, and no broader integration is invented here.
5. **`PC-01.4`'s manifest is configuration, not a component.** The checker reads and verifies it; an agent consuming it later is downstream consumption of a configuration artefact.
6. **Read-only by default**, with no silent permission changes, installs or GUI interception.

Two consequences follow and shape everything else. First, the application is **small and invocation-shaped**, not a resident platform: Phase 5D describes it as "the brief's desktop category, whether realised as a small guard tool rather than a large suite". Second, because each capability depends on a *different* external interface, the architecture must be **provider-shaped** so that a capability whose interface turns out not to exist can be absent without collapsing the rest.

### E2. Proposed application structure

**[PROP]** The structure below is a conceptual decomposition. It names responsibilities and boundaries, not technologies, frameworks, languages or processes. Twelve modules, of which nine are MVP and three are post-MVP.

| Module | Responsibility (one sentence) | MVP? |
|---|---|---|
| `MOD-01` Invocation surface | Turn an invocation (command line, wrapper call, later a client hook) into a normalised request and turn a verdict into an exit status. | Yes |
| `MOD-02` Preflight orchestrator | Load effective configuration, build the check plan, run checks with isolation and timeouts, aggregate verdicts. | Yes |
| `MOD-03` Workspace identity service | Canonicalise, validate and identify the workspace, repository root and check scope. | Yes |
| `MOD-04` Repository state reader | Answer read-only questions about version-control state via query commands only. | Yes |
| `MOD-05` Check provider framework | Define the check contract and host the individual check providers. | Yes |
| `MOD-06` Policy and configuration resolver | Resolve, merge, validate and version configuration; own precedence and power limits. | Yes |
| `MOD-07` Result model and classifier | Own the finding vocabulary, severity mapping, aggregation rule and exit-status mapping. | Yes |
| `MOD-08` Reporter | Render the human report and the machine-readable result, with redaction and stable ordering. | Yes |
| `MOD-09` Local diagnostics log | Optional, bounded, local, redacted run log for troubleshooting. | Yes |
| `MOD-10` Platform abstraction | Encapsulate OS path semantics, process/environment inspection and safe binary resolution. | Yes |
| `MOD-11` Client and editor adapters | Optional probes for editor-open path, connector health and folder enumeration. | Post-MVP |
| `MOD-12` Packaging and distribution | Produce an installable, signed artefact and a documented update story. | Post-MVP (MVP completes with a documented local build) |

### E3. Module responsibilities and boundaries

Each module states what it *must* do and what it *must not* do. The "must not" column is as binding as the "must" column; most failure modes of diagnostic tools come from a module quietly doing a neighbour's job.

#### `MOD-01` Invocation surface

- **Must:** accept a workspace argument and optional configuration overrides; validate and normalise the request via `MOD-03`; print the report; return the exit status from `MOD-07`.
- **Must not:** read configuration itself, run checks, or interpret a client's state; perform retries or background scheduling; contain any check logic.
- **Boundary:** the only module that knows how an invocation is shaped. This isolates the unresolved hook question (`UD-05`) to one module.

#### `MOD-02` Preflight orchestrator

- **Must:** obtain the effective configuration from `MOD-06`; select available and applicable checks from `MOD-05`; run each check in isolation with a bounded timeout; collect findings without letting one check abort the run; hand findings to `MOD-07`; hand the verdict to `MOD-08`; write the log via `MOD-09` if enabled.
- **Must not:** decide what a finding means (that is `MOD-05` + `MOD-07`); format output; read files outside `MOD-03`'s scope; mutate any state.
- **Boundary:** owns sequencing and isolation only. Any check-specific knowledge inside `MOD-02` is a defect.

#### `MOD-03` Workspace identity service

- **Must:** canonicalise paths via `MOD-10`; validate existence, type and scope; determine repository root; produce a stable workspace identity (`FR-WS-05`); refuse or flag scope escapes (`FR-TGT-06`).
- **Must not:** perform comparisons of *other* paths on behalf of a check (a check may canonicalise through it but must own its own verdict); modify anything; follow links out of scope.

#### `MOD-04` Repository state reader

- **Must:** answer "is `git` present and what version", "is this inside a work tree and where is its root", "is an operation in progress", "which branch" — each as a pure read.
- **Must not:** run any mutating git command (`FR-GIT-04`); contact a remote; read credential stores (`FR-GIT-05`); parse git output as instructions (`SEC-04`).
- **Boundary:** an evidence supplier only. It returns facts; it never decides severity.

#### `MOD-05` Check provider framework

- **Must:** define a check contract — identifier, display name, required inputs, declared timeout, whether it is overridable, whether it may be skipped, what it returns — and host the providers below. Each provider must be independently runnable, since the approved scope explicitly allows adopting one check alone.
- **Must not:** mutate anything; import orchestrator state; depend on the presence of another provider.
- **Contract property [PROP]:** a provider returns zero or more findings and never throws into the orchestrator; an internal failure becomes a `TOOL_ERROR` or `CANNOT_VERIFY` finding (`FR-BLK-07`).

Proposed providers and their checks:

| Provider | Checks | Component | MVP |
|---|---|---|---|
| `MOD-05.1` Environment provider | `CHK-01` shell availability and `PATH` resolution; `CHK-02` core tooling presence and versions; `CHK-03` client/engine installation detection | `PC-01.1` | Yes (`CHK-03` limited to documented locations) |
| `MOD-05.2` Target-lock provider | `CHK-08` manifest presence and schema validity; `CHK-09` pinned target versus declared session target; `CHK-15` manifest/policy version compatibility | `PC-01.4` | Yes |
| `MOD-05.3` Path identity provider | `CHK-04` workspace identity resolution; `CHK-05` repository identification and git state; `CHK-06` declared target versus agent write target; `CHK-07` editor-open path versus workspace (depends on `MOD-11`) | `PC-01.3` | Yes, except `CHK-07` |
| `MOD-05.4` Connector provider | `CHK-10` connector reachability; `CHK-11` routing/fallback signal; `CHK-12` approved-folder mapping | `PC-01.2` | No — post-MVP, probe-gated |
| `MOD-05.5` Self-integrity provider | `CHK-13` scope confinement of the tool's own reads; `CHK-14` configuration validity and effective-config echo | cross-cutting | Yes |

#### `MOD-06` Policy and configuration resolver

- **Must:** locate configuration sources; merge by declared precedence; validate against versioned schemas; refuse invalid configuration with a specific message; produce an effective, reportable configuration; enforce the power limits of Section C9.
- **Must not:** execute, interpolate or evaluate configuration content (`CFG-03`); widen scope (`CFG-07`); allow a data file to select a binary, a URL or a command (`SEC-06`); hide a non-exemptible check (`CFG-06`).

#### `MOD-07` Result model and classifier

- **Must:** hold the finding schema; map check output to the vocabulary of Section D3; aggregate per the documented rule; map to exit status; guarantee stable ordering (severity, then a fixed check order, then identifier) so output is diffable.
- **Must not:** read the filesystem, configuration or environment; know about specific checks beyond their declared metadata.
- **Boundary:** the single place where severity policy is applied. A provider that hard-codes a severity is a defect.

#### `MOD-08` Reporter

- **Must:** render human and machine output; state scope, moment, workspace identity and non-coverage (`RPT-05`, `RPT-08`, `RPT-09`); apply redaction when requested; never colour-only encode.
- **Must not:** decide any verdict; add findings; include file contents; emit language implying enforcement or security assurance (`SAF-04`, `SEC-08`).

#### `MOD-09` Local diagnostics log

- **Must:** be off by default; be bounded; stay outside the workspace; redact on the same rules as the report.
- **Must not:** capture environment dumps, file contents, or anything credential-adjacent (`SEC-03`); grow without bound (`NFR-07`).

#### `MOD-10` Platform abstraction

- **Must:** provide canonicalisation, comparison and containment tests that are correct per platform (`NFR-08`); resolve binaries absolutely and safely (`SEC-05`); expose version queries.
- **Must not:** leak platform-specific assumptions into other modules; shell out via a constructed command string.

#### `MOD-11` Client and editor adapters (post-MVP)

- **Must:** be individually optional; report unavailability as `CANNOT_VERIFY` with the adapter named; isolate all client/engine version knowledge (`NFR-13`).
- **Must not:** exist as a hard dependency of the core; execute anything a client or editor returns (`SEC-04`); automate a UI (`SEC-10`).
- **Boundary:** this module is where the entire `UD-01`, `UD-03`, `UD-04` risk is concentrated. Its absence must not break the core, and it must not silently shrink the product either: while it is absent, the affected capability is reported as interim or cannot-verify, and any decision to ship without it belongs to the Project Director (`DD-11`), not to this module's availability.

#### `MOD-12` Packaging and distribution (post-MVP)

- **Must:** produce a reproducible artefact with a documented integrity story (`SEC-09`).
- **Must not:** introduce an auto-update mechanism that itself becomes a network dependency in the check path.

### E4. How checks are performed

**[PROP]** Every check follows one four-stage shape, which is what makes them individually testable and individually removable:

1. **Gather** — read facts through an approved reader only (`MOD-03`, `MOD-04`, `MOD-10`, `MOD-11`). No check touches the filesystem, environment or a process directly.
2. **Evaluate** — compare the gathered facts against the expectation supplied by configuration or by the check's own documented rule. Pure computation; no I/O.
3. **Classify** — return findings in the shared vocabulary, each with identifier, evidence, expectation and remediation text. The check does not choose its own severity; it declares a default that `MOD-07` applies per policy.
4. **Isolate** — anything unexpected in stages 1–3 becomes a `TOOL_ERROR`/`CANNOT_VERIFY` finding for that check alone (`FR-ERR-01`, `FR-BLK-07`).

The check catalogue, with the substrate each depends on and therefore the risk each carries:

| Check | What it does | Substrate | Substrate status | MVP |
|---|---|---|---|---|
| `CHK-01` | Shell availability and `PATH` resolution anomalies | Environment + filesystem | Available | Yes |
| `CHK-02` | Core tooling presence and versions (`git`, `bash`, Node, Python) | Environment + safe binary resolution | Available | Yes |
| `CHK-03` | Supported client/engine installation detection | Documented install locations | Partly available; version-dependent | Yes, limited |
| `CHK-04` | Workspace identity resolution and validation | Filesystem metadata | Available | Yes |
| `CHK-05` | Repository identification and read-only git state | git binary | Available when git present | Yes |
| `CHK-06` | Declared target versus agent write target | Configuration-declared values | Partly: source of the write target is **unresolved** (`UD-02`) | Yes — declaration comparison only; does not complete `PC-01.3` |
| `CHK-07` | Editor-open path versus workspace | Editor integration | **Unresolved** (`UD-01`) | No — `MS-11` |
| `CHK-08` | Manifest presence and schema validity | Manifest file | Available | Yes |
| `CHK-09` | Pinned target versus declared session target | Manifest + session declaration | Available as declaration comparison | Yes |
| `CHK-10` | Connector reachability | Client/MCP health interface | **Unresolved** (`UD-03`) | No — `MS-9` |
| `CHK-11` | Routing/fallback signal | Client tool-selection telemetry | **Unresolved**, possibly nonexistent | No — `MS-9` |
| `CHK-12` | Approved-folder mapping | Client/engine enumeration | **Unresolved** (`UD-04`) | No — `MS-10` |
| `CHK-13` | Tool self-confinement to declared scope | Internal audit of every read | Available | Yes |
| `CHK-14` | Configuration validity and effective-config echo | Configuration | Available | Yes |
| `CHK-15` | Manifest/policy version compatibility | Configuration | Available | Yes |

Three observations follow and are load-bearing for the initial slice:

- Five of the fifteen checks depend on an unresolved external interface (`CHK-06` partly, `CHK-07`, `CHK-10`, `CHK-11`, `CHK-12`). The plan does not pretend otherwise.
- The two **essential** capabilities are unevenly exposed. `PC-01.4` (`CHK-08`/`09`) needs only a file the product itself defines, and is therefore fully implementable. `PC-01.3` (`CHK-06`/`07`) needs the *other* side of the comparison — the agent's write target and the editor's open path — and that is precisely where the exposure question bites.
- `CHK-13` exists so that the tool's own safety claim is auditable rather than asserted.

### E5. Configuration and policy representation

**[PROP]** Representation choices (format, file names, key names) are deliberately left open (`UD-06`); what is fixed is the *conceptual model* and its power limits.

Two artefacts, two authorities, one precedence chain:

| Artefact | Lives | Authority | May contain |
|---|---|---|---|
| **Project target manifest** (`PC-01.4`) | In the project workspace, version-controlled by the user's own choice | The declared engine/stack target for this project | Target identifier, optional constraint set, format version. Nothing executable. |
| **Preflight policy** | Tool-side configuration, optionally with a project-scoped overlay | Check selection, severities, required prerequisites, exemptions, scope roots, output preferences | Declarations only. Cannot widen scope, cannot disable non-exemptible checks, cannot name a binary or a command. |

Precedence, highest first: explicit invocation arguments → project-scoped policy overlay → user policy → tool defaults. **[PROP]** The manifest is *not* part of the severity chain: it supplies the declared target only; it never sets severities or exemptions. That separation is what stops a repository-committed file from weakening the tool (`CFG-06`).

Required properties of the representation:

- **Declarative only** (`CFG-03`, `SEC-06`): no expressions, references, includes, environment interpolation or commands.
- **Schema-versioned** (`CFG-10`, `CHK-15`): unknown versions block with a clear message.
- **Echoed** (`CHK-14`): the effective configuration and its sources appear in the report, so a surprising verdict can always be traced to a file.
- **Bounded** (`CFG-07`, `CFG-09`): scope roots only narrow; nothing outside declared scope is read.
- **Non-exemptible core** (`CFG-06`): scope escape, configuration invalidity, tool integrity and the read-only invariant cannot be waived by any file.

### E6. How results reach an agent or a user

Three channels, in decreasing order of reliability:

1. **Exit status + machine-readable result.** The deterministic, contractual channel. A wrapper, script or CI step can act on it. This is the only channel the MVP can guarantee.
2. **Human-readable report.** The channel the creator reads and acts on. Ordering, vocabulary and remediation quality decide whether the product is used at all.
3. **A pre-run hook inside a client.** The channel Phase 5D names as a *conceptual* boundary. **[UNRES]** `UD-05`: no verified mechanism exists by which a client invokes an external preflight and honours a non-zero exit. Until one is demonstrated, this channel is not a deliverable and must not be described as one.

**[PROP]** The architecture treats the agent as a *reader*, never an *actor*. The report may be written where an agent can read it, but the tool never asks the agent to comply, never passes instructions through the agent, and never accepts the agent's claims as evidence. An optional artefact telling an agent "the target is pinned to X; do not substitute Y" is *advisory text* whose effect is untested (`RK-T3`); it is not a guard.

### E7. Local data and configuration footprint

| Item | Location | Persistence | Content |
|---|---|---|---|
| Target manifest | Inside the project workspace | User-chosen, version-controlled at their discretion | Declared target + format version |
| Policy (user) | User configuration directory, outside the workspace | Persistent | Check selection, severities, scope roots, exemptions |
| Policy (project overlay) | Inside the workspace, optional | User-chosen | Narrowing only |
| Diagnostic log | User configuration directory, outside the workspace | Off by default, bounded | Redacted run trace |
| Machine-readable result | Emitted to the invocation's output channel, or a user-specified path | Not retained by the tool | Findings |

No database, no cache, no index, no telemetry spool, no installation registry beyond what packaging requires.

### E8. External integrations genuinely required

| Integration | Genuinely required? | Why | Status |
|---|---|---|---|
| Local filesystem metadata | **Yes** | Paths, existence, canonicalisation | Available |
| Local process/environment inspection | **Yes** | `PATH`, prerequisite discovery, platform detection | Available |
| `git` binary (read-only queries) | **Yes**, for `FR-GIT-01/02` | Named by `OPP-03`; repository identification | Available when installed; absence is itself a reportable finding |
| Engine editor (UE5, Roblox Studio) | **Yes only for `CHK-07`/`CHK-03` depth** | Open-project path, install detection | **Unverified** (`UD-01`) |
| Client MCP/connector interface | **Only for `PC-01.2`** | Reachability, folder enumeration | **Unverified** (`UD-03`, `UD-04`) |
| Network services, provider APIs, billing, accounts, cloud storage | **No** | Phase 5D: no cloud state required; nothing in the six records needs one | Not integrated |
| `I-2` shared pre-run hook with `PC-02` | **No, optional hypothesis only** | Phase 5E Part D: different threat models, optional pairing | Explicitly not built |
| `PC-14` staging-path handoff (`OP-003`) | **No, optional cross-link only** | Phase 5E: folder-path state may inform staging later | Explicitly not built |
| Telemetry/analytics endpoint | **No** | Privacy default; `DD-09` | Not integrated |

### E9. Security and privacy architecture

Five trust boundaries, each with a stated rule. **[PROP]** except where marked.

| Boundary | Rule | Basis |
|---|---|---|
| **TB-1 — user ↔ tool** | Same privileges as the invoking user; no elevation; no impersonation; the tool never holds authority the user did not have. | [PROP] |
| **TB-2 — tool ↔ filesystem** | Reads confined to declared workspace roots plus the declared configuration surface; escapes blocked; no writes to the workspace during a run. | [PROP], grounded in [EST] read-only default |
| **TB-3 — tool ↔ external processes** | Output from `git`, editors, clients and connectors is untrusted data: parsed for facts, never executed, never used to build a command line, never interpreted as instructions. | [PROP] |
| **TB-4 — tool ↔ agent** | The agent is never an authoritative evidence source and never receives executable instructions from the tool. | [EST] Phase 5D independence argument |
| **TB-5 — configuration ↔ tool** | Configuration is attacker-influenceable if the workspace is untrusted: declarative only, schema-validated, power-bounded, with a non-exemptible core. | [PROP] |

Three architectural honesty rules accompany these boundaries:

- **The tool is not a security control.** Adversarial protection of the agent belongs to `PC-02`; PC-01 must not adopt security-assurance language (`SEC-08`). This preserves the Phase 5E `F2` separation.
- **The tool is itself an attack surface.** Any local tool that reads a repository's files and reports on it can be used to mislead. Bounded configuration power (`TB-5`) and an auditable self-confinement check (`CHK-13`) are the mitigations available to this design.
- **Distribution integrity is part of the security story, not packaging trivia.** A preflight that reports on a workstation but arrives through an unverifiable channel is worse than no preflight (`SEC-09`, `UD-11`).

### E10. Unresolved architecture decisions

These are the decisions this plan deliberately does **not** take, with the information that is missing. None is hidden inside a requirement as if settled.

| ID | Unresolved decision | Why it cannot be settled here | What information would settle it | Owner of the next step |
|---|---|---|---|---|
| `UD-01` | How the editor's open-project path is obtained (editor plugin, editor log/config file, or not at all) | `OPP-1003`'s validation notes state this was never checked; Phase 5D records exposure as unresolved | A read-only capability probe per supported editor/version; documented API or file contract | `MS-1`, then `DD-06` |
| `UD-02` | Where the agent's write target comes from (client config file, session declaration, invocation argument) | No record establishes a client interface; `OPP-1003`'s complexity note says only that both values "would need to be available" | Client documentation, or a probe; otherwise an explicit user declaration is the only honest source | `MS-1`, then `DD-04` |
| `UD-03` | Whether a usable connector/MCP reachability mechanism exists (the `ping`/`list_children` hypothesis in `OPP-501`) | `OPP-501` explicitly says the report does not establish that the client exposes these calls, or that a check could distinguish unreachable from intentionally unselected | Client API documentation plus a probe | `MS-1`, then `MS-9` |
| `UD-04` | Whether approved upload folders can be enumerated | `OPP-06` records that the reviewed Roblox documentation did **not** establish whether a client can enumerate approved paths, and that a client cannot move files to bypass restrictions | Version-specific documentation plus a probe | `MS-1`, then `MS-10` |
| `UD-05` | Whether a client can invoke an external preflight and honour a non-zero exit | Phase 5D names a hook as a conceptual boundary; no verified hook exists | Client hook/permission documentation and a demonstration | `MS-1`, then `DD-05` |
| `UD-06` | Manifest and policy format, file names, keys, discovery rules | A representation choice with no research input; choosing one arbitrarily would be exactly what this phase forbids | A decision on interop needs (does an agent need to read it?) and platform conventions | `DD-04` |
| `UD-07` | Implementation runtime and packaging technology | Not a research question at all; depends on team skills, distribution constraint and signing story, none of which the research base contains | An explicit engineering decision | `DD-07` |
| `UD-08` | Whether the product is CLI-only or also has a windowed/tray presence | Phase 5D allows "a small guard tool rather than a large suite" but does not settle the surface | Usability decision informed by `NFR-09` | `DD-08` |
| `UD-09` | Platform scope (Windows only, or Windows + macOS) | Only Windows is evidenced; Phase 5D names path semantics as a consideration, not a user base | A product-scope decision | `DD-03` |
| `UD-10` | Elevation policy details (how to detect and refuse elevation per platform) | Mechanism is platform-specific; principle (no elevation) is already fixed by `NFR-06` | Platform documentation; no product decision needed | Engineering within `MS-2` |
| `UD-11` | Distribution, signing and update story | Requires organisational decisions outside the research base | An explicit distribution decision | `DD-10` |
| `UD-12` | Whether any remediation action is ever permitted | The approved boundary forbids remediation by action today; changing it is a scope change | A Project Director decision, not an engineering one | `DD-02` (no change proposed) |
| `UD-13` | Diagnostic log retention policy and opt-in diagnostics | Depends on privacy posture and support model | A privacy decision | `DD-09` |
| `UD-14` | Workspace topology model (monorepo, nested projects, multi-root) | Not addressed by any record; only the general workspace-identity need is established | A decision on scope after `CHK-04` is exercised on real workspaces | `DD-04` |
| `UD-15` | Whether working-tree dirtiness is reported | Cheap to produce, easy to misread, no research basis | A usability decision | `DD-04` |

**Pattern worth naming:** eight of the fifteen unresolved decisions (`UD-01`…`UD-05`, plus the depth of `CHK-03`) collapse into a single investigation — a read-only capability probe of the supported clients and editors (`MS-1`). That is why the milestone sequence in Section G places one investigation milestone before the capability-dependent work instead of scattering five speculative implementations through the plan.

---

## F. MVP definition and exclusions

### F1. MVP principle: an initial slice, not a scope decision

In this document, **MVP** means the *initial implementation slice*: the first body of work that can be built and accepted without depending on unverified external interfaces. It is a work-ordering device. It is **not** a statement of approved product scope, and it does not redefine `PC-01`.

Three things are kept distinct throughout Sections F, G and I, because conflating them is the one way this plan could quietly become a different product:

| # | What it is | Status |
|---|---|---|
| 1 | **Initial buildable implementation slice** — the work that can proceed now | Technically buildable, subject to `DD-01`. **Provisional** with respect to `PC-01.3`. |
| 2 | **Completion of the essential `PC-01.3` path guard** — the capability as documented in Section B3 | **Outstanding.** Requires both `UD-01` (editor-open path) and `UD-02` (agent write target) to be readable; delivered by `MS-11` under `DD-06`/`DD-11`, not by the slice. |
| 3 | **Technical investigation (`MS-1`)** — the read-only work that determines whether item 2 is achievable | Required before item 2 can be planned; produces a written capability report and triggers `DD-11`. |

The slice must satisfy four conditions simultaneously:

1. **It must not weaken or redefine the approved product scope.** All four components remain in scope, and `PC-01.3` and `PC-01.4` remain essential (`[EST]`, Section B3). Phase 5C identifies `OPP-1003` and `OPP-1101` as the only essential content. A slice selects work; it never reclassifies a capability.
2. **It must not depend on an unproven external interface for the value it claims.** Phase 5C's own analysis says the complexity is integration surface, and Phase 5D says that if exposure proves impossible the *scope* needs reconsideration. Building the whole product on unverified interfaces would be a bet; building the parts that need none is a slice.
3. **It must contain at least one essential capability in full.** `PC-01.4` is delivered completely, which is what makes this a `PC-01` slice rather than an unrelated diagnostic tool.
4. **It must be honest about what it does not deliver, and provisional about what it defers.** The slice delivers an *interim subset* of `PC-01.3` and must say so everywhere the subset appears. An unqualified "pass" from that subset would contradict the product's own premise.

Two consequences follow, and both bind the rest of this document:

- **The slice is `PC-01`'s first slice, not `PC-01`.** Where F2 says the slice delivers an interim subset of `PC-01.3`, it means exactly that and nothing more. A comparison between two user declarations is **not** equivalent to the editor-to-agent path guard, must never be presented as equivalent, and does not complete the capability (F2, F5).
- **The slice's existence does not imply approval of a reduced product scope.** It implies only that this work can start. Whether `PC-01` may ship without the completed guard is a decision the Project Director has not taken, and this plan does not propose it; F5 states what happens if the interfaces prove unavailable.

The cut below follows from those conditions, not from effort estimates or delivery preference.

### F2. Initial implementation slice — capability status

The table records what the slice delivers component by component, and — for the essential capability it does not complete — exactly what remains outstanding. No cell in this table changes a component's classification.

| Capability | Status in the initial slice | What the slice delivers | What remains outstanding |
|---|---|---|---|
| `PC-01.4` Target lock | **Delivered in full** (subject to `RK-T3`) | Manifest presence, schema validity, version compatibility, pinned target versus the session's declared target, with a blocking verdict on mismatch and a clear cannot-verify on any leg it cannot read | Nothing inside the capability's own scope. Agent compliance with the pin is not verifiable by `PC-01` at all (`RK-T3`) — a product limit, not slice debt |
| `PC-01.3` Path guard | **Interim subset only — `PC-01.3` is not completed** | Workspace identity, repository identification, read-only git state, and a comparison of the declared workspace against the declared agent write target, blocking on a verified contradiction between those two declarations | The editor-to-agent path guard itself: reading the editor's open project (`UD-01`, `CHK-07`) and reading the agent's actual write target instead of a declaration (`UD-02`). Completion requires **both**, and is delivered by `MS-11`, not by this slice |
| `PC-01.1` Environment readiness | **Delivered for the named tooling set** | `git`, shell/`bash`, `PATH` resolution, Node, Python: presence, resolved path, version, advisory remediation; client/engine detection limited to documented locations | Installing, repairing or reconfiguring anything; breadth beyond the named set |
| `PC-01.2` Connector health and folders | **Not started in the slice** | Nothing | Everything: no reachability probe, no folder enumeration, no fallback inference |
| Shared spine | **Delivered** | Deterministic verdict vocabulary and exit statuses, configuration validation with a non-exemptible core, scope confinement, human and machine reports, per-check isolation and timeouts, self-confinement audit | Enforcement of an agent's behaviour; any resident service; any network access |

**Declaration-versus-declaration is not the path guard.** The subset that `PC-01.3` receives here compares two values the *user* declared: the workspace root and the intended agent write target. It cannot detect the documented `OPP-1003` failure on its own — if the editor is open on one project while the user declares a target that matches the declaration, the check passes while the agent writes elsewhere. Its value is narrower and must be described that way: it catches a contradiction between the user's own declarations, and it establishes the workspace identity the completed guard will depend on. Describing it as the workspace path guard, or presenting its pass as evidence that the editor-to-agent path was checked, is prohibited by `SAF-03`/`SAF-04` and is `RK-T1` realised.

**Completion criterion for `PC-01.3`, stated once.** `PC-01.3` is complete only when both legs operate on read facts: the editor's open-project path (`UD-01`, `CHK-07`) and the agent's actual write target (`UD-02`, `CHK-06` in its read form). Any single-legged or fully declared form is interim, is labelled interim, and does not satisfy the essential capability.

**Provisional status.** The slice is conditional with respect to `PC-01.3` and proceeds only on that understanding. It may begin before `DD-11` is answered, because nothing in it depends on the interfaces `MS-1` investigates (G2, G3; starting conditions in I4.2); it may not be treated as a completed `PC-01` while the capability it is missing remains incomplete. If `MS-1` shows either interface unavailable, `DD-11` decides whether `PC-01` proceeds as specified, proceeds with a documented partial capability the Director has explicitly approved, or stops (F5). Nothing in the slice pre-empts any of those outcomes, and the slice's existence is not evidence that any of them has been decided.

Initial-slice check inventory: `CHK-01`, `CHK-02`, `CHK-03` (limited), `CHK-04`, `CHK-05`, `CHK-06` (declaration comparison only — `UD-02` unresolved), `CHK-08`, `CHK-09`, `CHK-13`, `CHK-14`, `CHK-15`. Eleven checks: eight across the three components plus three self-integrity checks.

**Why `PC-01.2` is not in the slice, stated as a planning judgement rather than a ranking.** Three independent reasons converge: (a) its mechanism is the least verified of the four (`OPP-501` says the report does not establish that the client exposes the calls, or that a check could distinguish unreachable from intentionally unselected; `OPP-06` says the documentation reviewed does not establish folder enumeration); (b) its default verdict would have to be warning-only until reachability semantics are proven, which means it cannot block and therefore adds information without adding protection; (c) `OPP-501` is the lowest-ranked member of the concept (49/100, Low band, rank 48) and Phase 5C classifies it as supporting. This is a proposal requiring `DD-01`; the alternative (a four-component slice gated on `MS-1`) is stated in F5.

### F3. Features explicitly excluded from the initial slice

Deferral here is work ordering, not a reduction of the approved product scope: every capability below remains inside `PC-01`, and the two essential components remain essential.

**Excluded from the initial slice but inside the product's approved scope (post-MVP work):**

| Feature | Why deferred | Where it lives |
|---|---|---|
| Connector reachability probe (`FR-CON-01`…`03`, `07`) | Unverified mechanism; warning-only value | `MS-9` |
| Approved upload-folder enumeration and mapping (`FR-CON-04`, `05`) | Unverified enumeration; `OPP-06` documentation gap | `MS-10` |
| Editor-open-path comparison (`FR-TGT-04`, `05`) | The outstanding half of an essential capability; needs an editor adapter (`UD-01`) and `MS-1` evidence | `MS-11` (completes `PC-01.3`) |
| Deeper client/engine detection (`FR-ENV-04` beyond documented locations) | Version-dependent and maintenance-heavy | `MS-11` |
| Scoped exemptions with expiry (`CFG-05`) | Only meaningful once severities are stable in use | Post-MVP, after `MS-6` |
| Report redaction for sharing (`RPT-06`) | Useful, not protective | Post-MVP |
| Branch-name reporting (`FR-GIT-03`) | Informational only; no research basis | Post-MVP |
| Multi-root/monorepo modelling (`FR-WS-06`, `07`) | Not established by any record | Post-MVP |
| Windowed/tray surface (`UD-08`) | Surface decision pending | `DD-08` |
| macOS support | Not evidenced | `DD-03` |
| Packaging, signing, update channel (`SEC-09`) | Required before release, not before MVP acceptance | `MS-12` |

**Excluded from PC-01 entirely (not "later", but out of scope):** every item in Section B4, plus:

- Any general AI coding agent behaviour: writing code, selecting engines, executing builds, orchestrating agents.
- Any security control, sandbox, injection defence or permission enforcement (`PC-02`).
- Any asset pipeline behaviour (`PC-14`).
- Any runtime recovery, auto-import or firewall handling (`OPP-1004`, Part F `F-D1`).
- Any map/world budget or design-scope validation (`PC-08`).
- Any team, multi-user, hosted, account or sync capability.
- Any marketplace, catalogue or third-party tool discovery.
- Any monitoring daemon, watch mode or scheduled task.
- Any automatic fix, auto-repair or "one-click setup" behaviour.

### F4. Later enhancements, ranked only by dependency

Enhancements are grouped by what must be true before they can start, not by desirability.

| Enhancement | Depends on | Notes |
|---|---|---|
| Connector reachability (warning-class) | `UD-03` proven | Enters policy as warning-only until semantics verified |
| Folder enumeration and mapping | `UD-04` proven | Cannot be inferred; must be enumerated or reported as unavailable |
| Editor-open-path comparison, with a readable agent write target | `UD-01` **and** `UD-02` proven + `MOD-11` | Completes `PC-01.3` to its documented form; until both are proven, the slice's comparison stays interim and is labelled so |
| Shared pre-run hook (`I-2`) | `UD-05` proven + `PC-02` decision | Remains an optional hypothesis; not a PC-01 deliverable |
| Machine-consumable result consumed by other tooling | MVP result schema stable | No cross-product commitment is created |
| Second platform | `DD-03` | Adapter work, not a rewrite, if `MOD-10` is honest |
| Broader prerequisite catalogue | A documented need per addition | The named set is the approved set (`FR-ENV-03`) |

### F5. Capability-dependent paths and stop conditions if probes fail

Because the essential capability `PC-01.3` depends on interfaces nobody has verified, the plan states in advance what happens if they do not exist. Two rules govern every row: the slice stays provisional until `DD-11` is answered — it may begin before then, because no milestone in the interface-independent slice depends on these interfaces — and no row authorises a reduced-scope product. This is not pessimism; it prevents a plan that quietly turns into a different product.

| Probe outcome | Effect on the product | Required action |
|---|---|---|
| Editor path unavailable (`UD-01` negative), agent write target available (`UD-02` positive) | The slice can compare the declared workspace against a **read** agent write target. That is substantive, but it is still not the documented guard: the editor leg stays unread and permanently `CANNOT_VERIFY` | Provisional continuation only with explicit `DD-06`/`DD-11` authorisation; label the editor leg cannot-verify; `PC-01.3` remains incomplete |
| Agent write target unavailable (`UD-02` negative), editor path available | The slice can compare the editor's open project against the *user-declared* target. Meaningfully different from a pure declaration comparison, but still not the documented guard, because the agent side is declared rather than read | Provisional continuation only with explicit `DD-06`/`DD-11` authorisation; `PC-01.3` remains incomplete |
| **Both unavailable** | The path comparison collapses to "the user's own two declarations agree", which is not the documented failure and cannot be presented as a path guard. The essential half of `PC-01` is then not deliverable | **Stop and return to the Project Director.** Phase 5D: if exposure proves impossible, the affected concept's *scope* needs reconsideration in a later phase. `DD-11` is the decision point. No reduced-scope product is authorised in advance, and this plan does not redefine `PC-01` |
| Connector interfaces unavailable (`UD-03`, `UD-04` negative) | `PC-01.2` is not buildable as specified; it remains unimplemented, not faked | Report as unimplemented; do not substitute inference |
| Hook unavailable (`UD-05` negative) | Enforcement remains human/wrapper-mediated; the product is still useful | `SAF-04` wording already prevents overclaiming |
| Several of the above, including both path interfaces | `PC-01` would consist of `PC-01.4`, `PC-01.1` and a declaration-consistency check | **Only by explicit Project Director decision.** This plan does not propose that outcome, does not authorise it, and never treats it as equivalent to `PC-01` |

**Completion of `PC-01.3` is not one of the outcomes the slice can deliver by finishing.** It is delivered only by `MS-11`, and only when both interfaces have been shown to exist (`UD-01`, `UD-02`) and the Director has answered `DD-11` and `DD-06`. Any row above that allows work to continue keeps `PC-01.3` explicitly incomplete.

**None of these rows converts a failed probe into an approved smaller product.** The first two rows keep `PC-01.3` incomplete and say so in the output; the third row is a stop; the last row is a decision reserved to the Project Director. A milestone schedule, an implementation team or an accumulating codebase must not be allowed to make that decision implicitly.

**The condition the Project Director most needs to see before authorising work:** an initial slice built on this plan can deliver `PC-01.4` and `PC-01.1` in full while `PC-01.3` remains incomplete for as long as the interfaces stay unreadable. That is a scope question, not a scheduling one, and it is answered by `DD-11` after `MS-1` — never by the slice's own momentum.

---

## G. Development milestones and implementation sequence

### G1. Milestone overview

Twelve milestones: one decision gate, one investigation, seven MVP build milestones, one MVP acceptance milestone, and four post-MVP milestones. No dates, durations, budgets, staffing levels or delivery commitments are stated or implied, and none should be inferred from the numbering.

| Milestone | Title | Type | Gates |
|---|---|---|---|
| `MS-0` | Decision resolution and authorisation | Decision | Nothing starts before it |
| `MS-1` | Capability investigation (read-only) | Investigation | `MS-9`, `MS-10`, `MS-11`; informs `DD-06`, `DD-11` |
| `MS-2` | Foundation: verdict, configuration and reporting spine | Build | Everything in the MVP |
| `MS-3` | Target-lock capability (`PC-01.4`) | Build | `MS-4` |
| `MS-4` | Workspace identity and interim path comparison (`PC-01.3` interim) | Build | `MS-6` |
| `MS-5` | Environment and dependency readiness (`PC-01.1`) | Build | `MS-6` |
| `MS-6` | Policy, severity and blocking hardening | Build | `MS-7` |
| `MS-7` | Reporting, error handling and user-facing quality | Build | `MS-8` |
| `MS-8` | MVP acceptance and hardening | Acceptance | Post-MVP work |
| `MS-9` | Connector reachability (post-MVP) | Build | — |
| `MS-10` | Approved-folder mapping (post-MVP) | Build | — |
| `MS-11` | Editor and client adapters, completing `PC-01.3` (post-MVP) | Build | — |
| `MS-12` | Packaging, signing and distribution (post-MVP) | Build | Any user-facing release |

### G2. Milestone detail and completion criteria

Completion criteria are written as observable conditions that a reviewer can check without reading the implementation. They are the contract between a milestone and the next.

#### `MS-0` — Decision resolution and authorisation

- **Purpose:** convert proposals in this plan into decisions, and confirm that implementation is authorised at all.
- **Work:** resolve `DD-01`…`DD-04` and `DD-07`…`DD-09`; identify the separate implementation repository and the `PROJECT-NNN` record (`DD-12`); confirm that no untracked scope has entered the plan. `DD-05`, `DD-06` and `DD-11` are recorded as deferred to after `MS-1`, with the milestones they gate named.
- **Entry condition:** this document reviewed by the Project Director.
- **Completion criteria:** every decision in Section H7 is either resolved or explicitly deferred with a named owner and a stated consequence for the milestones it blocks; a written authorisation to begin `MS-1`/`MS-2` exists.
- **If not met:** no build work begins. This is a hard gate, not a formality.

#### `MS-1` — Capability investigation (read-only)

- **Purpose:** replace five unresolved interface assumptions with facts, before any capability depends on them.
- **Work:** a documented, read-only investigation of what the supported clients and editors actually expose for: open-project path (`UD-01`), agent write target (`UD-02`), connector reachability (`UD-03`), approved-folder enumeration (`UD-04`), pre-run hook and exit-status handling (`UD-05`), and install detection depth (`CHK-03`). The deliverable is a written capability report with per-version evidence, not an implementation. Any executable probing beyond documentation reading requires its own approval, and produces no product code.
- **Entry condition:** `MS-0` complete.
- **Completion criteria:** for each of the six items, a documented finding of `available`, `unavailable` or `undetermined` with the source of that conclusion; the report stated as the input to a `DD-11` decision, which is required before any capability-dependent work begins — the slice is never rescoped implicitly and `PC-01` is never redefined by the investigation.
- **Note:** `MS-1` may run in parallel with `MS-2`, because the foundation depends on none of these interfaces.

#### `MS-2` — Foundation: verdict, configuration and reporting spine

- **Purpose:** build the parts every later check depends on, so that no check is written twice and no verdict vocabulary is improvised.
- **Work:** `MOD-01`, `MOD-02`, `MOD-07`, `MOD-08`, `MOD-09`, `MOD-10`, the `MOD-05` contract, `MOD-03`/`MOD-04` skeletons, and `MOD-06` at baseline depth (tool defaults plus one policy source, schema-validated, versioned).
- **Requirements delivered:** `FR-BLK-01`…`03`, `07`, `09`; `FR-ERR-01`…`05`; `SEC-01`…`04`; `NFR-01`…`07`, `NFR-11`, `NFR-12`; `FR-GIT-04`, `05`; `FR-ENV-08`; `FR-TGT-06`, `08`; `RPT-01`…`03`; `CFG-10` baseline.
- **Completion criteria:** (a) a run with zero checks produces a valid report and a documented exit status; (b) an injected exception inside a check yields a visible finding and a non-zero status, never a pass; (c) the same run repeated ten times yields byte-identical machine output; (d) an automated audit shows zero writes inside the workspace and zero network calls during a full run; (e) the result schema and finding vocabulary are documented and frozen as version 1; (f) a deliberate configuration syntax error produces a blocking finding naming the key.

#### `MS-3` — Target-lock capability (`PC-01.4`)

- **Purpose:** deliver the first complete essential capability, which depends only on a file the product itself defines.
- **Work:** `MOD-05.2` (`CHK-08`, `CHK-09`, `CHK-15`); manifest schema and version; the manifest-versus-policy authority rule (`CFG-08`).
- **Requirements delivered:** `CFG-08`; `CFG-10` complete for the manifest; `FR-ERR-08` for manifest conditions.
- **Completion criteria:** (a) a missing manifest produces the documented finding class for the configured policy, with a message naming the expected location; (b) a manifest with an unknown schema version blocks with a specific message; (c) a pinned target that matches the session declaration passes; (d) a pinned target that differs from the session declaration blocks and names both values; (e) a manifest whose target cannot be compared reports cannot-verify rather than pass; (f) fixture tests cover each of the above without any real engine installed.

#### `MS-4` — Workspace identity and interim path comparison (`PC-01.3` interim)

- **Purpose:** deliver the workspace-identity and declaration-comparison work that the completed path guard will depend on, in the strongest honest interim form available before `MS-11`. `MS-4` does **not** complete `PC-01.3`; it makes the essential capability's substrate real while the interfaces remain unverified.
- **Work:** `MOD-03`, `MOD-04` complete; `MOD-05.3` (`CHK-04`, `CHK-05`, `CHK-06`); canonicalisation and containment in `MOD-10`.
- **Requirements delivered:** `FR-WS-01`…`05`; `FR-GIT-01`, `02`; `FR-TGT-01`…`03`; `CFG-09`; `NFR-08`.
- **Completion criteria:** (a) case-only, separator-only and trailing-separator-only differences do **not** produce a mismatch; (b) a genuine directory difference produces a blocking finding naming both canonical paths and the consequence; (c) a junction or symlink escaping the declared root produces a blocking scope finding; (d) a workspace outside any repository is handled as a normal state, not an error; (e) an absent `git` binary produces a specific readiness finding while the rest of the run continues; (f) `CHK-13` self-audit confirms every path read during these checks was inside the declared scope; (g) the editor leg is reported as cannot-verify with the reason `UD-01` names, and the report does not claim otherwise; (h) the output and documentation label the comparison interim and state that `PC-01.3` is not completed by this milestone.

#### `MS-5` — Environment and dependency readiness (`PC-01.1`)

- **Purpose:** deliver the supporting capability that is fully implementable today and covers two of the six documented failures.
- **Work:** `MOD-05.1` (`CHK-01`, `CHK-02`, `CHK-03` limited to documented locations); safe binary resolution in `MOD-10`.
- **Requirements delivered:** `FR-ENV-01`…`03`, `05`, `06`; `SEC-05`.
- **Completion criteria:** (a) each tool in the named set reports present/absent with resolved path and version where determinable; (b) a missing required tool blocks per policy and a missing optional tool warns; (c) remediation text is present for every readiness finding and is never executed; (d) resolution never executes a binary from the working directory, verified by a fixture that shadows a tool name; (e) `PATH` anomalies are reported as warnings; (f) detection of the client/engine reports indeterminate rather than absent when the documented location is inconclusive.

#### `MS-6` — Policy, severity and blocking hardening

- **Purpose:** make the tool's own rules safe, inspectable and resistant to a hostile or careless configuration file.
- **Work:** `MOD-06` complete (full precedence, project overlay, effective-config echo), the non-exemptible core, severity policy, default blocking/warning matrix, and resolution of `FR-WS-06`/`07` scope if `DD-04` allows.
- **Requirements delivered:** `CFG-01`…`04`, `06`, `07`; `FR-BLK-04`, `05`, `08`; `FR-TGT-07`; `CHK-14`.
- **Completion criteria:** (a) precedence is demonstrated by a test matrix across all four sources; (b) a malformed or hostile configuration cannot widen scope, disable a non-exemptible check, or introduce an executable value — each attempt produces a blocking configuration finding; (c) every default severity is documented in one table that matches behaviour exactly; (d) cannot-verify never promotes the overall verdict to pass, proven by a run consisting only of cannot-verify results; (e) the effective configuration and its sources appear in the report; (f) an out-of-scope configured path is refused, not silently accepted.

#### `MS-7` — Reporting, error handling and user-facing quality

- **Purpose:** make the product usable by a non-developer and honest under failure.
- **Work:** `RPT-04`, `05`, `07`…`09`; `FR-ERR-06`, `07`; `SAF-04`, `07`; remediation text quality across all checks.
- **Requirements delivered:** the reporting and recovery remainder; `NFR-09`, `NFR-10`.
- **Completion criteria:** (a) every finding answers the four questions in D6; (b) a report with only passing checks still states scope, moment and non-coverage; (c) no report text claims enforcement, safety or security assurance, verified by a reviewed wording list; (d) each tool-level failure class has a documented recovery path; (e) an independent reader unfamiliar with the tool can explain what failed and what to do, using only the blocked section; (f) output is fully readable with colour disabled.

#### `MS-8` — MVP acceptance and hardening

- **Purpose:** verify the initial slice as a whole, including that it has not drifted into scope it excluded and that it does not claim capabilities it has not completed.
- **Work:** full test pass, determinism audit, no-write/no-network audit, documentation set, and a scope audit against Section B4.
- **Completion criteria:** (a) the full test suite passes, including negative safety tests; (b) the no-write and no-network audits pass on a clean machine; (c) determinism is demonstrated by repeated runs on identical inputs; (d) all documentation ships with the behaviour (`NFR-11`); (e) the scope audit finds zero implemented items from the exclusion list; (f) acceptance records that `PC-01.3` remains incomplete and that the slice is provisional with respect to it; (g) an acceptance review against Section I3 is signed off by the Project Director.

#### `MS-9` — Connector reachability (post-MVP)

- **Entry condition:** `MS-1` records `UD-03` as available, and `DD-01` has authorised `PC-01.2`.
- **Completion criteria:** reachable/unreachable/cannot-probe are distinguished and demonstrated; a displayed indicator is never reported as evidence of routing; the default verdict is warning until verified; a fabricated "fallback detected" claim cannot be produced.

#### `MS-10` — Approved-folder mapping (post-MVP)

- **Entry condition:** `MS-1` records `UD-04` as available.
- **Completion criteria:** enumerated folders are compared against configured project/staging paths; unavailable enumeration reports cannot-verify and names the manual check; no folder approval, no file move, no access-level change is performed.

#### `MS-11` — Editor and client adapters, completing `PC-01.3` (post-MVP)

- **Entry condition:** `MS-1` records `UD-01`/`UD-02` as available and `DD-06` confirms the approach.
- **Completion criteria:** the editor-open path is read for each supported editor version; the agent write target is read rather than declared; divergence between editor project and agent write target produces the documented blocking finding; an unsupported editor version degrades to cannot-verify with the version stated; adapter knowledge is isolated such that a version change touches one adapter; **`PC-01.3` is formally recorded as completed only here, and only if both legs read facts**.

#### `MS-12` — Packaging, signing and distribution (post-MVP)

- **Entry condition:** `DD-10` resolved.
- **Completion criteria:** a reproducible artefact; documented integrity verification; an update path that introduces no network dependency into a check run; installation requires no elevation.

### G3. Component dependencies

Dependencies are stated only where the component contract genuinely requires one. Nothing here converts the Phase 5C ordinal order into a dependency graph, and no cross-product dependency is created.

| Milestone | Depends on | Why |
|---|---|---|
| `MS-0` | This document | Decisions precede work |
| `MS-1` | `MS-0` | Investigation needs authorisation |
| `MS-2` | `MS-0` | Foundation build needs authorisation |
| `MS-3` | `MS-2` | Manifest findings need the verdict model, configuration plumbing and reporter |
| `MS-4` | `MS-2`, `MS-3` | Identity uses the reporter; the session target notion is shared with the manifest contract |
| `MS-5` | `MS-2` | Independent of `MS-3`/`MS-4`; could run in parallel |
| `MS-6` | `MS-2`, `MS-3`, `MS-4`, `MS-5` | Severity policy needs real findings to act on |
| `MS-7` | `MS-2`…`MS-6` | Reporting quality is judged across all checks |
| `MS-8` | All MVP milestones | Acceptance is whole-product |
| `MS-9`, `MS-10`, `MS-11` | `MS-1`, `MS-8` | Interface facts plus a stable MVP |
| `MS-12` | `MS-8`, `DD-10` | Release concerns follow product concerns |

Two dependency facts are worth stating explicitly because they are not obvious:

- `MS-4` does **not** depend on `MS-1`. The interim comparison `MS-4` delivers uses declarations and repository identity, both available without any client or editor interface. That is precisely why it is interim: the unverified interfaces gate only `MS-11`, and `MS-11` is where `PC-01.3` is completed.
- `MS-5` is independent of `MS-3` and `MS-4`. Environment readiness could legitimately ship as the very first user-visible value if the Project Director prefers an earlier demonstrable slice (`DD-01`).

### G4. Suggested implementation and testing sequence

Testing is ordered with the same logic as the build: contracts first, then behaviour, then safety, then usability. Each test group is stated so that it can be scheduled against the milestone that owes it.

| Group | What it verifies | First required in |
|---|---|---|
| `T-1` Contract tests | Result schema, finding vocabulary, exit-status mapping, provider contract | `MS-2` |
| `T-2` Configuration tests | Schema validation, version handling, precedence matrix, hostile-config refusal | `MS-2`, completed `MS-6` |
| `T-3` Determinism tests | Byte-identical machine output on repeated runs; stable ordering | `MS-2` |
| `T-4` Negative safety tests | Zero writes inside the workspace; zero network calls; no elevation; no mutation of client/editor state | `MS-2` |
| `T-5` Isolation tests | One failing, hanging or crashing check cannot suppress the others | `MS-2` |
| `T-6` Path semantics tests | Case, separators, trailing separators, junctions/symlinks, UNC, long paths, containment | `MS-4` |
| `T-7` Capability fixture tests | Per-check behaviour against synthetic workspaces and manifests, with no engine installed | `MS-3`, `MS-4`, `MS-5` |
| `T-8` Condition tests | Every documented blocking, warning and cannot-verify condition produces exactly its documented finding | `MS-6` |
| `T-9` Failure-injection tests | Missing binary, permission denied, timeout, unreadable file, corrupt manifest | `MS-5`, `MS-7` |
| `T-10` Wording and claim review | No enforcement, safety or security assurance language; D6 four-question test | `MS-7` |
| `T-11` Usability walkthrough | A non-developer completes S-1 and S-3 using only the report | `MS-7` |
| `T-12` Scope audit | No excluded feature is implemented; no new capability has appeared | `MS-8` |
| `T-13` Adapter tests | Per-version adapter behaviour and graceful degradation (post-MVP) | `MS-9`…`MS-11` |

Two sequencing notes:

- `T-4` (negative safety) is written at `MS-2` and re-run at every later milestone. A read-only guarantee that is only tested at the end is a guarantee nobody checked.
- `T-10` is a review gate, not an automated test, and it exists because the most likely product defect here is a *sentence*, not a bug.

### G5. What is explicitly not scheduled

No delivery dates, durations, sprint counts, team sizes, budgets, cost estimates, staffing plans, release dates, marketing steps or commitments of any kind are stated in this plan, and none should be derived from milestone numbering or ordering. Milestone order expresses technical dependency and honesty about unverified interfaces; it is not a schedule.

---

## H. Risks, uncertainties and decision register

### H1. Established, proposed and unresolved — consolidated view

| Category | Count | Items |
|---|---:|---|
| Established requirements carried from Phase 5 | 6 constraints (Section E1) + 4 boundaries (Section B4) + 6 opportunity-backed capability intents | Not reopened here |
| Proposed solutions introduced by this plan | The architecture (12 modules), the verdict model (6 classes), the check catalogue (15 checks), the initial implementation slice and its provisional status relative to `PC-01.3`, the milestone sequence, all `[PROP]` requirements | Require `DD-01`…`DD-10` |
| Unresolved questions | 15 (`UD-01`…`UD-15`) | 8 collapse into one investigation (`MS-1`) |
| Project Director decisions required | 12 (`DD-01`…`DD-12`) | Section H7 |

### H2. Technical risks

| ID | Risk | Why it is plausible (basis) | Mitigation in this plan | Residual |
|---|---|---|---|---|
| `RK-T1` | The agent's write target cannot be read from any client interface, so the essential path guard loses one side of its comparison | `OPP-1003`'s complexity note says only that both values "would need to be available"; never checked | `MS-1` investigation before any capability-dependent commitment (the interface-independent slice may run in parallel); interim declaration comparison explicitly labelled as not completing `PC-01.3`; `DD-11` scope reconsideration trigger | **High** — a positive probe result is not guaranteed |
| `RK-T2` | The editor's open-project path requires an editor plugin, which then becomes per-engine maintenance | Phase 5D records exposure as unresolved for both editor kinds | `MOD-11` isolation; `MS-11` gated on `MS-1`; cannot-verify fallback | Medium |
| `RK-T3` | An agent ignores the target manifest, so the check verifies a declaration nobody honours | `OPP-1101`: "Would a manifest prevent the failure, or would the agent ignore it?" — untested | Output states declaration-consistency only; `SAF-04`; no enforcement claim | **High** — cannot be mitigated by PC-01 alone |
| `RK-T4` | Connector health and folder enumeration do not exist as readable interfaces | `OPP-501` and `OPP-06` both record the interface question as unresolved | `PC-01.2` outside the initial slice; `MS-9`/`MS-10` gated | **High** for `PC-01.2`; no effect on the initial slice |
| `RK-T5` | Path canonicalisation produces false mismatches (junctions, case, UNC, long paths, drive-relative forms) and erodes trust in every verdict | Class of defect this product cannot afford; `NFR-08` exists because of it | `MOD-10` single authority; `T-6` dedicated test group; `MS-4` criteria (a)–(c) | Medium |
| `RK-T6` | Prerequisite detection misfires on shims, aliases, store-managed runtimes and multiple installations, producing false "missing" findings | Windows tooling commonly uses shims; `OPP-03` itself involves a shell-resolution failure | Report resolved path and version, not just presence; indeterminate state (`FR-ENV-04`); warning not block for ambiguity | Medium |
| `RK-T7` | Client and engine version drift makes checks wrong rather than absent | `NFR-13` exists because this is certain over time, not hypothetical | Adapter isolation; version reported in output; cannot-verify on unsupported versions | Medium, permanent |
| `RK-T8` | Some checks can only be validated against a real, licensed editor installation | Editor state cannot be fabricated faithfully | Core checks testable on synthetic fixtures (`NFR-12`); editor-specific validation confined to `MS-11` | Low for MVP |

### H3. Security risks

| ID | Risk | Why it matters here specifically | Mitigation | Residual |
|---|---|---|---|---|
| `RK-S1` | **False assurance.** A creator reads "pass" as "my agent is safe/correct" and skips the judgement the tool exists to support | The product's whole claim is that it fails loudly; a false pass is worse than no tool | `SAF-03`, `SAF-04`, `RPT-05`, `RPT-08`, `SEC-08`; `T-10` wording review; three-valued verdicts | Medium — mitigated by wording discipline, not eliminated |
| `RK-S2` | The tool becomes an attack surface: a hostile project manifest or policy file weakens or misdirects the checks | Manifest lives in a repository that may be untrusted | `TB-5`, `CFG-03`, `CFG-06`, `CFG-07`, `SEC-06`; `T-2` hostile-config tests | Low after mitigation |
| `RK-S3` | **TOCTOU.** The workspace, branch, editor or client configuration changes between a passing check and the agent's first write | Inherent to any preflight | `SAF-07` snapshot honesty; report states the moment checked; no continuous-protection claim | **Accepted** — disclosed, not mitigated |
| `RK-S4` | Binary resolution is hijacked by a shadowing executable on `PATH` or in the working directory | A diagnostic tool that executes the wrong `git` is a liability | `SEC-05` absolute resolution; `T-7` shadowing fixture | Low |
| `RK-S5` | Sensitive paths leak through shared reports or logs | Reports are the kind of artefact people paste into a chat | `RPT-06` redaction; `SEC-07` bounded local state; `SEC-03` credential exclusion | Medium until redaction ships |
| `RK-S6` | An unsigned or unverifiable distribution channel compromises the tool before it runs | Any local tool trusted to report on a workstation inherits its distribution trust | `SEC-09`; `MS-12`; `DD-10` | Medium — organisational, not technical |
| `RK-S7` | The product drifts into security language and implicitly claims to cover `PC-02`'s ground | The two concepts are adjacent and share setup vocabulary | `SEC-08`; Phase 5E `F2` separation preserved; `T-10` | Low after mitigation |

### H4. Compatibility risks

| ID | Risk | Mitigation | Residual |
|---|---|---|---|
| `RK-C1` | Coding-client versions change their configuration layout, connector behaviour or hook support | Adapter isolation; version reporting; cannot-verify on unknown versions | Medium, ongoing |
| `RK-C2` | Engine versions change project-file layout, install locations and MCP/plugin behaviour (`UE5.9` and Studio are both moving targets) | Documented version support matrix; indeterminate detection | Medium, ongoing |
| `RK-C3` | Windows variants (long paths, device paths, network drives, junctions) break path comparison | `T-6`; `MOD-10` | Low–Medium |
| `RK-C4` | macOS support is assumed by users because it is not explicitly refused | `DD-03` decides; documentation states supported platforms explicitly | Low if documented |
| `RK-C5` | Non-git or partially initialised workspaces are treated as errors | `MS-4` criterion (d): outside a repository is a normal state | Low |
| `RK-C6` | Multiple shells present (Git Bash, WSL, PowerShell, cmd) make "the" shell ambiguous | Report every shell found rather than choosing silently | Medium |

### H5. Usability risks

| ID | Risk | Mitigation | Residual |
|---|---|---|---|
| `RK-U1` | Alert fatigue: warnings accumulate until users ignore the whole report | Warnings reserved for substantive differences; passing items summarised, not listed individually | Medium |
| `RK-U2` | Remediation text is technically correct but not actionable for a non-developer | `RPT-04` four-question rule; `T-11` walkthrough with a non-developer | Medium |
| `RK-U3` | Cannot-verify results confuse users ("why can it not check?") and get read as failures or as passes | Distinct section, stated reason, manual-check guidance (`RPT-05`, `FR-ERR-07`) | Medium |
| `RK-U4` | First-party diagnostics already cover enough that the product feels redundant | Consolidation and verdict clarity as the stated value; overlap disclosed rather than hidden | Medium — a genuine product risk, not a defect |
| `RK-U5` | A blocking verdict on a workflow the user believes is fine creates pressure to override or bypass | Overrides visible while in force; non-overridable core is narrow and documented | Medium |
| `RK-U6` | CLI friction for the non-developer audience the reports propose | `DD-08` surface decision; plain-text-first output; no terminal-only features | Medium |
| `RK-U7` | Six result classes are more than users want to learn | Human report collapses to three visual groups (blocks you / worth knowing / not checked) while the machine schema keeps all six | Low |

### H6. Architectural uncertainties

| ID | Uncertainty | Effect if it resolves badly | Owner |
|---|---|---|---|
| `RK-A1` | The provider framework could become a plugin platform for four checks — over-engineering with no user value | Slower build, more surface, no capability | Mitigated by `MS-2` scope: a contract and five providers, no extension mechanism, no third-party plugins |
| `RK-A2` | Snapshot semantics: the product certifies a moment, not a state | Users over-trust a pass | Disclosed (`SAF-07`, `RPT-08`); accepted |
| `RK-A3` | Concentrating all client/hook knowledge in `MOD-01`/`MOD-11` risks rework if the hook model is different from assumed | Rework confined to two modules rather than the whole design | `UD-05`, `MS-1` |
| `RK-A4` | Identity and canonicalisation logic duplicated between `MOD-03` and individual checks would cause divergent verdicts | Contradictory findings in one report | Single-authority rule in `MOD-10`/`MOD-03`; `T-6` |
| `RK-A5` | The six-class vocabulary may not survive contact with real client behaviour (for example a connector that is intermittently reachable) | Vocabulary churn breaks machine consumers | Schema version 1 frozen at `MS-2`; changes versioned |

### H7. Decisions that require Project Director approval

None of the following is decided by this plan. Each is stated with what is being asked, and what it blocks.

| ID | Decision required | Why it is needed | Blocks |
|---|---|---|---|
| `DD-01` | **Approve, amend or reject this plan and its initial implementation slice** — specifically: `PC-01.4` in full, the interim subset of `PC-01.3`, `PC-01.1` for the named tooling set, and `PC-01.2` not started. Approval must record that the slice is provisional with respect to `PC-01.3` and does not reduce `PC-01`'s approved scope | The slice is a work-ordering proposal, not a scope decision, and must not be mistaken for one | All build milestones |
| `DD-02` | **Confirm the no-remediation boundary** (no installs, no permission changes, no auto-fix) or change it explicitly | Changing it would alter the approved `PC-01` boundary; staying silent lets it drift | `MS-2`, `MS-6` |
| `DD-03` | **Platform scope** — Windows-first, or Windows plus macOS in the first release | Only Windows is evidenced; macOS is a product choice | `MS-2`, `MS-12` |
| `DD-04` | **Configuration and manifest authority** — format family, file locations, discovery rules, precedence, exemption policy, override policy, and whether branch/repository state may influence a verdict | Nine open configuration questions collapse into one decision; without it the tool's rules are improvised during coding | `MS-3`, `MS-6`, `MS-7` |
| `DD-05` | **Enforcement and override policy** — may a user override a blocking finding, under what conditions, and is a client-hook integration pursued at all | Determines whether "block" means anything in practice; connects to `UD-05` | `MS-6`, `MS-9`+ |
| `DD-06` | **Editor/client integration approach**, decided after `MS-1` evidence — plugin, configuration file, or declaration-only | The single largest scope variable in the product | `MS-11`, and the `DD-11` decision |
| `DD-07` | **Implementation runtime and packaging technology** | Deliberately not chosen here; requires engineering input the research base does not contain | `MS-2` start, `MS-12` |
| `DD-08` | **Product surface** — CLI-only, or CLI plus a windowed/tray presence | Affects the non-developer usability claim and the packaging story | `MS-1` scope, `MS-12` |
| `DD-09` | **Privacy posture** — confirm no telemetry and no cloud, and settle diagnostic-log retention | The plan proposes strict local-only; that is a policy choice to be confirmed, not assumed | `MS-2`, `MS-7` |
| `DD-10` | **Distribution, signing and update channel** | A preflight tool trusted on a workstation needs a trusted delivery path | `MS-12`; any user-facing release |
| `DD-11` | **Proceed/no-proceed and scope-reconsideration decision after `MS-1`** — specifically whether `PC-01` remains as scoped if the path-guard interfaces prove unavailable. No reduced-scope product is authorised in advance, and approval of the slice does not pre-empt this decision | Phase 5D says that if exposure proves impossible the affected concept's *scope* needs Project Director reconsideration in a later phase. This is that decision point, and it is the only place where `PC-01`'s scope may change | All capability-dependent work; completion of `PC-01.3` |
| `DD-12` | **Authorise a separate implementation repository and the `PROJECT-NNN` record** | The research repository explicitly does not host implementation, and no project record exists for `PC-01` because no opportunity is `APPROVED` | Any code existing anywhere |

`DD-12` deserves emphasis: the research system's own rules require an explicit approval decision before an opportunity becomes a project, and all six PC-01 records are still `DISCOVERED / UNVALIDATED`. This plan does not, and cannot, change that; it records that implementation would require it.

### H8. Carried-forward research caveats (not gates)

Restated from Phase 5E Part B1, unchanged and **not** converted into validation gates, entry criteria or milestone blockers:

- Whether clients expose the open-project path, approved-folder lists and MCP routing health is unresolved; whether an agent would honour a target manifest is untested.
- The two lead observations are single-episode, report-only records with recurrence 1/5; their high scores reflect severity and workflow ratings, not breadth. Unsupported STREAM-009 window-edge/orphan citations are not corroboration.
- Roblox Quick Connect, the official setup plugin and client remediation hints may already overlap `OPP-01`/`OPP-03`. The STREAM-006 folder error and the `OPP-1003` workspace divergence are not established as the same problem.
- Phase 5D records a close Skill-versus-Desktop call: an agent grading its own path/target context would be circular for the lead failures, whereas the independent local check is the essential substrate.

These remain evidence limitations. They are handled in this plan by designing for honest unknown states (`SAF-03`), not by adding a validation phase.

---

## I. Acceptance criteria and implementation readiness

### I1. Plan-level acceptance criteria

This document is acceptable as a Phase 6 implementation plan when all of the following hold.

| ID | Criterion | Evidence in this document | Result |
|---|---|---|---|
| `AC-01` | PR #23 confirmed merged and the merged Phase 5E artifact confirmed present before any planning work | Section A2 | Met |
| `AC-02` | Phase 5A–5E artifacts and Phase 4B ranking evidence reviewed and used | Sections A2, A3, B1, B4 | Met |
| `AC-03` | The complete PC-01 entry reviewed, including opportunity references, scope, capabilities, boundaries, architecture and caveats | Sections A3, B1, B3, B4, B5, B6, H8 | Met |
| `AC-04` | Corresponding Phase 5B, 5C and 5D decisions reviewed and preserved | Sections A3, B3, B4, E1, H8 | Met |
| `AC-05` | Every planning area required for this phase is covered | Section A6 coverage map | Met |
| `AC-06` | Essential functionality, the interim status of `PC-01.3` and later enhancements distinguished from one another | Sections F1, F2, F3, F4 | Met |
| `AC-07` | Architecture consistent with the approved Phase 5D classification | Section E1; no hosted or agent-executed component proposed | Met |
| `AC-08` | Module responsibilities and boundaries documented | Sections E2, E3 | Met |
| `AC-09` | Check execution, configuration representation, result communication, local data, integrations, security and privacy documented | Sections E4…E9 | Met |
| `AC-10` | No technology selected arbitrarily; unresolved technical decisions named with the missing information | Sections E10, H7 | Met |
| `AC-11` | PC-01 not turned into a general-purpose coding agent and no portfolio product duplicated | Sections B4, F3, and the exclusion tables | Met |
| `AC-12` | MVP scope, exclusions, milestones, dependencies, testing sequence and completion criteria defined, with the slice's provisional status stated | Sections F, G | Met |
| `AC-13` | No dates, budgets, staffing or commitments invented | Sections G1, G5 | Met |
| `AC-14` | Risks and decisions registered; established requirements separated from proposals and unresolved questions | Sections A5, B6, H1…H7 | Met |
| `AC-15` | Approved Phase 5 decisions, opportunity IDs, ranking evidence, classifications and statuses preserved; no previous phase document altered | Section I2 verification | Met |
| `AC-16` | No implementation, code, prototype or new product concept created | Repository change set contains this document only | Met |
| `AC-17` | Initial slice explicitly provisional with respect to `PC-01.3`; single completion criterion for `PC-01.3` stated; no reduced product scope implied or pre-authorised | Sections F1, F2, F5, I3, I4 | Met |

### I2. Conformance and preservation verification

Checks performed against the repository after writing this document. Each is repeatable.

| Check | Method | Expected | Actual |
|---|---|---|---|
| Only the Phase 6 artifact changed | `git status --porcelain` and `git diff --stat` against the base commit | One added file | One added file: `research/phase-6-pc-01-implementation-plan.md` (nothing else staged, modified or deleted) |
| No Phase 5 or earlier document modified | `git diff --name-status 57ef720 -- research/` | Only the new file appears | Only `A research/phase-6-pc-01-implementation-plan.md` |
| All six PC-01 opportunity IDs present and unchanged | Compare the six IDs and their Phase 4B values in this document against Phase 5E Part B1 | Identical values | Identical: 69/1/High/MEDIUM, 69/1/High/MEDIUM, 61/6/Medium/MEDIUM, 57/16/Medium/MEDIUM, 56/19/Medium/MEDIUM, 49/48/Low/MEDIUM |
| Opportunity records untouched | `git status` on `research/opportunities/` | No changes | No changes |
| No new opportunity ID created | Search this document for `OPP-`/`OP-` identifiers and confirm each exists in the register | All pre-existing | All pre-existing; no new ID |
| No new scoring, ranking or product-level value | Search for score/rank/band language and confirm it only reproduces Phase 4B record-level values | No product-level value | No product-level value introduced |
| Phase 5C position and Phase 5D category preserved | Compare to Phase 5E Part B1 and Part G1 | Position 1; Full Desktop Application; no secondary component | Preserved |
| Portfolio product count unchanged | This document plans PC-01 only | No other `PC-xx` planned | No other product planned, scored or expanded |
| Internal Markdown links resolve | Script check of every relative Markdown link in this document against the filesystem | All targets exist | 23 relative links checked, 0 broken |
| Heading structure matches the required A–I organisation | Script check of level-1 and level-2 headings | Nine required parts present | All nine present (A, B, C, D, E, F, G, H, I) |

### I3. Implementation readiness assessment

Readiness is assessed item by item rather than summarised as a single verdict, because "ready" is true in one sense and false in another.

| Readiness dimension | Status | Basis |
|---|---|---|
| Problem and purpose defined from approved research | **Ready** | Sections B1, B2 |
| Scope and boundaries fixed, including exclusions | **Ready** | Sections B3, B4, F3 |
| Core workflows defined | **Ready** | Section C1 |
| Functional requirements defined and traceable | **Ready** (proposals flagged) | Sections C3…C12 |
| Non-functional and safety requirements defined | **Ready** | Section D |
| Architecture defined at module and boundary level | **Ready** (conceptual only) | Section E |
| Initial implementation slice defined | **Ready as a proposal** — needs `DD-01`; **provisional** with respect to `PC-01.3` | Section F |
| Milestones and completion criteria defined | **Ready** (no schedule) | Section G |
| Risks and decisions registered | **Ready** | Section H |
| Technology decisions | **Not ready** — deliberately unresolved | `UD-07`, `DD-07` |
| Capability assumptions (the essential ones) | **Not ready** — unverified | `UD-01`, `UD-02`, `MS-1` |
| Completion of the essential `PC-01.3` path guard | **Not ready** — neither interface verified; requires `MS-1`, `DD-11`, `DD-06` and `MS-11` | Sections F2, F5; `MS-11` |
| Authorisation to implement | **Not ready** — requires Project Director decision | `DD-01`, `DD-12` |
| Implementation location | **Not ready** — no project record; research repo cannot host code | `DD-12` |
| Distribution and integrity story | **Not ready** — required before release only | `DD-10`, `MS-12` |

**Assessment.** This plan is complete as a plan and is ready for Project Director review. It is **not** ready for implementation, and does not claim to be. The gates are graduated rather than uniform (I4): any implementation needs authorisation (`DD-01`) and an implementation location (`DD-12`); the interface-independent slice then needs only its own decisions (`DD-04`, `DD-07`, `DD-08`); and capability-dependent work — including completion of `PC-01.3` — needs the `MS-1` findings plus the `DD-06`/`DD-11` decisions. `MS-1` therefore runs alongside the slice rather than before it.

Two different states must not be read as one. The **initial slice** is specified well enough to start: it delivers `PC-01.4` in full, `PC-01.1` in full for the named tooling set, and an interim subset of `PC-01.3`. **Completion of `PC-01.3`** is a separate matter and cannot be made ready by planning: it needs both external interfaces, the `MS-1` findings, a `DD-06` decision on integration approach and a `DD-11` decision on scope, and it is delivered only by `MS-11`. The honest reading of the research is that `PC-01.4` and `PC-01.1` are buildable now, while `PC-01.3` is buildable only as an interim declaration comparison until the editor and agent interfaces are shown to exist.

Authorising the slice is therefore **not** a decision to ship `PC-01` without its essential path guard, and it is not a decision to reduce `PC-01`'s scope. It is a decision to do the buildable work while the investigation runs, on the explicit understanding that `PC-01` remains incomplete until `DD-11` is answered — and that a negative answer on both interfaces returns the scope question to the Project Director rather than to a backlog or a later milestone.

### I4. Conditions to proceed

The conditions are **graduated**, not uniform. Interface-independent work and capability-dependent work have different prerequisites, and conflating them would require the capability investigation to finish before any work at all — which would contradict `MS-1` running in parallel with `MS-2` (G2) and `MS-2` depending only on `MS-0` (G3).

#### I4.1 Prerequisites for any implementation at all

Both must hold before any build work starts, interface-independent or otherwise:

1. **`MS-0` is complete**, meaning every decision in Section H7 is resolved or explicitly deferred with a named owner and a stated consequence for the milestones it blocks, and the Project Director has authorised work in writing. The authorisation must state that the initial slice is **provisional with respect to `PC-01.3`** and does not reduce `PC-01`'s approved scope.
2. **A separate implementation repository exists** and a `PROJECT-NNN` record links this plan to the six opportunity records (`DD-12`). Nothing is built in this research repository.

If either is missing, the correct outcome is to pause.

#### I4.2 Conditions for starting the authorised, interface-independent slice

Once I4.1 holds, the initial slice (`MS-2`…`MS-8`, including the interface-independent parts of `MS-3`, `MS-4` and `MS-5`) may begin as soon as the decisions its own work needs are recorded:

3. The configuration and manifest authority decisions (`DD-04`) are recorded for `MS-3` and `MS-6`, and the technology and surface decisions (`DD-07`, `DD-08`) for `MS-2`, so that no build milestone begins under an unstated assumption.
4. The plan's exclusions (Section B4, Section F3) are restated in the authorisation, so that scope drift is a reviewable event rather than a matter of memory.
5. Completion of `PC-01.3` is tracked as outstanding in the project record from the start, so the capability cannot quietly disappear from the definition of done.

**`MS-1` is not a prerequisite for this slice.** It may run in parallel with the authorised interface-independent work (G2), because no milestone in `MS-2`…`MS-8` depends on the client or editor interfaces `MS-1` investigates (G3). The slice proceeds while the investigation runs, and it remains provisional throughout (`F2`).

#### I4.3 Conditions for capability-dependent work

None of the following may start, or continue, before its own investigation finding and decision exist:

6. **`MS-11`, which completes `PC-01.3`,** requires the `MS-1` findings for `UD-01` and `UD-02`, a `DD-06` decision on integration approach, and a `DD-11` decision on scope.
7. **`MS-9`** requires the `MS-1` finding for `UD-03` and `DD-01` authorising `PC-01.2`; **`MS-10`** requires the `MS-1` finding for `UD-04`.
8. **Any use of a connector or client-hook channel** (`UD-05`) requires the `MS-1` finding and a `DD-05` decision.

**`PC-01.3` remains incomplete until the `MS-11` completion criteria are met exactly** — both legs reading facts, as stated once in F2. No slice milestone, no partial probe result and no accumulating code closes it early.

#### I4.4 Stop rule on negative probe results

If **both `UD-01` and `UD-02` resolve negatively**, the affected work stops at the boundary of I4.2: no capability-dependent work proceeds, the authorised slice is not extended in lieu of the missing capability, and the scope question returns to the Project Director for an explicit decision under `DD-11`. A reduced-scope product is not built by default, `PC-01` is not silently redefined, and the outstanding `PC-01.3` completion item stays outstanding until that decision is recorded.

### I5. Completion statement

Phase 6 has produced one deliverable: an implementation plan for `PC-01` — AI Coding Workspace Preflight & Target Guard — covering purpose and source basis, product definition and scope, workflows and functional requirements, non-functional and safety requirements, architecture and technical design, MVP definition and exclusions, milestones and implementation sequence, risks and a decision register, and acceptance criteria and readiness.

No implementation, prototype, code, script, build, deployment or working application was created. No new product concept, opportunity record, score, rank, band, confidence label, classification, lifecycle status or validation claim was introduced or altered. No Phase 5 decision was reopened, and no Phase 7 work was performed. `PC-01` remains portfolio position 1 with Phase 5D category Full Desktop Application, all four components remain in scope with `PC-01.3` and `PC-01.4` still essential, and all six source opportunities remain `DISCOVERED / UNVALIDATED`. The initial implementation slice is recorded as provisional with respect to the essential `PC-01.3` path guard, which the plan does not treat as delivered.

**Phase 6 PC-01 implementation plan complete — ready for Project Director review. Nothing in this document authorises implementation.**
