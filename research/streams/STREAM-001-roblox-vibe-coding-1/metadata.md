# Stream metadata — STREAM-001

- **Stream ID:** STREAM-001
- **YouTube URL:** https://www.youtube.com/watch?v=uaCyO5FRyyo
- **YouTube video ID:** `uaCyO5FRyyo`
- **Stream title (as supplied; not independently checked):** *xQc Tries Vibe Coding a Roblox Game #1*
- **Channel (as supplied):** `xQc`
- **Published (as supplied; not independently checked):** 2026-12-09
- **Duration (as supplied; not independently checked):** 1:10:54 (`4,254` seconds)
- **Analysis/import date (UTC):** 2026-12-18. The Gemini analysis date itself was not supplied.
- **Analysis status:** PARTIAL — report imported and desk-audited; source verification pending (documented status vocabulary per research/README.md).
- **Gemini model (if known):** Not stated in the supplied report

## Coverage report as stated by Gemini

The following coverage description is imported from the Gemini report and has **not** been independently checked against the video, transcript, or frames in this task.

- **Transcript coverage claimed:** Full spoken transcript from `00:00:01` to `01:10:50` (Gemini reports 100% audio-text coverage).
- **Visual method claimed:** Multi-frame inspection at low sampling rates from `0.06` to `0.20` frames per second, in six selected windows:

| Elapsed window | Sampling rate | Focus stated in the report |
|---|---:|---|
| `02:35`–`03:45` | `0.20` fps | Claude Desktop/Code onboarding and Roblox Studio MCP setup |
| `15:20`–`17:40` | `0.10` fps | Model/effort selection, Git Bash warning, initial Roblox MCP run |
| `26:40`–`30:37` | `0.08` fps | MS Paint map sketch and annotation workflow |
| `48:26`–`49:53` | `0.15` fps | MCP Permissions modal and asset upload failures |
| `01:01:02`–`01:03:57` | `0.08` fps | 16–19 active agents, context percentage, visual output inspection |
| `01:08:20`–`01:10:33` | `0.06` fps | Final map critique, *Rob Rush* benchmark, lighting wrap-up |

- **Visual spans reported as not inspected:** `00:00`–`02:34`; `03:46`–`15:19`; `17:41`–`26:39`; `30:38`–`48:25`; `49:54`–`01:01:01`; `01:03:58`–`01:08:19`. The Gemini report says findings in those spans rely strictly on the spoken transcript.
- **Coverage limitation stated by Gemini:** selected low-rate windows are not full frame-by-frame coverage.
- **Presence of `a_developer` (as reported):** UNKNOWN / Not observed. The report names Victor as an off-stream collaborator and says it does not mention or show `a_developer`; neither claim has been independently checked here.

## Record links

- [Untouched Gemini report](gemini-raw-analysis.md)
- [Independent critical review](analysis-review.md)
- [Verified-findings status](verified-findings.md)
- [Opportunity links from this stream](opportunities.md)

## Unresolved questions — all OPEN

These questions are carried forward from the Gemini report and remain unresolved. Their full original wording is also retained in [analysis-review.md](analysis-review.md).

1. **Identity of `a_developer`:** The request specifically asked to focus on `a_developer`, who does not appear or get referenced in this video (`uaCyO5FRyyo`). Confirm whether `a_developer` appears in a different xQc stream VOD/part (`#2` or an earlier livestream) or whether the collaborator **Victor** is the person in question.
2. **Actual API Spend & Billing Configuration:** Exact credit draw between `15:30` and `01:10:50` was never shown on the Anthropic/billing dashboard screen—only spoken estimates (`$100`, `$500` auto-reload, `$10,000` monthly cap).
3. **Post-`49:53` Blender Upload Resolution:** Whether xQc eventually resolved the `Approved upload directories` issue in Roblox Studio or gave up on Blender uploads for the remainder of the session requires checking frames between `49:54` and `01:01:01`.
4. **Roblox Studio `Lighting.Technology` API Restriction:** Verify against current Roblox Engine documentation whether `Lighting.Technology` can be mutated from a Studio Plugin / MCP tool context or if it remains strictly restricted to the Studio Properties UI / manual edit.
5. **Uninspected Visual Windows:** Minor visual errors, terminal outputs, or plugin pop-ups inside the transcript-only spans (`03:46`–`15:19`, `17:41`–`26:39`, `30:38`–`48:25`, `49:54`–`01:01:01`) were not frame-verified. If you want a follow-up frame pass on any specific timestamp span from those gaps, share the range and I can inspect it next.

## Import boundary

This record imports the supplied report only. The source video and transcript were not independently watched or reviewed for this task. The archived Markdown is the only report copy available in the workspace; no original attachment/source file was available for byte-for-byte comparison, so exact archive equivalence remains unverified. No finding, market claim, billing figure, or technical feasibility claim is marked validated.
