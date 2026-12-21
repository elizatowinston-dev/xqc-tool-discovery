# Phase 5C — Product Prioritisation

**Status:** Prioritisation analysis for Project Director review only. No opportunity or product concept is validated, approved, rejected, selected for development, rescored, re-banded, merged, renamed, or moved out of `DISCOVERED / UNVALIDATED`. **No new weighted product score, average, sum, normalised index, or ranking formula is created in this document.** The single priority order in Part C is a reasoned, qualitative ordering that uses the existing Phase 4B individual opportunity rankings and the existing Phase 5B product-group analysis as evidence — not a computed product ranking.

---

## Part A — Scope and Methodology

### A1. Preflight and Repository State

- **Active branch:** `arena/d39d43c1-xqc-tool-discovery` (Arena-assigned; used for all work).
- **PR #20 (Phase 5B):** `MERGED` into `main` at `2026-12-21T18:19:51Z`; merge commit `8364ac194e5fa179144b8591bf7b01f4af239d55` (`Phase 5B: Complete Product Group Formation (15 concepts, 87 records)`).
- **Base commit:** the working branch is based on `8364ac194e5fa179144b8591bf7b01f4af239d55` (`origin/main`), i.e. the merge commit of PR #20. `git merge-base --is-ancestor origin/main HEAD` succeeded and `origin/main` is one commit behind/equal, with no divergence.
- **Merged Phase 5B correction present on latest `main`:** confirmed. Working tree clean at preflight; [`research/phase-5b-product-group-formation.md`](phase-5b-product-group-formation.md) at `main` is the merged PR #20 artifact, including the Phase 5A `C-08`/`C-13` → `H-01`/`H-02` reclassification note, the 15 `PC-01`–`PC-15` concepts, and the 21-record Part F.
- **Canonical inventory:** exactly **87** Markdown records in `research/opportunities/discovered/`, matching the 87 canonical rows in [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md). Three non-canonical source labels (`OPP-503`, `OPP-604`, `OPP-1102`) remain mappings/carry-forwards only and are not treated as opportunities.
- **Documentary path note (carried forward from Phase 5B):** the task brief references `research/opportunity-register.md`; the canonical register lives at [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md) and was reviewed there.

### A2. Purpose and Scope Boundary

Phase 5C answers one question: **which of the 15 proposed product concepts from Phase 5B deserve attention first?**

In scope:
- Evaluating all 15 concepts (`PC-01`–`PC-15`) on opportunity ranking profile, problem importance, product coherence, potential usefulness, implementation considerations, evidence confidence and limitations, and relative priority rationale.
- Producing one transparent priority order of all 15 concepts.
- Reviewing the 21 deferred/unassigned opportunities retained in Phase 5B Part F for any separate prioritisation relevance.
- Portfolio-level observations and Phase 5D readiness.

Out of scope / explicitly not performed:
- Any validation phase, market research, competitor research, source verification, technical validation, user study, or existing-alternative scan.
- Any revision of Phase 4B scores, ratings, priority bands, confidence labels, or ordering.
- Any change to Phase 5B product concepts, memberships, component structures, or deferral dispositions.
- Creating new product concepts; building prototypes, skills, web apps, desktop applications, or deployments.
- Phase 5D product classification into Skills / Vercel web apps / full desktop applications.
- Merging the pull request.

**This is a prioritisation exercise, not a validation phase.** Evidence limitations are carried forward as caveats, not as automatic disqualifiers, mandatory research tasks, or selection gates.

### A3. Sources Reviewed

Read in full prior to analysis:

1. [`research/phase-5b-product-group-formation.md`](phase-5b-product-group-formation.md) — the 15 proposed product concepts, their memberships, components, boundaries, relationships (`I-1`–`I-4`, D2–D5), and the 21-record Part F.
2. [`research/phase-5a-opportunity-clustering.md`](phase-5a-opportunity-clustering.md) — same-idea/functional-overlap/complementary clusters (`S-01`–`S-02`, `F-01`–`F-12`, `C-01`–`C-12`), `H-01`–`H-02`, isolated records, related-only entries `R-01`–`R-14`.
3. [`research/phase-4b-opportunity-ranking.md`](phase-4b-opportunity-ranking.md) — authoritative individual scores, ratings, bands, confidence labels, Part A5 audit dispositions, Part C comparable order and competition ranks, Part D non-comparable records, and Part E qualitative concept evaluation.
4. [`research/opportunity-ranking-framework.md`](opportunity-ranking-framework.md) — the approved Phase 4A criteria, weights, scale, formula, missing-information rule, confidence categories, and band thresholds.
5. [`research/cross-stream-opportunity-analysis.md`](cross-stream-opportunity-analysis.md) — Phase 3 themes, recurring-problem analysis, relationship matrix, the eight conceptual directions (A–H), and the isolated list.
6. [`research/evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) — the controlled documentary reconstruction of Phase 2 and its provenance limitations.
7. [`research/opportunities/opportunity-register.md`](opportunities/opportunity-register.md) — the canonical 87-row index, composite/duplicate flags, and non-canonical source-ID mappings.
8. All **87** canonical opportunity records in [`research/opportunities/discovered/`](opportunities/discovered/) — problem descriptions, proposed solutions, evidence, existing-alternative notes, related links, uncertainties, and lifecycle/validation status.

All 87 records were verified to be `DISCOVERED / UNVALIDATED` and to fall **exactly once** into either one of the 15 concepts (66 records) or Phase 5B Part F (21 records); see A6.

### A4. How the Existing Phase 4B Rankings Were Used

The approved Phase 4A/4B framework is used **unchanged**:

| Criterion | Weight |
|---|---:|
| Problem severity | 20% |
| Workflow impact | 15% |
| Recurrence | 10% |
| Potential usefulness | 15% |
| Technical feasibility | 15% |
| Implementation effort (reverse: 5 = relatively easy) | 10% |
| Evidence quality | 15% |
| **Total** | **100%** |

Bands: **80–100 Very high; 65–<80 High; 50–<65 Medium; 35–<50 Low; 0–<35 Very low.** `N/A` records are banded **Needs further evidence** whenever confidence is **INSUFFICIENT** and are not treated as zero-score opportunities. Confidence is a separate classification (HIGH / MEDIUM / LOW / INSUFFICIENT), not a score multiplier.

In Phase 5C the Phase 4B individual values are used as **evidence about the product's constituent problem**, in these specific ways:

1. **Recording, not recomputing.** Every score, rating, band, confidence label and competition rank quoted in this document is transcribed verbatim from Phase 4B Part A5, Part B and Part C. As a transcription-only consistency check, the transcribed integer score of each of the 73 scored records was verified to equal `Σ((rating ÷ 5) × weight)`; this confirms the table entries are internally consistent and changes nothing.
2. **Reading the distribution, not collapsing it.** Where a concept contains opportunities at different levels, Part B shows the whole spread — highest-ranked and lowest-ranked members, band mix, confidence mix — and explains it qualitatively.
3. **Reading the criteria, not only the total.** Because severity, workflow impact, feasibility, effort and evidence quality are already rated per opportunity, they are quoted as the Phase 4B judgements about the problem; they are not re-rated or adjusted at product level.
4. **No arithmetic at product level.** No product receives a total, mean, median, weighted score, index, band, or confidence grade.

**Explicit confirmation:** this document creates **no** new weighted product score, **no** product average, **no** sum of opportunity scores, **no** product-level priority band and **no** product-level confidence label. The words "top", "highest-ranked", "lowest-ranked", "band mix" and "confidence mix" in this document always refer to the existing Phase 4B **individual opportunity** values.

### A5. Scoring Restrictions Applied

In line with the brief, Phase 5C does **not**:

- create a new weighted product score or any scoring framework;
- average the scores of opportunities belonging to a product;
- sum opportunity scores to create a product score;
- change any Phase 4B score, rating, priority band or confidence label;
- treat the number of opportunities assigned to a product as proof that it deserves higher priority;
- automatically rank a product first because it contains one of the highest-scoring opportunities.

The last two restrictions are active throughout: concepts with 9 members (`PC-10`) and 6 members (`PC-01`, `PC-05`, `PC-14`) receive no size advantage, and the concepts holding the three `High`-band records (`PC-01` ×2, `PC-07` ×1) were assessed on their whole composition — including low anchors, confidence and implementation friction — rather than promoted on a single record.

### A6. ID, Membership and Preservation Check

Programmatic verification before writing found:

| Check | Result |
|---|---|
| Canonical records in `research/opportunities/discovered/` | **87** |
| Records with a single primary placement inside `PC-01`–`PC-15` | **66** (50 core + 16 supporting primary-here, matching Phase 5B Part G1) |
| Records in Phase 5B Part F | **21** |
| Duplicate or missing primary placements across 66 + 21 | **0** |
| Phase 4B `High`-band records | **3** — `OPP-1003` (69) and `OPP-1101` (69) in `PC-01`; `OPP-601` (68) in `PC-07` |
| Phase 4B `Medium`-band records inside concepts | **40** |
| Phase 4B `Low`-band records inside concepts | **15** |
| Phase 4B `N/A / Needs further evidence` records inside concepts | **8** (`OPP-10`, `OPP-1205`, `OPP-502`, `OPP-1604`, `OPP-1705`, `OPP-1206`, `OPP-403`, `OPP-1502`) |
| Confidence mix inside concepts | **25 MEDIUM, 33 LOW, 8 INSUFFICIENT, 0 HIGH** |
| Part F confidence mix | **1 MEDIUM** (`OPP-1702`), **14 LOW**, **6 INSUFFICIENT** |
| Part F band mix | **4 Medium, 11 Low, 6 Needs further evidence** |

All values preserve the Phase 4B record. Every opportunity quoted retains `DISCOVERED / UNVALIDATED`.

### A7. Method Used to Compare Concepts

Each concept was examined against the seven required dimensions (opportunity ranking profile; problem importance; product coherence; potential usefulness; implementation considerations; evidence confidence and limitations; prioritisation rationale). The comparative judgement then weighed, for each concept:

- the **strength of its strongest anchor** — its own existing Phase 4B score, band and confidence — as evidence about a concrete, specific problem;
- the **floor and shape of its distribution** — whether weak or `N/A` members are essential to the concept or explicitly optional/separable, since a low-scoring optional module says little about the core;
- **confidence profile** — whether the concept's strongest records are MEDIUM or LOW / INSUFFICIENT, remembering that Phase 4B warns a high score does not make a low-confidence record more decision-ready;
- **coherence and scope** — whether the proposed capabilities form one recognisable product with one user moment, and how many distinct mechanisms, engines or external APIs it depends on;
- **implementation reality implied by the existing ratings** — Phase 4B feasibility/effort values and the external dependencies named in the records (client APIs, provider billing APIs, engine/OAuth surfaces);
- **practical value** — whether the concept removes a recurring, consequential friction for the creator workflow, stated as a potential rather than an established benefit.

### A8. Handling Ties and Close Decisions

- **No manufactured precision.** The 15 concepts cannot be reduced to a defensible numerical scale, and this document does not attempt it. Positions are ordinal; the gap between adjacent positions is not claimed to be uniform or measurable.
- **Close calls are named as such.** Where two concepts were difficult to separate — `PC-01` vs `PC-07`, `PC-07` vs `PC-08`, `PC-08` vs `PC-03`, `PC-05` vs `PC-06`, `PC-12` vs `PC-11`, and `PC-14` vs `PC-15` — Part B and Part C state the trade-off explicitly, state which evidence would invert the order, and decline to assert more certainty than the analysis supports.
- **Tied Phase 4B scores are not tie-broken by this document.** Score ranks in Part B are Phase 4B's own competition ranks (equal scores share a rank); Phase 5C does not re-tie-break them.
- **Position is not a disposition.** A lower position is not rejection, unsuitability, or a lifecycle change. **No product in this list is classified as rejected or unsuitable for future development**, and no position authorises or blocks implementation.

### A9. Inherited Limitations (Caveats, Not Gates)

1. **Report-only, single-creator evidence base.** All 87 records derive from archived Gemini reports over one creator's stream series (`STREAM-001`–`STREAM-013`). No source footage, transcript, invoice, hardware telemetry, provider account, or implementation was independently inspected. Same-creator repetition is not independent-user corroboration. No claim is made about market demand, adoption, willingness to pay, novelty, or proven technical feasibility.
2. **Evidence-coverage gaps.** 14 records remain `N/A / Needs further evidence / INSUFFICIENT`, 47 of the 73 scored records carry `LOW` confidence and **no record carries HIGH confidence**.
3. **Composite records.** `OP-003`, `OP-006`, `OPP-05`, `OPP-303`, `OPP-304`, `OPP-804`, `OPP-1001`, `OPP-1002`, `OPP-1004`, `OPP-1103`, `OPP-1304`, `OPP-1404` (plus bundled proposals in `OPP-1201`, `OPP-701`, `OPP-02`) bundle distinct sub-problems inside one canonical ID. Where such a record anchors a concept, the bundle is noted as a scope caveat.
4. **Unresolved duplicate-risk and mapping conflicts.** `S-01` (`OPP-08`/`OPP-404`), `S-02` (`OPP-1104`/`OPP-1202`), `OBS-1102` (`OPP-701` vs `OPP-1002`), `OBS-1309` (`OP-007` vs `OPP-1201`/`OPP-1205`), `OBS-1310` (`OPP-902` vs `OPP-1103`), `STREAM-004 #4:48:15` (`OPP-301` vs `OBS-401`/`OBS-407`), and the `OBS-1703`/`OPP-1703` distinction remain open. Duplicate-risk pairs are not double-counted.
5. **Reconstructed Phase 2 provenance.** [`evidence-reconciliation-inventory-reconstructed.md`](evidence-reconciliation-inventory-reconstructed.md) is a controlled documentary reconstruction, not the recovered original; its locator checks establish document traceability only.
6. **Existing-alternatives coverage.** No comprehensive market, open-source, or current vendor documentation scan exists across the 15 concepts; conceptual coherence does not establish novelty.

These limitations lower confidence across the portfolio. They do not remove any concept from this prioritisation, and they are not prerequisites to it.

---

## Part B — Product-by-Product Prioritisation

> **Reading the tables.** *Score rank* is the Phase 4B Part C competition rank among the 73 comparable scores (`—` = not comparable, `N/A / Needs further evidence`). *Score / band / confidence* are Phase 4B values transcribed unchanged. *Severity / workflow* and *feasibility / effort* are the individual Phase 4B criterion ratings (severity and workflow 0–5, feasibility 0–5, effort reversed 0–5 with 5 = relatively easy). Every row is `DISCOVERED / UNVALIDATED`.

### B1. PC-01 — AI Coding Workspace Preflight & Target Guard

*Classification: standalone product concept (modular suite of read-only checks and target manifest).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1003`](opportunities/discovered/OPP-1003-editor-agent-workspace-path-preflight.md) | 1 | 69/100 | High | MEDIUM | 4 / 4 | 4 / 3 |
| [`OPP-1101`](opportunities/discovered/OPP-1101-explicit-tech-stack-build-target-lock.md) | 1 | 69/100 | High | MEDIUM | 4 / 4 | 4 / 3 |
| [`OPP-06`](opportunities/discovered/OPP-06-approved-upload-folders.md) | 6 | 61/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-01`](opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) | 16 | 57/100 | Medium | MEDIUM | 2 / 3 | 4 / 3 |
| [`OPP-03`](opportunities/discovered/OPP-03-windows-agent-preflight.md) | 19 | 56/100 | Medium | MEDIUM | 2 / 2 | 4 / 4 |
| [`OPP-501`](opportunities/discovered/OPP-501-mcp-fallback-preflight.md) | 48 | 49/100 | Low | MEDIUM | 2 / 2 | 3 / 3 |

- **Highest-ranked contributor:** `OPP-1003` and `OPP-1101`, tied at score rank 1 (`69/100`, High, MEDIUM).
- **Lowest-ranked contributor:** `OPP-501` (`49/100`, Low, MEDIUM).
- **Distribution:** the strongest upper end of any concept — two of the three High-band records in the whole ranking — followed by a genuinely mid-range block (`OPP-06` 61, `OPP-01` 57, `OPP-03` 56, all Medium/MEDIUM) and one Low-band record. No `N/A` members and no member below MEDIUM confidence. Concentration: all six are Roblox Studio / local-client or Windows desktop setup concerns from STREAM-001, STREAM-002, STREAM-005 and STREAM-008.
- **Interpretation of the distribution:** the two top records are single-episode, report-only observations (`recurrence 1/5` each) whose high scores come from severity and workflow ratings (4/4 each) rather than breadth. The concept therefore has a **high-impact but narrow-evidence tip** and a **broad, moderate tail** — two distinct kinds of support that should not be conflated.

**2. Problem importance**

The product addresses pre-execution mismatches between what the creator intended and what the coding agent actually acts on: an editor open on one project while the agent writes to another (`OPP-1003`), an agent substituting a WebGL prototype for the requested UE5.9 C++ target (`OPP-1101`), approved upload-folder permissions the user cannot see or verify (`OPP-06`), multi-step MCP onboarding and machine migration (`OPP-01`), missing shell/tooling prerequisites (`OPP-03`), and connectors that appear healthy while the agent silently falls back to desktop automation (`OPP-501`). Phase 4B severity/workflow ratings reflect this gradient honestly: 4/4 for the wrong-directory and wrong-engine failures, 3/3 for folder permissions, 2/3 for onboarding and 2/2 for shell and connector checks. These are setup- and configuration-layer problems with sharp but infrequent consequences, not continuously recurring workflow damage.

**3. Product coherence**

Coherent. All six members share one lifecycle moment (before the agent mutates anything) and one low-blast-radius mechanism (read-only diagnostics plus declarative constraints that fail loudly with remediation). `PC-01.1`–`PC-01.4` are four separable checks rather than a monolith: a user could adopt path-match (`OPP-1003`) or target-lock (`OPP-1101`) alone. **Essential:** `OPP-1003` and `OPP-1101` (the only High-band content). **Supporting:** `OPP-06`, `OPP-01`, `OPP-03`, `OPP-501`. Dependencies on other concepts are loose and optional only: a shared pre-run hook with `PC-02` (`I-2`), and folder-path state that relates to `PC-14`'s staging (`OP-003`). Neither integration is required for `PC-01` to be useful.

**4. Potential usefulness**

High *if* the reported failures are real: catching a wrong write target or wrong engine target before build time is a cheap check against expensive rework, and target-manifest semantics transfer to any agent-driven coding workflow. Stated as potential, not established: whether clients expose open-project path, approved-folder lists and MCP routing health is unresolved, and whether an agent would honour a `target_engine` manifest is untested. The Phase 4B record for `OPP-01` also notes Roblox's Quick Connect and official setup plugin may already cover part of the onboarding path.

**5. Implementation considerations**

Phase 4B rates technical feasibility 4/5 for `OPP-1003`, `OPP-1101`, `OPP-01`, `OPP-03` and 3/5 for `OPP-06` and `OPP-501`, with implementation effort 3–4/5 (relatively straightforward to moderate). The concept is read-only, needs no provider billing or destructive-action APIs, and is therefore the least externally constrained concept in the portfolio. The significant complexity is not algorithmic but **integration surface**: each check depends on a different client/editor/OS capability, which is why `PC-01.3` and `PC-01.4` are the natural first slices. No new rating is assigned here.

**6. Evidence confidence and limitations**

All six members are MEDIUM confidence — the most uniform confidence profile in the portfolio. That is the ceiling of this research base, not strong evidence: the two lead observations are single episodes, unverified, from one creator, and STREAM-009 citations relating to `OPP-1003`/`OPP-1101` are explicitly unsupported window-edge references excluded from support. `OPP-501` rests on a single routing episode; `OPP-06`'s later wrong-folder reference is related path context, not confirmed same-problem recurrence.

**7. Prioritisation rationale**

`PC-01` is **first** because it is the only concept that combines the ranking's strongest anchors (two High-band records at the top of the entire comparable order) with a uniformly MEDIUM confidence profile, a coherent single-moment workflow and modest implementation friction. This is not a ranking-by-one-high-score decision: the two top records are joined by four further MEDIUM-confidence records across a range of setup failures, and none of the six is optional filler or `N/A`. Its weaknesses are real — narrow single-episode evidence at the top, and a runtime-recovery omission (`OPP-1004`) deliberately deferred — but no other concept offers as strong a combination of consequence, coherence and tractability without a heavier dependency load.

---

### B2. PC-02 — Delegated-Code Safety & Untrusted-Input Guard

*Classification: standalone product concept (two distinct security components).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1106`](opportunities/discovered/OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) | 38 | 51/100 | Medium | LOW | 3 / 2 | 3 / 2 |
| [`OPP-602`](opportunities/discovered/OPP-602-scoped-agent-permission-policies.md) | 56 | 47/100 | Low | MEDIUM | 2 / 2 | 2 / 2 |

- **Highest-ranked contributor:** `OPP-1106` (`51/100`, Medium, LOW).
- **Lowest-ranked contributor:** `OPP-602` (`47/100`, Low, MEDIUM).
- **Distribution:** the smallest concept in the portfolio — two records, one mid-Medium and one low-Low, with **split confidence** (LOW for the scanner, MEDIUM for the policy templates). Neither member has recurrence above 1/5.
- **Interpretation of the distribution:** the concept rests on a two-record base with no strong point. Its scores reflect *anticipated* consequence rather than observed harm; Phase 4B explicitly frames `OPP-1106` as "an evidence lead rather than a demonstrated security incident".

**2. Problem importance**

The product addresses two halves of delegated-code risk: granting desktop/coding agents unbounded permissions when the blast radius is unclear (`OPP-602`), and pasting third-party prompts, repositories or `SKILL.md` files into a privileged agent without inspection (`OPP-1106`). The severity ratings (3/5 and 2/5) acknowledge that a broad-permission agent *could* reach payment, filesystem or destructive actions — but no actual malicious payload, unauthorised charge, destructive command or boundary failure is documented.

**3. Product coherence**

Coherent and deliberately narrow: policy enforcement ("what an agent may do") and untrusted-content inspection ("what pasted content asks the agent to do") share a threat-model discipline while remaining independently shippable. Both components are essential; there are no optional members. `PC-02` is expressly kept separate from `PC-01` (setup ergonomics vs adversarial threat model), from stream privacy masking (`OPP-702`, Part F) and from viewer-PR sandboxing (`OP-006`, Part F). Dependencies on other concepts are optional pre-run/pre-install hooks only (`PC-01` via `I-2`, `PC-05`'s skill launcher).

**4. Potential usefulness**

Potentially valuable for anyone running agents with broad permissions — least-privilege templates are a well-understood control, and scanning pasted content before execution addresses a real class of agent risk. Stated as potential: the practical value depends on whether native client permission modes and OS sandboxes already do most of this, whether static/LLM scanners can achieve usable false-positive/false-negative rates, and whether the threat is present in this workflow at all.

**5. Implementation considerations**

Phase 4B feasibility/effort are the weakest tier in the portfolio outside the video suite: 3/5 feasibility and 2/5 effort for the scanner, 2/5 and 2/5 for permission policy. Enforcement must live inside client/OS/MCP mechanisms that are unverified; false-negative risk in a safety tool is materially worse than in a diagnostic. The record itself declines to claim guaranteed prompt-injection prevention.

**6. Evidence confidence and limitations**

Split confidence (LOW / MEDIUM) on two records, both `recurrence 1/5`, neither demonstrating an actual harmful event. The `#6:31:35` carry-forward overlaps `OPP-602`'s permission discussion and is not independent evidence (`OPP-1106`). Under the framework's own rule — a high-impact score must not automatically outrank better-supported evidence — this concept cannot be promoted on the strength of worst-case reasoning alone.

**7. Prioritisation rationale**

`PC-02` is **11th**: the problem it targets could be serious, and its separation from `PC-01` is correct, but it has the thinnest and least demonstrated evidence base of any concept (two records, no observed harm), one of the weakest feasibility/effort profiles in the portfolio (alongside `PC-06` and `PC-15`), and the highest cost of being wrong (a security control that gives false assurance). It is a legitimate low-position candidate for later evidence, not a rejected direction.

---

### B3. PC-03 — Parallel-Agent Observability Dashboard

*Classification: standalone product concept (read-only telemetry focus).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-901`](opportunities/discovered/OPP-901-live-agent-wall-telemetry-dashboard.md) | 10 | 59/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-802`](opportunities/discovered/OPP-802-headless-cli-usage-visibility.md) | 10 | 59/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-1001`](opportunities/discovered/OPP-1001-unified-agent-heartbeat-context-budget.md) | 38 | 51/100 | Medium | LOW | 3 / 3 | 3 / 2 |
| [`OPP-10`](opportunities/discovered/OPP-10-spatial-agent-dashboard.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 3 / 2 |

- **Highest-ranked contributors:** `OPP-901` and `OPP-802`, tied at score rank 10 (`59/100`, Medium, MEDIUM).
- **Lowest-ranked contributor:** `OPP-10` (`N/A`, Needs further evidence, INSUFFICIENT) — an explicit optional supporting member.
- **Distribution:** two solid MEDIUM-confidence Medium-band anchors, one LOW-confidence Medium record (`OPP-1001`) and one non-comparable `N/A` record whose spatial-rollback claim is unverified. No Low-band scored member; the only weak element is optional.
- **Interpretation of the distribution:** this is a **clean two-anchor profile**. The essential concept (live wall + headless CLI visibility) is carried by the two 59-scoring MEDIUM records; the `N/A` member does not drag the core down because Phase 5B placed it explicitly as optional.

**2. Problem importance**

The problem is visibility: creators running many parallel GUI and headless coding agents cannot tell which workers are active, stalled, blocked, queued or finished, nor see model/effort, token use or context-window composition in one place — leading to ad-hoc `localhost` dashboards built by hand mid-stream. Phase 4B rates severity and workflow 3/3 for the two anchors, i.e. a noticeable, recurring operational impediment rather than a workflow-critical failure.

**3. Product coherence**

Coherent: all four records are read-only surfaces over agent state. Essential: `OPP-901` (live wall) and `OPP-802` (headless CLI/subagent logs), with `OPP-1001` (heartbeat + context-budget breakdown, composite) as a substantial third component. Optional/unverified: `OPP-10`'s spatial lot-ownership view and any mutating rollback. Keeping `PC-03` read-only is what makes it separable from `PC-04` (mutating coordination) and `PC-06` (billing). Integration `I-1` with `PC-04`/`PC-05` is optional; `PC-05` could consume `OPP-1001`'s budget readings as handoff triggers, but nothing requires it.

**4. Potential usefulness**

Genuinely practical: a single live view of parallel agent work would replace manual `localhost` hacks and make stalling/stalling-detection and context exhaustion visible before they waste a session. Caveat carried forward: whether vendor apps expose stable status, token, subagent and context-breakdown telemetry is unverified; `OPP-10`'s spatial controls are inferred, not demonstrated.

**5. Implementation considerations**

Phase 4B feasibility 3/5 and effort 3/5 for both anchors, 3/5 feasibility and 2/5 effort for `OPP-1001`. Read-only scope avoids destructive-action APIs, billing APIs and write-lock semantics. The real constraint is the **telemetry surface** — vendor-specific status APIs, CLI log parsing and OpenTelemetry-style exports — which is an integration unknown rather than a design barrier. `OPP-1001` bundles three sub-problems (idle/stalled UI, context composition, concurrency hot-reload) and may need splitting later.

**6. Evidence confidence and limitations**

Two MEDIUM, one LOW, one INSUFFICIENT. `OPP-901`'s Video 11 citation has no observation block and the `OBS-1501` draft-loss reference on `OPP-1001` is unverified; STREAM-009's dashboard observation is related context, not recurrence. The medium confidence reflects one creator's own tooling gap, not a cross-user pattern.

**7. Prioritisation rationale**

`PC-03` is **4th**, completing the top tier defined in Part C. It sits behind `PC-01`, `PC-07` and `PC-08` because it lacks a High-band anchor and because its value depends on external vendor telemetry that is unverified. It sits ahead of `PC-05`, `PC-13`, `PC-04` and the rest because it has **two distinct MEDIUM-confidence opportunity anchors in the Medium band, one clear workflow moment, read-only risk, no destructive dependencies, and no optional-member drag on its core**. It is the most immediately tractable well-evidenced concept within the top tier; the close call with `PC-05` is discussed in Part C.

---

### B4. PC-04 — Multi-Agent Routing & Coordination Plane

*Classification: potential integrated product (modular control-plane components; not a mandatory monolith).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-302`](opportunities/discovered/OPP-302-multi-agent-session-router.md) | 6 | 61/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-301`](opportunities/discovered/OPP-301-spatial-contract-validator.md) | 25 | 54/100 | Medium | MEDIUM | 3 / 2 | 3 / 2 |
| [`OPP-1002`](opportunities/discovered/OPP-1002-hierarchical-studio-coordinator-tree.md) | 38 | 51/100 | Medium | LOW | 3 / 3 | 2 / 2 |
| [`OPP-201`](opportunities/discovered/OPP-201-mcp-session-lock-coordinator.md) | 52 | 48/100 | Low | MEDIUM | 3 / 2 | 2 / 2 |
| [`OPP-701`](opportunities/discovered/OPP-701-multi-provider-agent-task-bus.md) | 73 | 39/100 | Low | LOW | 2 / 2 | 2 / 1 |

- **Highest-ranked contributor:** `OPP-302` (`61/100`, Medium, MEDIUM) — score rank 6.
- **Lowest-ranked contributor:** `OPP-701` (`39/100`, Low, LOW) — score rank 73, the single lowest comparable score in the entire ranking.
- **Distribution:** wide and downward-skewed. One strong Medium anchor, two mid-band Medium records (`OPP-301`, `OPP-1002`), one Low/MEDIUM (`OPP-201`) and one Low/LOW (`OPP-701`). Confidence is 3 MEDIUM / 2 LOW.
- **Interpretation of the distribution:** the top of the concept is credible, but three of five members carry Low-band or weakest-tier scores, and the lowest is explicitly labelled in Phase 5B as the "weakest anchor, optional". The concept's value concentrates in **one routing component**, not in the control-plane bundle as a whole.

**2. Problem importance**

Creators driving several parallel chats/providers against one project lose track of which chat owns which domain, misroute prompts, lack hierarchy/scheduling visibility when workers idle or stall, face uncoordinated edits across concurrent sessions, and hand work between providers through fragile ad-hoc mailbox files. Phase 4B severity 3/5 across most members; workflow impact 2–3/5. The failure mode is wasted effort and confusion rather than loss — no overwrite loss is documented in any record.

**3. Product coherence**

Loosely coherent: the components are all **state-mutating coordination controls** over parallel agents, but they use five very different mechanics (UI send interception, scheduler, write lease, spatial bounding-box contract, cross-vendor message bus). Essential: `OPP-302` (routing/ownership cues) as the anchor, with `OPP-301` (spatial contract) and `PC-04.3`'s `OPP-201` (write lease) as the next most concrete. Optional: `OPP-1002`'s work-stealing queue and `OPP-701`'s task bus. Dependencies: optional `I-1` pairing with `PC-03`/`PC-05`; `OPP-301` could consume `PC-08` zone definitions. Every component depends on client interception or MCP write-path coverage, none verified.

**4. Potential usefulness**

Routing cues and ownership labels are a plausible, low-cost response to a reported multi-chat confusion; write-lease and spatial contracts are more speculative because no data-loss event was documented. The bundle's usefulness is lower than the sum of its parts would suggest, because a user who only needs routing labels gains nothing from a task bus.

**5. Implementation considerations**

Phase 4B feasibility 3/5 for `OPP-302`, `OPP-301` and 2/5 for `OPP-1002`, `OPP-201`, `OPP-701`; effort 3/5, 2/5, 2/5, 2/5 and 1/5 respectively. `OPP-701` is rated 1/5 on effort (very difficult) and 2/5 on feasibility: a cross-provider task bus is the most implementation-heavy item in the portfolio. Interception hooks, MCP write-path coverage and vendor task APIs are all unverified; Phase 5B also flags open questions about `OPP-1002`'s work-stealing scheduling and `OBS-1102`'s `OPP-701`/`OPP-1002` mapping conflict.

**6. Evidence confidence and limitations**

3 MEDIUM / 2 LOW. `OPP-701` is composite (mailbox vs missing-chat delivery) and mapping-conflicted; `OPP-1002` is composite (hierarchy view vs work-stealing queue) with an unresolved `OBS-1102` conflict; `OPP-201`/`OPP-301` are slash-paired records that are explicitly kept distinct, and `STREAM-004 #4:48:15` conflicts between `OPP-301` and Part 2's `OBS-401`/`OBS-407`.

**7. Prioritisation rationale**

`PC-04` is **7th**, under the potential-integrated header. It has one genuinely competitive anchor (`OPP-302`, 61, MEDIUM) — better than `PC-05`'s highest and equal to `PC-08`'s second — but is held back by a wide downward spread (the lowest member is the lowest comparable score in the entire ranking), two of five members in the Low band, two composite records with mapping conflicts, and heavy implementation risk (interception, locks, cross-provider delivery). If pursued, the evidence supports a narrow routing-cue slice rather than the whole plane; Phase 5B itself questions whether `OPP-701` warrants inclusion. Placing it here reflects the *concept as proposed*, which is broader and riskier than its best component.

---

### B5. PC-05 — Cross-Session Context Handoff & Project Memory Kit

*Classification: standalone product concept (modular toolkit / CLI + skill workflow).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1201`](opportunities/discovered/OPP-1201-one-click-agent-loop-skill-launcher.md) | 10 | 59/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-404`](opportunities/discovered/OPP-404-context-threshold-decision-log-handoff.md) | 19 | 56/100 | Medium | LOW | 2 / 2 | 4 / 4 |
| [`OPP-08`](opportunities/discovered/OPP-08-context-and-handoff.md) | 33 | 53/100 | Medium | LOW | 2 / 2 | 4 / 4 |
| [`OP-001`](opportunities/discovered/OP-001-cross-session-prompt-aliases.md) | 35 | 52/100 | Medium | MEDIUM | 1 / 2 | 4 / 4 |
| [`OPP-1105`](opportunities/discovered/OPP-1105-selective-context-reset-asset-pinning.md) | 58 | 46/100 | Low | LOW | 2 / 2 | 3 / 3 |
| [`OPP-1205`](opportunities/discovered/OPP-1205-learn-from-correction-game-bible-compiler.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 3 / 3 |

- **Highest-ranked contributor:** `OPP-1201` (`59/100`, Medium, MEDIUM) — score rank 10. Note that this is a **supporting, optional separable member** (`PC-05.5`), not the core.
- **Lowest-ranked contributor:** `OPP-1205` (`N/A`, Needs further evidence, INSUFFICIENT) — also a supporting member (`PC-05.4`).
- **Distribution:** four Medium-band scored records (`OPP-1201` 59, `OPP-404` 56, `OPP-08` 53, `OP-001` 52), one Low/LOW (`OPP-1105` 46) and one `N/A`. Confidence: 2 MEDIUM, 3 LOW, 1 INSUFFICIENT. All five scored records sit in a narrow 46–59 corridor.
- **Interpretation of the distribution:** very **flat**. Unlike `PC-01` or `PC-07`, there is no strong tip; and unlike `PC-08`, the weakest members are not all `N/A`. The core handoff pair (`OPP-404`/`OPP-08`, 56 and 53) is LOW-confidence and shares the same underlying idea (`S-01`), so the concept's central capabilities carry duplicate risk and low confidence together.

**2. Problem importance**

The problem: across long or fresh AI sessions, creators are unsure how much context has been consumed, fear losing durable decisions, repeatedly re-explain personal shorthand (`swarm`, `checkpoint`), see rejected art/models linger in context, and struggle to install or invoke reusable builder-vs-critic loop skills. Phase 4B severity is modest — `1/5` to `3/5` — with workflow 2–3/5. This is persistent low-grade friction, not a workflow-critical failure.

**3. Product coherence**

Coherent as a lifecycle (author → invoke → hand off → persist → prune), but composed of loosely related mechanisms: a threshold-triggered state writer (`S-01`), a portable alias bundle, a selective context purge with asset pinning, a correction-to-bible capture and a loop/skill launcher. Essential: the `S-01` handoff pair. Supporting/optional: `OPP-1205` (`N/A`) and `OPP-1201` (explicitly separable). The strongest evidence point (`OPP-1201`) is not the core capability but the launcher, which Phase 5B suggests could split out standalone. Dependencies: optional `I-1` with `PC-03`; `OPP-1201` should pass third-party skills through `PC-02` if both are pursued; `OPP-1105` has an uncertain link to `PC-13`'s version gallery; `OP-001` must not be conflated with `PC-09`'s STT aliases (`R-01`).

**4. Potential usefulness**

Durable `STATE.md`/`DECISIONS.md` handoff and portable aliases are simple, broadly applicable ideas — but the value hinges on how much native `CLAUDE.md`, Cursor rules, `skills/`, `/compact` and auto-memory already provide, which is unverified and explicitly listed as an open question in Phase 5B. `OPP-1105`'s premise (rejected assets are actually reused) is described in the record as the user's belief, not a traced event.

**5. Implementation considerations**

Phase 4B feasibility is high (4/5 for `OPP-404`, `OPP-08`, `OP-001`) and effort favourable (4/5 each), reflecting that durable Markdown files and command bundles are simple to build. The lower-rated members are `OPP-1105` (3/5, 3/5) and `OPP-1205` (3/5, 3/5). The main complexity is not technical but **scope control**: six components across three different mechanisms (file writing, prompt context management, skill installation), plus third-party licensing for `OPP-1201`'s loop repository (CC-BY-4.0 attribution if redistributed).

**6. Evidence confidence and limitations**

Weak on the core: `OPP-404` and `OPP-08` are LOW-confidence single/duplicate-risk records with no demonstrated lost decision or failed resume. `OPP-1201` is MEDIUM but `recurrence 1/5` and its addendum is the same source video. `OPP-1105` is LOW (`recurrence 1/5`, belief not event). `OPP-1205` is `INSUFFICIENT` (no lost correction shown). `OBS-1309`'s `OP-007` vs `OPP-1201`/`OPP-1205` conflict is excluded as corroboration.

**7. Prioritisation rationale**

`PC-05` is **5th**. It earns its place through the generally favourable quality and distribution of its existing evidence, the relatively light implementation requirements of its technically feasible components, and the coherence of the cross-session context lifecycle they collectively describe. These strengths are tempered by the LOW-confidence duplicate-risk core and the absence of any opportunity scoring above 59. It is held below `PC-03` and the top tier because it lacks any record above 59, its central `S-01` pair is LOW-confidence and duplicate-risk, its strongest member is an optional side-component, and the practical value question (existing native features) is unresolved. It edges `PC-06` narrowly — `PC-05`'s existing evidence sits mainly in the Medium band with a stronger confidence profile and lighter implementation, while `PC-06` has the stronger recurrence story and a more consequential problem — a close call revisited in Part C.

---

### B6. PC-06 — AI Spend Visibility & Pre-Execution Cost Guard

*Classification: standalone product concept.*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-02`](opportunities/discovered/OPP-02-ai-session-cost-monitor.md) | 16 | 57/100 | Medium | MEDIUM | 3 / 3 | 2 / 2 |
| [`OPP-1401`](opportunities/discovered/OPP-1401-async-video-render-job-pre-flight-remote-cancel-guard.md) | 38 | 51/100 | Medium | LOW | 3 / 3 | 2 / 2 |
| [`OPP-1703`](opportunities/discovered/OPP-1703-mcp-live-balance-preflight-cost-estimator.md) | 65 | 44/100 | Low | LOW | 2 / 2 | 2 / 2 |

- **Highest-ranked contributor:** `OPP-02` (`57/100`, Medium, MEDIUM) — score rank 16.
- **Lowest-ranked contributor:** `OPP-1703` (`44/100`, Low, LOW) — score rank 65.
- **Distribution:** narrow and mid-band. One Medium/MEDIUM anchor (`OPP-02`), one Medium/LOW (`OPP-1401`) and one Low/LOW (`OPP-1703`). Confidence: 1 MEDIUM, 2 LOW. No High band, no `N/A`.
- **Interpretation of the distribution:** the concept's evidentiary weight leans almost entirely on `OPP-02`, which has the distinct property of being the **strongest same-opportunity multi-stream recurrence in the register** (`recurrence 4/5` — the highest recurrence rating in the portfolio) while scoring only 57 because feasibility and effort are both 2/5. The two gate components are weaker and lower-confidence.

**2. Problem importance**

Creators spending credits across multiple AI providers, MCP connectors and asynchronous media-render APIs report confusion over billing mode and balance, fast-burning totals, unverified job costs before execution, and remote render jobs that keep consuming credits after a stop command. Phase 4B severity 3/5 and workflow 3/5 for `OPP-02` and `OPP-1401`; 2/2 for `OPP-1703`. The failure is financial waste and lack of control rather than lost work — but the reported amounts (`$8,708`, `$8,249`, `1,680 credits`) are explicitly unverified and are not treated as invoices.

**3. Product coherence**

Coherent: all three records sit in one financial data domain and differ cleanly by *timing* — during a session (`OPP-02`), before a paid MCP tool call (`OPP-1703`), and around an asynchronous remote render job (`OPP-1401`). Essential: `OPP-02`. Supporting: the two gates. Boundaries are well drawn and important: strictly separate from local host resources (`PC-07`) — unlike units — and from provider concurrency/rate caps (`OPP-1501`, Part F). Loose cross-link to `PC-15` (`OPP-1401` gates `OPP-1402`'s renders) and to `PC-13` (`OPP-801` avoids waste by comparison, not telemetry).

**4. Potential usefulness**

Clearly practical: knowing what a session is costing, being warned before a paid call and being able to stop or cancel a runaway remote render map directly onto reported pain. Stated as potential: whether providers expose accurate real-time balances, per-session attribution and cancel/refund semantics is unverified; the record also asks how much of `OPP-02` is already covered by `/usage`, OpenTelemetry, org spend limits and `--max-budget-usd`.

**5. Implementation considerations**

This is the concept's weak point. Phase 4B feasibility is 2/5 for all three members and effort 2/5 for all three — the lowest uniform feasibility/effort profile in the portfolio alongside `PC-02`. Every capability depends on **external provider billing/job/cancel APIs**, MCP cost estimation, and OpenTelemetry export, none verified. Atomic "kill switch" cancellation of in-flight requests is explicitly not guaranteed. The concept is conceptually simple and operationally hard.

**6. Evidence confidence and limitations**

One MEDIUM, two LOW. The recurring spend concern is real *as documentation* but all of it is one creator's reporting; totals, account modes and providers vary and cannot be normalised into one spend series. `OPP-1703`'s `OBS-1707` is distinct from `OBS-1703` (mapped to `OPP-601`); `OPP-1401`'s job/cost message is agent-reported, not provider-account evidence, and final job status and charges are unknown.

**7. Prioritisation rationale**

`PC-06` is **6th**. It has a genuinely distinctive evidence property — the clearest cross-stream recurrence in the corpus — plus a coherent three-moment design and evident utility. It is held below the top five by its uniformly weak feasibility/effort ratings (2/5 across the board), heavy reliance on unverified provider APIs, and a confidence profile with only one MEDIUM record. It is a strong "worth investigating" candidate rather than a near-term build.

---

### B7. PC-07 — Local Machine Resource & Storage Manager

*Classification: standalone product concept (two distinct host layers).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-601`](opportunities/discovered/OPP-601-local-resource-governor.md) | 3 | 68/100 | High | MEDIUM | 4 / 4 | 3 / 2 |
| [`OPP-1701`](opportunities/discovered/OPP-1701-safe-dry-run-repo-build-cleaner.md) | 10 | 59/100 | Medium | MEDIUM | 3 / 2 | 4 / 3 |
| [`OPP-1602`](opportunities/discovered/OPP-1602-build-artifact-disk-usage-auditor.md) | 10 | 59/100 | Medium | LOW | 3 / 3 | 4 / 3 |

- **Highest-ranked contributor:** `OPP-601` (`68/100`, High, MEDIUM) — score rank 3, the third and last High-band record in the ranking.
- **Lowest-ranked contributors:** `OPP-1701` and `OPP-1602`, tied at score rank 10 (`59/100`, Medium; MEDIUM and LOW respectively).
- **Distribution:** compact and strong-top. One High/MEDIUM anchor, two 59-scoring Medium records, no Low-band member, no `N/A`, no INSUFFICIENT. Confidence: 2 MEDIUM, 1 LOW. All three members have severity 3–4 and workflow 3–4.
- **Interpretation of the distribution:** the **strongest three-record profile in the portfolio**. Unlike `PC-01`'s top-heavy shape, `PC-07`'s upper anchor is paired with two records only 9 points below it, all directly aligned in one measure-then-clean workflow (`OPP-1602` → `OPP-1701`) plus a separate runtime governor (`OPP-601`).

**2. Problem importance**

Running many concurrent engine instances, agents and OBS on one workstation is reported alongside freezes, low memory, peripheral dropouts, critically low disk space (`6 GB` free on `2 TB`), and risky natural-language cleanup requests that nearly touched Git history or wrong projects. Phase 4B severity 4/5 for `OPP-601` (if accurate, freezes/material interruptions), 3/5 for both storage records; workflow 4/5 for `OPP-601`, 3/5 for `OPP-1602`, 2/5 for `OPP-1701` (retracted before any deletion, hence the post-audit 63→59 revision).

**3. Product coherence**

Coherent as **two clearly layered halves** inside one product: runtime compute/memory governance (`PC-07.1`) and persistent storage measure-then-clean (`PC-07.2` → `PC-07.3`), with no shared root-cause claim. Essential: `OPP-601` and the `OPP-1602`/`OPP-1701` pair. There is no weak filler member and no `N/A` record. Dependency posture is clean: strictly separate from provider spend (`PC-06`) and in-engine profilers (`OPP-1702`, `OPP-1603`, `OPP-703`, Part F); only optional outbound links (a "safe to spawn" signal for `PC-04`/`PC-13`, and running alongside `PC-06` panels without merged metrics).

**4. Potential usefulness**

High practical utility for a single-workstation creator running many heavy processes and a nearly full drive — local resource visibility and confirmation-gated cleanup with dry-run classification are concrete, familiar benefits. Stated as potential: the records do not establish what actually caused the freezes (`OPP-601`) or what filled the drive (`OPP-1602`), and existing OS monitors, WizTree/WinDirStat, `git clean -n` and engine cache tools may already cover part of this. The cleaner must never delete or relocate silently.

**5. Implementation considerations**

Phase 4B feasibility 3/5 (`OPP-601`) and 4/5 (`OPP-1701`, `OPP-1602`); effort 2/5 for `OPP-601` (OS/OBS/Studio integrations and safe process controls are substantial) and 3/5 for the storage pair. The main complexity is in `OPP-601`: process attribution, safe pause/limit semantics and cross-application hooks. The storage half is comparatively self-contained. No billing or provider APIs are involved, which removes the largest external unknown seen in `PC-06`.

**6. Evidence confidence and limitations**

2 MEDIUM / 1 LOW. `OPP-601`'s causal model is unproven — no hardware telemetry; `STREAM-009 #12:35:15–36:55` and `STREAM-010 #13:45:20` are not resource evidence; `OBS-1703` maps to `OPP-601` while `OPP-1703` is a different record. `OPP-1602`'s `6 GB` figure is report-only. `OPP-1701` is a near-miss, not a loss, and its score was adjusted for that reason.

**7. Prioritisation rationale**

`PC-07` is **2nd**. It has the best *shape* of evidence in the portfolio: one High-band MEDIUM anchor at rank 3, two further 59-scoring records, no weak or `N/A` members, the cleanest internal coherence (a direct measure-then-clean handoff plus an independent runtime governor), low external dependency exposure, and strong practical value for a workstation-bound creator. It is **below `PC-01`** only because `PC-01` holds two High-band records and a uniformly MEDIUM confidence profile; `PC-07`'s `OPP-601` feasibility/effort (3/5, 2/5) and unproven causation make it marginally less clean at the very top. It is **ahead of `PC-08`** because `PC-07`'s top anchor is higher (`OPP-601` 68 vs `OPP-04` 64), `PC-07` has no `N/A` members while three of `PC-08`'s five are `N/A`, and every `PC-07` member sits in the Medium band or above. The close call between `PC-07` and `PC-08` is revisited in Part C.

---

### B8. PC-08 — Game Design Brief & Spatial Layout Workspace

*Classification: potential integrated product (modular design suite; anchors + optional `N/A` modules).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-04`](opportunities/discovered/OPP-04-map-annotation-bridge.md) | 4 | 64/100 | Medium | MEDIUM | 3 / 3 | 4 / 3 |
| [`OPP-07`](opportunities/discovered/OPP-07-map-scope-guardrails.md) | 6 | 61/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-502`](opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 4 / 4 |
| [`OPP-1604`](opportunities/discovered/OPP-1604-long-voice-prompt-game-spec.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 2 / 2 |
| [`OPP-1705`](opportunities/discovered/OPP-1705-sketch-to-layer-game-concept-annotator.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 3 / 3 |

- **Highest-ranked contributor:** `OPP-04` (`64/100`, Medium, MEDIUM) — score rank 4.
- **Lowest-ranked contributors:** `OPP-502`, `OPP-1604`, `OPP-1705` — all `N/A`, Needs further evidence, INSUFFICIENT.
- **Distribution:** sharply **bimodal**: two solid MEDIUM-confidence anchors (`OPP-04` 64, `OPP-07` 61) and then **nothing** — three `N/A` records with no comparable score. Confidence: 2 MEDIUM, 3 INSUFFICIENT (0 LOW scored).
- **Interpretation of the distribution:** the anchors are good (rank 4 and tied 6th, both MEDIUM). But 60% of the concept's members are `N/A` and `INSUFFICIENT` — the highest unresolved share of any concept. Phase 5B deliberately kept all three as optional supporting modules precisely because they show no demonstrated failure; the *core* design workspace is therefore a **two-opportunity concept** with three speculative extensions.

**2. Problem importance**

Creators repeatedly improvise map layouts in MS Paint, verbally re-explain coloured marks, shift world scale and building counts mid-build, and deliver long rambling voice pitches without a stable reviewable brief. Phase 4B severity 3/5 and workflow 3/5 for both anchors — a noticeable design-stage friction, not a workflow-critical failure. `OPP-04` is supported by a repeated sketch and map-scale discussion across the first three streams; `OPP-07` by scope/world-budget and scale/traversal discussion.

**3. Product coherence**

Coherent **if limited to the core**: `OPP-04` (annotate map screenshots → structured layout JSON/prompt payload) and `OPP-07` (record district budgets, scale assumptions, density targets) share one pre-build design-artifact flow. Supporting/optional: `OPP-502` (MVP GDD wizard), `OPP-1604` (long voice → dependency-aware spec) and `OPP-1705` (sketch-to-layer annotator), all `N/A`, all using different input modes and artifacts. Boundaries: economy modelling (`OPP-204`, `OPP-1005`) deferred; prompt translation (`PC-09`), engine build-target locks (`PC-01`) and live spatial conflict enforcement (`PC-04`) separate. Optional handoffs: layout JSON could seed `PC-04`'s `OPP-301`; `PC-09` could supply terminology.

**4. Potential usefulness**

A structured layout export is a plausible bridge between a rough sketch and an agent-buildable spec, and scope guardrails address the real pattern of mid-build scale changes. Stated as potential: it is unresolved whether a designer wants annotation, JSON export, traversal-time calculators or agent prompt payloads; whether `OPP-07`'s revisions were ordinary exploration rather than a missing guardrail; and what existing diagramming/level-design/GDD tools already solve.

**5. Implementation considerations**

Phase 4B feasibility 4/5 and effort 3/5 for `OPP-04`; 3/5 and 3/5 for `OPP-07`. Annotation-plus-export is among the more tractable ideas in the portfolio (a canvas and a JSON schema). The `N/A` modules vary: `OPP-502` 4/5 feasibility/4/5 effort (light), `OPP-1705` 3/5 & 3/5, `OPP-1604` 2/5 & 2/5 (harder parsing). Dependency risk is mainly semantic (coordinate/unit/elevation conventions, engine portability), not methodological.

**6. Evidence confidence and limitations**

Two MEDIUM anchors, three INSUFFICIENT optional modules. `OPP-04` is supported by report claims across STREAM-001–003 with timestamp variations; `OPP-07`'s revisions are not shown to be a failure. `OPP-1604`'s chronology/dependency claims are unresolved (`OBS-1607`) and `OPP-1705` is an idea-only record (`OBS-1711`, classified INFERRED by source). The concept must not treat STREAM-003's "studs per player" idea as a validated formula.

**7. Prioritisation rationale**

`PC-08` is **3rd**. Its two MEDIUM-confidence anchors are among the better records in the ranking (`64` at rank 4 and `61` at tied 6th) and they form the most self-contained design-stage workflow in the portfolio — this puts it clearly above the mid-table concepts. It is **below `PC-01`** and **`PC-07`** because 60% of its members are `N/A` (so the concept as proposed is more speculative than its two anchors imply), its top anchor is 4 points below `PC-07`'s, and its optional modules pull in three unrelated input modes; and it is **barely above `PC-03`**, a genuine close call discussed in Part C.

---

### B9. PC-09 — Creator Prompt & Art-Direction Assistant

*Classification: standalone product concept (modular language/prompt layer).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1202`](opportunities/discovered/OPP-1202-casual-to-pro-prompt-translator-glossary.md) | 38 | 51/100 | Medium | MEDIUM | 2 / 2 | 3 / 3 |
| [`OPP-804`](opportunities/discovered/OPP-804-voice-alias-phonetic-dictionary.md) | 38 | 51/100 | Medium | LOW | 2 / 2 | 3 / 3 |
| [`OPP-1104`](opportunities/discovered/OPP-1104-visual-style-extractor-prompt-compiler.md) | 56 | 47/100 | Low | LOW | 2 / 2 | 3 / 2 |
| [`OPP-1301`](opportunities/discovered/OPP-1301-engine-aware-prompt-buzzword-reality-check-linter.md) | 68 | 41/100 | Low | LOW | 2 / 2 | 2 / 2 |

- **Highest-ranked contributors:** `OPP-1202` and `OPP-804`, tied at score rank 38 (`51/100`, Medium; MEDIUM and LOW respectively).
- **Lowest-ranked contributor:** `OPP-1301` (`41/100`, Low, LOW) — score rank 68.
- **Distribution:** weak and tightly clustered: 51, 51, 47, 41 across four records, with 1 MEDIUM and 3 LOW confidence. Two Low-band members. No High, no `N/A`.
- **Interpretation of the distribution:** the core of the concept is the `S-02` duplicate-risk pair (`OPP-1202` 51, `OPP-1104` 47), which the Phase 5A/5B analysis flags as likely the *same underlying capability*. If the duplicate risk resolves toward one record, the concept shrinks to a single Medium anchor plus two low-confidence optional modules.

**2. Problem importance**

Non-technical creators struggle to name graphics/engine concepts, translate casual rants or reference images into engine-usable prompts, filter fake or obsolete rendering buzzwords, and prevent speech-to-text from mangling codenames. Phase 4B severity 2/5 and workflow 2/5 across all four records — minor friction, low recurrence (1–2/5). This is communication friction, not workflow interruption.

**3. Product coherence**

Coherent as a pre-send language layer: casual/visual intent → accurate engine prompt (`S-02`), extended by a buzzword linter (`OPP-1301`, explicitly framed as an extension of `OPP-1202`) and an optional upstream STT-hygiene module (`OPP-804`, which could ship standalone as a preset). Essential: the `S-02` pair. Supporting/optional: `OPP-1301`, `OPP-804`. Boundaries are carefully preserved: not `OP-001` command aliases (`PC-05`, different mechanism), not video reference slots (`PC-15`), not lighting presets (`Part F`), not legal de-branding (`OPP-1303`, deferred). Dependencies: outputs feed any downstream agent workspace; `OPP-1301` needs versioned engine documentation; `OPP-1202` raises image-licensing questions.

**4. Potential usefulness**

Plausible for non-technical creators: a visual terminology board and a rant-to-prompt translator address a real gap in vocabulary, and STT alias correction is a small but concrete utility. Stated as potential: whether structured prompts actually improve outcomes over plain prompts with reference images is explicitly unresolved; what the reported `in-your-own-words` skill already does is unknown; whether `OPP-1301`'s buzzwords are truly invalid or version-dependent is unconfirmed.

**5. Implementation considerations**

Phase 4B feasibility 3/5 and effort 3/5 for `OPP-1202` and `OPP-804`, 3/5 and 2/5 for `OPP-1104`, 2/5 and 2/5 for `OPP-1301`. The concept is technically light (text/image tooling), with no destructive or provider-billing dependencies; the real work is curated terminology and engine documentation rather than engineering. `OPP-1301`'s low scores reflect the difficulty of maintaining accurate engine-version-specific jargon rules, not implementation cost.

**6. Evidence confidence and limitations**

One MEDIUM, three LOW. **`S-02` is the highest-priority ambiguity in Phase 5A**: the register flags `OPP-1202` as a possible duplicate of `OPP-1104`; both IDs are preserved unmerged; inputs differ (spoken rant vs reference screenshots) and Phase 3 dissents on equivalence. Duplicate risk must not be double-counted. `OPP-804`'s OBS-808/OBS-908 bundle may contain different issues (alias vs filler). `OPP-1301`'s disputed terminology was not technically checked.

**7. Prioritisation rationale**

`PC-09` is **10th**. It is coherent, low-risk and technically light, but its evidence is thin: no record above 51, three LOW-confidence members, severity 2/5 throughout, and a core that may collapse from two records to one under the `S-02` duplicate question. It sits above `PC-15` and `PC-11`, which have lower or single-source evidence, and below every concept that offers either a stronger anchor or a more consequential problem.

---

### B10. PC-10 — Playtest Session Control & QA Workbench

*Classification: potential integrated product (explicitly modular components; engine-specific implementations required).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-05`](opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md) | 16 | 57/100 | Medium | LOW | 3 / 3 | 3 / 3 |
| [`OPP-202`](opportunities/discovered/OPP-202-playtest-safe-ai-edits.md) | 19 | 56/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-803`](opportunities/discovered/OPP-803-roblox-qa-teleport-spawn-panel.md) | 25 | 54/100 | Medium | LOW | 2 / 2 | 4 / 4 |
| [`OP-004`](opportunities/discovered/OP-004-post-playtest-audio-state-qa-checklist.md) | 25 | 54/100 | Medium | MEDIUM | 2 / 2 | 4 / 4 |
| [`OPP-303`](opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md) | 33 | 53/100 | Medium | LOW | 3 / 3 | 2 / 2 |
| [`OPP-402`](opportunities/discovered/OPP-402-ui-zone-state-visibility-matrix.md) | 38 | 51/100 | Medium | LOW | 2 / 2 | 4 / 4 |
| [`OPP-1203`](opportunities/discovered/OPP-1203-f5-live-physics-gameplay-tuner.md) | 48 | 49/100 | Low | LOW | 2 / 2 | 3 / 3 |
| [`OP-002`](opportunities/discovered/OP-002-studio-play-mode-handoff.md) | 58 | 46/100 | Low | LOW | 2 / 2 | 3 / 3 |
| [`OPP-206`](opportunities/discovered/OPP-206-private-playtest-collaboration.md) | 58 | 46/100 | Low | LOW | 2 / 2 | 3 / 3 |

- **Highest-ranked contributor:** `OPP-05` (`57/100`, Medium, LOW) — score rank 16.
- **Lowest-ranked contributors:** `OP-002` and `OPP-206`, tied at score rank 58 (`46/100`, Low, LOW).
- **Distribution:** the **widest and largest** concept — 9 records spanning 57 down to 46, all in the Medium or Low bands (no `N/A`, no High). Confidence is heavily LOW: 2 MEDIUM, 7 LOW. Three Low-band members. Band composition: 6 Medium, 3 Low.
- **Interpretation of the distribution:** size does not help here. No member reaches 59; the top is a LOW-confidence composite; most members cluster at 51–57 (Medium, LOW) and three sit in the Low band. Phase 5B deliberately describes it as four independent component tracks rather than one capability.

**2. Problem importance**

Creators testing AI-built games report unsaved places before destructive AI runs, Play-mode contention between human testing and agent edits, blocked playtests, multiplayer spawn issues, tedious walking/restarting to reach test content, lingering audio/pause-state bugs, and out-of-context UI banners. Severity 3/5 for the top few (`OPP-05`, `OPP-202`, `OPP-303`) and 2/5 for the rest; workflow 2–3/5. These are real but individually modest playtest frictions spread across also-modest failure modes.

**3. Product coherence**

Coherent only at the *track* level. The four component tracks — contention/safe-edit (`F-09`), checkpoints/queue/access, in-game QA and live tuning, and state/UI checklists — all concern the active playtest lifecycle, but they need **different engines and implementations** (Roblox Luau/Studio plugins vs UE5/Unity for `OPP-1203`) and different data. Essential: `OPP-202`/`OP-002` (contention), `OPP-05` (checkpoint/QA). Supporting: `OPP-303`, `OPP-803`, `OP-004`, `OPP-402`, `OPP-1203`, `OPP-206`. Many dependencies: Studio MCP `save_place`/playtest APIs, `StudioTestService`, Version History, Team Create, bindable game constants. Feedback capture (`PC-11`) and scene linting (`PC-12`) are correctly split out.

**4. Potential usefulness**

Each module is individually plausible and `OPP-202`'s play-mode-safe edit staging addresses a concrete, relatable friction. But the practical value of the *workbench as a whole* is less than the sum of its modules, and Phase 4B already judged the Phase 3 playtest umbrella "useful as a broad research umbrella, but weak as a single product concept". Native Roblox MCP `stop_playtest`/`save_place` may already cover parts of `OPP-202`/`OPP-05`.

**5. Implementation considerations**

Phase 4B feasibility/effort are mixed: `OPP-05`, `OPP-202`, `OPP-803`, `OP-004`, `OPP-402` at feasibility 3–4/5 and effort 3–4/5; `OPP-303` at 2/5, 2/5; `OPP-1203` and `OP-002` and `OPP-206` at 3/5, 3/5. The complexity is **breadth**, not depth: nine modules needing engine-specific hooks, plus composites (`OPP-05`, `OPP-303`) that may split. Phase 5B also notes `OPP-1203`'s cross-engine complexity was understated as Low in source.

**6. Evidence confidence and limitations**

2 MEDIUM / 7 LOW — the weakest confidence profile of the larger concepts. `OPP-05` is composite (unsaved place vs `Lighting.Technology` vs walkability) and LOW; `OPP-303` is composite (spawn smoke test vs FIFO contention vs multiple Studio copies); `OPP-1203`'s "reset all" claim is unreproduced; `OPP-206` may be answered by existing Team Create docs. `OPP-05`'s sparse title-bar samples do not establish continuous unsaved state or data loss.

**7. Prioritisation rationale**

`PC-10` is **8th** — the top of the "broad and complex" tier. It is ahead of `PC-09`/`PC-13` and the lower half because it contains nine real, mostly-scoreable records with two MEDIUM-confidence members and addresses the live testing moment at the centre of the creator workflow; it is **behind `PC-04`** despite having nearly twice the members, because `PC-04`'s strongest anchor (`OPP-302`, 61, MEDIUM) is better supported than anything in `PC-10`. It is below the top tier because **no member exceeds 57**, its confidence is dominated by LOW, its nine records are four loosely coupled engine-specific tracks rather than one coherent product, and the concept's breadth multiplies integration work without clear core synergy — precisely the Phase 4B "weak as a single product" warning. If pursued, individual modules (notably `OPP-202`, `OPP-05`) are the sensible units.

---

### B11. PC-11 — Narrated Playtest Feedback Reporter

*Classification: standalone product concept (lightweight companion app / optional plugin).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1204`](opportunities/discovered/OPP-1204-visual-playtest-recorder-annotator.md) | 35 | 52/100 | Medium | MEDIUM | 2 / 2 | 3 / 3 |
| [`OPP-401`](opportunities/discovered/OPP-401-voice-to-spatial-playtest-bug-reporting.md) | 65 | 44/100 | Low | LOW | 2 / 2 | 2 / 2 |

- **Highest-ranked contributor:** `OPP-1204` (`52/100`, Medium, MEDIUM) — score rank 35.
- **Lowest-ranked contributor:** `OPP-401` (`44/100`, Low, LOW) — score rank 65.
- **Distribution:** the smallest evidence base alongside `PC-02`: two records, one mid-Medium (MEDIUM) and one Low (LOW). Severity 2/5 and workflow 2/5 for both; recurrence 1/5 for both.
- **Interpretation of the distribution:** two low-impact records forming one clean workflow. The concept's anchor (`OPP-1204`) has the notable property that the workflow is *already being done manually* — a clip was recorded during the stream — which is why workflow impact is rated only 2/5.

**2. Problem importance**

Verbal-only walkthrough feedback during playtests is proposed to lose spatial and temporal precision and requires manual relaying into task lists. Phase 4B rates severity 2/5 ("precision loss is plausible, not demonstrated") and workflow 2/5 ("a manual clip was recorded, suggesting an existing workaround"). This is a convenience/efficiency problem, not a blocking one.

**3. Product coherence**

Clean two-record coherence (`F-03`): both convert narrated tester observations into structured, located agent tickets — live hotkey capture with spatial telemetry (`OPP-401`) vs post-hoc clip annotation with keyframes (`OPP-1204`). Both members are essential; the open question is whether the two capture modes are one product with two modes or two different workflows. The concept is **engine-agnostic and separable** from `PC-10` (engine-coupled session control) and `PC-12` (static scene checks), which is a genuine design strength. Dependencies: optional shared session/build metadata with `PC-10` (`I-3`) and ticket routing to `PC-04`; nothing mandatory.

**4. Potential usefulness**

Narrated, spatially located bug reports are a plausible efficiency gain over typed problem descriptions, and the concept could sit alongside ordinary screen-recording or issue-tracking workflows. Strong caveat: the report itself shows existing bespoke tools (Thariq's animation editor and storyboard feedback board) and ordinary screen recorders plus vision-capable agents, so the **productisation gap is unverified** — the workflow is already achievable.

**5. Implementation considerations**

Phase 4B feasibility 3/5 and effort 3/5 for `OPP-1204`; 2/5 and 2/5 for `OPP-401`. Capture is standard; aligning spoken complaints to extracted frames and pulling engine spatial telemetry are the uncertain parts. Speech-to-complaint alignment reliability and microphone/screen-capture consent are open. No destructive or billing dependencies.

**6. Evidence confidence and limitations**

One MEDIUM, one LOW. `OPP-1204` is MEDIUM but rests on very sparse visual sampling; STREAM-010's `#13:01:18:00` citation is a documented mismatch (`OBS-1304` z-fighting) and is **not** corroboration. `OPP-401`'s 21:45 relay falls outside its OBS window and no failed ticket is shown. Neither record demonstrates a failed text-only report.

**7. Prioritisation rationale**

`PC-11` is **13th**. It is coherent, low-risk and engine-agnostic, but its evidence is weak and low-impact: severity 2/5 throughout, a manual workaround already exists, and existing tools may cover most of the need. It sits above only `PC-14` and `PC-15`; it is below `PC-12` in a close call (Part C) because `PC-12`'s three consistently Medium-band records and uniformly higher severity outweigh `PC-11`'s single MEDIUM-confidence record.

---

### B12. PC-12 — Scene Geometry & Placement QA Suite

*Classification: component-based concept (explicitly engine-split validator modules).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-09`](opportunities/discovered/OPP-09-roblox-scene-quality-checks.md) | 19 | 56/100 | Medium | LOW | 3 / 3 | 3 / 2 |
| [`OPP-304`](opportunities/discovered/OPP-304-studio-performance-biome-validator.md) | 25 | 54/100 | Medium | LOW | 3 / 3 | 3 / 2 |
| [`OPP-1302`](opportunities/discovered/OPP-1302-automated-coplanar-z-fighting-mesh-detector.md) | 47 | 50/100 | Medium | LOW | 3 / 3 | 2 / 2 |

- **Highest-ranked contributor:** `OPP-09` (`56/100`, Medium, LOW) — score rank 19.
- **Lowest-ranked contributor:** `OPP-1302` (`50/100`, Medium, LOW) — score rank 47.
- **Distribution:** three records, all Medium band, **all LOW confidence** (0 MEDIUM, 0 HIGH), all composite or audio-reported, spread 56/54/50. No `N/A`, no Low band.
- **Interpretation of the distribution:** consistent but low-confidence throughout — the mirror image of `PC-01`. The scores are uniform and respectable, but **nothing in the concept is better than LOW confidence**, and the anchor score (56) is the lowest "highest-ranked contributor" of any concept except `PC-02` (51), `PC-09` (51) and `PC-11` (52), level with `PC-14` (56).

**2. Problem importance**

AI-assembled 3D levels are reported to suffer recurring scene defects caught only during manual playtests: overlapping/coplanar z-fighting panels, terrain/road clipping, interior clearance/collision issues, biome-inconsistent vegetation with exposed obstructing roots, and heavy un-LOD'd procedural foliage. Phase 4B severity 3/5 and workflow 3/5 across all three — a noticeable quality problem.

**3. Product coherence**

Coherent mechanically (all three inspect assembled world geometry and placement rather than individual asset files), but **the engine split is real and unresolved**: `OPP-09` and `OPP-304` target Roblox Studio/Luau while `OPP-1302` targets Blender/UE5. All three members are essential (only two modules, `PC-12.1` and `PC-12.2`). Boundaries are clear: per-asset validators (`PC-14`), host resources (`PC-07`), profilers (Part F) and lighting (`C-10`, Part F) are separate; `OPP-902`/`OPP-1103` in `PC-14` are asset-level analogues. Optional `I-3` trigger between generation and playtest.

**4. Potential usefulness**

Deterministic geometry checks that catch flicker and clearance defects before human playtesting are an attractive idea and reuse familiar static-analysis patterns. Stated as potential: several `OPP-09` defect classes may not be machine-detectable, the `<1 mm` coplanar threshold is untested and may not transfer across scales/engines, and whether the z-fighting claims are reproducible in saved scenes is unresolved — most cited timestamps are audio-only or outside visual windows.

**5. Implementation considerations**

Phase 4B feasibility 3/5 and effort 2/5 for `OPP-09` and `OPP-304`; 2/5 and 2/5 for `OPP-1302`. `OPP-304` is composite (performance/LOD profiling vs biome/root placement). A reliable multi-defect scene plugin is moderately complex, and the engine split may force two separate plugins sharing only rule documentation. No destructive or billing APIs, but engine-specific APIs and geometry algorithms carry real uncertainty.

**6. Evidence confidence and limitations**

**All three LOW**, all affected by the same class of problem: `OPP-09`'s cited visual-defect anchors fall partly outside stated sample windows and the absence of a linter is inferred; `OPP-304` is composite and partly audio-only; `OPP-1302`'s defect and cause are audio-reported and the threshold was not tested. The concept is therefore **uniformly plausible and uniformly unverified**.

**7. Prioritisation rationale**

`PC-12` is **12th**. It is a clean, internally coherent concept with consistent Medium-band scores — but every member is LOW confidence, the highest anchor is 56 (well below `PC-01`/`PC-07`/`PC-08`), all three records carry unreproduced defect claims or audio-only evidence, and the engine split undermines the "suite" premise. It sits below `PC-02`, `PC-09`, `PC-13` and the rest of the upper table, which have at least one better-supported or higher-scoring record; it sits above `PC-11`, `PC-14` and `PC-15` because its three scores are consistently in the Medium band without `N/A` members and it does not depend on a single video or a single unverified mechanism.

---

### B13. PC-13 — 3D Asset Review, Comparison & Version Gallery

*Classification: standalone product concept (human visual judgment & asset-history surface).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-801`](opportunities/discovered/OPP-801-blind-ab-3d-model-evaluator.md) | 5 | 62/100 | Medium | MEDIUM | 3 / 3 | 4 / 3 |
| [`OPP-1704`](opportunities/discovered/OPP-1704-2d-3d-art-style-cohesion-gate.md) | 19 | 56/100 | Medium | MEDIUM | 3 / 3 | 3 / 3 |
| [`OPP-603`](opportunities/discovered/OPP-603-roblox-asset-showroom-generator.md) | 25 | 54/100 | Medium | LOW | 2 / 2 | 4 / 4 |
| [`OP-007`](opportunities/discovered/OP-007-model-version-gallery-and-rollback.md) | 48 | 49/100 | Low | LOW | 2 / 2 | 4 / 3 |
| [`OPP-1206`](opportunities/discovered/OPP-1206-sequential-style-variant-batch-runner.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 3 / 2 |

- **Highest-ranked contributor:** `OPP-801` (`62/100`, Medium, MEDIUM) — score rank 5.
- **Lowest-ranked contributor:** `OPP-1206` (`N/A`, Needs further evidence, INSUFFICIENT) — optional supporting member.
- **Distribution:** one strong MEDIUM anchor at rank 5, a second MEDIUM record (`OPP-1704` 56, tied 19th), a MEDIUM-band LOW record (`OPP-603` 54), a LOW/LOW (`OP-007` 49) and one `N/A` optional. Confidence: 2 MEDIUM, 2 LOW, 1 INSUFFICIENT.
- **Interpretation of the distribution:** the top is strong — `OPP-801` at 62 is the fifth-highest comparable score in the ranking and one of only a handful of MEDIUM-confidence records in the top ten — with a solid second MEDIUM record. Unlike `PC-08`, the weak end is a single optional `N/A` member, not 60% of the concept.

**2. Problem importance**

Creators iterating on AI-generated 3D assets report no fair blind comparison between generators before spending credits, jarring 2D→3D style-cohesion regressions on asset swaps, incomplete in-world showcase areas, difficulty viewing earlier intermediate character iterations side by side, and ad-hoc requests for sequential style variants. Phase 4B severity 3/5 and workflow 3/5 for `OPP-801`/`OPP-1704`, 2/2 for the gallery records — a quality-and-waste problem at the review stage.

**3. Product coherence**

Coherent as a human visual-judgment surface: side-by-side comparison with approval (`F-12`: `OPP-801` blind A/B + `OPP-1704` style-cohesion gate), an in-engine showroom (`OPP-603`), version gallery and rollback (`OP-007`), and an optional style-variant batch runner (`OPP-1206`, `N/A`). Essential: `OPP-801` and `OPP-1704`. Supporting: the gallery/showroom pair and the optional batch runner. It is cleanly split from automated asset checks (`PC-14`) and upstream sourcing (Part F). Optional `I-4` links visual approval outputs to `PC-14`; `OPP-904` hashes could be shared with `OP-007`; `OPP-1206` touches `PC-07` VRAM and `PC-06` cost. Key unresolved: whether one asset-identity schema can span GLB/Three.js previews, Blender/UE5 and Roblox Studio.

**4. Potential usefulness**

Fair blind comparison before spending generator credits and a versioned visual review space are concrete, appealing benefits. Stated as potential: whether an intermediate model was actually overwritten (`OP-007`) or whether it was a comparison preference is unconfirmed; the `OPP-1206` request ended before execution so its VRAM framing is borrowed from `OPP-601`, not observed.

**5. Implementation considerations**

Phase 4B feasibility 4/5 and effort 3/5 for `OPP-801`; 3/5 & 3/5 for `OPP-1704`; 4/5 & 4/5 for `OPP-603`; 4/5 & 3/5 for `OP-007`; 3/5 & 2/5 for `OPP-1206`. Comparison/gallery features are among the more buildable ideas in the portfolio, but they depend on identifying and previewing assets across three different toolchains — the same asset-schema question that limits `PC-14`. `OPP-1206`'s sequential batch execution against paid generators adds cost dependencies absent from the rest.

**6. Evidence confidence and limitations**

2 MEDIUM / 2 LOW / 1 INSUFFICIENT. `OPP-801` has `recurrence 1/5` and `OBS-1208` is not corroboration; `OPP-1704`'s before/after views are sparsely sampled and style is subjective (chat reaction is not technical corroboration); `OP-007` is an audio-only request with the unresolved `OBS-1309` mapping conflict; `OPP-1206` is a request with no execution.

**7. Prioritisation rationale**

`PC-13` is **9th**. `OPP-801` at rank 5 with MEDIUM confidence is a strong single anchor — better than the highest member of `PC-10`, `PC-11`, `PC-12` or `PC-14` — but the concept loses ground because its remaining members are diffuse in purpose (generator fairness, style gating, showroom, version history, batch variants), its confidence profile is mixed, and its shared asset-schema dependency is unresolved. It is a narrow, well-scoped *slice* (`OPP-801`/`OPP-1704` side-by-side review) that ranks lower as the five-record surface proposed.

---

### B14. PC-14 — Asset Preflight, Upload Integrity & Sanity Pipeline

*Classification: standalone product concept (modular CLI / script / pre-import validator pipeline).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-904`](opportunities/discovered/OPP-904-roblox-upload-idempotency-guard.md) | 19 | 56/100 | Medium | LOW | 3 / 3 | 3 / 3 |
| [`OP-003`](opportunities/discovered/OP-003-roblox-asset-upload-preflight.md) | 25 | 54/100 | Medium | LOW | 3 / 3 | 3 / 2 |
| [`OPP-902`](opportunities/discovered/OPP-902-multi-angle-3d-depth-checker.md) | 38 | 51/100 | Medium | LOW | 3 / 3 | 2 / 2 |
| [`OPP-1103`](opportunities/discovered/OPP-1103-modular-character-rigging-sanity-checker.md) | 52 | 48/100 | Low | LOW | 3 / 3 | 2 / 2 |
| [`OPP-403`](opportunities/discovered/OPP-403-blender-hard-edge-smoothing-export.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 4 / 4 |
| [`OPP-1502`](opportunities/discovered/OPP-1502-base-mesh-material-skin-lock.md) | — | N/A | Needs further evidence | INSUFFICIENT | N/A / N/A | 2 / 2 |

- **Highest-ranked contributor:** `OPP-904` (`56/100`, Medium, LOW) — score rank 19.
- **Lowest-ranked contributors:** `OPP-403` and `OPP-1502` — both `N/A`, Needs further evidence, INSUFFICIENT.
- **Distribution:** six records, **no MEDIUM confidence anywhere**: 4 LOW, 2 INSUFFICIENT. Scores 56, 54, 51, 48 plus two `N/A`. No High band; only one Low-band scored record (`OPP-1103` 48). Composite anchoring: `OP-003` and `OPP-1103` are both composites.
- **Interpretation of the distribution:** Phase 5B's own observation is decisive here — "every single member carries LOW or INSUFFICIENT confidence". It is the **largest concept with the weakest confidence ceiling**: no member is better than LOW, and two of six are `N/A`.

**2. Problem importance**

Assets moving through Blender, AI generators, UE5/MetaHuman and Roblox uploads face duplicate/unconfirmed/diverged uploads, permanent-upload and scale/colour drift warnings, flat "cardboard/slab" geometry defects that pass front previews, mismatched character textures/rigs, smoothing/normal issues, and unintended geometry changes during material-only requests. Phase 4B severity 3/5 and workflow 3/5 for the four scored records — a noticeable asset-quality risk; the two `N/A` members show no demonstrated failure.

**3. Product coherence**

Coherent as deterministic, automated file/asset validation at export, import, swap and upload moments. Essential: `PC-14.1` upload idempotency (`OPP-904`), `PC-14.2` staging/normalization (`OP-003`), `PC-14.3` pre-import depth (`OPP-902`). Supporting: `OPP-1103` (character rigging composite), `OPP-403` and `OPP-1502` (`N/A`). The boundary against `PC-13` (human visual review) and `PC-12` (whole-scene checks) is one of the clearest in the portfolio. Dependencies: `PC-13` via optional `I-4`; `OP-003` consumes approved staging paths related to `PC-01` (`OPP-06`); Roblox Open Cloud and MetaHuman/Epic OAuth policies are unverified; the `OBS-1310` `OPP-902`/`OPP-1103` mapping conflict persists.

**4. Potential usefulness**

Upload-idempotency guarding and multi-angle depth pre-checks are concrete, testable propositions with clear waste-avoidance value (duplicate uploads, repeated failed jobs). Stated as potential: `OPP-1502`'s mesh-history premise is unestablished (different silhouettes do not prove mutation), `OPP-403` is a single relayed tip with no defective asset shown, and Roblox dry-run/idempotent upload semantics are unknown.

**5. Implementation considerations**

Phase 4B feasibility/effort: `OPP-904` 3/5 & 3/5; `OP-003` 3/5 & 2/5 (composite, substantial); `OPP-902` 2/5 & 2/5; `OPP-1103` 2/5 & 2/5 (composite); `OPP-403` 4/5 & 4/5; `OPP-1502` 2/5 & 2/5. The pipeline spans **four toolchains** (Blender, UE5/MetaHuman, Roblox, AI generators) plus two composite records and an OAuth/upload API surface — the highest integration breadth alongside `PC-10`, without `PC-10`'s usable low-band anchors.

**6. Evidence confidence and limitations**

4 LOW / 2 INSUFFICIENT. `OP-003` bundles permanent-upload, import drift, stale folder and OBS-blocked dialog; `OPP-1103` bundles Epic OAuth rejection, MetaHuman export and skin-tone mismatch (the skin-tone claim rests on one compressed frame at `48:20`); `OPP-904`'s upload totals and causes are unverified; `OPP-902`'s `OBS-1310` mapping conflicts with `OPP-1103`. No member reaches MEDIUM confidence.

**7. Prioritisation rationale**

`PC-14` is **14th**. It is a well-boundaried, mechanistically sensible idea, but it is the weakest-evidenced concept of any size: six records, none above 56, none better than LOW confidence, two composite records, two `N/A` records and a four-toolchain integration surface. It sits below `PC-12` because `PC-12` at least has three consistently Medium-band records without `N/A` members, and above only `PC-15` on the strength of its clearer boundary and absence of single-video dependence.

---

### B15. PC-15 — AI Video Storyboard, Reference & Finishing Suite

*Classification: potential integrated product (single-source modular workflow; NOT a validated suite requirement).*

**1. Opportunity ranking profile**

| Opportunity | Phase 4B score rank | Score (Phase 4B) | Phase 4B band | Confidence | Severity / workflow | Feasibility / effort |
|---|---:|---:|---|---|---|---|
| [`OPP-1402`](opportunities/discovered/OPP-1402-ai-video-storyboard-splitter-shot-reroll-studio.md) | 10 | 59/100 | Medium | LOW | 3 / 4 | 3 / 2 |
| [`OPP-1403`](opportunities/discovered/OPP-1403-multi-reference-video-prompt-builder.md) | 35 | 52/100 | Medium | LOW | 2 / 3 | 3 / 3 |
| [`OPP-1404`](opportunities/discovered/OPP-1404-ai-anime-post-mix-styled-subtitle-tool.md) | 58 | 46/100 | Low | LOW | 2 / 2 | 3 / 3 |

- **Highest-ranked contributor:** `OPP-1402` (`59/100`, Medium, LOW) — score rank 10.
- **Lowest-ranked contributor:** `OPP-1404` (`46/100`, Low, LOW) — score rank 58.
- **Distribution:** three records, scores 59/52/46, **all LOW confidence**, **all from a single video** (STREAM-010 Video 14), with substantial transcript-only coverage gaps and timestamp caveats. `OPP-1404` is a composite. No `N/A`, no MEDIUM confidence.
- **Interpretation of the distribution:** `OPP-1402` is a respectable Medium-band score at tied rank 10, so the concept is not empty — but the entire concept's evidence base is **one stream report from one video**, which is the narrowest provenance in the portfolio. `OPP-1401` (51, LOW) belongs primarily to `PC-06` and is only cross-linked here.

**2. Problem importance**

A single stream report describes end-to-end friction producing short AI-generated anime episodes: long monolithic prompts yielding stitched five-second hallucinations, mixed or forgotten typed references with manual `yt-dlp` frame clipping, fullscreen preview issues, script-logic slips, and complaints about generated SFX, missing music, dub quality and bulky subtitles. Phase 4B severity 3/5 and workflow 4/5 for `OPP-1402` (workflow impact the highest single rating in the concept), 2/3 for `OPP-1403`, 2/2 for `OPP-1404` — the problem matters within a workflow that is **outside the game-creation core** the rest of the portfolio addresses.

**3. Product coherence**

Narratively coherent (script → references → shots → finishing) — `OPP-1403`'s record explicitly cites pairing with `OPP-1402`, and `OPP-1404` is the finishing stage. Essential: `PC-15.1`/`PC-15.2`; supporting/composite: `OPP-1404`. But Phase 3, Phase 4B and Phase 5B all caution this **does not require one integrated product**: the modules may be better as standalone micro-tools, and `OPP-1404` bundles audio mixing and subtitle styling. Dependencies: `OPP-1401` in `PC-06` is an essential adjacent spend/cancel stage; `yt-dlp` frame clipping raises unreviewed terms/rights issues; provider API support (e.g. `Kling` model/shot controls) is untested.

**4. Potential usefulness**

Shot-level storyboard/reroll control and typed reference slots are plausible productivity gains for AI-video producers, and `OPP-1402`'s workflow-impact rating (4/5) suggests the current iteration loop is genuinely cumbersome. Stated as potential: whether provider APIs support shot continuity or clean audio stems, whether automated YouTube frame clipping is lawful, and how existing storyboard/NLE/AI-video editors compare are all unresolved; most `OBS-1403`–`OBS-1405` timestamps fall outside visual windows.

**5. Implementation considerations**

Phase 4B feasibility 3/5 and effort 2/5 for `OPP-1402` (providers, rendering and media pipeline are substantial); 3/5 & 3/5 for `OPP-1403`; 3/5 & 3/5 for `OPP-1404`. The concept depends on paid async video-generation provider APIs, FFmpeg and media handling — an entirely different domain from the Roblox/UE5 agent workflow, with real provider and rights unknowns. No engine tooling is reusable.

**6. Evidence confidence and limitations**

**All LOW**, all from STREAM-010 Video 14; `OPP-1404` is composite; `OBS-1403`'s header/evidence/window ranges differ; `OPP-1403` has a `25:45` vs `25:55` endpoint discrepancy; all `OPP-1404` complaint intervals are audio-only. Phase 4B notes "their adjacency in one video is not recurrence or validation".

**7. Prioritisation rationale**

`PC-15` is **15th** (last). It is the only concept whose entire evidence base comes from one video, with all-LOW confidence, a composite member, and a domain (AI video production) that sits outside the game-creation workflow that unites the other 14 concepts. `OPP-1402` at 59 is respectable, but a single-video base cannot justify placing this concept above others that have multiple records, mixed confidence and cross-stream support. It is a legitimate standalone micro-tool candidate in a different domain — not a rejected idea.

---

## Part C — Final Product Priority Order

### C1. Ordered list (all 15 concepts)

The table below is this phase's deliverable priority order, **highest priority at position 1**. It is a reasoned ordinal ordering, not a computed score: the "Phase 4B score ranks / scores / band mix / confidence mix" columns transcribe existing individual Phase 4B values as evidence context only, and **no product-level score, average, band or confidence grade exists or should be inferred**. Every listed opportunity remains `DISCOVERED / UNVALIDATED`; every product concept remains unvalidated and unapproved; **a lower position is not rejection or unsuitability**.

| Position | Concept ID & name | Classification | Primary opportunities (essential, then supporting/optional `N/A`) | Phase 4B score ranks | Phase 4B scores | Band mix | Confidence mix |
|---:|---|---|---|---|---|---|---|
| 1 | `PC-01` — AI Coding Workspace Preflight & Target Guard | Standalone product concept | `OPP-1003`, `OPP-1101`, `OPP-06`, `OPP-01`, `OPP-03`, `OPP-501` | 1, 1, 6, 16, 19, 48 | 69, 69, 61, 57, 56, 49 | 3 Medium / 2 High / 1 Low | 6 MEDIUM |
| 2 | `PC-07` — Local Machine Resource & Storage Manager | Standalone product concept | `OPP-601`, `OPP-1701`, `OPP-1602` | 3, 10, 10 | 68, 59, 59 | 2 Medium / 1 High | 2 MEDIUM / 1 LOW |
| 3 | `PC-08` — Game Design Brief & Spatial Layout Workspace | Potential integrated product | `OPP-04`, `OPP-07`; optional: `OPP-502` (`N/A`), `OPP-1604` (`N/A`), `OPP-1705` (`N/A`) | 4, 6 | 64, 61 (+3 `N/A`) | 3 N/A / 2 Medium | 3 INSUFFICIENT / 2 MEDIUM |
| 4 | `PC-03` — Parallel-Agent Observability Dashboard | Standalone product concept | `OPP-901`, `OPP-802`, `OPP-1001`; optional: `OPP-10` (`N/A`) | 10, 10, 38 | 59, 59, 51 (+1 `N/A`) | 3 Medium / 1 N/A | 2 MEDIUM / 1 LOW / 1 INSUFFICIENT |
| 5 | `PC-05` — Cross-Session Context Handoff & Project Memory Kit | Standalone product concept | `OPP-1201`, `OPP-404`, `OPP-08`, `OP-001`, `OPP-1105`; optional: `OPP-1205` (`N/A`) | 10, 19, 33, 35, 58 | 59, 56, 53, 52, 46 (+1 `N/A`) | 4 Medium / 1 Low / 1 N/A | 3 LOW / 2 MEDIUM / 1 INSUFFICIENT |
| 6 | `PC-06` — AI Spend Visibility & Pre-Execution Cost Guard | Standalone product concept | `OPP-02`, `OPP-1401`, `OPP-1703` | 16, 38, 65 | 57, 51, 44 | 2 Medium / 1 Low | 2 LOW / 1 MEDIUM |
| 7 | `PC-04` — Multi-Agent Routing & Coordination Plane | Potential integrated product | `OPP-302`, `OPP-301`, `OPP-1002`, `OPP-201`, `OPP-701` | 6, 25, 38, 52, 73 | 61, 54, 51, 48, 39 | 3 Medium / 2 Low | 3 MEDIUM / 2 LOW |
| 8 | `PC-10` — Playtest Session Control & QA Workbench | Potential integrated product | `OPP-05`, `OPP-202`, `OPP-803`, `OP-004`, `OPP-303`, `OPP-402`, `OPP-1203`, `OP-002`, `OPP-206` | 16, 19, 25, 25, 33, 38, 48, 58, 58 | 57, 56, 54, 54, 53, 51, 49, 46, 46 | 6 Medium / 3 Low | 7 LOW / 2 MEDIUM |
| 9 | `PC-13` — 3D Asset Review, Comparison & Version Gallery | Standalone product concept | `OPP-801`, `OPP-1704`, `OPP-603`, `OP-007`; optional: `OPP-1206` (`N/A`) | 5, 19, 25, 48 | 62, 56, 54, 49 (+1 `N/A`) | 3 Medium / 1 Low / 1 N/A | 2 MEDIUM / 2 LOW / 1 INSUFFICIENT |
| 10 | `PC-09` — Creator Prompt & Art-Direction Assistant | Standalone product concept | `OPP-1202`, `OPP-804`, `OPP-1104`, `OPP-1301` | 38, 38, 56, 68 | 51, 51, 47, 41 | 2 Medium / 2 Low | 3 LOW / 1 MEDIUM |
| 11 | `PC-02` — Delegated-Code Safety & Untrusted-Input Guard | Standalone product concept | `OPP-1106`, `OPP-602` | 38, 56 | 51, 47 | 1 Medium / 1 Low | 1 LOW / 1 MEDIUM |
| 12 | `PC-12` — Scene Geometry & Placement QA Suite | Component-based concept | `OPP-09`, `OPP-304`, `OPP-1302` | 19, 25, 47 | 56, 54, 50 | 3 Medium | 3 LOW |
| 13 | `PC-11` — Narrated Playtest Feedback Reporter | Standalone product concept | `OPP-1204`, `OPP-401` | 35, 65 | 52, 44 | 1 Medium / 1 Low | 1 MEDIUM / 1 LOW |
| 14 | `PC-14` — Asset Preflight, Upload Integrity & Sanity Pipeline | Standalone product concept | `OPP-904`, `OP-003`, `OPP-902`, `OPP-1103`; optional: `OPP-403` (`N/A`), `OPP-1502` (`N/A`) | 19, 25, 38, 52 | 56, 54, 51, 48 (+2 `N/A`) | 3 Medium / 2 N/A / 1 Low | 4 LOW / 2 INSUFFICIENT |
| 15 | `PC-15` — AI Video Storyboard, Reference & Finishing Suite | Potential integrated product | `OPP-1402`, `OPP-1403`, `OPP-1404` | 10, 35, 58 | 59, 52, 46 | 2 Medium / 1 Low | 3 LOW |

### C2. The order in words, with the main reason for each position

| Position | Concept | Main problem addressed | Main reason for its position | Important scope or dependency considerations |
|---:|---|---|---|---|
| **1** | `PC-01` AI Coding Workspace Preflight & Target Guard | Wrong workspace, wrong engine target, invisible folder permissions and setup gaps before an agent acts | Best combination in the portfolio: two High-band MEDIUM anchors (the ranking's top two scores), four more MEDIUM-confidence records, one coherent pre-run moment, read-only low-risk mechanics, no `N/A` members | Depends on each client/editor exposing path, folder and MCP health; `OPP-1004` (UE5 runtime recovery) is deliberately deferred; shares an optional pre-run hook with `PC-02` (`I-2`) |
| **2** | `PC-07` Local Machine Resource & Storage Manager | Workstation freezes/low memory, critically low disk space, risky cleanup requests | Best evidence *shape*: one High-band MEDIUM anchor (rank 3) plus two 59-scoring records, two cleanly layered halves, no `N/A` or Low-band members, low external dependency exposure, high practical utility | `OPP-601` cause is unproven (no telemetry) and rated effort 2/5; must never delete/relocate silently; strictly separate from provider spend (`PC-06`) and in-engine profilers (Part F) |
| **3** | `PC-08` Game Design Brief & Spatial Layout Workspace | Ad-hoc map sketches, re-explained marks, mid-build world-scale and scope churn, unstructured pitched briefs | Two solid MEDIUM-confidence anchors (rank 4 and tied 6th) forming a self-contained pre-build design workflow — but 3 of 5 members are `N/A` optional modules with unrelated input modes | Depends on unresolved coordinate/unit/elevation semantics and engine portability; optional handoffs to `PC-04` (`OPP-301`) and `PC-09`; economy modelling deferred (`F-D3`) |
| **4** | `PC-03` Parallel-Agent Observability Dashboard | Parallel GUI/headless agents whose status, stalling, token use and context composition are invisible | Two distinct MEDIUM-confidence opportunity anchors in the Medium band, one clear read-only workflow moment, no destructive dependencies, optional `N/A` member does not drag the core; sits just behind `PC-08` as a close call | Depends on vendor telemetry/status APIs and CLI log parsing — unverified; read-only scope kept separate from `PC-04`'s mutating controls and `PC-06`'s billing; `OPP-10` spatial controls inferred |
| **5** | `PC-05` Cross-Session Context Handoff & Project Memory Kit | Context exhaustion and compaction fear, lost durable decisions, re-explained shorthand, lingering rejected assets, hard-to-install loop skills | Four Medium-band records of similar modest weight, three of them technically light — but no record above 59, the central `S-01` pair is LOW-confidence and duplicate-risk, and the strongest member (`OPP-1201`) is an optional side component | `S-01` duplicate risk unmerged; native `CLAUDE.md`/`skills/`/`/compact` overlap unresolved; `OPP-1201` third-party licensing (CC-BY-4.0) and `PC-02` scanning hook; `OPP-1205` is `N/A` |
| **6** | `PC-06` AI Spend Visibility & Pre-Execution Cost Guard | Unclear provider balances and fast-burning spend, unverified job costs, remote render jobs continuing after stop | Clearest cross-stream recurrence in the corpus (`OPP-02`, recurrence 4/5) and a coherent three-moment design — but uniformly weak feasibility/effort (2/5 across all three) and only one MEDIUM record | Depends on provider billing/job/cancel APIs and OpenTelemetry — unverified; no guaranteed atomic kill switch; `OPP-1703` vs `OBS-1703` distinction preserved; strictly separate from `PC-07` and `OPP-1501` |
| **7** | `PC-04` Multi-Agent Routing & Coordination Plane | Misrouted prompts and lost chat ownership, hierarchy/scheduling blindness, uncoordinated concurrent edits, ad-hoc mailboxes | One genuinely competitive anchor (`OPP-302`, 61, MEDIUM) but a wide downward spread including the ranking's lowest comparable score, two composite records, and heavy interception/lock/bus implementation risk | Optional `I-1` with `PC-03`/`PC-05`; `OPP-301` could consume `PC-08` zones; `OBS-1102` conflict; no data loss documented, so no guaranteed lock enforcement claim; `OPP-701` bound for isolation |
| **8** | `PC-10` Playtest Session Control & QA Workbench | Unsaved places before destructive runs, Play-mode contention, blocked playtests, tedious test navigation, lingering audio/pause and UI-state bugs | Nine scoreable records and two MEDIUM members addressing the core testing moment — but no member above 57, confidence dominated by LOW, four loosely coupled engine-specific tracks, and the Phase 4B "weak as a single product" warning | Engine-specific (Roblox Luau/Studio vs UE5/Unity); depends on Studio MCP save/playtest APIs, `StudioTestService`, Version History, Team Create; composites `OPP-05`/`OPP-303` may split; feedback (`PC-11`) and scene QA (`PC-12`) kept separate |
| **9** | `PC-13` 3D Asset Review, Comparison & Version Gallery | No fair generator comparison before spend, style-cohesion regressions, incomplete showrooms, lost intermediate iterations, ad-hoc variant requests | Strong single anchor (`OPP-801`, 62, rank 5, MEDIUM) — but remaining members are diffuse in purpose, confidence is mixed, and the shared asset-identity schema across GLB/Blender/UE5/Roblox is unresolved | Optional `I-4` with `PC-14`; `OPP-1206` is `N/A` and would depend on paid generators plus `PC-07` VRAM; `OBS-1309` mapping conflict preserved; kept separate from deterministic checks (`PC-14`) |
| **10** | `PC-09` Creator Prompt & Art-Direction Assistant | Non-technical creators cannot name art/engine terminology, translate rants or reference images into prompts, or clean speech-to-text | Coherent, low-risk and technically light — but no record above 51, three LOW-confidence members, severity 2/5 throughout, and a core that may collapse from two records to one under the `S-02` duplicate question | `S-02` duplicate risk unmerged; `OP-001`/`OPP-804` mechanism distinction (`R-01`); `OPP-1301` depends on versioned engine docs; `OPP-1202` image licensing; `OPP-1303` legal de-branding deferred |
| **11** | `PC-02` Delegated-Code Safety & Untrusted-Input Guard | Broad agent permissions with unclear blast radius; pasting untrusted prompts, repos or `SKILL.md` into privileged agents | Thinnest evidence base (two records, no observed harm), weak feasibility/effort, and the highest cost of being wrong — a security control giving false assurance is worse than none | Client/OS/MCP enforcement unverified; no guaranteed prompt-injection prevention; optional hooks only into `PC-01` (`I-2`) and `PC-05` (`OPP-1201`); kept separate from `PC-01`, `OPP-702` and `OP-006` |
| **12** | `PC-12` Scene Geometry & Placement QA Suite | Overlapping/z-fighting geometry, clipping and clearance defects, biome-inconsistent vegetation and heavy foliage discovered only in playtests | Internally consistent Medium-band scores — but every member is LOW confidence, the top anchor is 56, all defects are audio-reported or outside sample windows, and the Roblox vs Blender/UE5 engine split undermines the suite premise | Engine-split validators likely two plugins; `OPP-09`/`OPP-304` composites; `<1 mm` threshold untested; optional `I-3` with `PC-10`/`PC-11`; kept separate from asset-level `PC-14` |
| **13** | `PC-11` Narrated Playtest Feedback Reporter | Verbal feedback loses spatial/temporal precision and needs manual relaying into agent tickets | Weak and low-impact evidence (severity 2/5 throughout, a manual workaround already exists) — but clean, bounded, engine-agnostic, with one MEDIUM-confidence anchor | Productisation gap unverified against existing recorders, vision-capable agents and bespoke tools; speech-to-frame alignment and capture consent open; `OPP-1204` mismatched STREAM-010 citation excluded; optional `I-3` |
| **14** | `PC-14` Asset Preflight, Upload Integrity & Sanity Pipeline | Duplicate/unconfirmed uploads, import drift, cardboard/slab geometry defects, rig/texture mismatches, unintended mesh changes | Six records with **no member better than LOW confidence**, two composites, two `N/A` records and a four-toolchain integration surface — the weakest-evidenced concept of any size | Blender + UE5/MetaHuman + Roblox + AI generators; Roblox Open Cloud and Epic OAuth policies unverified; `OBS-1310` conflict; `OPP-1502` premise unestablished; optional `I-4` with `PC-13` and staging-path link to `PC-01` (`OPP-06`) |
| **15** | `PC-15` AI Video Storyboard, Reference & Finishing Suite | Monolithic video prompts producing stitched hallucinations, forgotten typed references, manual frame clipping, post-mix and subtitle friction | The only concept whose entire evidence base is **one video** (STREAM-010 Video 14), all LOW confidence, one composite member, and a domain outside the game-creation workflow that unites the other 14 concepts | Depends on paid async video-provider APIs and FFmpeg; `OPP-1401` spend/cancel gate is primary in `PC-06`; `yt-dlp` frame-clipping rights unreviewed; `OPP-1404` composite; `OPP-1403` timestamp discrepancy; may be better as micro-tools |

### C3. Relative positions, close decisions and trade-offs

**Top tier (1–4).** Three concepts — `PC-01`, `PC-07` and `PC-08` — have at least one Phase 4B anchor above `60/100` at MEDIUM confidence and no weak core. `PC-03` completes the tier at position 4 on the strength of its two distinct MEDIUM-confidence anchors (59/100 each), its coherent read-only scope and its lightweight implementation, although it has no anchor above 60. They separate from the rest on *evidence strength plus coherence plus tractability combined*, not on size: `PC-01` has 6 members, `PC-07` 3, `PC-08` 5 and `PC-03` 4.

- **`PC-01` vs `PC-07` (positions 1 and 2) — close.** `PC-01` wins because it holds the two `69`-scoring records and an all-MEDIUM confidence profile; `PC-07`'s single `68` anchor is slightly softer on feasibility/effort (3/5, 2/5) and its causation is unproven. The counter-argument — that `PC-07` is the cleaner three-record concept with no `N/A` members across a direct measure-then-clean handoff, while `PC-01`'s top two records are each single-episode (`recurrence 1/5`) — is strong, and a Project Director who weights uniform coherence over peak score could reasonably invert these two. **This document does not claim the gap is wide.**
- **`PC-07` vs `PC-08` (2 and 3) — close.** `PC-07`'s top anchor is higher (68 vs 64), it has no `N/A` members (all three in the Medium band or above), and its implementation is better bounded; `PC-08`'s advantage is that its two anchors are both MEDIUM and span a coherent design flow, but three of five members are `N/A` optional modules with three different input modes. The balance tips to `PC-07`; if `PC-08`'s optional modules were set aside and the concept treated as its two-record core, the two would be near-indistinguishable.
- **`PC-08` vs `PC-03` (3 and 4) — the closest call in the top tier.** Both have exactly two MEDIUM-confidence anchors; `PC-08` has the higher single score (`OPP-04`, 64 vs `OPP-901`/`OPP-802`, 59) but `PC-03` has the stronger *pair* (59 + 59 with equal MEDIUM confidence, plus a further scored Medium record), a single non-optional workflow moment, and read-only risk, whereas `PC-08` depends on unresolved spatial semantics and carries 60% `N/A` members. `PC-08` is placed ahead on the strength of its top anchor and its cross-stream (STREAM-001–003) design-stage support; a Project Director who prefers the lower-risk, better-bounded internal telemetry surface could reasonably invert positions 3 and 4.

**Upper-middle tier (5–9).** These concepts each have a credible anchor but a distinct limiting factor: `PC-05` has too many only-modest, LOW-confidence records and an optional strongest member; `PC-06` has strong recurrence but uniformly weak feasibility/effort and external billing dependencies; `PC-04` has a good anchor at the top of a long downward tail; `PC-10` has breadth without a strong point; `PC-13` has one strong anchor surrounded by diffuse purposes.

- **`PC-05` vs `PC-06` (5 and 6) — close.** `PC-05` has four Medium-band records (52–59) and light implementation, but no record above 59 and a LOW-confidence duplicate-risk core; `PC-06` has the strongest recurrence evidence in the corpus (`OPP-02`, recurrence 4/5) but only 57, an entirely 2/5 feasibility/effort profile and heavy provider-API dependence. `PC-05` is placed ahead on the strength of the distribution and quality of its existing evidence rather than its record count: its band and confidence profile is stronger (four of its five scored records sit in the Medium band, two at MEDIUM confidence, against two Medium-band records with one MEDIUM-confidence member for `PC-06`), its implementation ratings are generally lighter (feasibility/effort 4/5 on three of its members, against 2/5 on every `PC-06` component, although its lowest-ranked member `OPP-1105` is Low band), and its components form one coherent cross-session context lifecycle, whereas `PC-06`'s advantage rests on recurrence alone and on unverified provider billing, job and cancellation APIs; `PC-06` would move ahead if provider spend data were as accessible as its recurrence signal implies.
- **`PC-04` vs `PC-10` (7 and 8) — clear.** `PC-04`'s anchor (61, MEDIUM) is better than anything in `PC-10`; `PC-10`'s nine members give it breadth but no point above 57 and a LOW-dominated confidence profile.
- **`PC-13` (9) — clear over the lower tier.** `OPP-801` at 62 with MEDIUM confidence is the fifth-highest comparable score in the ranking and distinguishes `PC-13` from everything below it; the remainder of the concept is what pulls it out of the top tier.

**Lower tier (10–15).** Only `PC-12` and `PC-14` reach 56 at the top of this tier; both are held back by uniformly LOW/INSUFFICIENT confidence, and `PC-09` (51), `PC-02` (51) and `PC-11` (52) have no anchor above 52. `PC-09` (10) is placed above `PC-02` (11) because `PC-09` has four scored records and a clearer core; `PC-02` is below it because it has only two records, the weakest feasibility/effort profile in this tier and no observed harm. `PC-12` (12) is above `PC-11` (13) because it has three MEDIUM-band records versus `PC-11`'s single MEDIUM-confidence one and higher severity ratings. `PC-14` (14) sits below `PC-12` because of its LOW-ceiling confidence and two `N/A` members, and above `PC-15` only because its boundary is clearer and its evidence is not single-video.

- **`PC-12` vs `PC-11` (12 and 13) — close.** `PC-12` has three uniformly Medium-band records and higher severity (3/5 vs 2/5), but every member is LOW confidence; `PC-11` has one MEDIUM-confidence record and a manual workaround already in place. `PC-12` is placed ahead on consistent band profile and problem seriousness.
- **`PC-14` vs `PC-15` (14 and 15) — close for different reasons.** `PC-14` is better boundaried and cross-stream; `PC-15` has the higher anchor (`OPP-1402` 59 vs `PC-14`'s best 56). `PC-14` is placed ahead because its evidence is not drawn from a single video.

### C4. What this order does and does not mean

- It means: **if effort is to be directed at the proposed concepts in this research base, this is the order in which the evidence and analysis suggest they merit attention.**
- It does **not** mean: that any product is validated, approved for build, prioritised for spending, scheduled, or selected; that a higher position guarantees feasibility; or that a lower position is rejection, unsuitability, or a lifecycle change.
- **All 15 positions are reversible on the evidence named in each section.** Where a position is described as close, the specific evidence that would invert it is stated.

---

## Part D — Deferred and Unassigned Opportunities (Phase 5B Part F, 21 records)

### D1. Handling rule

The 21 records retained in Phase 5B Part F were reviewed against their **existing Phase 4B rankings and confidence labels only**. No record was forced into a product concept, no new product concept was created, none was reassigned, and none had its ID, score, band, confidence or `DISCOVERED / UNVALIDATED` status altered. All 21 **remain deferred in their original Phase 5B Part F dispositions**. Whether any deserves *separate prioritisation attention* is answered in the "Phase 5C prioritisation observation" column — that column records an observation only; it does not change a disposition or create a product.

### D2. All 21 records with existing rankings

| Opportunity | Working title | Phase 5B Part F group | Phase 4B score rank | Score | Band | Confidence |
|---|---|---|---:|---:|---|---|
| [`OPP-1702`](opportunities/discovered/OPP-1702-ue5-draw-call-performance-target-auditor.md) | UE5 Draw-Call & Performance Target Auditor | F-I1 | 6 | 61/100 | Medium | MEDIUM |
| [`OPP-704`](opportunities/discovered/OPP-704-roblox-mobile-first-ui-standards.md) | Roblox mobile-first UI standards pack | F-I1 | 25 | 54/100 | Medium | LOW |
| [`OPP-903`](opportunities/discovered/OPP-903-normalized-custom-chime-generator.md) | Normalized Custom Chime Generator & Per-Channel Audio Spec | F-I1 | 25 | 54/100 | Medium | LOW |
| [`OPP-702`](opportunities/discovered/OPP-702-streamer-privacy-curtain.md) | Streamer privacy curtain for sensitive windows | F-I1 | 58 | 46/100 | Low | LOW |
| [`OPP-703`](opportunities/discovered/OPP-703-roblox-network-replication-profiler.md) | Roblox network replication and animation profiler | F-I2 | 68 | 41/100 | Low | LOW |
| [`OPP-1601`](opportunities/discovered/OPP-1601-markerless-webcam-hand-mocap.md) | Markerless webcam hand-motion capture | F-I2 | 68 | 41/100 | Low | LOW |
| [`OPP-1603`](opportunities/discovered/OPP-1603-cctv-capture-performance-profiler.md) | CCTV capture performance profiler | F-I2 | 68 | 41/100 | Low | LOW |
| [`OPP-1501`](opportunities/discovered/OPP-1501-api-concurrency-session-cap-batcher.md) | API concurrency and session-cap batcher | F-I2 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OPP-1503`](opportunities/discovered/OPP-1503-audio-soundboard-variant-picker.md) | Audio soundboard variant picker | F-I2 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OP-006`](opportunities/discovered/OP-006-community-pr-preview-sandbox-and-provider-capability-matrix.md) | Community PR preview sandbox & provider capability matrix | F-I3 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OPP-1004`](opportunities/discovered/OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) | UE5 build, auto-import & crash-recovery wrapper | F-D1 | 52 | 48/100 | Low | LOW |
| [`OPP-12`](opportunities/discovered/OPP-12-stream-chat-suggestion-filter.md) | Stream chat technical-suggestion filtering | F-D2 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OP-005`](opportunities/discovered/OP-005-viewer-suggestion-intake-triage.md) | Viewer suggestion intake & triage | F-D2 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OPP-204`](opportunities/discovered/OPP-204-game-economy-wave-balance.md) | Game-economy and wave-balance modeling | F-D3 | — | N/A | Needs further evidence | INSUFFICIENT |
| [`OPP-1005`](opportunities/discovered/OPP-1005-game-economy-progression-simulator.md) | Game economy & progression curve simulator | F-D3 | 48 | 49/100 | Low | LOW |
| [`OPP-205`](opportunities/discovered/OPP-205-lighting-atmosphere-presets.md) | Roblox lighting and atmosphere presets | F-D4 | 52 | 48/100 | Low | LOW |
| [`OPP-1504`](opportunities/discovered/OPP-1504-global-zone-lighting-scope-guard.md) | Global versus zone lighting scope guard | F-D4 | 58 | 46/100 | Low | LOW |
| [`OPP-1304`](opportunities/discovered/OPP-1304-ue5-audio-foley-lighting-test-strip-template.md) | UE5 audio foley & lighting test-strip template | F-D4 | 38 | 51/100 | Medium | LOW |
| [`OPP-11`](opportunities/discovered/OPP-11-3d-asset-catalog.md) | 3D asset discovery and curation | F-D5 | 58 | 46/100 | Low | LOW |
| [`OPP-203`](opportunities/discovered/OPP-203-image-to-3d-asset-bridge.md) | Image/catalog reference to 3D asset workflow | F-D5 | 65 | 44/100 | Low | LOW |
| [`OPP-1303`](opportunities/discovered/OPP-1303-game-asset-de-branding-palette-shift-audit-tool.md) | Game asset de-branding & palette-shift audit tool | F-D6 | 68 | 41/100 | Low | LOW |

### D3. Individual observations and continued deferral

| ID | Phase 5C prioritisation observation | Remains deferred? |
|---|---|---|
| `OPP-1702` | **Most notable Part F record.** At `61/100` it is the highest-scoring unassigned opportunity and ranks 6th overall. Its score is driven by usefulness (4/5) and mid-range severity/workflow, but it is **isolated** with no functional counterpart and depends on engine-profiler attribution (draw calls, `stat unit`/RenderDoc) that has not been checked. It merits separate prioritisation attention roughly in the `PC-13`/`PC-03` band if ever pursued — but is not drawn into `PC-07` or `PC-12`, and remains deferred as a standalone single-record candidate. | Yes |
| `OPP-704` | `54/100`, Medium, LOW, isolated design-standards pack. Modest score, low confidence, and no functional counterpart; overlap with official Roblox UI guidance unassessed. No separate prioritisation attention indicated at this time; remains a single-record candidate. | Yes |
| `OPP-903` | `54/100`, Medium, LOW, isolated; one long, report-only OBS interval and an app/audio cause unverified; overlap with existing OS/app per-channel volume controls unassessed. No separate prioritisation attention indicated now; remains a single-record candidate. | Yes |
| `OPP-702` | `46/100`, Low, LOW, isolated; an audio/report-only email-exposure remark with no verified screenshot; distinct risk surface from `PC-02`. Low priority, no separate attention indicated; remains deferred. | Yes |
| `OPP-703` | `41/100`, Low, LOW, isolated; a single unverified packet-rate claim; different layer and remedy from `PC-07`/`PC-12`. Deferred; no separate attention. | Yes |
| `OPP-1601` | `41/100`, Low, LOW, isolated; unique webcam mocap workflow, quality/mirroring/existing-tool gaps untested. Deferred; no separate attention. | Yes |
| `OPP-1603` | `41/100`, Low, LOW, isolated; speculative render-target capture mechanism with no telemetry. Deferred; no separate attention. | Yes |
| `OPP-1501` | `N/A / Needs further evidence / INSUFFICIENT`, isolated; cap type and missing outputs unproven; distinct from `PC-06` spend layer. Deferred; cannot be prioritised on the present evidence. | Yes |
| `OPP-1503` | `N/A / Needs further evidence / INSUFFICIENT`, isolated; a prototype was observed without a demonstrated failure or reuse burden. Deferred; no separate attention on present evidence. | Yes |
| `OP-006` | `N/A / Needs further evidence / INSUFFICIENT`, isolated; an unsplit composite of two unrelated `INFERRED` problems pointing at different domains (`PC-02` safety vs provider GPU capability). Deferred; unsplit, not referenced by any concept. | Yes |
| `OPP-1004` | `48/100`, Low, LOW; deferred from `C-02` because it is runtime build/crash/firewall recovery, not preflight. A 4+ concern composite; no demonstrated failure or cause. Notable mainly as an **adjacent runtime-recovery capability to `PC-01`**, but it is not a preflight check and was not forced into `PC-01`. Deferred; no separate attention indicated. | Yes |
| `OPP-12` | `N/A / Needs further evidence / INSUFFICIENT`, from `F-04`; no consequential chat-filtering problem established, timestamp sets differ. Deferred; weakest multi-member cluster by evidence. | Yes |
| `OP-005` | `N/A / Needs further evidence / INSUFFICIENT`, from `F-04`; the manual convention worked without demonstrated failure. Deferred; no separate attention. | Yes |
| `OPP-204` | `N/A / Needs further evidence / INSUFFICIENT`, from `F-05`; tabular economy modelling with no shared data model with `PC-08` and no failed design outcome. Deferred; no separate attention. | Yes |
| `OPP-1005` | `49/100`, Low, LOW, from `F-05`; a single remark about a prior game's upgrade math, paired with `N/A` `OPP-204`. Deferred; insufficient evidence to form or prioritise a concept. | Yes |
| `OPP-205` | `48/100`, Low, LOW, from `C-10`; Roblox lighting preset pack in a cross-engine, all-LOW tentative cluster with incompatible mechanisms. Deferred; no separate attention. | Yes |
| `OPP-1504` | `46/100`, Low, LOW, from `C-10`; causal chain unverified (`00:29:35` outside header). Deferred; no separate attention. | Yes |
| `OPP-1304` | `51/100`, Medium, LOW, from `C-10`; a composite bundling an audio foley corridor and a lighting gallery; three separate audio ranges presented as continuous evidence. Deferred; the highest-scoring `C-10` member but the cluster mechanisms do not justify a concept. | Yes |
| `OPP-11` | `46/100`, Low, LOW, from `C-06`; upstream marketplace/local-pack catalog and licensing domain, distinct from `PC-13`/`PC-14`; Roblox MCP already exposes `search_asset`/`insert_asset` (unassessed). Deferred; no separate attention. | Yes |
| `OPP-203` | `44/100`, Low, LOW, from `C-06`; external 3D-generation API brokerage with high complexity, licensing and cost risk. Deferred; no separate attention. | Yes |
| `OPP-1303` | `41/100`, Low, LOW, from `C-12`; a **legal/rights risk surface** (IP/DMCA de-branding), not prompt translation; single anecdote with an unresolved `Annex` discrepancy and no legal review. Deferred; specifically must not be merged into `PC-09`. | Yes |

### D4. Whether any Part F record deserves separate prioritisation attention

- **One record is worth flagging explicitly: `OPP-1702` (61/100, Medium, MEDIUM).** It is the only Part F record that scores within the top ten of the ranking and the only one whose band and confidence would place it alongside mid-table *product concepts* rather than at the bottom of the portfolio. Its observation is that it would merit separate prioritisation attention **if** a future phase chose to evaluate standalone single-record candidates; it is **not** promoted, grouped, or given a product position here.
- **Two further records (`OPP-704`, `OPP-903`, both 54/100 Medium/LOW) and `OPP-1304` (51/100 Medium/LOW)** sit in the Medium band but carry LOW confidence and isolated/weak-cluster support; they are noted for completeness, but the analysis does not indicate separate prioritisation attention for them now.
- **All other 17 records** score in the Low band or are `N/A / INSUFFICIENT`, and none warrants separate prioritisation attention on the existing evidence. Six of them (`OPP-1501`, `OPP-1503`, `OP-006`, `OPP-12`, `OP-005`, `OPP-204`) are non-comparable and marked **Needs further evidence**.
- **No forced assignments were made.** Every Part F record keeps its original Phase 5B group (`F-I1`–`F-I3`, `F-D1`–`F-D6`), its canonical ID, its Phase 4B ranking and confidence label, and its `DISCOVERED / UNVALIDATED` status.

---

## Part E — Portfolio-Level Observations

### E1. Strongest product directions

1. **Pre-execution workspace preflight (`PC-01`)** — the ranking's strongest anchors, highest uniform confidence, lowest external risk, and the clearest single user moment.
2. **Local workstation resource management (`PC-07`)** — the best evidence shape in the portfolio and a self-contained host-level domain with no provider APIs.
3. **Parallel-agent observability (`PC-03`)** — read-only, two distinct MEDIUM-confidence opportunity anchors, and a reported operational gap in the creator's parallel-agent workflow; among the most tractable concepts in the portfolio.
4. **Game design brief / spatial layout (`PC-08`)** — the strongest design-stage workflow, but carried by two anchors plus three `N/A` optional modules.
5. **Context handoff and project memory (`PC-05`)** — broad, shallow, technically light evidence; the most "many small wins" concept.

### E2. Concepts with significant dependencies or overlapping capabilities

- **`PC-04`** — interdependencies across interception hooks, write leases, spatial contracts and a cross-provider bus; overlaps `PC-03` (session identity) and `PC-05` (handoff artifacts) via optional `I-1`; the lowest-scoring member `OPP-701` is the weakest anchor in the portfolio.
- **`PC-10`** — nine modules across two engine families, depending on Studio MCP, `StudioTestService`, Version History and Team Create; overlaps `PC-11` and `PC-12` via optional `I-3`.
- **`PC-14`** — four toolchains (Blender, UE5/MetaHuman, Roblox, AI generators), two composites, Roblox Open Cloud and Epic OAuth policies unverified; overlaps `PC-13` (asset approval → upload) via optional `I-4` and `PC-01` (`OPP-06` folder paths).
- **`PC-06`** — depends entirely on provider billing/job/cancel APIs; overlaps `PC-15` (`OPP-1401`) and touches `PC-13` (`OPP-801`) and `PC-03` (separate panels, never summed).
- **`PC-13`** — depends on a shared asset-identity schema across GLB/Three.js, Blender/UE5 and Roblox; overlaps `PC-14` via `I-4` and `PC-05` (`OPP-1105` ↔ `OP-007`).
- **`PC-01` / `PC-02`** — optional shared pre-run hook (`I-2`), different threat models; `PC-05`'s skill launcher (`OPP-1201`) should pass through `PC-02`'s scanner if both proceed.
- **`PC-08` / `PC-09` / `PC-15`** — `PC-08` can consume `PC-09` terminology; `PC-15`'s reference slots are distinct from both.

### E3. Concepts that may be complementary

- `PC-01` ↔ `PC-14` (approved folder paths ↔ canonical staging), `PC-08` ↔ `PC-04` (layout JSON ↔ spatial contracts), `PC-08` ↔ `PC-09` (brief ↔ terminology), `PC-05` ↔ `PC-02` (skill installation ↔ scanning), `PC-05` ↔ `PC-13` (versioned assets ↔ context pruning), `PC-06` ↔ `PC-15` (cost gate ↔ shot renders), `PC-11` ↔ `PC-04` (tickets ↔ owning chats), `PC-13` ↔ `PC-07` (VRAM headroom ↔ batch variants), `PC-13` ↔ `PC-06` (better generator choice ↔ avoided spend).
- These are loose handoffs/exports only; none is a mandated architecture. The optional integration hypotheses `I-1`–`I-4` remain non-committal and were not evaluated as products in this phase.

### E4. Concepts whose scope should remain separate

- `PC-06` (provider spend/credits) **vs** `PC-07` (local CPU/RAM/disk) — unlike units, data sources and failure modes; merging invites false causal links.
- `PC-01` (setup ergonomics) **vs** `PC-02` (delegated-code security) — read-only diagnostics vs adversarial threat modelling.
- `PC-03` (read-only observability) **vs** `PC-04` (mutating coordination/locks) — different permission and recovery semantics.
- `PC-13` (human visual review) **vs** `PC-14` (deterministic file gates) — subjective judgment vs headless checks.
- `PC-14` (per-asset validators) **vs** `PC-12` (whole-scene checks) — file sanity vs assembled-world relationships.
- `PC-10` (engine-coupled session control) **vs** `PC-11` (engine-agnostic narrated capture) **vs** `PC-12` (static scene QA) — different runtimes and owners.
- `PC-05` (`OP-001` command aliases) **vs** `PC-09` (`OPP-804` STT phonetic correction) — different mechanisms (`R-01`).
- `PC-15` (AI video finishing) **vs** `PC-10` and the Part F audio records (`OP-004`, `OPP-903`, `OPP-1503`, `OPP-1304`) — different domains (`R-03`).
- `PC-09` (prompt translation) **vs** Part F `OPP-1303` (IP/DMCA de-branding) — language vs legal/rights risk.
- `PC-08` (spatial design) **vs** Part F `F-D3` (economy math) — no shared data model.

### E5. Important prioritisation trade-offs

1. **Peak score vs uniform evidence shape.** `PC-01` wins on peak (two 69s), `PC-07` on shape (68 + 59 + 59, no `N/A`). This document prefers peak-plus-uniform-confidence for `PC-01`, but the choice is a preference, not a calculation.
2. **Breadth vs coherence.** The largest concepts (`PC-10`, `PC-14`, `PC-04`) do not rank highest; breadth of members is not evidence of product coherence and was explicitly not rewarded.
3. **Recurrence vs feasibility.** `PC-06` carries the corpus's clearest recurrence signal but is dragged down by uniformly weak feasibility/effort — recurrence is only 10% of the individual Opportunity framework and does not compensate for implementation difficulty.
4. **Confidence ceiling.** No concept holds a HIGH-confidence record; the two concepts with the widest `N/A`/INSUFFICIENT share (`PC-08`, `PC-14`) are correspondingly capped in their ranking.
5. **Engine/domain split.** `PC-10`, `PC-12`, `PC-14` and `PC-15` each presuppose multi-engine or multi-domain delivery; the internal coherence ratings of those concepts are lower than their member scores alone would suggest.
6. **Composites.** Where a concept's anchor is a composite (`PC-10`'s `OPP-05`/`OPP-303`, `PC-04`'s `OPP-1002`, `PC-14`'s `OP-003`/`OPP-1103`, `PC-15`'s `OPP-1404`), part of its score may reflect bundled sub-problems that later scoping could separate.
7. **Single-video provenance.** `PC-15`'s entire base comes from one video; no other concept is as narrow.

---

## Part F — Phase 5D Readiness

### F1. Confirmation of coverage

- [x] All **15** proposed product concepts (`PC-01`–`PC-15`) have been evaluated on all seven required dimensions (Part B).
- [x] All **15** have been placed in one ordered list from highest to lowest priority (Part C).
- [x] All **87** canonical opportunity IDs are preserved; every Phase 4B score, rating, band and confidence label is quoted verbatim and unchanged; all lifecycle statuses remain `DISCOVERED / UNVALIDATED`.
- [x] All **15** Phase 5B product concepts and their memberships are preserved; no concept was renamed, split, merged, created, or reassigned.
- [x] All **21** Part F deferred/unassigned records are preserved in their original dispositions; none was reassigned or forced into a concept.
- [x] The reconstructed Phase 2 inventory's provenance limitations are preserved (A9).
- [x] **No new weighted product score, average, sum, or scoring framework was created** (A4–A5).
- [x] No validation phase, market/competitor research, source verification, technical validation or user study was conducted; no prototype, skill, web app, desktop application or deployment project was created.

### F2. Information needed for Phase 5D (not performed here)

Phase 5D will classify the prioritised concepts into **Skills**, **Vercel web apps**, or **full desktop applications**. **No classification is performed in Phase 5C.** The following information — already present in Phases 4B/5B and consolidated below — is what Phase 5D will need, plus the specific gaps it will have to resolve qualitatively:

1. **Existing classification hints per concept.** Each Phase 5B concept section names a candidate delivery shape (e.g. `PC-01` "modular suite of read-only checks and target manifest"; `PC-05` "modular toolkit / CLI + skill workflow"; `PC-11` "lightweight companion app / optional plugin"; `PC-12` "component-based concept (explicitly engine-split validator modules)"; `PC-15` "single-source modular workflow"). Phase 5D needs these alongside Part C positions.
2. **Component granularity per concept.** The `PC-xx.y` component lists (50 named components in Phase 5B Part G1 / D6) show which sub-capabilities could be delivered as separate Skills vs a hosted app vs a desktop tool — e.g. `PC-05.2` command bundle vs `PC-05.1` file writer; `PC-13.1` comparison UI vs `PC-14.1` CLI manifest.
3. **Engine and platform dependencies.** Which concepts need local filesystem/OS access (`PC-07`, `PC-14`, `PC-01`), engine plugins (`PC-10`, `PC-12`), desktop/agent telemetry (`PC-03`, `PC-04`), provider APIs (`PC-06`, `PC-15`), or only web-friendly inputs (`PC-09`, `PC-08` annotation). This determines whether a Skill, a Vercel web app or a desktop application is even viable.
4. **Trust and data boundaries.** Concepts touching credentials, permissions, deletion or billing (`PC-02`, `PC-06`, `PC-07`'s cleaner, `PC-14`'s upload guard) carry delivery constraints a Skill or hosted app cannot satisfy.
5. **Cross-concept reuse.** Optional shared artifacts (`I-1` session identity, `I-2` pre-run hook, `I-3` build/session metadata, `I-4` asset ID/hash) indicate where one delivery vehicle could serve several concepts, and where it must not.
6. **Evidence confidence per concept** (Part C tables) so Phase 5D can calibrate how much classification detail is warranted before further evidence exists.
7. **Open conceptual questions** carried in each Phase 5B concept section (the "Unresolved conceptual questions" item) that Phase 5D should not silently answer by choosing a delivery shape.

Phase 5D should treat the Part C positions as an input signal, not a mandate: a high-priority concept may be a Skill and a low-priority one a desktop app, or vice versa. No delivery medium has been chosen, approved or scoped in Phase 5C.

### F3. Readiness statement

**This document is ready for Project Director review.** It completes the required Phase 5C scope: all 15 concepts evaluated and ordered with transparent rationale, all 21 deferred records reviewed without reassignment, portfolio observations recorded, and Phase 5D inputs identified. No validation, implementation, delivery classification or approval has been performed or implied. Phase 5D must not begin until the Project Director reviews this document and explicitly authorises it.

---

*Phase 5C complete. This artifact prioritises only: it does not validate, approve, reject, select for development, rescope, or authorise implementation of any product or opportunity. All 87 opportunities remain `DISCOVERED / UNVALIDATED`; no product-level score, average, band or confidence grade exists. Awaiting Project Director review.*
