# Stream metadata — STREAM-008

- **Stream ID:** STREAM-008
- **YouTube URLs (as supplied by project director):**
  - Video 10: https://youtu.be/sK_0avt6bOQ (report canonical form: `https://www.youtube.com/watch?v=sK_0avt6bOQ`)
  - Video 11: https://youtu.be/zee-bwv6Lh4
- **Stream titles (as supplied in the attached report; not independently verified):**
  - Video 10 (`sK_0avt6bOQ`): *xQc Rage prompts his First Unreal Engine 5 Game!*
  - Video 11 (`zee-bwv6Lh4`): *xQc Tries to Vibe Code a Horror Game in Unreal Engine 5 and Slowly Loses His Mind*
- **Stream title (verified):** Unknown — not verified
- **Duration (as supplied by report; not verified):** Video 10 `54:10` (`3,249.933` s); Video 11 `51:40` (`3,099.137` s)
- **Published (as supplied by report; not verified):** Video 10 `2026-12-14T01:56:27Z`; Video 11 `2026-12-14T04:49:26Z`
- **Channel (as supplied by report):** xQc (`UCmDTrq0LNgPodDOFZiSbsww`)
- **Views / likes at retrieval (as supplied by report; not verified):** Video 10 `541,957` / `9,034`; Video 11 `372,468` / `8,718`
- **Analysis date (UTC):** 2026-12-19 (report "Date Prepared" as supplied; matches import date)
- **Analysis status:** PARTIAL — the Gemini report claims full transcripts plus sparse targeted visual windows for both videos. Transcript endpoints are stated as 20 seconds short of each supplied duration, and visual coverage is sparse (see Coverage). Desk review is complete; footage verification is not performed.
- **Gemini model (if known):** Unknown — the attached report does not name the model.
- **Source report:** `xqc_forensic_analysis_videos_10_and_11.md` (attachment; 35,389 bytes). The archived copy is [gemini-raw-analysis.md](gemini-raw-analysis.md). `cmp` reports byte-identical content, and both files have SHA-256 `997798026d5d87a6a503ef878b098b58500702d334fdfd0bae03c43aa8a92130`.

## Coverage

- **Coverage summary:** Report claims complete spoken transcripts for both videos plus targeted visual inspection windows (`0.06`–`0.08` fps). It states that full frame-by-frame inspection was not performed. The method used to obtain the transcripts (captions or audio transcription) is not stated.
- **Reviewed intervals (elapsed HH:MM:SS; as claimed by report):**
  - Video 10 transcript: `00:00:00`–`00:53:50`
  - Video 10 visual windows: `14:35`–`16:27` (0.08 fps); `24:26`–`28:03` (0.06 fps); `39:02`–`41:11` (0.07 fps)
  - Video 11 transcript: `00:00:00`–`00:51:20`
  - Video 11 visual windows: `15:25`–`16:52` (0.08 fps); `32:55`–`33:57` (0.08 fps); `39:31`–`41:40` (0.07 fps)
- **Coverage estimate (calculated by this desk review from the report's own windows):** Visual windows total 458 s (Video 10) + 278 s (Video 11) = 736 s of 6,350 s combined supplied runtime, about 11.6%. Transcript coverage is claimed for about 105:10 of 105:50 combined, but this is not checked against source.
- **Unreviewed intervals / gaps:**
  - Video 10: `53:50`–`54:10` (20 s) is not covered by the stated transcript endpoint and is not described as visually reviewed. The report's transcript-only list ends at `54:10`, so the gap is internal to the report.
  - Video 11: `51:20`–`51:40` (20 s), same issue.
  - Visual-only gaps: all remaining intervals are transcript-only per the report (Video 10: `00:00`–`14:34`, `16:28`–`24:25`, `28:04`–`39:01`, `41:12`–`54:10`; Video 11: `00:00`–`15:24`, `16:53`–`32:54`, `33:58`–`39:30`, `41:41`–`51:40`).
- **Review method and notes:** Desk review of the supplied report only. No footage, transcript, or frame was accessed by this import. Source-footage verification is outstanding.
