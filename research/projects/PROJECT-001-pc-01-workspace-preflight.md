# PROJECT-001 — PC-01: AI Coding Workspace Preflight & Target Guard

- **Project ID:** PROJECT-001
- **Product ID & exact Phase 5E name:** `PC-01` — AI Coding Workspace Preflight & Target Guard
- **Portfolio position (Phase 5C):** 1 of 15
- **Primary product category (Phase 5D):** Full Desktop Application *(no secondary component; `PC-01.4` is an internal configuration component)*
- **Related opportunity IDs:** [OPP-1003](../opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md), [OPP-1101](../opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md), [OPP-06](../opportunities/discovered/OPP-06-approved-upload-folders.md), [OPP-01](../opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md), [OPP-03](../opportunities/discovered/OPP-03-windows-agent-preflight.md), [OPP-501](../opportunities/discovered/OPP-501-mcp-fallback-preflight.md)
- **Opportunity lifecycle / validation status (unchanged):** All 6 records remain `DISCOVERED / UNVALIDATED`. See **Project Director waiver** under Planning Notes below.
- **Authoritative planning documents:**
  - [Phase 6 — Implementation Plan: PC-01](../phase-6-pc-01-implementation-plan.md) (PR #24, merged `2026-12-21T20:18:23Z`, commit `77f8b29e2ac296afaf1693534c03d5344f590804`)
  - [Phase 5E — Final Product Portfolio](../phase-5e-final-product-portfolio.md) (Part B1, C1, D1, G1)
  - [Phase 5D — Product Classification](../phase-5d-product-classification.md) (Part B1)
- **Product type:** desktop app (CLI-only for initial slice `MS-2`–`MS-8`)
- **Project status:** PLANNING
- **Development status:** BLOCKED *(awaiting creation of separate private implementation repository `elizatowinston-dev/pc-01-workspace-preflight`; `gh repo create` returned HTTP 403 `Resource not accessible by integration`)*
- **Testing status:** NOT_STARTED *(Go compiler/runtime not installed in Arena sandbox; live Windows `MS-1` environment also unavailable)*
- **Destination repository URL:** TBD — authorised as private repository `https://github.com/elizatowinston-dev/pc-01-workspace-preflight` (not yet created; see Blockers)
- **Created (UTC):** 2026-12-27
- **Last updated (UTC):** 2026-12-27

## Source Opportunity Traceability (unchanged Phase 4B / 5E values)

| Component | Opportunity ID | Approved role | Phase 4B score rank | Score | Band | Confidence | Lifecycle / Validation |
|---|---|---|---:|---:|---|---|---|
| `PC-01.1` | [OPP-01](../opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) | Primary anchor | 16 | 57/100 | Medium | MEDIUM | `DISCOVERED / UNVALIDATED` |
| `PC-01.1` | [OPP-03](../opportunities/discovered/OPP-03-windows-agent-preflight.md) | Primary anchor | 19 | 56/100 | Medium | MEDIUM | `DISCOVERED / UNVALIDATED` |
| `PC-01.2` | [OPP-501](../opportunities/discovered/OPP-501-mcp-fallback-preflight.md) | Primary anchor | 48 | 49/100 | Low | MEDIUM | `DISCOVERED / UNVALIDATED` |
| `PC-01.2` | [OPP-06](../opportunities/discovered/OPP-06-approved-upload-folders.md) | Primary anchor | 6 | 61/100 | Medium | MEDIUM | `DISCOVERED / UNVALIDATED` |
| `PC-01.3` | [OPP-1003](../opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md) | Primary anchor (**Essential**) | 1 | 69/100 | High | MEDIUM | `DISCOVERED / UNVALIDATED` |
| `PC-01.4` | [OPP-1101](../opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md) | Primary anchor (**Essential**) | 1 | 69/100 | High | MEDIUM | `DISCOVERED / UNVALIDATED` |

## Requirements

Requirements remain authoritative in [Phase 6 PC-01 Implementation Plan](../phase-6-pc-01-implementation-plan.md) (Sections B–D, F, G, I). The table below tracks the four approved product components and the cross-cutting spine without altering scope.

| ID | Requirement / Component | Rationale / opportunity link | Acceptance criteria / status | Priority |
|---|---|---|---|---|
| `REQ-001` | Shared spine (`MOD-01`–`MOD-10` foundation): deterministic 6-class verdict model, exit statuses, strict JSON schema-validated config, non-exemptible core, scope confinement, human + machine JSON reporting, per-check isolation/timeouts, bounded local log (off by default), zero network/telemetry | Phase 6 `MS-2`, `MS-6`, `MS-7` (`FR-BLK-*`, `CFG-*`, `RPT-*`, `FR-ERR-*`, `SEC-01`–`07`, `NFR-01`–`13`) | Meets `MS-2`/`MS-6`/`MS-7`/`MS-8` criteria; verified by `T-1`–`T-12` (NOT_STARTED) | Must |
| `REQ-002` | `PC-01.4` — Explicit tech-stack / build-target lock (project manifest `.pc01-target.json` — internal config component, not a Skill) | [OPP-1101](../opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md) · Phase 6 `MS-3` | Manifest presence, schema/version check, pinned target vs. declared session target, honest `RK-T3` caveat that agent compliance is unverified (NOT_STARTED) | Must (Essential) |
| `REQ-003` | `PC-01.3` — Workspace path match guard *(provisional interim subset in initial slice; **full completion OUTSTANDING**)* | [OPP-1003](../opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md) · Phase 6 `MS-4` (interim) & `MS-11` (completion) | **Interim (`MS-4`):** canonical workspace identity, repo root/read-only git state, declared workspace vs. declared write target — **explicitly NOT a complete Path Guard**. **Complete (`MS-11`):** requires BOTH actual editor-open project path (`UD-01`) AND actual agent write target (`UD-02`) read as facts, compared and blocking out-of-scope writes, plus `DD-06`/`DD-11` decisions (OUTSTANDING) | Must (Essential) |
| `REQ-004` | `PC-01.1` — MCP & environment onboarding readiness check (`git`, `bash`/shell, `PATH`, Node, Python; limited documented install locations) | [OPP-01](../opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md), [OPP-03](../opportunities/discovered/OPP-03-windows-agent-preflight.md) · Phase 6 `MS-5` | Presence, resolved absolute binary path, version where determinable, advisory-only remediation, `PATH` anomalies, shadowing safety (`SEC-05`) (NOT_STARTED) | Must (Supporting) |
| `REQ-005` | `PC-01.2` — Connector-health & approved upload-folder validator | [OPP-501](../opportunities/discovered/OPP-501-mcp-fallback-preflight.md), [OPP-06](../opportunities/discovered/OPP-06-approved-upload-folders.md) · Phase 6 `MS-9`, `MS-10` | **Not started in initial slice.** Probe-gated on live `MS-1` findings for `UD-03`/`UD-04` and separate `DD-01` authorisation (DEFERRED / NOT_STARTED) | Should (Supporting, post-MVP) |

## Technical Specification (Approved Defaults)

Approved defaults recorded by the Project Director on 2026-12-27 (preserving Phase 6 `DD-01`–`DD-12` traceability):

- **Implementation language / runtime (`DD-07`):** **Go** — single static executable (no runtime dependency on Node or Python, preventing circularity with `PC-01.1` prerequisite checks and satisfying Windows exec-form hook requirements).
- **Target platform (`DD-03`):** **Windows-first**, with thin `MOD-10` platform abstraction so macOS can be added later as an adapter.
- **Product surface (`DD-08`):** **CLI-only** for initial slice (`MS-2`–`MS-8`); machine-readable JSON output contract preserved for future wrappers/GUI if warranted by `T-11`.
- **Output (`RPT-01`, `RPT-02`):** **Machine-readable JSON** (stable versioned schema, stable finding identifiers) plus plain-text human-readable summary ordered by severity (no colour-only encoding).
- **Operating mode (`DD-02`):** **Read-only / no remediation.** No installs, upgrades, permission changes, folder approvals, file moves, GUI click interception, or auto-fix. Remediation is advisory text only.
- **Configuration & manifest authority (`DD-04`):** Strict JSON with versioned schema (`schema_version: "1"`). Separate files:
  - Project target manifest: `<workspace>/.pc01-target.json` (target engine/stack declaration only; never sets severities/exemptions).
  - User policy: `%APPDATA%\pc01\policy.json` (outside workspace).
  - Optional narrowing-only project overlay: `<workspace>/.pc01-policy.json`.
  - Precedence: CLI flags → project overlay (narrowing only) → user policy → tool defaults.
  - Single workspace root for MVP (`UD-14` monorepo/multi-root deferred).
  - Git state: read-only root/active-operation queries (`FR-GIT-02`) and optional informational branch name (`FR-GIT-03`); never gating (`FR-GIT-06` excluded); working-tree dirtiness omitted in MVP (`UD-15`).
  - Timed/scoped exemptions (`CFG-05`) deferred post-`MS-6`; non-exemptible core (`CFG-06`) enforced from day one.
- **Network access (`DD-09`, `SEC-02`, `NFR-03`):** **None.** Zero network calls in MVP.
- **Telemetry (`DD-09`):** **None.** Zero telemetry, analytics, crash uploads, or cloud state.
- **Logging (`DD-09`, `MOD-09`):** **Local, bounded, disabled by default.** Stored outside workspace (`%LOCALAPPDATA%\pc01\logs\`), redacted identically to shareable reports (`RPT-06`), user-deleted only.
- **Trust boundaries & safety:** All five Phase 6 trust boundaries (`TB-1`–`TB-5`), `SAF-01`–`SAF-09`, and `SEC-01`–`SEC-09` apply unchanged. No security-assurance or enforcement-guarantee language (`SEC-08`, `SAF-04`).

### Open / Deferred Technical Items

- **Live `MS-1` verification (NOT closed):** Documentary investigation only has been performed (`UD-01`–`UD-05`, `CHK-03`). Live Windows verification against the Project Director's actual installed UE 5.9, Roblox Studio, Claude Code, and standalone Claude Desktop versions has **not** been executed.
- **Hook integration (`DD-05`):** Deferred post-live-`MS-1`. Baseline for `MS-6`: deterministic exit codes + explicit visible override flag (never suppressing `CFG-06` non-overridable checks).
- **Editor/client adapter approach (`DD-06`):** Deferred post-live-`MS-1`. Blocks `MS-11` and completion of `PC-01.3`.
- **Distribution/signing/update channel (`DD-10`):** Deferred until `MS-12` (before any user-facing release). Minimum baseline: reproducible GitHub Actions builds, SHA-256 checksums, Windows Authenticode signing prior to public release, no runtime auto-update pings.
- **Post-`MS-1` scope/proceed gate (`DD-11`):** Deferred post-live-`MS-1`. **Stop rule (`I4.4`):** If both `UD-01` and `UD-02` are unavailable on the target client/editor stack, work stops at `I4.2` and returns to the Project Director; no reduced-scope `PC-01` is pre-authorised.

## Architecture (Conceptual — Not Yet Implemented)

Follows Phase 6 Section E2–E3 (`MOD-01`–`MOD-12`) in Go inside the independent repository `elizatowinston-dev/pc-01-workspace-preflight`:

- `cmd/pc01/` — `MOD-01` invocation surface (CLI flags, request normalisation, exit-status mapping)
- `internal/orchestrator/` — `MOD-02` check plan, isolation, bounded timeouts
- `internal/workspace/` — `MOD-03` canonical workspace identity & scope confinement
- `internal/gitread/` — `MOD-04` read-only `git` queries only (`FR-GIT-04`, `FR-GIT-05`)
- `internal/checks/` — `MOD-05` provider contract + `env` (`MOD-05.1`), `targetlock` (`MOD-05.2`), `pathid` (`MOD-05.3` interim only), `selfaudit` (`MOD-05.5`)
- `internal/config/` — `MOD-06` strict JSON resolver, schema validator, precedence & non-exemptible core
- `internal/verdict/` — `MOD-07` 6-class finding vocabulary, pure aggregation rule, exit codes
- `internal/report/` — `MOD-08` JSON (`RPT-02`) + plain-text human (`RPT-01`) renderer with non-coverage & snapshot notices
- `internal/diaglog/` — `MOD-09` optional bounded redacted local log (disabled by default)
- `internal/platform/` — `MOD-10` OS path canonicalisation, containment, safe binary resolution (`SEC-05`)
- Post-MVP only: `internal/adapters/` (`MOD-11`, gated on live `MS-1` + `DD-06`/`DD-11`), packaging/signing (`MOD-12`, gated on `DD-10`/`MS-12`)
- `schemas/`, `docs/`, `testdata/` — versioned JSON schemas, documentation, synthetic fixtures

**No application code exists in `xqc-tool-discovery`.**

## Preserved Exclusions (Section B4 / F3)

Explicitly out of scope for `PC-01` (unchanged):

- Delegated-code security, permission policy templates, untrusted prompt/repo/`SKILL.md` scanning (`PC-02`)
- Asset normalization, staging, permanent-upload checks (`PC-14`)
- UE5 Live Coding crash recovery, headless asset reimport, UE settings toast, dev-firewall popup (`OPP-1004`, Part F `F-D1`)
- Playable-camera smoke test and capability-warning-matrix extensions noted in `OPP-1101` STREAM-009
- Map-scope / world-budget guardrails (`PC-08`)
- Silent permission changes, software installation/upgrade, GUI click interception, auto-fix
- Grading an agent's own path/target context from inside the agent
- Cloud state, hosted reporting, account systems, telemetry
- Merging with `PC-02` into one product (`I-2` remains optional hypothesis only)
- Branch policy enforcement, PR workflows, commit gating (`FR-GIT-06`)
- General-purpose AI coding agent behaviour (writing code, selecting engines, executing builds)
- Resident background daemon, watch mode, scheduled task

## Planning Notes

### Decision Register (`DD-01` through `DD-12` + Portfolio Repository Strategy)

| ID | Decision | Status | Owner | Summary / Consequence |
|---|---|---|---|---|
| `DD-01` | Phase 6 plan & provisional initial slice | **APPROVED (2026-12-27)** | Project Director | Approved as written. Initial slice (`PC-01.4` full, `PC-01.1` named set, `PC-01.3` interim only, `PC-01.2` unstarted) is **provisional w.r.t. `PC-01.3`** and does not reduce approved scope. |
| `DD-02` | Read-only / no-remediation boundary | **APPROVED (2026-12-27)** | Project Director | Confirmed read-only; no installs, permission changes, or auto-fix. Advisory text only. |
| `DD-03` | Platform scope | **APPROVED (2026-12-27)** | Project Director | **Windows-first** for MVP; thin `MOD-10` abstraction for future macOS adapter. |
| `DD-04` | Configuration & manifest authority | **APPROVED (2026-12-27)** | Project Director | Strict JSON (`schema_version: "1"`), separate `.pc01-target.json` vs. user/overlay policy, single root MVP, informational-only Git state, `CFG-05` deferred post-`MS-6`. |
| `DD-05` | Enforcement & override policy | **PARTIALLY DEFERRED** | Project Director | MVP exit-code + visible override baseline applies at `MS-6`. **Client pre-run hook decision deferred post-live-`MS-1`.** Blocks hook channel / `MS-9`+ / optional `I-2`. |
| `DD-06` | Editor/client integration approach | **DEFERRED (post-live-`MS-1`)** | Project Director | Requires live Windows `MS-1` findings for `UD-01` and `UD-02`. Blocks `MS-11` and completion of `PC-01.3`. |
| `DD-07` | Implementation runtime & packaging | **APPROVED (2026-12-27)** | Project Director | **Go** (single static executable). |
| `DD-08` | Product surface | **APPROVED (2026-12-27)** | Project Director | **CLI-only** for initial slice (`MS-2`–`MS-8`); JSON output preserved for potential post-MVP GUI wrapper. |
| `DD-09` | Privacy posture & logging | **APPROVED (2026-12-27)** | Project Director | **Zero network, zero telemetry**; local bounded redacted diagnostic log **disabled by default**. |
| `DD-10` | Distribution, signing & update channel | **DEFERRED (until `MS-12`)** | Project Director | Blocks `MS-12` and any external user-facing release; does not block `MS-2`–`MS-8`. |
| `DD-11` | Post-`MS-1` proceed / scope reconsideration | **DEFERRED (post-live-`MS-1`)** | Project Director | Hard `I4.4` stop rule if both `UD-01` and `UD-02` are unavailable. Blocks `MS-9`–`MS-11` and completion of `PC-01.3`. |
| `DD-12` | Separate private repo & `PROJECT-001` record | **APPROVED (2026-12-27)** | Project Director | Authorised `elizatowinston-dev/pc-01-workspace-preflight` (private) and `PROJECT-001`. **Repo creation currently blocked by GitHub integration token (`HTTP 403`).** |
| *(Portfolio)* | Shared Skills repository | **APPROVED (2026-12-27)** | Project Director | Dedicated private `elizatowinston-dev/xqc-agent-skills` approved for future `PC-05` + `PC-06.2` work (do **not** reuse existing public `claude-skills`). **Not created during this task.** |

### Project Director Waiver on Opportunity Lifecycle Status

Per `research/projects/README.md`, project records are normally created from explicitly `APPROVED` opportunities. On 2026-12-27, the Project Director authorised `PROJECT-001` creation and the `PC-01` provisional initial slice under `DD-01` and `DD-12` **while all six source opportunities remain `DISCOVERED / UNVALIDATED`**. No opportunity lifecycle status, validation status, score, rank, band, or confidence label has been modified.

### Open Questions / Risks & Current Blockers

- **Blocker 1 — Repository creation (`HTTP 403`):** Running `gh repo create elizatowinston-dev/pc-01-workspace-preflight --private ...` failed with `HTTP 403: Resource not accessible by integration (https://api.github.com/user/repos)`. The Arena GitHub token has full access to `xqc-tool-discovery` but cannot create new repositories. **Action required:** Either create the empty private repo `elizatowinston-dev/pc-01-workspace-preflight` manually and grant the Arena GitHub App/integration access to it, or supply a connection with repo-creation + push permissions. Until it exists and is accessible, Phase 6 `I4.1` prevents starting implementation (`MS-2`).
- **Blocker 2 — Go toolchain unavailable in Arena sandbox:** `go` is not installed in the sandbox, and `go.dev` / `dl.google.com` are outside the sandbox's allowed outbound hosts (`github.com`, `codeload.github.com`, `api.github.com`, `registry.npmjs.org`, `pypi.org`, `files.pythonhosted.org`). Once the repo is created and accessible, CI builds/tests can run via GitHub Actions (`ubuntu-latest` + `windows-latest`) with `actions/setup-go`, or Go code can be compiled/tested in an environment with Go installed.
- **Investigation gap — Live Windows `MS-1` not yet executed:** The Arena sandbox is Linux with no Windows OS, UE 5.9, Roblox Studio, Claude Code, or Claude Desktop installed. Required live Windows tests remain open for `UD-01` (UE5 Project Browser switch behavior & MCP `.uproject` path; Roblox Studio `list_roblox_studios` local `.rbxl` output), `UD-02` (exact Windows `tool_input.file_path` formatting in Claude Code `PreToolUse`), `UD-03` (`claude mcp list`/`get` behavior against live Studio/UE5 MCP), `UD-04` (informational check whether `AssistantSettings/<userId>.json` exists on native Windows), `UD-05` (`PreToolUse` exit `2` / `onFailure: "block"` with and without Git Bash), and `CHK-03` (native Windows install paths).
- **Outstanding essential capability:** `PC-01.3` completion remains **OUTSTANDING** and tracked here until `MS-11` passes with both `UD-01` and `UD-02` read as facts.
- **Key carried-forward risks:** `RK-T1` (write target unreadable on non-Claude-Code clients), `RK-T3` (agent may ignore `.pc01-target.json`), `RK-T4` (no public API for `UD-04`), `RK-S1` (false assurance if interim check misread as complete guard), `RK-S3` (TOCTOU snapshot limit), `RK-U4` (overlap with first-party diagnostics).

### Handoff Notes

- **Repository strategy preserved:** 1 shared private Skills repo (`xqc-agent-skills` for `PC-05` and `PC-06.2`, not yet created), 5 independent Vercel Web App repos (`PC-08`, `PC-06`, `PC-13` with `PC-13.2`, `PC-09`, `PC-15`), 9 independent Full Desktop App repos (`PC-01`, `PC-07`, `PC-03`, `PC-04`, `PC-10`, `PC-02`, `PC-12`, `PC-11`, `PC-14`). None of the other 14 implementation repos are created here.
- **Next milestone after blockers clear:** `MS-2` (Foundation: verdict, configuration and reporting spine) in `elizatowinston-dev/pc-01-workspace-preflight`, running in parallel with live Windows `MS-1` investigation.
