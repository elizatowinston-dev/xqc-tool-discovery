# Stream records

Create one directory for each analyzed stream: `STREAM-NNN-short-name/`. Assign the next unused `STREAM-NNN` ID after checking existing directories; never reuse an ID. Use `templates/stream-template.md` to create the record files:

- `metadata.md` — verified title and duration when available, source URL, analysis date/status, Gemini model when known, reviewed intervals, coverage, and gaps.
- `gemini-raw-analysis.md` — the original Gemini report, archived verbatim. Do not add a heading, edit wording, reformat, or otherwise change the report after archiving. Keep provenance such as the known model in `metadata.md`, outside the raw report.
- `verified-findings.md` — findings checked against the source stream, with exact elapsed timestamps, direct evidence, context, and uncertainty. Gemini claims alone are not verification.
- `opportunities.md` — links to the relevant central opportunity records and the timestamps this stream contributes. Do not copy full opportunity records here or assign a second ID for an existing problem.

Record the actual reviewed ranges and any skipped or unavailable segments. A `COMPLETE` status refers to the scope stated in metadata; it is not a claim of full-stream coverage unless the coverage record supports that claim. Use `Unknown` or `Not verified` for unconfirmed title, duration, or model details. Stream timestamps use elapsed `HH:MM:SS` offsets; mark approximate offsets explicitly.

No stream analysis is performed by the existence of this structure. Add a stream directory only when its source and research record are ready.
