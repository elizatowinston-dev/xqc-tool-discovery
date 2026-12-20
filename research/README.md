# Stream Research System

## Purpose and scope

This directory is the canonical home for evidence-led research on xQc and a_developer's streams, software opportunities found during that research, and planning for opportunities that are approved to become projects. It is for **research, evidence, opportunity tracking, and project planning only**. Build applications and AI skills in separate implementation repositories; do not put their source code here or create those repositories as part of research setup.

Keep observations traceable to their source. A Gemini analysis is a lead for human review, not verified evidence by itself. The current stream inventory and import status are indexed in [streams/README.md](streams/README.md). STREAM-007 is recorded as two videos (#8 and #9), and STREAM-008 as two videos (#10 and #11). STREAM-009 records one new video (#12) together with a visual addendum for video #11, which is already held by STREAM-008; the report disclosed that duplicate and was imported under a new stream ID because STREAM-008 was already assigned. Their report-only claims are not independently verified, and all new opportunities remain DISCOVERED / UNVALIDATED.

STREAM-010 records Videos 13 and 14 (`U2OC2o0ecRI` and `de6EZdLnBkU`) under `research/streams/STREAM-010-xqc-vibe-coding-13-and-14/`. Its supplied report is archived byte-for-byte and contains 17 report-only observations. The import creates eight new source-issued opportunities (`OPP-1301`–`OPP-1304`, `OPP-1401`–`OPP-1404`) plus repository-assigned `OP-007` for the unresolved OBS-1309 version-gallery mapping. Existing records receive scoped report-only evidence or related-only cross-references; mismatched and carry-forward-only citations are documented rather than treated as corroboration. The source footage and transcript were not independently reviewed, and all new opportunities remain DISCOVERED / UNVALIDATED.

## Research workflow

1. **Register a stream.** Check the existing stream directories, assign the next unused `STREAM-NNN` ID, and create `research/streams/STREAM-NNN-short-name/`. Start from the stream template. Record the YouTube URL, verified metadata, review dates, coverage ranges, and gaps. Use `Unknown` or `Not verified` rather than guessing.
2. **Archive the analysis.** Save the original Gemini report as `gemini-raw-analysis.md` without editing its text or formatting. Record a known model in `metadata.md`. If the original attachment is unavailable or format conversion prevents exact comparison, state that limitation. Do not treat the report as verified findings.
3. **Separate claims from verification.** Use an optional `findings.md` for structured report-only claims when useful; label them clearly as unverified. Only record items in `verified-findings.md` after checking the source stream at cited offsets, with direct quotes or observable actions, context, and uncertainty. Keep observation distinct from interpretation.
4. **Track unique opportunities.** Search the register and existing records before assigning an ID. Add a new, distinct candidate once in `opportunities/discovered/`; link its exact source stream IDs and timestamps. If another stream supports the same problem, add evidence to that existing opportunity and link its ID from the new stream—do not create a duplicate.
5. **Validate and decide.** Record validation work, frequency, impact, complexity, existing solutions investigated, and decision rationale. Keep the canonical opportunity record in the folder matching its current lifecycle status and update the register link when it changes status. Preserve its ID and decision history.
6. **Plan approved opportunities.** Only an explicitly approved opportunity can become a project. Create a project record from the project template and link the approved opportunity record(s). Implementation, including applications and AI skills, belongs in a separate repository; record its URL here when one exists.

Rejected opportunities remain documented with a reason. If an already-numbered record is later found to duplicate another, keep its permanent ID, mark it rejected as a duplicate, and cross-link the canonical opportunity rather than deleting or reusing the ID.

## Directory structure

```text
research/
├── README.md
├── streams/
│   ├── README.md
│   └── STREAM-NNN-short-name/
│       ├── README.md (optional overview)
│       ├── metadata.md
│       ├── gemini-raw-analysis.md
│       ├── analysis-review.md (optional desk review)
│       ├── findings.md (optional report-only claims)
│       ├── verified-findings.md
│       └── opportunities.md
├── opportunities/
│   ├── opportunity-register.md
│   ├── discovered/
│   ├── validated/
│   ├── approved/
│   └── rejected/
├── projects/
│   ├── README.md
│   └── PROJECT-NNN-short-name.md
└── templates/
    ├── stream-template.md
    ├── opportunity-template.md
    └── project-template.md
```

## IDs, timestamps, and statuses

- **Streams:** `STREAM-001`, `STREAM-002`, and so on. Use one directory per stream. IDs are permanent and never reused.
- **Opportunities:** New records use `OP-001`, `OP-002`, and so on. Preserve source-issued IDs from imported records verbatim (including `OPP-01`–`OPP-12`); do not renumber or reuse either form. One ID represents one distinct problem and remains the same when more streams add evidence. Search first and assign the next unused ID only to a distinct candidate.
- **Projects:** `PROJECT-001`, `PROJECT-002`, and so on. Create a project record only for approved opportunities. A project may cover one or more related approved opportunity IDs.
- **Dates:** use ISO `YYYY-MM-DD` (UTC where a timezone applies). Stream timestamps are elapsed offsets in `HH:MM:SS`; link to the source video where possible. Label an approximate offset as approximate—never present it as exact.

Use these stream analysis statuses consistently: `PLANNED`, `IN_PROGRESS`, `PARTIAL`, `COMPLETE`, or `BLOCKED`. `COMPLETE` means the stated review scope is complete, not necessarily that every minute of the stream was covered; document the actual intervals and gaps.

Opportunity lifecycle status is separate from classification and validation status:

- `DISCOVERED` — a distinct candidate has been recorded with its available evidence.
- `VALIDATED` — the cited evidence and problem interpretation have been independently reviewed and the validation work is documented.
- `APPROVED` — an explicit decision has authorized project planning; it does not mean implementation has started.
- `REJECTED` — the opportunity will not proceed, with the reason retained in its decision history.

The canonical opportunity file belongs in the matching `discovered/`, `validated/`, `approved/`, or `rejected/` directory. Move the same record on a status change; preserve the filename/ID, update the register link, and do not keep active duplicate copies. Validation status is recorded separately as `UNVALIDATED` (no independent validation completed), `IN_PROGRESS`, `VALIDATED`, `NOT_VALIDATED`, or `NOT_APPLICABLE`.

## Opportunity classifications

- **CONFIRMED:** the source explicitly states the problem or directly demonstrates the problem or its impact. Cite the exact evidence.
- **OBSERVED:** relevant behavior or context is directly visible, but the problem itself is not stated or demonstrated; an interpretation is still needed.
- **INFERRED:** the need is a hypothesis drawn from context without direct evidence of the problem. Mark the uncertainty and define how it could be validated.

Classification describes the strength/type of evidence, not whether the opportunity is approved. Keep frequency tied to an observed count and coverage window. Explain impact and complexity estimates; use `Unknown` when they have not been assessed. List alternatives actually investigated—do not claim that no existing solution exists without checking.

## Validation and approval

Validation should re-check the source at exact timestamps, separate direct evidence from interpretation, and assess whether the problem is distinct, recurring, consequential, and insufficiently served by existing solutions. Record gaps and uncertainty rather than filling them with assumptions. A validated opportunity is **not automatically approved**. Approval is a separate, explicit decision to allocate project-planning effort; record the date and rationale in `Decision history` before moving the record to `approved/`. Rejection is also a documented decision, not deletion.

## Maintenance and implementation boundary

Use the templates in `templates/` and relative Markdown links between records. The central opportunity register is an index; the canonical opportunity file holds the detailed evidence and decision history. Preserve archived Gemini reports unchanged after capture. Check documents for secrets or credentials before adding them; never commit secrets. This repository does not contain application or AI-skill implementation.

## STREAM-011 and STREAM-012 import

[STREAM-011](streams/STREAM-011-video-15/README.md) covers Video 15; [STREAM-012](streams/STREAM-012-video-16/README.md) covers Video 16, per the user mapping. Each archives the same combined report unchanged and separates its own report-only observations. Eight source-issued opportunities OPP-1501–1504 and OPP-1601–1604 remain DISCOVERED / UNVALIDATED. No video footage or transcripts were independently reviewed; source rankings are not adopted.


## STREAM-013 import

[STREAM-013](streams/STREAM-013-xqc-video-17/README.md) imports the attached Video 17 report. The attachment/user label said STREAM-008, but that permanent ID is already assigned to Videos 10 and 11; the supplied URLs also differ from the report URL, and the canonical identity (`JkJC8FTo0NQ`) was confirmed by the Project Director on 2026-12-19 (see its metadata). Five new source IDs OPP-1701–OPP-1705 remain DISCOVERED / UNVALIDATED. See its desk review for source identity, scope and evidence limitations. No source footage was independently reviewed.
