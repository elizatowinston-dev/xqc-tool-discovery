# Stream metadata — STREAM-004

- **Stream ID:** STREAM-004
- **YouTube URL (as supplied):** https://youtu.be/lPRVpqEhjsA?si=QjNckWiLLNTLk7F8 (not independently checked)
- **Video ID (as supplied):** `lPRVpqEhjsA` (not independently checked)
- **Stream title (as supplied):** *xQc Takes His Vibe Coded ROBLOX Slop for a Test Run.. #4* (not independently checked)
- **Channel (as supplied):** `xQc` (not independently checked)
- **Published (as supplied):** `2026-12-10` (not independently checked)
- **Duration (as supplied):** `57:02` (`3,422` seconds; not independently checked)
- **Import / desk-review date (UTC):** 2026-12-18
- **Analysis status:** PARTIAL — report imported and desk-audited; source verification not performed.
- **Gemini model:** Not stated in the supplied report.

## Coverage claimed by Gemini — not independently confirmed

- **Transcript interval claimed:** `00:00:00`–`00:56:50`, described by the report as “100% audio-text coverage.” Compared with the supplied `57:02` duration, the stated interval leaves the final `00:00:12` outside its endpoint. This import does not verify the transcript, its completeness, or the reported percentage.
- **Visual method claimed:** sparse frame inspection at the following low rates and exact windows:

| Elapsed window | Sampling rate | Focus stated by Gemini |
|---|---:|---|
| `04:01`–`04:43` | `0.12` fps | “How to escape my owner” stray chat/desktop notification check |
| `22:13`–`22:46` | `0.12` fps | `Claude Usage` overlay (`Extra Spend: $1,783.23`), `Settings → Usage` (`$788.57` remaining), and `Start wave` UI during exploration |
| `27:13`–`27:46` | `0.12` fps | `VictorB` relaying an unnamed developer's smoothing tip; `The place is not saved.` notices across `MAIN` and `ISLAND` panes |
| `52:10`–`53:10` | `0.10` fps | Multiple Roblox Studio windows / `.rbxl` copies, `Extra Spend` changing from `$2,533` to `$2,583`, and `CARS` waiting for Play mode |

- **Other visual spans:** Frames outside those four windows were not reported as frame-inspected. Sparse sampling also does not establish continuous visual state between sampled frames. Observations outside the windows rely on the report's transcript claims.
- **Actual independent review coverage in this import:** No footage, frames, or transcript were reviewed. The windows above describe Gemini's claimed method only.
- **`a_developer` presence (as reported):** “UNKNOWN / Not observed” across Videos `#1`–`#4`; not independently checked. The report separately says `VictorB` relayed a tip from an unnamed developer at `27:21`.

## Provenance and archive notes

The full report was supplied inline in the latest user turn; no separate source attachment was present in the workspace. We compared the earlier archive transcription against this available full copy. The diff found only formatting differences: the full copy contains two-space spacer lines after `OBS-401`–`OBS-407` and a terminal newline; the report wording, IDs, timestamps, values, and structure otherwise matched. The archive now uses the available full inline copy, including those spacer lines.

The prior conversation context indicated the report/import prompt may have appeared twice, but only one complete source occurrence is available here; the second original paste could not be compared. One occurrence is archived, not treated as a second analysis. With no separate original attachment or second full pasted copy, byte-for-byte equivalence to those unavailable originals cannot be established.

The archived file is [gemini-raw-analysis.md](gemini-raw-analysis.md). Report provenance and review commentary are kept outside that file.

## Open items

- Confirm the supplied title, video ID, URL, publication date, and duration against the intended source before any source review.
- Verify the transcript endpoints and coverage claim, including the final 12 seconds, if a transcript/source becomes available.
- Resolve the report's open questions in [analysis-review.md](analysis-review.md) only through appropriate future review; none are resolved by this import.

## Related records

- [Stream overview](README.md)
- [Desk review](analysis-review.md)
- [Report-only findings](findings.md)
- [Verification status](verification-status.md)
- [Verified findings status](verified-findings.md)
- [Opportunity mapping](opportunities.md)
