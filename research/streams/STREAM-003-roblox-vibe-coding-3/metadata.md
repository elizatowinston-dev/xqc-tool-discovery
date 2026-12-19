# Stream metadata — STREAM-003

- **Stream ID:** STREAM-003
- **YouTube video ID (canonical):** `1ZkOhe8zYQw`
- **YouTube URL (canonical):** https://www.youtube.com/watch?v=1ZkOhe8zYQw
- **Stream title (canonical):** *xQc DRAINS OCEANS with his Vibe Coded Roblox Game #3*
- **Channel (canonical):** `xQc`
- **Published (canonical):** 2026-12-10
- **Duration (canonical):** `1:01:45` (`3,705` seconds)
- **Identity provenance:** Confirmed by the Project Director on 2026-12-19 based on the original Gemini report (Part 1), which states the same ID, title, channel, publication date, and duration. The URL previously supplied in task instructions, https://youtu.be/0uW7fX9J38Y?si=GdeMUnCG-xScZar4, has video ID `0uW7fX9J38Y`, which is recorded for STREAM-002, and is incorrect for STREAM-003. The identity fields are report-derived; source footage has not been independently reviewed.
- **Analysis/import date (UTC):** 2026-12-18. The Gemini analysis date/model were not supplied.
- **Analysis status:** PARTIAL — report imported and desk-audited; source verification pending.
- **Gemini model (if known):** Not stated in the supplied report

## Coverage claimed by Gemini

The following is the report's coverage description, not an independently confirmed review log.

- **Transcript coverage claimed:** Full spoken transcript from `00:00:01` to `01:01:40`, described as 100% audio-text coverage. Compared with the stated duration `01:01:45`, those endpoints leave the first second (`00:00`–`00:00`) and the final five seconds (`01:01:41`–`01:01:45`) outside the stated interval. The report does not explain this arithmetic discrepancy.
- **Visual method claimed:** Multi-frame inspection at low sampling rates in four selected windows:

| Elapsed window | Sampling rate | Focus stated in report |
|---|---:|---|
| `02:26`–`03:13` | `0.15` fps | Settings → Usage balance, Fast mode, `CONTRACT.md`, Studio scaling, `Untitled Experience` |
| `16:17`–`17:24` | `0.09` fps | Balance change, split-pane sessions, `MAIN`, `ISLAND`, and `FUNCTIONALITY` |
| `35:50`–`36:31` | `0.12` fps | Cross-session conflict warning, radius `882`, unsaved-place notice, contract files |
| `52:21`–`53:03` | `0.12` fps | Vegetation lag and split-pane agent dashboard |

- **Visual spans reported as not frame-inspected:** `00:00`–`02:25`, `03:14`–`16:16`, `17:25`–`35:49`, `36:32`–`52:20`, and `53:04`–`01:01:45`.
- **Coverage limitation:** Four sparse visual windows are not full frame-by-frame review. Most observation timestamps fall outside those windows or only partially overlap them; any transcript coverage claim is also unverified here.
- **Presence of `a_developer` (as reported):** UNKNOWN / Not observed across all three videos. The report says Victor is mentioned once at `02:50`; this was not checked against any source video or transcript.

## Record links

- [Stream overview](README.md)
- [Archived Gemini report](gemini-raw-analysis.md)
- [Structured report-only findings](findings.md)
- [Desk review](analysis-review.md)
- [Independent verification status](verified-findings.md)
- [Opportunity mapping](opportunities.md)

## Unresolved questions

Questions 1–3 reproduce the substance of the supplied report's Part 5 and remain OPEN. Question 4 was resolved on 2026-12-19 (see below).

1. **Identity of `a_developer`:** Across all three videos (`uaCyO5FRyyo`, `0uW7fX9J38Y`, and `1ZkOhe8zYQw`), does `a_developer` appear in a later video (`#4+`) or an unedited Kick VOD? The report says only Victor (`Vic`) is referenced off-stream.
2. **Exact total bill across `#1`–`#3`:** The report claims two balance snapshots in Video #3, `$877.26` at `02:33` and `$617.53` at `16:17`; total invoices across all three sessions remain unknown. These are report claims, not amounts independently verified here.
3. **Final Playtest Deadlock / Multi-Instance Feasibility:** Can Roblox Studio MCP reliably drive two isolated Studio instances (one building, one playtesting) to solve OPP-303 without manual intervention? The report says current Studio MCP specifications and practical testing are needed.
4. **Source identity — RESOLVED (2026-12-19):** The Project Director confirmed the canonical source for STREAM-003 as video ID `1ZkOhe8zYQw` (https://www.youtube.com/watch?v=1ZkOhe8zYQw), *xQc DRAINS OCEANS with his Vibe Coded Roblox Game #3*, published 2026-12-10, duration `1:01:45`, based on the original Gemini report. The previously supplied URL pointing at STREAM-002's video is incorrect for this stream. Independent footage verification of the confirmed source is still outstanding.

## Import boundary

The report was supplied inline in the user message; no separate attachment file was available for byte-for-byte comparison. The archived Markdown is a transcription of the supplied report. Trailing spaces on whitespace-only separator lines were normalized for a clean diff; no report wording was changed. Exact byte equivalence to a separate original cannot be established. No source footage, frames, or transcript were independently reviewed. Gemini claims, estimates, classifications, and proposals are not verified findings.
