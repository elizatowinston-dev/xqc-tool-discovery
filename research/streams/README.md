# Stream records

Create one directory for each analyzed stream: `STREAM-NNN-short-name/`. Assign the next unused `STREAM-NNN` ID after checking existing directories; never reuse an ID. Use `templates/stream-template.md` for the core records and add only useful supporting documentation:

- `README.md` (optional) — a short stream overview and links to the canonical records; do not duplicate detailed metadata unnecessarily.
- `metadata.md` — supplied or verified title/duration with provenance, source URL, analysis date/status, Gemini model when known, claimed/reviewed intervals, coverage, and gaps. Mark supplied but unverified metadata.
- `gemini-raw-analysis.md` — the original Gemini report, archived without editing. Do not add a heading, fix wording, reformat, or otherwise change it. If the original attachment is unavailable or format conversion prevents byte comparison, document the limitation in `metadata.md` or the desk review. Keep provenance outside the raw report.
- `analysis-review.md` (optional) — a desk review of the report. It is not source-footage verification; label the scope and use cited external research only to narrow claims.
- `findings.md` (optional) — structured **report-only** observations or claims when useful. Explicitly say they are not verified; do not place Gemini claims in `verified-findings.md`.
- `verified-findings.md` — findings actually checked against the source stream, with exact elapsed timestamps, direct evidence, context, method, and uncertainty. If none were independently checked, say so clearly.
- `opportunities.md` — links to the relevant central opportunity records and the timestamps this stream contributes. Do not copy full opportunity records here or assign a second ID for an existing problem.

Record the actual reviewed ranges and any skipped or unavailable segments. A `COMPLETE` status refers to the scope stated in metadata; it is not a claim of full-stream coverage unless the coverage record supports that claim. Use `Unknown` or `Not verified` for unconfirmed title, duration, or model details. Stream timestamps use elapsed `HH:MM:SS` offsets; mark approximate offsets explicitly.

## Current stream records

| Stream ID | Title (as supplied) | Status | Record |
|---|---|---|---|
| STREAM-001 | *xQc Tries Vibe Coding a Roblox Game #1* | Gemini report imported; awaiting validation | [Metadata](STREAM-001-roblox-vibe-coding-1/metadata.md) · [Desk review](STREAM-001-roblox-vibe-coding-1/analysis-review.md) |
| STREAM-002 | *xQc spent THOUSANDS Vibe Coding a Roblox Game.. #2* | Gemini report imported; awaiting validation | [Overview](STREAM-002-roblox-vibe-coding-2/README.md) · [Metadata](STREAM-002-roblox-vibe-coding-2/metadata.md) · [Desk review](STREAM-002-roblox-vibe-coding-2/analysis-review.md) |
| STREAM-003 | *xQc DRAINS OCEANS with his Vibe Coded Roblox Game #3* | Gemini report imported and desk-audited; source ID/URL conflict unresolved, footage unverified | [Overview](STREAM-003-roblox-vibe-coding-3/README.md) · [Metadata](STREAM-003-roblox-vibe-coding-3/metadata.md) · [Desk review](STREAM-003-roblox-vibe-coding-3/analysis-review.md) |
| STREAM-004 | *xQc Takes His Vibe Coded ROBLOX Slop for a Test Run.. #4* | Gemini report imported and desk-audited; metadata and report claims unverified; source footage not reviewed | [Overview](STREAM-004-roblox-vibe-coding-4/README.md) · [Metadata](STREAM-004-roblox-vibe-coding-4/metadata.md) · [Desk review](STREAM-004-roblox-vibe-coding-4/analysis-review.md) |
| STREAM-005 | *This Vibe Coded Roblox Game will make me MILLIONS! #5* | Gemini report imported and desk-audited; supplied metadata and report claims unverified; source footage/transcript not reviewed | [Overview](STREAM-005-roblox-vibe-coding-5/README.md) · [Metadata](STREAM-005-roblox-vibe-coding-5/metadata.md) · [Desk review](STREAM-005-roblox-vibe-coding-5/analysis-review.md) |
| STREAM-006 | Two separately titled videos (#6 and #7; see metadata; no shared title supplied) | Gemini report imported and desk-audited; supplied metadata/report claims unverified; source footage/transcripts not reviewed | [Overview](STREAM-006-roblox-vibe-coding-6-and-7/README.md) · [Metadata](STREAM-006-roblox-vibe-coding-6-and-7/metadata.md) · [Desk review](STREAM-006-roblox-vibe-coding-6-and-7/analysis-review.md) |
| STREAM-007 | Two separately titled videos (#8 and #9; see overview; titles as supplied) | Gemini report imported and desk-audited; metadata/report claims unverified; source footage/transcripts not reviewed | [Overview](STREAM-007-roblox-vibe-coding-8-and-9/README.md) · [Report-only findings](STREAM-007-roblox-vibe-coding-8-and-9/findings.md) · [Desk review](STREAM-007-roblox-vibe-coding-8-and-9/analysis-review.md) |
| STREAM-008 | Two separately titled videos (#10 and #11; see overview; titles as supplied: *xQc Rage prompts his First Unreal Engine 5 Game!* and *xQc Tries to Vibe Code a Horror Game in Unreal Engine 5 and Slowly Loses His Mind*) | Gemini report imported and desk-audited; analysis status PARTIAL; metadata/report claims unverified; source footage/transcripts not reviewed | [Overview](STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md) · [Metadata](STREAM-008-unreal-engine-5-vibe-coding-10-and-11/metadata.md) · [Report-only findings](STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md) · [Desk review](STREAM-008-unreal-engine-5-vibe-coding-10-and-11/analysis-review.md) |

No stream analysis is performed by the existence of this structure. Add a stream directory only when its source and research record are ready.
