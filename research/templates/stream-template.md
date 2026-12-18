# Stream record template

Copy the relevant blocks below into a new `research/streams/STREAM-NNN-short-name/` directory. Replace placeholders with verified information and create all four required files for an analyzed stream. The `gemini-raw-analysis.md` section below is an instruction, not text to copy: put only the original report there, unchanged. If the report is not yet available, do not mark the stream as analyzed or complete, and do not create an empty placeholder; add the archive when the original report is ready.

## `metadata.md`

```markdown
# Stream metadata — STREAM-NNN

- **Stream ID:** STREAM-NNN
- **YouTube URL:** <canonical URL>
- **Stream title (verified):** Unknown — not verified
- **Duration (verified):** Unknown — not verified
- **Analysis date (UTC):** YYYY-MM-DD
- **Analysis status:** PLANNED | IN_PROGRESS | PARTIAL | COMPLETE | BLOCKED
- **Gemini model (if known):** Unknown

## Coverage

- **Coverage summary:** Not assessed
- **Reviewed intervals (elapsed HH:MM:SS):** Not reviewed
- **Coverage estimate (if calculated):** Not calculated
- **Unreviewed intervals / gaps:** Not assessed
- **Review method and notes:** Not recorded
```

## `gemini-raw-analysis.md`

Archive the original Gemini report verbatim as the complete file. Do not prepend a title, add commentary, fix typos, reformat, or edit it after archiving. Keep metadata and human verification in their separate files.

## `verified-findings.md`

```markdown
# Verified findings — STREAM-NNN

Findings below were checked against the source stream. Keep direct evidence separate from interpretation and record the exact elapsed timestamp. A finding not yet checked belongs in a clearly marked review queue, not among verified findings.

## Finding 1 — <short neutral label>

- **Timestamp (elapsed HH:MM:SS):** HH:MM:SS
- **Direct evidence (quote or observable action):** <quote or concrete description>
- **Context:** <what was happening around this moment>
- **Verified observation:** <what the source directly supports>
- **Interpretation / uncertainty:** <what is inferred, if anything>
- **Verification method / result:** <how the source was checked>
```

Duplicate the `Finding` section as needed. Use `Approx. HH:MM:SS` when the offset is approximate; do not label it exact.

## `opportunities.md`

```markdown
# Opportunities linked from STREAM-NNN

List central opportunity IDs supported by this stream. Keep opportunity details in the canonical file under `research/opportunities/`.

| Opportunity ID | Exact timestamp(s) in this stream | Evidence contributed | Canonical opportunity record |
|---|---|---|---|

No opportunities identified yet — update this statement after reviewing the documented coverage.
```

If no opportunity is found after the stated coverage is reviewed, replace the final line with that conclusion and its review date. If review is incomplete, say so rather than implying the whole stream was checked.
