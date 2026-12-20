# Phase 4 — Opportunity Ranking Framework

## Purpose and scope

Phase 4A documents the Project Director-approved methodology for a future, separately authorised ranking of the 87 discovered opportunities. **Framework design is not actual ranking:** no opportunity is scored, ranked, validated, approved, or rejected here. The [Phase 3 cross-stream analysis](cross-stream-opportunity-analysis.md), including its limitations, is the research context; use the canonical [opportunity register](opportunities/opportunity-register.md) and linked records for traceability. The Phase 3 conceptual groups are hypotheses, not approved projects.

## Criteria and weights

| Criterion | Weight | Assessment |
|---|---:|---|
| Problem severity | 20% | How seriously the reported problem affects the workflow. |
| Workflow impact | 15% | Time lost, interruptions, repeated manual work, and operational disruption. |
| Recurrence | 10% | How often the same underlying problem is documented, without inflating carry-forwards. |
| Potential usefulness | 15% | Potential usefulness beyond the specific reported situation. |
| Technical feasibility | 15% | Whether a practical solution appears achievable with available technologies and integrations. |
| Implementation effort | 10% | Development complexity, dependencies, and maintenance burden. |
| Evidence quality | 15% | Clarity, specificity, traceability, and reliability of supporting observations. |
| **Total** | **100%** | |

## Scale and practical anchors

All criteria use a 0–5 rating: **0** no supporting basis / not applicable; **1** very low; **2** low; **3** moderate; **4** high; **5** very high. Implementation effort is reversed: **5** means relatively easy and **1** very difficult. The anchors below are qualitative guides, not additional criteria. Record rationale and uncertainty rather than inventing precision; assess each dimension separately.

A genuine **0** requires a documented basis that the criterion is not applicable or has no supporting basis after assessment. It is not a substitute for an unknown: see the missing-information rule below. A zero for evidence quality, in particular, is not proof that the problem does not exist.

| Criterion | 1 — very low | 2 — low | 3 — moderate | 4 — high | 5 — very high |
|---|---|---|---|---|---|
| Problem severity | Negligible inconvenience | Minor friction | Noticeable impediment | Serious impediment | Workflow critically impaired |
| Workflow impact | Negligible disruption | Small occasional interruption or manual task | Noticeable lost time or repeated work | Substantial interruption or manual burden | Extensive disruption or repeated work dominates the workflow |
| Recurrence | Isolated documented occurrence | Few documented instances | Several instances of the same problem | Repeated across multiple documented contexts | Extensive repeated documentation of the same problem |
| Potential usefulness | Highly specific to the reported situation | Slight applicability elsewhere | Plausible use in some related situations | Broad applicability across related workflows | Potentially useful across many situations |
| Technical feasibility | Practical solution appears highly unlikely with available technology/integrations | Major feasibility barriers | Plausible but with significant unresolved technical questions | Practical approach appears likely with manageable uncertainties | Practical approach appears readily achievable with available technology/integrations |
| Implementation effort (reverse) | Very difficult; substantial complexity, dependencies, and maintenance | Difficult; major complexity or dependencies | Moderate complexity and ongoing burden | Relatively straightforward with limited dependencies | Relatively easy; minimal complexity, dependencies, and maintenance |
| Evidence quality | Very vague, weakly attributed material | Limited specificity or traceability | Some specific, traceable observations with significant limitations | Clear, specific and traceable observations with limited gaps | Clear, specific, traceable and reliable observations with minimal material gaps |

For recurrence, count distinct documented occurrences of the same underlying problem within the known coverage, not citations; do not assume that a shared workflow proves a shared problem. Recurrence is not a count of independent users. For feasibility, effort, and usefulness, distinguish documented facts from reasoned estimates and identify assumptions. If a meaningful rating cannot be supported, use `N/A`.

## Formula and missing information

For a fully assessable opportunity, calculate:

**S = Σ ((criterion rating / 5) × criterion weight)**

Here **S** is the total out of 100, each criterion rating is 0–5, and each criterion weight is its approved percentage weight expressed in percentage points. Do not calculate this formula for an actual opportunity in Phase 4A.

Record unknown or materially unsupported information as **`N/A`**, with the reason and what would resolve it—not zero. Do not impute a rating, renormalise the remaining weights, or present a partial sum as a final comparable score when material criterion information is missing. Record the score and priority band as `N/A` pending a meaningful assessment. A documented genuine zero remains a rating of 0; explain its basis.

## Evidence confidence

Evidence confidence is a separate classification from the numerical score and from the evidence-quality criterion; it is not an extra weighted criterion or a numerical adjustment.

- **HIGH:** Clear, specific, traceable supporting observations.
- **MEDIUM:** Some clear supporting evidence, but important gaps or limitations remain.
- **LOW:** Sparse, ambiguous, conflicting, or weakly attributed supporting material.
- **INSUFFICIENT:** Not enough information to make a meaningful assessment.

Describe the evidence and limitations supporting the classification. A high potential-impact score must not automatically outrank an opportunity with stronger supporting evidence: consider confidence and limitations alongside score, and explain any ordering decisions. An opportunity with **INSUFFICIENT** evidence must be marked **Needs further evidence**, regardless of any numerical score; do not present it as a normal priority decision.

## Priority bands

| Score | Priority |
|---|---|
| 80–100 | Very high priority |
| 65–79 | High priority |
| 50–64 | Medium priority |
| 35–49 | Low priority |
| 0–34 | Very low priority |

For fractional scores, apply thresholds to the unrounded score: 80 ≤ S ≤ 100, 65 ≤ S < 80, 50 ≤ S < 65, 35 ≤ S < 50, and 0 ≤ S < 35, respectively. Display any rounding separately so it does not change the band. Where a comparable score cannot be calculated, use `N/A` for the band; apply **Needs further evidence** whenever confidence is INSUFFICIENT.

## Project-concept evaluation

Only after individual opportunities are ranked in a future authorised phase, evaluate the eight Phase 3 conceptual project groups separately. Consider:

- The strength of the highest-priority constituent opportunities, including evidence confidence and uncertainty.
- Coherence of the shared workflow and whether components genuinely complement one another.
- Integration and technical dependencies, and whether the concept can deliver standalone value.
- Whether combining opportunities introduces unnecessary complexity.

Explain supporting links, limitations, and reasons to keep functions separate. Do **not** add opportunity scores together to rank concepts or give a concept an automatic advantage because it contains more opportunity records. A conceptual grouping is not a project approval or a decision to consolidate records.

## Required fields for future opportunity-ranking records

For each opportunity, record in the separately authorised ranking output:

1. Permanent opportunity ID, name, and link to the canonical record; existing lifecycle and validation statuses, reported without changing them.
2. Each of the seven ratings (0–5 or `N/A`), its approved weight, a concise rationale, and traceable supporting sources or a reason for `N/A`.
3. Total score out of 100 and priority band, or `N/A` with the missing-information explanation; identify any display rounding.
4. Separate evidence-confidence classification and rationale; **Needs further evidence** where applicable.
5. Evidence references and provenance, distinct occurrence/coverage context for recurrence, conflicting mappings, gaps, assumptions, and uncertainties.
6. A brief ordering rationale that considers evidence confidence alongside score, and information needed to resolve material gaps. If relevant, link to the Phase 3 conceptual group without implying approval or consolidation.

## Evidence and uncertainty safeguards

- Retain the Phase 3 analysis and its documented limitations as context. Gemini reports contain report-only claims, not independent verification. Do not independently reanalyse stream footage as part of this framework or a ranking-only task.
- Do not present repeated mentions by the same creator as independent-user validation. Do not count carry-forward citations, conflicting or mismatched mappings, or ambiguous links as independent corroboration. Identify source, coverage, and limitations rather than inferring frequency or broader demand from citation counts.
- Separate observations from interpretations and technical or usefulness assumptions. Do not treat absence of a documented observation as proof of absence. Preserve disagreements and unresolved gaps.
- Ranking is not validation, approval, rejection, a lifecycle change, or authorisation to build. Do not infer those decisions from score, band, confidence, or concept membership.

## Rules for the future ranking task

When explicitly authorised, the future task may apply this framework to individual opportunities, document ratings and rationales in its ranking output, and then separately evaluate the eight conceptual groups. It must use the seven approved criteria, weights, scale, formula, missing-information treatment, confidence classifications, priority bands, and safeguards above. It may not change them without Project Director approval.

A ranking-only task must not validate, approve, or reject opportunities; merge, delete, rename, or consolidate records; modify the canonical register or lifecycle statuses; alter original Gemini reports or Phase 2/Phase 3 research documents; or independently reanalyse footage. Preserve all 87 IDs and their `DISCOVERED / UNVALIDATED` statuses. Any different research, validation, lifecycle, or framework change requires a separate explicit authorisation.

## Phase 4A completion and next step

Phase 4A ends with this framework documented and checked. Phase 4B is a separate actual-ranking task and must not begin until the Project Director reviews the framework and explicitly authorises it.
