# Stream metadata — STREAM-006

This stream record imports one attached Gemini report covering two videos. The titles below are video-specific and reproduced as supplied; no separate combined video title is asserted.

| Report section | Title (as supplied) | Video ID | URL (as supplied in report) | Published (as supplied) | Duration (as supplied) |
|---|---|---|---|---|---|
| Video 6 / Part 6 | *Claude AI CRASHED xQc's $10K PC Vibe Coding a Roblox Game (not clickbait)* | `hchAxhGURCY` | https://www.youtube.com/watch?v=hchAxhGURCY | `2026-12-11` | `38:39` (`2,319` seconds) |
| Video 7 / Part 7 | *xQc nearly BRICKS his PC trying to combine ChatGPT Astra 6.3 and Claude Ultra* | `MAjejS3xpPk` | https://www.youtube.com/watch?v=MAjejS3xpPk | `2026-12-12` | `26:37` (`1,597` seconds) |

- **Stream ID:** STREAM-006
- **Channel / series context:** xQc Vibe-Coding Roblox Series, as described by the report; not independently verified.
- **Source report filename:** `xqc_forensic_analysis_videos_6_and_7.md`
- **Report title (as supplied):** *Forensic Stream Analysis & Software Product Discovery Report*
- **Date prepared (as supplied):** `2026-12-19`; timezone not stated. This is later than the import/desk-review date below and is preserved without explanation or reconciliation.
- **Import / desk-review date (UTC):** `2026-12-18`
- **Analysis status:** PARTIAL — report imported and desk-audited; neither source video nor transcript was independently verified.
- **Independent source-coverage estimate:** None; this review did not inspect footage or transcript files.
- **Gemini model:** Not stated in the attachment.

## Coverage claimed by Gemini — not independently checked

The attached report says it reviewed a “complete” timestamped spoken transcript for each video and sampled frames at low rates in selected windows. The transcript files were not separately included in the attachment.

### Video 6 — report claim

- **Transcript interval claimed:** `00:00:00`–`00:38:10`, described as `100%` audio-text coverage. Compared with the supplied duration `38:39`, the final 29 seconds are outside the stated transcript endpoint.
- **Visual windows claimed:**

| Elapsed window | Sampling rate | Focus stated by Gemini |
|---|---:|---|
| `12:42`–`13:45` | `0.08` fps | PowerShell resource check, extra Studio windows, `Total Spend: $3,509` |
| `25:12`–`26:15` | `0.08` fps | CARS upload / approved folders, asset/import caveats, `Settings → Usage`, `Total Spend: $3,578` → `$3,584` |
| `31:06`–`34:10` | `0.06` fps | MCP permissions, approved-folder path, OBS focus conflict, upload result, spend readings |

- **Visual spans reported as transcript-only:** `00:00`–`12:41`, `13:46`–`25:11`, `26:16`–`31:05`, `34:11`–`38:39`.

### Video 7 — report claim

- **Transcript interval claimed:** `00:00:00`–`00:26:11`, described as `100%` audio-text coverage. Compared with the supplied duration `26:37`, the final 26 seconds are outside the stated transcript endpoint.
- **Visual windows claimed:**

| Elapsed window | Sampling rate | Focus stated by Gemini |
|---|---:|---|
| `15:25`–`16:06` | `0.12` fps | 8–10+ Studio instances, `Total Spend: $4,713`, request to close instances |
| `19:17`–`21:25` | `0.07` fps | Codex app/CLI, markdown mailbox, network diagnostic, spend readings |
| `25:00`–`26:17` | `0.09` fps | `Total Spend: $4,887`, cross-chat delivery message, reported PC freeze/lag |

- **Visual spans reported as transcript-only:** `00:00`–`15:24`, `16:07`–`19:16`, `21:26`–`24:59`. The report does not explicitly account for `26:18`–`26:37` after its last visual window and before the supplied duration; preserve as an unreported visual span rather than infer coverage.

### Cross-video coverage claims

The report says neither video contains an appearance or verbal mention of `a_developer`, and Part 5 extends this assertion across seven videos. These are Gemini's claims; no source footage was independently examined.

## Provenance and byte comparison

The attached file was copied to [gemini-raw-analysis.md](gemini-raw-analysis.md) without editing. `cmp` and SHA-256 checks confirmed that the workspace archive is byte-for-byte identical to the attachment available in this task. This establishes identity with the supplied attachment, not with an unavailable upstream Gemini export.

## Open items

- Verify titles, IDs, URLs, publication dates, and durations against the intended source before any footage review.
- Do not reconcile the Video 6 `38:10` / `38:39` or Video 7 `26:11` / `26:37` endpoints without source review; preserve the stated gaps.
- Clarify the report's `2026-12-19` prepared date versus the `2026-12-18` import date; no timezone or explanation is supplied.
- Video 7 visual coverage after `26:17` through the stated `26:37` end is not described in Part 1.
- Resolve report-to-Part-3 mappings and related IDs in [analysis-review.md](analysis-review.md).

## Related records

- [Stream overview](README.md)
- [Attached report archive](gemini-raw-analysis.md)
- [Report-only findings](findings.md)
- [Desk review](analysis-review.md)
- [Verified-findings status](verified-findings.md)
- [Opportunity mapping](opportunities.md)
