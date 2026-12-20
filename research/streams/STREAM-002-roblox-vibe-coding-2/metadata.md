# Stream metadata — STREAM-002

- **Stream ID:** STREAM-002
- **YouTube URL (as supplied):** https://youtu.be/0uW7fX9J38Y?si=GdeMUnCG-xScZar4
- **YouTube video ID:** `0uW7fX9J38Y`
- **Stream title (as supplied; not independently checked):** *xQc spent THOUSANDS Vibe Coding a Roblox Game.. #2*
- **Channel (as supplied):** `xQc`
- **Published (as supplied; not independently checked):** 2026-12-10
- **Duration (as supplied; not independently checked):** 55:53 (`3,353` seconds)
- **Analysis/import date (UTC):** 2026-12-18. The Gemini analysis date itself was not supplied.
- **Analysis status:** PARTIAL — report imported and desk-audited; source verification pending (documented status vocabulary per research/README.md).
- **Gemini model (if known):** Not stated in the supplied report

## Coverage report as stated by Gemini

The report claims a complete spoken-transcript review from `00:00:00` to `00:55:51` (described as 100% audio-text coverage) and low-rate visual inspection in five selected windows:

| Elapsed window | Sampling rate | Focus stated in the report |
|---|---:|---|
| `08:20`–`10:37` | `0.08` fps | Git Bash warning, `ROTRUN` folder, `winget` Git installation, Fast mode / Buy credits UI |
| `13:46`–`14:20` | `0.15` fps | MCP permissions, Full access, approved upload folder after PC migration |
| `30:16`–`31:06` | `0.12` fps | House/backyard playtest, Untitled Experience title, playtest blocker |
| `44:20`–`45:40` | `0.10` fps | Sunflower generation, reported $170 spend check, parallel chat thread |
| `53:05`–`55:42` | `0.07` fps | Second MS Paint map sketch, multi-session warning, save prompt, Windows watermark |

- **Visual intervals reported as not frame-inspected:** `00:00`–`08:19`, `10:38`–`13:45`, `14:21`–`30:15`, `31:07`–`44:19`, and `45:41`–`53:04`.
- **Reviewer's coverage note:** The listed windows end at `55:42`, while the supplied duration is `55:53`; the report's skipped-interval list does not mention `55:43`–`55:53`. That final interval is not covered by the stated frame-sampling windows. The claimed transcript ends at `00:55:51`, two seconds before the supplied duration. These are coverage arithmetic notes, not independently checked facts about the video.
- **Coverage limitation:** Sparse sampling in five windows is not frame-by-frame review; events between sampled frames and the long uninspected spans remain unknown.
- **Presence of `a_developer` (as reported):** UNKNOWN / Not observed. The report says only Victor (`Vic`) is addressed by name; this was not independently checked.

## Record links

- [Stream overview](README.md)
- [Archived Gemini report](gemini-raw-analysis.md)
- [Structured report-only observations](findings.md)
- [Desk review](analysis-review.md)
- [Independent verification status](verified-findings.md)
- [Opportunity links](opportunities.md)

## Unresolved questions — all OPEN

These are carried forward from Part 5 of the supplied report. None is resolved by this import or by the scoped desk review.

1. **`a_developer` still absent:** Across Video #1 (`uaCyO5FRyyo`) and Video #2 (`0uW7fX9J38Y`), the report says `a_developer` never appears or is named and only Victor (`Vic`) is referenced off-stream. Check a different VOD/part (such as `#3` or a full Kick VOD) before identifying the collaborator.
2. **Exact Studio Playtest vs. MCP API capability:** At `31:06`, Claude reportedly asks xQc to stop Play mode before applying changes. Check whether the current Studio MCP client exposes a reliable stop-playtest action, and whether the behavior is version- or permission-dependent.
3. **Actual multi-session overwrite damage:** The report says frames from `45:41` to `53:04` were transcript-only. It remains unknown whether the parallel sessions actually corrupted or overwrote map/plant instances before the `53:05` warning.
4. **Exact billing breakdown:** The report says the `$170` at `44:38` was checked off-screen or briefly shown outside the sampled frames. Per-model, Fast Mode, subscription, and subagent billing details remain unknown.

## Import boundary

The source report was supplied as a text block in the user request; no separate attachment filename was provided or mounted in the workspace. The source video, frames, and underlying transcript were not independently reviewed here. The archived Markdown is transcribed from that supplied block; no separate original attachment file was available for a byte-for-byte file comparison. Gemini claims, estimates, classifications, and proposed solutions are not verified findings.
