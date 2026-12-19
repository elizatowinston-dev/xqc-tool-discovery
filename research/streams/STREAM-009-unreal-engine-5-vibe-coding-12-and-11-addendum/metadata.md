# Stream metadata — STREAM-009

- **Stream ID:** STREAM-009 (assigned by this import; see the ID note below)
- **Director-supplied stream ID:** The import brief labelled this report `STREAM-008` and stated that the stream titles were contained in the attachment. `STREAM-008` was already assigned before this import to Videos #10 and #11 in [STREAM-008](../STREAM-008-unreal-engine-5-vibe-coding-10-and-11/metadata.md), so the director selected **STREAM-009** for this report during the import. Stream IDs are permanent and are not reused; STREAM-008's records were left unchanged.
- **YouTube URLs (as supplied by project director):**
  - Video 12: https://youtu.be/C3nuKQN_JUE (report canonical form: `https://www.youtube.com/watch?v=C3nuKQN_JUE`)
  - Video 11: https://youtu.be/zee-bwv6Lh4 — **duplicate of [STREAM-008](../STREAM-008-unreal-engine-5-vibe-coding-10-and-11/metadata.md) Video 11.** This report adds two previously unsampled visual windows for it and does not re-import the video.
- **Stream titles (as supplied in the attached report; not independently verified):**
  - Video 12 (`C3nuKQN_JUE`): *xQc ASSEMBLES the AVENGERS of AI Just to Teach Him How to PROMPT*
  - Video 11 (`zee-bwv6Lh4`): not restated in this report. STREAM-008 records the supplied title *xQc Tries to Vibe Code a Horror Game in Unreal Engine 5 and Slowly Loses His Mind*.
- **Stream title (verified):** Unknown — not verified
- **Duration (as supplied by report; not verified):** Video 12 `1:03:13` (`3,793.233` s); Video 11 `51:40` (repeat of the STREAM-008 figure)
- **Published (as supplied by report; not verified):** Video 12 `2026-12-14T11:00:14Z`; Video 11 not restated
- **Channel (as supplied by report):** xQc (`UCmDTrq0LNgPodDOFZiSbsww`)
- **Views / likes at retrieval (as supplied by report; not verified):** Video 12 `334,173` / `6,016`
- **Participants named in the report (not independently verified):** xQc; Lauren ("Potato"); Thariq. The report states that `a_developer` was not observed in any of the 12 videos analysed to date. Identity, employer, and role claims for Lauren and Thariq are the report's characterisations, not verified facts.
- **Analysis date (UTC):** 2026-12-19 (report "Date Prepared" as supplied; matches import date)
- **Analysis status:** PARTIAL — the report claims a complete spoken transcript plus four targeted visual windows for Video 12, and two additional visual windows for Video 11. Full frame-by-frame inspection is explicitly not claimed. The stated transcript endpoint falls short of the supplied duration, and several observation blocks label intervals as visual that fall outside the report's own windows (see Coverage and the desk review). Desk review is complete; footage verification is not performed.
- **Gemini model (if known):** Unknown — the attached report does not name the model.
- **Source report:** `xqc_forensic_analysis_video_12_and_11_update.md` (attachment; 25,936 bytes; 198 lines). The archived copy is [gemini-raw-analysis.md](gemini-raw-analysis.md). `cmp` reports byte-identical content and both files have SHA-256 `c5f5f2e25e5aadbfefb50a9231484acc2bf95c29c316f70be82d9cb2fd46054f`. No format conversion was applied; the raw copy is a file copy, not a transcription.

## Coverage

- **Coverage summary:** Report claims a complete spoken transcript of Video 12 (`00:00:00`–`01:02:51`) plus four targeted visual windows at `0.06`–`0.08` fps. For Video 11 it claims only two additional visual windows (`23:57`–`25:12`, `45:16`–`48:53`) on top of the coverage already recorded in STREAM-008. The method used to obtain the transcript (platform captions or audio transcription) is not stated.
- **Reviewed intervals (elapsed HH:MM:SS; as claimed by report):**
  - Video 12 transcript: `00:00:00`–`01:02:51`
  - Video 12 visual windows: `02:13`–`03:53` (0.06 fps); `33:32`–`35:00` (0.08 fps); `39:17`–`40:28` (0.07 fps); `49:02`–`50:57` (0.07 fps)
  - Video 11 visual windows (this report): `23:57`–`25:12` (0.08 fps); `45:16`–`48:53` (0.06 fps)
- **Coverage estimate (calculated by this desk review from the report's own windows):**
  - Video 12: visual windows total `374` s of `3,793` s, about `9.9%`. At the stated sampling rates the windows contain roughly 26 sampled frames in total (`100 s × 0.06` + `88 s × 0.08` + `71 s × 0.07` + `115 s × 0.07`).
  - Video 11: this report adds `292` s of `3,099` s, about `9.4%`, roughly 19 sampled frames. Combined with the `278` s recorded in STREAM-008, Video 11 visual sampling is about `570` s of `3,099` s, about `18.4%` — but the two reports' windows should be read together before that figure is used.
  - Transcript coverage is claimed for `3,771` s of `3,793` s for Video 12 (about `99.4%`); this is not checked against source.
- **Unreviewed intervals / gaps:**
  - Video 12: `01:02:51`–`01:03:13` (approx. 22 s) falls outside the claimed transcript endpoint, yet the report's "transcript-only" list extends to `01:03:13` (T-1).
  - Video 12 transcript-only spans as stated: `00:00`–`02:12`, `03:54`–`33:31`, `35:01`–`39:16`, `40:29`–`49:01`, `50:58`–`01:03:13`. The report labels these "inaccessible / skipped"; nothing in the report shows that any interval was inaccessible rather than simply not sampled.
  - Video 11: the two windows in this report are the only new visual coverage; all intervals outside STREAM-008's three windows and these two remain transcript-only in both reports (`00:00`–`15:24`, `16:53`–`23:56`, `25:13`–`32:54`, `33:58`–`39:30`, `41:41`–`45:15`, `48:54`–`51:40`).
- **Review method and notes:** Desk review of the supplied report only. No footage, transcript, or frame was accessed by this import. Source-footage verification is outstanding. The report was checked against the repository's STREAM-008 record for the duplicate-video claim; the two new Video 11 windows are indeed outside STREAM-008's recorded windows.
