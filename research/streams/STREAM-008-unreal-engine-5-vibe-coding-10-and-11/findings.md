# Report-only findings — STREAM-008

The 17 entries below restate the report's observation blocks (`OBS-1001`–`OBS-1009` for Video 10; `OBS-1101`–`OBS-1108` for Video 11) as **report-only claims**. No source video, transcript, or frame was checked by this import. Timestamps, quotes, labels, and estimates are retained as supplied. The "Limitations" line is the desk reviewer's note and does not change the report's labels. The raw report is the authoritative original: [gemini-raw-analysis.md](gemini-raw-analysis.md).

Classification and estimate fields are Gemini's labels, not validated assessments. Modality is as stated by the report (`audio` = transcript-based; `visual` = sampled frame(s) in a visual window).

## Video 10 — `sK_0avt6bOQ`

## OBS-1001

- **Timestamp (elapsed):** `00:40`–`05:10` (audio); quote at `02:30`–`02:42`
- **Person:** xQc
- **Problem or event:** Reviewing his earlier Roblox game before moving to UE5, xQc says the game's math is bad, and the report generalises this to AI-generated economies.
- **Evidence modality:** audio (transcript-based)
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** Quote `"the math is all bad... upgrade the car oh the math is terrible on all this"`; the tutorial loop and map are described as playable.
- **Limitations:** A single creator's remark about one prior game. "Consistently ship" across AI-generated economies is not shown in the report. Transcript not checked.
- **Related opportunity IDs:** OPP-1005; possible overlap with OPP-204 (STREAM-002, not merged).

## OBS-1002

- **Timestamp (elapsed):** `14:35`–`16:27`, `16:50`–`17:20` (visual + audio)
- **Person:** xQc
- **Problem or event:** The Codex desktop app shows `Command failed: Out-Children...` errors while visually static. xQc says it feels like the agent is stalled. He praises Claude's `Thinking...` indicator and live context-window breakdown (`24% used`). He raises the `3 subagents` cap to `30`, but a new subagent is still rejected until the session is restarted.
- **Evidence modality:** visual (`14:35`–`16:27`, 0.08 fps) + audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated · Complexity Low–Medium
- **Supporting details (as reported):** Quote `"when it's working there should be something in here that says that it's working..."`; quote `"you start a new chat why me, I am the prompter."`
- **Limitations:** `16:50`–`17:20` falls outside the report's visual windows. "Stalled" is xQc's perception, not a measured process state. The restart requirement is a single reported behaviour, not a tested one. The three problems are combined in one observation.
- **Related opportunity IDs:** OPP-1001 (Part 3); OPP-10, OPP-901, OPP-08, OPP-802 (existing, cross-reference only).

## OBS-1003

- **Timestamp (elapsed):** `13:35`–`14:05`, `19:20`–`21:20` (audio)
- **Person:** xQc
- **Problem or event:** xQc coins an escalation word (`"zerg"`, meaning 10× swarm effort) and asks for a hierarchical `"main coordinator"` / `"hive mind core"` chat with child chats pinned underneath.
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium–High · Frequency Repeated (`#6`, `#10`, `#11`) · Complexity Medium
- **Supporting details (as reported):** Feature request expressed in conversation; the `#6` recurrence is cited without a STREAM-008 timestamp.
- **Limitations:** A request for a feature is not direct evidence that users lose track of which chat owns which project, as the report states. The `#6` recurrence was not found in existing STREAM-006 records (no `coordinator`, `hive`, or `zerg` text was found in repository records).
- **Related opportunity IDs:** OPP-1002; OPP-302 and OPP-10 (existing, cross-reference only).

## OBS-1004

- **Timestamp (elapsed):** `24:26`–`25:50` (visual + audio); audio at `24:21`
- **Person:** xQc (and the agent, on screen)
- **Problem or event:** xQc opens UE5 and sees no changes from the agent's work. On-screen, the agent says the project he is looking at is the original in `Documents`, and that it built the game in `Desktop GOTY`.
- **Evidence modality:** visual (`24:26`–`28:03`, 0.06 fps) + audio
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated (`#6`, `#10`, `#11`) · Complexity Low
- **Supporting details (as reported):** On-screen text `"Yes, this is a native Unreal Engine 5.9 C++ game... I should have made that clearer."`
- **Limitations:** The agent did disclose the divergence, although late. The report calls it "silent". The `#6: 32:46` reference points to a different path-selection issue in STREAM-006 (OPP-06). It does not describe this same `Documents` / `Desktop` split.
- **Related opportunity IDs:** OPP-1003; OPP-1101 (same Part 4 item); OPP-06 (existing, folder-path cross-reference).

## OBS-1005

- **Timestamp (elapsed):** `27:00`–`28:03`, `33:57` (visual + audio)
- **Person:** xQc (via the agent's prototype)
- **Problem or event:** The agent serves `HQ-snapshot` on `localhost:4191`, a pixel-art office dashboard with cubicles, cockroach model review, a `waves.cpp` diff preview, and summary counters. xQc is pleased with it (`28:15`–`28:30`).
- **Evidence modality:** visual (`24:26`–`28:03`, sampled at `28:03`) + audio
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated (`#9`, `#10`, `#11`) · Complexity Medium
- **Supporting details (as reported):** Counters `11 Active | 35 Completed | 2 Outside | 2 Attention`; quote `"this is my studio look at this..."`.
- **Limitations:** `33:57` lies outside Video 10's visual windows; it may be a Video 11 timestamp (see [analysis-review.md](analysis-review.md), item T-3). The "proven viral UX" wording is the streamer's reaction, not audience data. The "Virtual Studio Floor" proposal is not evaluated.
- **Related opportunity IDs:** OPP-901 (existing; report-only evidence added); OPP-1001.

## OBS-1006

- **Timestamp (elapsed):** `29:00`–`29:20`, `39:02`–`39:45`, `40:00`–`40:14` (visual + audio)
- **Person:** xQc
- **Problem or event:** UE5 closes during a build (`29:05`). At `39:02`, `40:00`, and `40:14`, a `"4 changes to source content files have been detected. Would you like to import them?"` prompt appears. At `39:17` the crash dialog `An Unreal process has crashed: UE-GOTY` appears after a Live Coding C++ patch.
- **Evidence modality:** visual (`39:02`–`41:11`, 0.07 fps) for the prompt and crash; `29:00`–`29:20` is transcript-only per the report's windows
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated · Complexity Medium
- **Supporting details (as reported):** xQc `"I thought it was going to do it for me"` (`39:10`); agent `"log points to the live coding patch while it read tower settings"` (`39:30`).
- **Limitations:** The crash cause is the agent's attribution; the `.log` / callstack was not visible (report Part 5, Q3). `29:00`–`29:20` is labelled visual but lies outside the visual windows. "Frequently crashes" is a generalisation from this session. Existing Unreal guidance says header and layout changes are not reliably patched by Live Coding (see [analysis-review.md](analysis-review.md)).
- **Related opportunity IDs:** OPP-1004.

## OBS-1007

- **Timestamp (elapsed):** `34:20`–`34:50` (audio)
- **Person:** xQc
- **Problem or event:** xQc introduces a "heckler alert" convention to separate viewer suggestions (for example, a pencil ballista, a meatball spoon catapult, a toaster DoT, and an ice maker AoE slow) from his own director prompts. The report says these were built and playtested by `40:00`–`41:11`.
- **Evidence modality:** audio (the `40:00`–`41:11` playtest is partly in a visual window)
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium · Frequency Repeated (`#10`, `#11`) · Complexity Low–Medium
- **Supporting details (as reported):** Viewer suggestions were built and playtested during the stream.
- **Limitations:** No Part 3 source ID. The `CONFIRMED` label describes an observed streamer workflow, not a demonstrated failure of intake. The report does not show a lost or mishandled suggestion.
- **Related opportunity IDs:** OP-005 (repository-assigned, from this observation); OPP-12 (existing, possible overlap; not merged).

## OBS-1008

- **Timestamp (elapsed):** `37:20`–`37:40` (audio)
- **Person:** xQc
- **Problem or event:** xQc says `"load it up on the live server"` to mean open the latest build locally in UE5. The agent asks for a remote IP or server address.
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact Low · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** One 20-second exchange; the agent's exact words are not quoted.
- **Limitations:** The "Repeated" label has no second instance in this report. Part 3 places this observation in a combined row with speech-to-text problems (OPP-804), which may be a different problem.
- **Related opportunity IDs:** OPP-804 + OPP-604 (Part 3 composite; OPP-604 mapped to OP-001); OP-001 (related, not merged).

## OBS-1009

- **Timestamp (elapsed):** `14:35`, `24:26`, `28:03`, `39:17` (visual)
- **Person:** xQc (overlay)
- **Problem or event:** The on-screen `AI Usage` overlay shows `$8,703.74` (`14:35`) and `$8,708` (`24:26`), with itemised `Claude: $8,231.74` (`100%` weekly) and `ChatGPT: $532.00` (`48%` weekly).
- **Evidence modality:** visual (sampled at each timestamp)
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated (`#1`–`#10`) · Complexity Medium
- **Supporting details (as reported):** Values as displayed; they were not verified against any invoice.
- **Limitations:** Headline total `$8,703.74` differs from the component sum `$8,763.74` by `$60`. The report attributes the gap to a sync lag, which is an interpretation (report Part 5, Q4). The overlay shows account totals, not charges. `#1`–`#10` recurrence was not checked. Part 4's "across all 11 videos" framing extends one overlay reading beyond its scope.
- **Related opportunity IDs:** OPP-02 (existing; report-only evidence added).

## Video 11 — `zee-bwv6Lh4`

## OBS-1101

- **Timestamp (elapsed):** `15:25`–`17:15` (visual + audio)
- **Person:** xQc
- **Problem or event:** The agent builds the first playable prototype as a browser WebGL app instead of UE 5.9, and xQc objects. The agent apologises on screen.
- **Evidence modality:** visual (`15:25`–`16:52`, 0.08 fps) + audio; `16:53`–`17:15` is transcript-only
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** On-screen quote `"You didn't ask for a browser game. I chose WebGL to get a preview running quickly, and that was the wrong engine choice for Missed."`
- **Limitations:** The report does not establish whether the user's instructions named the engine explicitly. The agent's reason is its own stated reason. "Repeated" has no second instance in this stream.
- **Related opportunity IDs:** OPP-1101 (Part 3); OPP-1003 (related workflow, not merged).

## OBS-1102

- **Timestamp (elapsed):** `21:55`–`22:15`, `24:20`–`24:40` (audio)
- **Person:** xQc
- **Problem or event:** Finished workers do not automatically take on other workers' tasks. A single slow worker blocks the studio (`"the whole studio is waiting on one guy"`).
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium–High · Frequency Repeated · Complexity Medium
- **Supporting details (as reported):** Two spoken observations.
- **Limitations:** The report's mapping conflicts. Part 2 proposes adding a work-stealing queue to OPP-701; Part 3 places the same evidence under OPP-1002. Idle or stalled states are not measured in the source.
- **Related opportunity IDs:** OPP-1002 (Part 3 composite); OPP-701 (Part 2 proposal; existing, cross-reference only).

## OBS-1103

- **Timestamp (elapsed):** `22:55`–`23:50`, `32:40`–`34:00` (visual + audio)
- **Person:** xQc
- **Problem or event:** The agent finds ElevenLabs' hosted OAuth MCP server (`"supports Google sign-in without copying a key"`) at `33:20`. Chat then posts `LEAKED` / `SENSITIVE INFO` at `33:32`–`33:57`. xQc asks for sensitive values to be shown in a spoiler-style window.
- **Evidence modality:** visual (`32:55`–`33:57`, 0.08 fps) + audio; `22:55`–`23:50` is transcript-only
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated (`#7`, `#11`) · Complexity Medium
- **Supporting details (as reported):** Chat warnings during an authentication flow; the report says no raw secret was visible in the sampled frames.
- **Limitations:** Whether any sensitive value appeared on screen is **UNKNOWN** (report Part 5, Q2). The `LEAKED` label is chat text, not a verified exposure. ElevenLabs product claims were not checked. The `#7: 19:20` reference matches the existing STREAM-006 OPP-702 record (a report-to-report consistency check only).
- **Related opportunity IDs:** OPP-702 (existing; report-only evidence added); OPP-1102 (mapping only); OPP-1106.

## OBS-1104

- **Timestamp (elapsed):** `24:15`–`27:40`, `43:00`–`43:30`, `46:05`–`46:15`, `48:45`–`49:00` (visual + audio)
- **Person:** xQc
- **Problem or event:** Character rigging and skin workflows break. The on-screen text at `33:20` reads `"Epic rejected the unattended sign-in for facial rigging."` Spoken reports describe a `"potato tongue"`, a `"local MetaHuman export failed... on a missing animated skin"`, and `"a black guy that has white hands"` (mismatched skin-tone textures across character parts).
- **Evidence modality:** visual at `33:20` (window `32:55`–`33:57`) and `39:45`–`40:57`; the other timestamps are transcript-based
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated · Complexity Medium–High
- **Supporting details (as reported):** The report says the models are stylised and blocky, not MetaHuman-quality.
- **Limitations:** Visual labels for `24:15`–`27:40` and `43:00`–`49:00` fall outside sampled windows. The skin-tone mismatch is spoken, not visually confirmed (report Part 5, Q5). The Epic sign-in rejection is recorded only as an on-screen statement, not checked against Epic documentation.
- **Related opportunity IDs:** OPP-1103; OPP-203 (existing, adjacent 3D pipeline; not merged).

## OBS-1105

- **Timestamp (elapsed):** `27:20`–`27:40`, `35:25`–`36:05`, `37:20`–`39:25`, `45:25`–`45:50`, `50:20`–`51:20` (audio)
- **Person:** xQc
- **Problem or event:** xQc says he is a poor prompter (`"how are people prompting these masterpieces when I'm doing garbage?"`), asks contacts for prompting tips, looks at a GitHub repo, and pastes unfamiliar prompts mentioning `skill.md`, `Fabula`, and `Megascans` into the agent.
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact High · Frequency Repeated · Complexity Medium
- **Supporting details (as reported):** The report names Poly Haven and Quixel Megascans as reference asset sources mentioned in the stream.
- **Limitations:** The "DMs to OpenAI contacts" claim is the streamer's own statement. The "blindly pastes" behaviour overlaps OBS-1108 (security); the two are different problems. Existing tools for style or prompt guidance were not checked.
- **Related opportunity IDs:** OPP-1104; OPP-1106 (same moment at `50:25`).

## OBS-1106

- **Timestamp (elapsed):** `34:55`–`36:05`, `37:40`, `47:05`–`47:40` (audio)
- **Person:** xQc
- **Problem or event:** Static preview images are not live frames (`"this is just photos"`). The agent keeps reusing rejected models and lighting from earlier context (`"the context is cooking him up hard"`), and xQc wants a reset that keeps the map but flushes stale art.
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** CONFIRMED · Impact Medium–High · Frequency Repeated · Complexity Low–Medium
- **Supporting details (as reported):** Quote at `37:40` about static previews.
- **Limitations:** The report does not measure context drift or show that the agent reused the specific rejected assets. The "context is cooking him up" quote is colloquial.
- **Related opportunity IDs:** OPP-1105; OPP-08 and OPP-404 (existing, related context and handoff; not merged).

## OBS-1107

- **Timestamp (elapsed):** `41:40` (visual)
- **Person:** Agent (self-review), reported as xQc's session
- **Problem or event:** After the first UE5 playtest, the agent reports two runtime issues itself: `"Dialogue keeps playing when paused, and the volume stays low after the door. I'm fixing both without interrupting your screen."`
- **Evidence modality:** visual (`39:31`–`41:40` window; `41:40` is the window's last sampled timestamp)
- **Evidence classification (Gemini label):** OBSERVED · Impact Medium · Frequency Repeated · Complexity Low
- **Supporting details (as reported):** The agent identifies the issues during its own review.
- **Limitations:** No Part 3 source ID. One instance is labelled "Repeated". The claim that "most game-dev agents lack" a checklist is not supported by the report. The two defects are not verified.
- **Related opportunity IDs:** OP-004 (repository-assigned, from this observation); OPP-303 (existing playtest smoke tests; related, not merged).

## OBS-1108

- **Timestamp (elapsed):** `45:00`–`45:10`, `50:20`–`51:20` (audio)
- **Person:** xQc
- **Problem or event:** xQc copies a prompt or repo snippet from chat into the agent: `"is this going to cook my brain? I'm sending it... I don't know what I'm looking at but just do that"`.
- **Evidence modality:** audio
- **Evidence classification (Gemini label):** OBSERVED · Impact High · Frequency Repeated (`#6`, `#11`) · Complexity Medium
- **Supporting details (as reported):** The report says no malicious content was seen in the supplied passages.
- **Limitations:** Prompt contents are not reproduced in the report. The prompt-injection and supply-chain risks are the report's inference, not demonstrated effects. The `#6: 31:35` reference is the Part 3 timestamp.
- **Related opportunity IDs:** OPP-1106; OPP-602 and OPP-702 (existing, related; not merged).
