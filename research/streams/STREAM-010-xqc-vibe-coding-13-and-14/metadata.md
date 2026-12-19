# Stream metadata — STREAM-010

- **Stream ID:** STREAM-010 (assigned by the project director; next unused ID after STREAM-009)
- **YouTube URLs (as supplied by the project director):**
  - Video 13: https://youtu.be/U2OC2o0ecRI?si=JonpOhJvo7PwDTRT
  - Video 14: https://youtu.be/de6EZdLnBkU?si=Za5284bFqvinjIEU
- **Canonical URL forms stated in the report:** `https://www.youtube.com/watch?v=U2OC2o0ecRI` and `https://www.youtube.com/watch?v=de6EZdLnBkU`
- **Stream titles (as supplied in the attached report; not independently verified):**
  - Video 13 (`U2OC2o0ecRI`): *xQc Vibe Codes Severance Into an Actual Horror Game…*
  - Video 14 (`de6EZdLnBkU`): *xQc Tries Making Anime With AI... and It’s Actually PEAK*
- **Channel (as supplied by the report):** xQc (`UCmDTrq0LNgPodDOFZiSbsww`)
- **Published (as supplied by the report; not verified):**
  - Video 13: `2026-12-16T23:25:14Z`
  - Video 14: `2026-12-16T12:15:34Z`
- **Duration (as supplied by the report; not verified):** Video 13 `2:21:58` (`8,518.466` seconds); Video 14 `1:23:29` (`5,008.933` seconds)
- **Views / likes at retrieval (as supplied by the report; not verified):** Video 13 `251,847` / `2,383`; Video 14 `522,886` / `6,023`
- **Analysis date (UTC):** 2026-12-19 (the report's “Date Prepared”; import and desk-review date are also 2026-12-19)
- **Analysis status:** PARTIAL — the report claims full spoken transcripts plus three targeted visual windows per video; it explicitly does not claim full-frame inspection. Desk review of the report is complete, but source-footage verification is not performed.
- **Gemini model (if known):** Unknown — the report does not name the Gemini model. Model names shown in its description of other on-screen tools are not treated as the report author's model.
- **Source report filename:** `xqc_forensic_analysis_videos_13_and_14.md`
- **Archive provenance:** The supplied Markdown attachment was copied directly to [gemini-raw-analysis.md](gemini-raw-analysis.md), without transcription or formatting changes. `cmp` reports byte-identical content. The attachment and archive are both 30,036 bytes with SHA-256 `920f4d13290aef502500a683abf445ed62e5ca5d7254bdfbcbdceb0a2529116a`. Exact byte-for-byte preservation between the supplied attachment and the archive is therefore established; no format-conversion limitation applies.

## Coverage report as stated by Gemini

The following is a structured restatement of the report's own coverage claims, not an independent observation of the videos. “Visual window” means a low-rate sampled interval, not continuous frame review.

### Video 13 — `U2OC2o0ecRI`

- **Transcript coverage claimed:** `00:00:00`–`02:21:40` (the report calls this full spoken transcript / 100% audio-text).
- **Visual windows claimed:**

| Elapsed window | Sampling rate | Focus stated in the report |
|---|---:|---|
| `12:46`–`14:10` | `0.06` fps | `MDR · Production monitor` dashboard at `127.0.0.1:4761`, asset cards, Blender previews, and Codex prompt window |
| `50:50`–`55:00` | `0.04` fps | UE5 `Visual controls` debug panel, Windows Defender Firewall popup at `51:15`, and carpet shader/fiber inspection |
| `02:09:10`–`02:13:20` | `0.04` fps | ElevenLabs SFX waveform player, Glock 19 / first-person hand defects, agent self-audit claim, and `V5 build` recovery note |

- **Visual spans reported as not inspected / transcript-only:** `00:00`–`12:45`, `14:11`–`50:49`, `55:01`–`02:09:09`, and `02:13:21`–`02:21:58`.
- **Desk-review calculation from the report's own values:** the three windows total `584` seconds, approximately **6.86%** of the supplied `8,518.466`-second duration. At the stated rates they correspond to roughly **25 frame samples**, depending on endpoint counting. The claimed transcript endpoint is `18.466` seconds before the supplied decimal duration (about 18 seconds using the displayed rounded timestamps). This endpoint discrepancy is preserved, not reconciled.

### Video 14 — `de6EZdLnBkU`

- **Transcript coverage claimed:** `00:00:00`–`01:23:10` (the report calls this full spoken transcript / 100% audio-text).
- **Visual windows claimed:**

| Elapsed window | Sampling rate | Focus stated in the report |
|---|---:|---|
| `02:22`–`03:20` | `0.07` fps | Kling 4.5 inside Codex, credit balances and price/credit cards |
| `22:40`–`25:00` | `0.05` fps | Multi-reference prompt setup and remote-job cancellation message |
| `45:50`–`48:45` | `0.04` fps | Generated `Fishing` anime frames, vertical white-bar split glitch, and beach end-card padding mismatch |

- **Visual spans reported as not inspected / transcript-only:** `00:00`–`02:21`, `03:21`–`22:39`, `25:01`–`45:49`, and `48:46`–`01:23:29`.
- **Desk-review calculation from the report's own values:** the three windows total `373` seconds, approximately **7.45%** of the supplied `5,008.933`-second duration. At the stated rates they correspond to roughly **18 frame samples**, depending on endpoint counting. The claimed transcript endpoint is `18.933` seconds before the supplied decimal duration (about 19 seconds using the displayed rounded timestamps). This endpoint discrepancy is preserved, not reconciled.

### Cross-video limitations

- The two videos' claimed visual windows total `957` seconds of `13,527.399` seconds (about **7.07%**) and roughly **43 frame samples** at the stated rates. These calculations describe only the report's sampling plan; they do not establish that every frame in a window was inspected.
- The report's header refers to “all 14 videos” and `~13h 53m` combined. That wider total and the claim that `a_developer` is absent across all 14 videos depend on earlier reports and are **not independently derived or verified by this import**.
- The report calls the non-sampled intervals “Inaccessible / Skipped Visual Sections.” The report does not establish that they were technically inaccessible; they are simply outside its stated visual sampling plan.
- No transcript file, caption file, frame export, or source video was supplied for independent checking in this import.

## Record links

- [Untouched Gemini report](gemini-raw-analysis.md)
- [Independent critical desk review](analysis-review.md)
- [Structured report-only findings](findings.md)
- [Opportunity mapping](opportunities.md)
- [Verified-findings status](verified-findings.md)
- [Central opportunity register](../../opportunities/opportunity-register.md)

## Source unresolved questions — all remain OPEN

The following four questions are carried forward from Part 5 of the supplied report. They are not resolved by the desk review.

1. **Absence of `a_developer` across all 14 videos (`~13h 53m` total):** No person named `a_developer` appears or is verbally mentioned across any of the 14 videos analysed. Confirm whether `a_developer` appears in a different xQc stream series or older VOD archive.
2. **Outcome of the `1,680`-credit remote `Kling 4.0` jobs (`#14: 23:20`):** Whether those four background renders completed, failed, or were manually refunded on Kling's web dashboard remains `UNKNOWN`.
3. **Final `Glock 19` + hand anatomy iteration (`#13: 02:13:20`+):** Frames stop before the re-modeled `V6` hand build completed; whether the `"thumb tumor"` was fixed or superseded by a downloaded asset remains `UNKNOWN`.
4. **Actual cumulative total across all 14 streams:** Combined invoiced totals across Anthropic (`$8,231+`), OpenAI (`$532+` + plan reloads), Kling (`57,000+` credits), ElevenLabs, and Magnific remain `UNKNOWN` without provider invoices.

## Import boundary

This record imports and audits the supplied report only. No finding, quotation, timestamp, visual state, billing amount, credit balance, technical capability, or market claim is marked independently verified. See [analysis-review.md](analysis-review.md) for the full audit and [verified-findings.md](verified-findings.md) for the explicit verification status.
