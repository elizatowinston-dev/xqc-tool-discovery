# Stream metadata — STREAM-005

- **Stream ID:** STREAM-005
- **YouTube URL (as supplied):** https://youtu.be/fPypzNCJI0Y?si=rig8o4QT0UG-HG5Y (not independently checked)
- **Video ID (as supplied):** `fPypzNCJI0Y` (not independently checked)
- **Stream title (as supplied):** *This Vibe Coded Roblox Game will make me MILLIONS! #5* (not independently checked)
- **Channel (as supplied):** `xQc` (not independently checked)
- **Published (as supplied):** `2026-12-11` (not independently checked)
- **Duration (as supplied):** `38:44` (`2,324` seconds; not independently checked)
- **Chapters (as supplied):** `00:00` “scouting the competition”; `10:54` “prompting”
- **Import / desk-review date (UTC):** 2026-12-18
- **Analysis status:** PARTIAL — report archived and desk-audited; source video/transcript, metadata, and claims were not independently verified.
- **Gemini model:** Not stated in the report.

## Coverage claimed by Gemini — not independently confirmed

- **Transcript interval claimed:** `00:00:00`–`00:38:21`, described as “100% audio-text coverage.” Against the report's supplied `38:44` duration, the stated endpoint leaves the final `00:00:23` outside that interval. No transcript was separately supplied or checked.
- **Visual method claimed:** Sparse frame inspection at the following low rates and windows:

| Elapsed window | Sampling rate | Focus stated by Gemini |
|---|---:|---|
| `13:36`–`14:10` | `0.12` fps | MCP/Computer Use routing and `Total Spend: $2,693` |
| `28:36`–`29:18` | `0.12` fps | `Total Spend: $2,949`, agent sessions, and model routing |
| `30:22`–`31:28` | `0.09` fps | `Settings → Usage` (`$23.29` remaining), Fast-mode failure toast, `Total Spend` `$3,020` → `$3,112` |

- **Other visual spans reported as not frame-inspected:** `00:00`–`13:35`, `14:11`–`28:35`, `29:19`–`30:21`, and `31:29`–`38:44`. These are Gemini's stated gaps, not an independent review log. Sampling is sparse even inside the three selected windows.
- **Actual independent review coverage:** No source video, frame, or transcript was reviewed.
- **`a_developer` presence (as reported):** `UNKNOWN / Not observed` across videos `#1`–`#5`; the cross-video assertion was not independently checked.

## Provenance and duplicate-copy note

The initial supplied report was inline and appeared twice in the intake context; no separate attachment or source filename was available. One complete copy of the report body is archived in [gemini-raw-analysis.md](gemini-raw-analysis.md). The later inline copy is also available in the conversation, but there is no separate Gemini export against which to establish byte-for-byte equivalence. The archive excludes the surrounding import prompt and Arena metadata. No source video or transcript was downloaded or reviewed.

## Open items

- Verify title, URL, video ID, publication date, duration, and chapters against the intended source before source review.
- Reconcile the transcript endpoint `00:38:21` with the stated video duration `38:44`; Part 5 also describes frames through `38:44` as transcript-only, which extends past the stated transcript endpoint.
- Resolve the report's Part 5 questions and the mapping/coverage discrepancies documented in [analysis-review.md](analysis-review.md).

## Related records

- [Stream overview](README.md)
- [Archived Gemini report](gemini-raw-analysis.md)
- [Desk review](analysis-review.md)
- [Report-only findings](findings.md)
- [Verified-findings status](verified-findings.md)
- [Opportunity mapping](opportunities.md)
