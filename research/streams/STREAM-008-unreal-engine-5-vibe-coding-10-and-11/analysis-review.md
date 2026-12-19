# Desk review — STREAM-008

**Scope:** Internal audit of the supplied Gemini report (`xqc_forensic_analysis_videos_10_and_11.md`) only. This is **not** independent verification of either video, its transcript, its on-screen data, or its technical claims. Where external sources are cited, they are used only to narrow claims, and each is labelled as secondary or community material. No footage was reviewed.

## A. Coverage

- **Claimed scope:** Full spoken transcripts for Video 10 (`00:00:00`–`00:53:50`) and Video 11 (`00:00:00`–`00:51:20`), plus six targeted visual windows at `0.06`–`0.08` fps (Video 10: `14:35`–`16:27`, `24:26`–`28:03`, `39:02`–`41:11`; Video 11: `15:25`–`16:52`, `32:55`–`33:57`, `39:31`–`41:40`).
- **Method:** The report describes the transcript as "100% audio-text" but does not say whether the transcript came from platform captions or from audio transcription. This determines how much weight the quotations can carry, and the report does not state it.
- **Visual coverage:** The visual windows total 736 s of 6,350 s combined runtime, about 11.6% (see [metadata.md](metadata.md)). The report itself says full 60 fps inspection was not performed. Visual claims therefore rest on a small number of sampled frames.
- **Uninspected intervals:** Both videos have stated transcript-only spans. The transcript endpoints also fall 20 seconds short of the supplied durations (T-1, T-2).
- **Over-claiming:** The header claims "100% audio-text" for both videos. The stated endpoints do not support that for the final 20 seconds of each video. Part 4's "across all 11 videos" spend framing and Part 5's absence-of-`a_developer` claim extend beyond this two-video scope.

## B. Evidence quality

- **Timestamps:** Most observations include timestamps. Several observations label a visual modality for intervals that lie outside the report's own visual windows (T-3 to T-7). These visual labels are not supported by the report's own methodology.
- **Direct observation vs. inference:** Quotes and on-screen text are mostly separated from the report's interpretation, but several interpretive labels are mixed into "Problem" lines (for example, "most game-dev agents lack…", "proven viral UX", "silently substitute"). These are inferences in the report, and are recorded here as such.
- **Quote attribution:** Quotes are attributed to xQc, to the agent (on-screen text), or to chat. Some quotes are described as "verbatim" but the report's transcript source is not stated, so verbatim status cannot be checked.
- **Chat vs. confirmed problem:** `LEAKED` and `SENSITIVE INFO` (OBS-1103) are chat messages. The report itself states that raw secrets were not visible in its sampled frames and that exposure is unknown (Part 5, Q2). The label `CONFIRMED` for OBS-1103 describes the credential-safety concern, not a confirmed leak.
- **Agent statements:** The Live Coding crash cause (OBS-1006) and the `UE-GOTY` attribution are the agent's own statements. The report also states that the full log is not legible (Part 5, Q3).
- **Frequency labels:** "Repeated" is applied to several observations that have one instance in this stream (for example OBS-1008, OBS-1101, OBS-1107). Cross-stream recurrence (`#6`, `#7`) is cited without matching STREAM-008 evidence in some cases (OBS-1003, see T-11). Frequency labels are recorded as report claims only.

## C. Opportunity quality

- **Logical link to observations:** Most Part 3 rows map cleanly to their observations. Exceptions are listed in E.
- **Scope beyond evidence:** Several proposals extend far beyond what the footage shows, for example a "Virtual Studio Floor" (OBS-1005), a Vercel-hosted economy simulator (OBS-1001), and a browser-based style extractor (OBS-1105). These are proposals only.
- **Combined problems:** The following records combine distinct problems and are flagged for later split decisions (not split here, because the report defines each ID):
  - **OPP-1001:** status ambiguity, context-window composition, and session-restart requirement (OBS-1002).
  - **OPP-1002:** hierarchy UI and work-stealing scheduling (OBS-1003 and OBS-1102).
  - **OPP-1004:** Live Coding crash, import prompt, and crash-log capture (OBS-1006).
  - **OPP-1103:** Epic sign-in rejection, missing animated skin, and skin-tone texture mismatch (OBS-1104).
  - **OPP-1104:** style extraction, prompt compilation, and asset-catalogue lookup (OBS-1105).
  - **Part 4, item 5:** `OPP-702` + `OPP-1102` + `OPP-1106` are presented as one "suite" although they are separate records.
- **Technical assumptions:** Solution sketches assume capabilities that are not shown in the footage. Examples: JSON balance-table parsing (OPP-1005), `sha256` manifests (OPP-904, not this stream), local Studio plug-ins, and OBS auto-blur (OPP-702). Each needs validation before any claim is made.
- **Market-demand claims:** "Non-technical directors and indie teams want…" (OBS-1005), "Most game-dev agents lack…" (OBS-1107), and "viral" (Part 4, item 1) are unsupported by the report. They are not demand evidence.

## D. Technical context

- **Existing features and alternatives mentioned or relevant:**
  - Claude's `Thinking...` indicator and context-window panel are praised in the Claude desktop app (OBS-1002). Anthropic's Claude Code documentation describes a `/context` command that shows a category breakdown of context usage, including system prompt, system tools, MCP tools, and memory files ([4](https://code.claude.com/docs/en/context-window)). The report does not say whether the desktop app exposes the same breakdown, and the desk review did not test the desktop app. The existence of `/context` in the CLI means the report's "missing" claim should be scoped to the desktop UI.
  - Unreal Engine Live Coding: community and tutorial sources state that Live Coding does not reliably patch UPROPERTY, UFUNCTION, struct or class layout changes, and recommend closing the editor and building from the IDE for those changes ([1](https://bugnet.io/blog/how-to-fix-unable-to-build-while-live-coding-is-active-in-unreal), [2](https://unrealcommunity.wiki/live-compiling-in-unreal-projects-tp14jcgs), [3](https://store.algosyntax.com/tutorials/unreal-engine/ue5-unable-to-build-while-live-coding-is-active/)). This is consistent with the report's crash attribution (OBS-1006), but it does not establish the crash cause in this session. These are not official Epic documents and should be checked against Epic's own documentation before use.
  - Other tools named in the report (Codex/`max_subagents` configuration, ElevenLabs hosted MCP, Epic MetaHuman export/OAuth, Magnific, Poly Haven, Quixel Megascans, Vercel) were **not** checked during this desk review.
- **Overly broad technical claims:**
  - "Live Coding hot-reload frequently crashes" (OBS-1006). One session is cited.
  - "Desktop AI coding apps fail on three UX fundamentals" (OBS-1002). Three observations are generalised from one app and one session.
  - "Epic rejected the unattended sign-in" (OBS-1104). The report shows an on-screen statement, not Epic's policy.
  - "Silent" dual-workspace divergence (OBS-1004). The agent disclosed the divergence on screen, although late.
- **Questions needing official documentation or practical testing:**
  - Current Codex and Claude desktop UI capabilities for idle/working state, context breakdown, and runtime concurrency limits (OBS-1002).
  - Whether the `max_subagents`-style setting is hot-reloadable in the product at all (OBS-1002).
  - Unreal Live Coding behaviour with the project's engine version (UE 5.9 per report) and with reflection-macro changes (OBS-1006).
  - Epic and MetaHuman policy on unattended sign-in and export (OBS-1104).
  - ElevenLabs hosted MCP OAuth behaviour and the content of any chat-visible auth prompt (OBS-1103).
  - Claude Code and Codex headless or subagent controls (not tested).

## E. Consistency

- **Observation IDs:** `OBS-1001`–`OBS-1009` (Video 10) and `OBS-1101`–`OBS-1108` (Video 11) are unique and sequential within each block. Total: 17. No duplicated observation IDs were found.
- **Opportunity IDs:** Source-issued IDs are preserved as supplied. New to the repository: `OPP-1001`, `OPP-1002`, `OPP-1003`, `OPP-1004`, `OPP-1005`, `OPP-1101`, `OPP-1103`, `OPP-1104`, `OPP-1105`, `OPP-1106`. Mapped or referenced without a standalone definition: `OPP-1102`, `OPP-604`. Existing repository records referenced: `OPP-02`, `OPP-06`, `OPP-204`, `OPP-203`, `OPP-302`, `OPP-303`, `OPP-601`, `OPP-602`, `OPP-701`, `OPP-702`, `OPP-804`, `OPP-901`, `OPP-12`, `OPP-08`, `OPP-404`, `OPP-10`, `OP-001`.
- **Observation → opportunity mapping:** 15 of the 17 observations map to a Part 3 row or a repository-assigned record. OBS-1007 and OBS-1107 have no Part 3 row and were given repository-assigned records (OP-005, OP-004). OBS-1008 maps to a composite row (OPP-804 + OPP-604) that combines unrelated problems (see C). OBS-1102 is mapped inconsistently between Part 2 (OPP-701) and Part 3 (OPP-1002); both are recorded.
- **Part 3 references without Part 2 observations:** `OPP-02` cites `#11: 33:07`, and `OPP-901` cites `#11: 32:55`. Neither has a Video 11 observation block, although `32:55` is the start of a visual window (T-10).
- **Duplicates within the report:** `OBS-1005` and `OPP-901` restate the same live-dashboard concept; `OPP-901` already exists in STREAM-007 and is treated as the same record. The Part 4 "Virtual Studio Floor" upgrade does not create a new ID.
- **Timestamp discrepancies (documented; not reconciled):**
  - **T-1:** Video 10 transcript endpoint `00:53:50` vs supplied duration `54:10` (20 s). The stated transcript-only span runs to `54:10`, which overlaps the claimed transcript coverage.
  - **T-2:** Video 11 transcript endpoint `00:51:20` vs supplied duration `51:40` (20 s). Same pattern.
  - **T-3:** `OBS-1005` (Video 10) is labelled visual + audio and includes `33:57`. That time is outside Video 10's visual windows (`24:26`–`28:03`). `33:57` is the end of Video 11's window `32:55`–`33:57`, so this may be a cross-video timestamp slip. Not corrected.
  - **T-4:** `OBS-1006` lists `29:00`–`29:20` as visual + audio. Per the report's windows, `28:04`–`39:01` is transcript-only.
  - **T-5:** `OBS-1104` lists `24:15`–`27:40`, `43:00`–`43:30`, `46:05`–`46:15`, and `48:45`–`49:00` as visual + audio. Those intervals are transcript-only per the report's windows. Only `33:20` and `39:45`–`40:57` have visual support.
  - **T-6:** `OBS-1103` lists `22:55`–`23:50` as visual + audio, which is transcript-only. `OBS-1101` lists `15:25`–`17:15`, but its visual window ends at `16:52`.
  - **T-7:** `OBS-1002` lists `16:50`–`17:20` as visual + audio. The window `16:28`–`24:25` is transcript-only, so the setting-change claim at `16:50`–`17:10` is audio only.
  - **T-8:** Part 3 `OPP-1106` cites `#11: 45:25`. `OBS-1108` covers `45:00`–`45:10`; `45:25`–`45:50` belongs to `OBS-1105`.
  - **T-9:** Part 3 `OPP-1101` cites `#11: 15:25–16:52` while `OBS-1101` covers `15:25`–`17:15`. Minor range difference.
  - **T-10:** `#11: 33:07` (`OPP-02`) and `#11: 32:55` (`OPP-901`) have no Video 11 observation block. `32:55` is in a visual window, but the Studio floor is described only in Part 1.
  - **T-11:** `OBS-1003` lists frequency as `#6`, `#10`, `#11`; the Part 3 row for `OPP-1002` cites `#10` and `#11` only.
  - **T-12:** `OBS-1009` lists `Repeated (#1–#10)`; Part 4 describes the same overlay as spend "across all 11 videos". The two scopes differ.
  - **T-13:** Overlay headline `$8,703.74` vs. component sum `$8,763.74` (`$60` difference). The report calls this a sync lag, which is an interpretation. The on-screen values are not reconciled here.
  - **T-14:** Video 10 Part 1 team panel shows `2 attention`; `OBS-1005` shows `2 Outside | 2 Attention`. The counters may refer to different panels. Not reconciled.
- **Cross-report timestamp consistency (report claims only; not verification):** `OPP-702` `#7: 19:20` matches the STREAM-006 OPP-702 record; `OPP-1106` `#6: 31:35` matches the time range in STREAM-006 OPP-602 (a different aspect of chat-driven permission changes); `OPP-1003` `#6: 32:46` matches a STREAM-006 path-selection record under OPP-06, which is a different problem from the `Documents`/`Desktop` divergence.

## F. Repository consistency notes

- **Missing `metadata.md` in STREAM-007:** The directory structure in `research/README.md` lists `metadata.md` as a required stream file. STREAM-007 has `README.md`, `analysis-review.md`, `findings.md`, `gemini-raw-analysis.md`, `opportunities.md`, and `verified-findings.md`, but no `metadata.md`. This import includes a `metadata.md`. The STREAM-007 gap is recorded here and was **not** changed in this import.
- **Register table continuity:** The register's existing table has a blank line before the STREAM-007 block. New rows are appended directly to the same table.

## G. Checks not performed

- No footage, transcript, frame, or caption file was accessed. No timestamp was verified against source.
- The stream's YouTube metadata (titles, durations, publication dates, view counts) was not checked.
- Existing alternatives for most proposed solutions were not investigated.
- No product, vendor, or Epic policy was checked beyond the two external search results cited above.

## Review outcome

- All 17 observations are recorded as **report-only** claims. None is verified.
- All 12 new canonical records (10 source-issued, 2 repository-assigned) are `DISCOVERED / UNVALIDATED`.
- Existing records receive report-only evidence only, with no status change.
- Timestamp discrepancies (T-1 to T-14) are recorded and not reconciled.
- Human review and independent source-footage verification remain outstanding.

## References

1. [Bugnet — How to fix "Unable to build while Live Coding is active" in Unreal Engine](https://bugnet.io/blog/how-to-fix-unable-to-build-while-live-coding-is-active-in-unreal) (third-party blog; checked via search, not official documentation).
2. [Unreal Community Wiki — Hot Reload and Live Coding](https://unrealcommunity.wiki/live-compiling-in-unreal-projects-tp14jcgs) (community wiki; dated 2022).
3. [Algosyntax — Unable to Build While Live Coding Is Active (UE5 Fix)](https://store.algosyntax.com/tutorials/unreal-engine/ue5-unable-to-build-while-live-coding-is-active/) (third-party tutorial).
4. [Claude Code Docs — Explore the context window](https://code.claude.com/docs/en/context-window) (vendor documentation; describes `/context`).
