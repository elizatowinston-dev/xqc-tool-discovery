# Report-only findings — STREAM-009

The nine entries below restate the report's Video 12 observation blocks (`OBS-1201`–`OBS-1209`) as **report-only claims**. No source video, transcript, or frame was checked by this import. Timestamps, quotes, labels, and estimates are retained as supplied. The "Limitations" line is the desk reviewer's note and does not change the report's labels. The raw report is the authoritative original: [gemini-raw-analysis.md](gemini-raw-analysis.md).

Classification and estimate fields are Gemini's labels, not validated assessments. Modality is as stated by the report (`audio` = transcript-based; `visual` = sampled frame(s) inside a stated visual window).

The report also supplies a 4-bullet visual addendum for Video 11 (`zee-bwv6Lh4`). Those bullets carry **no observation IDs**; they are transcribed separately at the end of this file rather than given invented IDs.

## Video 12 — `C3nuKQN_JUE`

## OBS-1201

- **Timestamp (elapsed):** `00:35`–`01:25`, `06:50`–`07:20`, `02:13`–`03:53`; quote at `00:55`–`01:15`
- **Person:** xQc and Lauren ("Potato")
- **Problem or event:** Lauren recommends a "gauntlet loop" workflow (builders and critics compared blind until a quality bar is met); xQc repeatedly asks how to plug it in or type it into context. At `02:13`–`03:53`, Codex is reported to run `gauntlet loop against resident evil 7` with reviewer rounds.
- **Evidence modality:** visual (`02:13`–`03:53`, 0.06 fps) for the run; audio for `00:35`–`01:25` and `06:50`–`07:20`, which lie outside the stated windows
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated (`#11`, `#12`) · Complexity Low–Medium
- **Supporting details (as reported):** Quote `"turn any goal into a short prompt that makes your agent set a real quality bar, run builders and critic pairs, compare blind, and loop until it wins"`; on-screen reviewer log text `"The first independent review called for changes... Round two passed all 10 gameplay checks"`.
- **Limitations:** The `#11` recurrence is not given a timestamp in this observation, so the "Repeated" label rests on the report's own Part 3 row (`#11: 45:33`, a repository reference rather than a second loop run). Quoted log text is read from a `0.06` fps sample; the report does not say whether it was legible in one frame or assembled across frames. "Zero one-click installation" is an assertion about the ecosystem, not an observation.
- **Related opportunity IDs:** OPP-1201; OPP-01 and OPP-1106 (existing, cross-reference only).

## OBS-1202

- **Timestamp (elapsed):** `03:15`–`04:10`, `31:30`–`32:30`, `33:57`–`34:55`, `45:50`–`46:05`, `53:00`–`55:05`
- **Person:** xQc, Lauren ("Potato"), Thariq
- **Problem or event:** Lauren advises saying `"I don't know the terminology for graphics, tell me"` (`03:22`–`03:38`). xQc asks for `"a board that has all the types of art so I know what terminology to use"` (`03:48`–`04:05`) and pitches a translator tool at `31:45`–`32:15`. At `33:57`, Lauren shows a `Pstack` `skills/` repository listing skill directories.
- **Evidence modality:** visual for `33:57`–`34:55` (inside window `33:32`–`35:00`, 0.08 fps); audio for the remaining intervals, which lie outside the stated windows
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated (`#8`–`#12`) · Complexity Low
- **Supporting details (as reported):** Quote `"what if I took all the good word prompts right and I built myself a translator and it translates some of the mumbo jumbo that I'm throwing into it... 'he probably means this good word that we know how to operate with.'"`; skill directories `automate-me`, `blast-radius`, `create-formal-verification-skill`, `create-verification-skill`, `figure-it-out`, `in-your-own-words`, `interrogate`, `learn`.
- **Limitations:** An explicit product request is strong evidence of a stated want; "massive wasted token loops" is not quantified anywhere in the report. The `#8`–`#12` recurrence is asserted without timestamps. The observation is labelled visual + audio as a block although only `33:57`–`34:55` is inside a visual window (T-3). Overlap with existing OPP-1104 is a desk-review finding (see [analysis-review.md](analysis-review.md), section C).
- **Related opportunity IDs:** OPP-1202; OPP-1104 (existing; possible overlap, not merged).

## OBS-1203

- **Timestamp (elapsed):** `05:50`–`06:25` (audio)
- **Person:** xQc
- **Problem or event:** xQc cannot work out how to open a chat that is not attached to a project: `"this seems like almost like a grandpa asking how to open the phone... how do I open a chat that's standalone by itself?"`. Lauren walks him through changing the active folder/project selector.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact Low · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** No product is named in the quote; the episode is one 35-second exchange inside a session.
- **Limitations:** "Repeated" has no second instance in this report. The report describes the resolution (a project selector) in a later video's terms; it does not show the selector. This observation adds no new record; it is proposed as an extension of OPP-1001.
- **Related opportunity IDs:** OPP-1001 (existing; report-only evidence added).

## OBS-1204

- **Timestamp (elapsed):** `10:45`–`13:15`, `25:55`–`26:25` (audio)
- **Person:** xQc and Thariq
- **Problem or event:** Thariq states model capability limits (`"if you want it to look exactly like GTA it's probably not going to happen right now unless you get pre-built models... there are no faces — the model is way worse at faces"`). At `25:55`–`26:25`, xQc finds that a quickly "completed" replication scene is a static picture with no playable camera or movement.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** Two separate events combined in one block: a third party describing model limits, and the streamer discovering a static build.
- **Limitations:** The static build is not inspected in any sampled window, so its "static picture" status is the streamer's spoken assessment. "Agents do not disclose capability ceilings" is a generalisation from one conversation about one model family. "Repeated" has no second timestamp. The proposal extends an existing record (OPP-1101).
- **Related opportunity IDs:** OPP-1101 (existing; report-only evidence added); OPP-1001 (adjacent, UI-scope).

## OBS-1205

- **Timestamp (elapsed):** `46:05`–`46:55`, `01:01:05`–`01:01:30` (audio)
- **Person:** xQc and Lauren ("Potato")
- **Problem or event:** Lauren suggests asking the agent to build an in-game `F5` debug tuning menu for live constants (`gravity`, `suspension`, `acceleration`); xQc compares it to `"a DJ panel where you just turn a knob up and down"` and requests it for `Ridge Rush`.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated (`#8`, `#12`) · Complexity Low
- **Supporting details (as reported):** The practice is described as a workflow tip that two experienced builders know; the streamer requests it but the report does not state that it was built or used in this video.
- **Limitations:** No evidence is given that the menu was implemented or that slider tuning changed an outcome. "Waste huge token/time cycles" is not measured. The `#8` recurrence carries no timestamp (T-15). The solution assumes a game-side constants export path that is not shown.
- **Related opportunity IDs:** OPP-1203.

## OBS-1206

- **Timestamp (elapsed):** `47:20`–`50:57`, `01:00:05`–`01:02:20`; visual content at `49:31`–`50:57`
- **Person:** xQc and Thariq
- **Problem or event:** Thariq recommends recording narrated playtest clips instead of dictating feedback (`"record yourself playing the game and point at things"`). xQc records a screen clip while narrating wheelie and suspension feedback. At `49:45`–`50:00` and `50:14`–`50:57`, Thariq's X post shows two custom AI-built visual workspaces: a `Kesar Meteor Leap` animation editor and an infinite-canvas storyboard/feedback board.
- **Evidence modality:** visual for `49:31`–`50:57` (inside window `49:02`–`50:57`, 0.07 fps); audio for the rest, including `47:20`–`49:01` and `01:00:05`–`01:02:20`, which lie outside the windows
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated · Complexity Medium
- **Supporting details (as reported):** `Kesar Meteor Leap` timeline states (`Idle`, `Windup`, `Leap`, `Slam`, `Anticipation`, `Smears`); storyboard board with sprite sheets, pose notes, and arrow callouts.
- **Limitations:** The strongest material here is a third party displaying **working bespoke tools**; that supports the existence of the workflow gap but also shows bespoke solutions already in use. The block is labelled visual + audio although most of it is transcript-only (T-4). "Repeated" has no second timestamp. Overlap with existing OPP-401 is a desk-review finding.
- **Related opportunity IDs:** OPP-1204; OPP-401 (existing; possible overlap, not merged), OP-004 and OPP-902 (adjacent).

## OBS-1207

- **Timestamp (elapsed):** `47:48`–`48:45`, `54:25`–`55:05` (audio); Part 3 cites `54:25`–`54:55`
- **Person:** xQc, Thariq, Lauren ("Potato")
- **Problem or event:** Thariq describes a persistent `"Game Bible"` workspace read at the start of every session; Lauren describes asking the agent to save every correction as a skill.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated (`#5`–`#12`) · Complexity Low
- **Supporting details (as reported):** `"every time I correct you, save it as a skill"`; the workspace contents are described as art styles, script, references, and mechanic specs.
- **Limitations:** The pattern is described by two experts as a practice they use; the report does not show a correction being lost, only the recommendation. The end time differs between Part 2 (`55:05`) and Part 3 (`54:55`) (T-17). `#5`–`#12` recurrence is asserted without timestamps. The solution assumes Claude-Code-style `skills/` and `PROJECT_BIBLE.md` conventions.
- **Related opportunity IDs:** OPP-1205; OP-001, OPP-08, OPP-404, OPP-1105 (existing, cross-reference only).

## OBS-1208

- **Timestamp (elapsed):** `01:01:35`–`01:02:15` (audio)
- **Person:** xQc
- **Problem or event:** xQc asks for the game to be redone visually four times, one style at a time, so his PC does not crash: `cell shaded`, `photorealistic`, `cyberpunk`, `clay animation`.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium · Frequency Occasional · Complexity Medium
- **Supporting details (as reported):** The request is the last action in the video; the report states in Part 5 that no style result is visible before the video ends.
- **Limitations:** A request for a feature is not evidence that the workflow is unsupported, nor that a batch runner would prevent a crash. The crash framing borrows from a separate resource-exhaustion claim (OPP-601). No outcome is observed.
- **Related opportunity IDs:** OPP-1206; OPP-801 and OPP-205 (existing, cross-reference only).

## OBS-1209

- **Timestamp (elapsed):** `28:05`–`28:35`, `32:30`–`33:15`; the evidence text also cites `35:15`–`36:55`, which is absent from the timestamp line
- **Person:** xQc, Thariq, Lauren ("Potato")
- **Problem or event:** Thariq suggests open-sourcing the game so chat can open pull requests; xQc worries that suggestions arriving live will go wrong. Thariq then notes that cloud coding VMs lack GPUs for Unreal Engine.
- **Evidence modality:** audio only. `28:05`–`28:35` and `32:30`–`33:15` lie outside the stated visual windows; the prose interval `35:15`–`36:55` covers most of a window boundary (`35:00`) but is not declared as sampled.
- **Evidence classification (Gemini label):** INFERRED · Impact Medium · Frequency Occasional · Complexity Medium
- **Supporting details (as reported):** No quote is given verbatim for the open-source suggestion; the `"every time I hear an idea... with everything will go wrong"` fragment is partial.
- **Limitations:** No Part 3 source ID, so the candidate is recorded as repository-assigned OP-006. The block combines two unrelated problems: a community pull-request preview gate and a provider GPU-capability matrix. Neither is demonstrated — no viewer code was merged and no cloud-VM test is shown.
- **Related opportunity IDs:** OP-006 (repository-assigned); OPP-602, OPP-1106, OPP-601, OPP-1004 (existing, cross-reference only).

## Video 11 — `zee-bwv6Lh4` supplementary visual claims (no observation IDs in the report)

The report states that `zee-bwv6Lh4` was already analysed in full in `xqc_forensic_analysis_videos_10_and_11.md` and that this turn adds two previously unsampled visual windows. The bullets below are transcribed as supplied; **the report assigns them no OBS ID**, so no ID is invented here. All four lie inside the stated windows.

| Supplied timestamp | Claim (as reported) | Modality as reported | Desk-review limitation |
|---|---|---|---|
| `23:57`–`25:12`, 0.08 fps | `Context automatically compacted` banner at `24:22`–`24:47` before a straggler delay; horror-street van cutscene at `24:10`; `NORTHBRIDGE COLLEGE` / `ECE 314` classroom at `25:00`–`25:12` | Visual (about 6 sampled frames) | The banner text is a legible single-line UI element, the strongest of the four claims. The "holding up the handoff" quote is transcribed speech, not sampled text. |
| `45:16`–`48:53`, 0.06 fps | GitHub repo `/gauntlet-loop` (`robinmaggots`, MIT) at `45:33`; verbatim MetaHuman agent error at `46:06`; `Review reel` storyboard strip at `46:40`–`47:13`; UE5 `Missing Project Settings!` toast (`r.Substrate`, `r.MegaLights`) at `48:03`; mismatched skin-tone character at `48:20` | Visual (about 13 sampled frames) | Roughly 13 frames must carry five separate fine-text and colour claims. The repository path does not resolve through the public GitHub API today (see [analysis-review.md](analysis-review.md), section D). The skin-tone claim is a colour judgement on a single low-sample frame and is placed 30 s before the spoken defect recorded in STREAM-008 (`48:50`). |

These bullets corroborate report-only claims already recorded in STREAM-008 (`OPP-1002`, `OPP-1103`, `OPP-1004`, `OPP-901`, and the `Gauntlet Loop` reference now mapped to OPP-1201). They are **not** footage verification by this import: no frame was viewed here, and a sampled still is not the same evidence as a reviewed frame.
