# Forensic Stream Analysis & Software Product Discovery Report
**Videos Analysed:** `hchAxhGURCY` (Part 6) & `MAjejS3xpPk` (Part 7) — xQc Vibe-Coding Roblox Series  
**Date Prepared:** 2026-12-19  
**Role:** Forensic Stream Analyst — Software Product Discovery  

> **Coverage Transparency Note:** Complete spoken transcripts (`100%` audio-text) were examined for both videos, paired with targeted multi-frame visual inspection across critical timestamps (`0.06`–`0.12` fps). Full 60fps frame-by-frame inspection was not performed; exact inspected visual windows vs. transcript-only spans are documented in Part 1 for each video. Neither video contains an appearance or verbal mention of `a_developer`.

---

## VIDEO 6: *Claude AI CRASHED xQc's $10K PC Vibe Coding a Roblox Game (not clickbait)* (`hchAxhGURCY`)

### PART 1 — VIDEO COVERAGE REPORT (Video 6)
* **URL:** `https://www.youtube.com/watch?v=hchAxhGURCY`
* **Duration:** `38:39` (`2,319` seconds)
* **Published:** `2026-12-11`
* **Actual Footage Examined:** Full spoken transcript `00:00:00`–`00:38:10`, plus 3 targeted visual inspection windows:
  * `12:42`–`13:45` (`0.08` fps) — PowerShell PC resource check alongside OBS, extra Studio window spawning, `Total Spend: $3,509`.
  * `25:12`–`26:15` (`0.08` fps) — `CARS` upload blocked by `Approved upload directories`, Roblox permanent asset & importer scale/color caveats, `Settings → Usage` (`97%` session reset, `$176.26` → `$519.59` credits), `Total Spend: $3,578` → `$3,584`.
  * `31:06`–`34:10` (`0.06` fps) — MCP permissions, wrong folder (`C:\Users\xQC\Desktop\garbage\cloud_layout\models`) in approved list, **OBS blocking Computer Use clicks on the Studio file dialog**, first car upload succeeding (`37` remaining), `Total Spend: $3,618` → `$3,642`.
* **Inaccessible / Skipped Visual Sections:** `00:00`–`12:41`, `13:46`–`25:11`, `26:16`–`31:05`, `34:11`–`38:39` were transcript-only.
* **Presence of `a_developer`:** **UNKNOWN / Not observed.** No mention or visual appearance.

### PART 2 — CHRONOLOGICAL OBSERVATIONS (Video 6)

* **`OBS-601`**
  * **Timestamp:** `02:30`–`03:15`, `10:40`–`10:52`, `34:45`–`35:25` (audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / D (Game QA)
  * **Evidence:** Repeated confusion over whether the agent or the human owns Studio Play Mode (`03:05`: *"Is he testing it or does he want me to test it?"*, `10:45`: *"I don't know how to get out of the car — they're testing the game"*, `35:10`: *"Studio is still in play mode and cars going to be dropped"*).
  * **Problem:** Ambiguous control handoff between AI playtest sessions and live human interaction inside a single Studio viewport.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** Clear **Studio Control Banner / Lock Overlay** showing who owns Play Mode (`AI QA` vs. `Human`) plus an automatic queue/resume hook.

* **`OBS-602`**
  * **Timestamp:** `04:00`–`04:35`, `09:40`–`10:20`, `14:10`–`14:25` (audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / B (Repetitive workflow)
  * **Evidence:** xQc asks Claude to download real-world car blueprints and render them in Blender (`04:05`), then immediately cancels (`04:30`: *"forget about that, overcooked"*). Chat repeatedly pushes external 3D AI services (`Tripo 3D`, `fal.ai`), while xQc struggles to determine whether they integrate cleanly or require Linux/manual downloads (`09:45`–`10:15`).
  * **Problem:** No simple, standardized MCP plugin/adapter comparing and connecting external 3D asset generation APIs (`Tripo 3D`, `Meshy`, `fal.ai`) into a single Blender → Roblox import pipeline.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#2`, `#6`) | Complexity: `High`
  * **Potential solution:** Unified **3D Asset Gen MCP Adapter** with polygon budget enforcement, auto-scaling, and direct staging folder output.

* **`OBS-603`**
  * **Timestamp:** `12:42`–`13:45`, `13:50`, `24:45`–`25:05` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (System performance / Windows)
  * **Evidence:** Visually at `13:20`, Claude runs a PowerShell resource probe (`"Checking what the PC can spare alongside OBS, then opening extra Studio windows for the swarm: Measure free memory, CPU and Studio's footprint"`). At `13:50`: *"computer overheating alert"*. At `13:32`, `My Recent Experiences` shows multiple cloned `GardenTest*.rbxl` windows alongside `Untitled Experience`.
  * **Problem:** Running multiple full Roblox Studio GUI instances alongside OBS and 20–50 AI subagents pushes RAM/CPU/thermals close to instability with **no hard system-resource governor** capping instance count automatically.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#4`, `#6`, `#7`) | Complexity: `Medium`
  * **Potential solution:** **Local Resource Governor for Multi-Instance Dev/Streaming** (desktop daemon watching CPU/RAM/GPU + OBS encoder headroom and blocking/pausing extra Studio spawns below configurable safety thresholds).

* **`OBS-604`**
  * **Timestamp:** `13:25`–`14:05` (audio)
  * **Person:** xQc
  * **Category:** B (Repetitive workflow) / C (AI orchestration)
  * **Evidence:** *"when I say swarm this, I want me and you to be like — I'm the spellcaster and you're the book... I think I should have a general Claude thread that applies to all the things and I just give it some context always on how I communicate with him."*
  * **Problem:** Lack of a global, cross-project **User Rules / Command Alias Registry** so shorthand instructions (`swarm`, `checkpoint`, `tell the other guys`) work identically across every new thread and project.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#5`, `#6`) | Complexity: `Low`
  * **Potential solution:** Portable **Global Agent Playbook / Command Pack** (`CLAUDE.md` + reusable AI skills repo) auto-injected into every new workspace.

* **`OBS-605`**
  * **Timestamp:** `19:50`–`20:35`, `29:10`–`29:35`, `36:30`–`36:40` (audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / D (Game dev QA)
  * **Evidence:** xQc explicitly asks for an isolated **asset showcase / test gallery area** on the main Studio instance (`20:05`: *"a showcase area that shows all the cars, all the types of cars, all the crates, all the sizes"*), and later complains that only crate agents populated it while car agents did not (`29:15`).
  * **Problem:** No automated **In-World Staging Showroom** convention where every department's completed 3D assets are automatically lined up by category/tier with labels for rapid visual QA before placing them on the map.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Reusable **Roblox Asset Showroom Generator Script / Plugin** placing every approved model on a labeled grid row automatically upon import.

* **`OBS-606`**
  * **Timestamp:** `25:12`–`25:45`, `32:46`–`34:10` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (Windows file management)
  * **Evidence:**
    1. At `25:12`, Claude flags two real Roblox pipeline traps: *"Each car becomes a **permanent asset on your Roblox account**; they can only be removed from the Creator Dashboard"* and *"The importer often gets **scale and colours wrong on the way in**, so each car needs a check and fix after it lands."*
    2. At `32:46`, Claude discovers the wrong folder (`C:\Users\xQC\Desktop\garbage\cloud_layout\models`) was approved in Roblox Studio's Windows folder picker (instead of `models` in the current project).
    3. At `33:03`, **Computer Use GUI automation hits a hard OS window-focus conflict**: *"I got as far as opening the folder picker in your main Studio, but then a **wall: OBS is the front window** (the file dialog opened behind it) so my clicks on Studio are being refused."*
    4. At `34:10`, once manually added, `upload_car1.ps1` succeeds (`37` remaining).
  * **Problem:** Four distinct friction points in the Roblox asset upload loop: permanent irreversible asset clutter, scale/color import drift, stale/wrong Windows folder-picker paths, and OBS window-focus blocking GUI automation.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#1`, `#2`, `#6`) | Complexity: `Low`–`Medium`
  * **Potential solution:** **CLI-Based Pre-Upload Normalizer & Staging Manager** (validates bounding-box scale + vertex/texture colors + dry-run preview before permanent Roblox Open Cloud upload, pinned to one canonical staging folder so Windows file dialogs aren't needed).

* **`OBS-607`**
  * **Timestamp:** `25:15`–`26:45`, `31:30`–`32:15`, `33:35`–`34:15` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (Security & permissions)
  * **Evidence:** Chat urges xQc to switch from `Auto mode` to `bypass all permissions` (`31:35`, `32:00`), and xQc legitimately hesitates: *"what if I bypass and he starts to bust me on the internet with my credit card?"* (`32:05`) and *"what if I say a bad prompt via voice and it embezzels funds?"* (`33:55`).
  * **Problem:** Binary permission models (`confirm every click` vs. `full bypass everything`) force non-technical users into dangerous all-or-nothing choices instead of scoped, **capability-based sandboxes** (e.g., *allow `Workspace/*` + `Blender export`, block network payments / filesystem delete / OS settings*).
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** **Scoped Permission Policy Templates** (`allow-gamedev-safe.json`) for MCP/desktop agents enabling frictionless file/Studio actions while hard-blocking destructive shell commands, browsers/email, and billing paths.

* **`OBS-608`**
  * **Timestamp:** `25:50`–`26:02`, `31:23`–`34:10` (visual)
  * **Person:** xQc
  * **Category:** C (Developer problems)
  * **Evidence:** `Total Spend` continues climbing on the `Claude Usage` overlay: **`$3,509`** (`12:42`) → **`$3,578`** (`25:12`) → **`$3,584`** (`26:02`, `Current session: 97%` right before hitting `Reset for free`) → **`$3,618`** (`31:40`) → **`$3,628`** (`33:03`) → **`$3,642`** (`34:10`).
  * **Problem:** Ongoing high-burn monitoring requirement (`OPP-02`) without automatic rate-limiting or per-agent attribution.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#6`) | Complexity: `Medium`
  * **Potential solution:** Per-agent cost attribution & hard circuit-breaker daemon (`OPP-02`).

---

## VIDEO 7: *xQc nearly BRICKS his PC trying to combine ChatGPT Astra 6.3 and Claude Ultra* (`MAjejS3xpPk`)

### PART 1 — VIDEO COVERAGE REPORT (Video 7)
* **URL:** `https://www.youtube.com/watch?v=MAjejS3xpPk`
* **Duration:** `26:37` (`1,597` seconds)
* **Published:** `2026-12-12`
* **Actual Footage Examined:** Full spoken transcript `00:00:00`–`00:26:11`, plus 3 targeted visual inspection windows:
  * `15:25`–`16:06` (`0.12` fps) — Windows taskbar showing **8–10+ simultaneous Roblox Studio instances**, `Total Spend: $4,713`, xQc ordering extra Studios shut down.
  * `19:17`–`21:25` (`0.07` fps) — OpenAI `Codex` desktop app setup (`GPT-6.3 Astra Medium`), **DIY `to_astra.md` / `from_astra.md` mailbox**, **network traffic diagnostic (`58.9` → `10.9` packets/s/player)**, installing **OpenAI Codex CLI** inside Claude Code, `Total Spend: $4,771` → `$4,805`.
  * `25:00`–`26:17` (`0.09` fps) — `Total Spend: $4,887`, cross-chat delivery failure (`"comms-log chat could not be found this time"`), PC freeze/lag right before video end.
* **Inaccessible / Skipped Visual Sections:** `00:00`–`15:24`, `16:07`–`19:16`, `21:26`–`24:59` were transcript-only.
* **Presence of `a_developer`:** **UNKNOWN / Not observed.** Victor is referenced once (`06:53`: *"something that Victor recommended"*).

### PART 2 — CHRONOLOGICAL OBSERVATIONS (Video 7)

* **`OBS-701`**
  * **Timestamp:** `05:35`–`06:58`, `16:05`–`19:15`, `19:31`–`20:35`, `21:11`–`21:25` (visual + audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / C (Multi-model orchestration)
  * **Evidence:**
    * xQc pays for **multiple AI providers** (Anthropic Claude + OpenAI ChatGPT/Codex `6.3 Astra` + considers `T3 Code` / `Orca`), but struggles for ~4 minutes figuring out how to make them collaborate (`16:10`, `17:40`, `20:05`).
    * At `20:28` (visual), Claude invents a fragile **filesystem mailbox (`to_astra.md` / `from_astra.md`)** and explicitly warns: *"Two teams editing the same files at once would overwrite each other's work."*
    * At `21:11`–`21:25`, Claude installs **OpenAI Codex CLI** inside Claude Code to invoke Astra directly as a subagent.
  * **Problem:** **No dead-simple, zero-boilerplate Multi-Provider Agent Bridge** letting non-CLI users route tasks between Claude Code, OpenAI Codex CLI, and other models with automatic file locking, shared task queues, and unified billing.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** Lightweight **Multi-LLM Agent Router / MCP Bridge** (local CLI + web status board) wrapping `claude` and `codex` behind a structured JSON task queue (`claim → lock → execute → review → release`) instead of ad-hoc markdown mailboxes.

* **`OBS-702`**
  * **Timestamp:** `15:25`–`16:06`, `17:15`–`18:10`, `25:15`–`26:11` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (System stability)
  * **Evidence:** Visually at `15:33`–`15:50`, the Windows taskbar preview displays **8–10+ simultaneous Roblox Studio instances** alongside OBS and Claude/Codex (`"Open four more spare Studio windows: Yes Ma"`). At `16:06`, xQc panics (*"too many instances — close the extra Studios I just opened"*). By `25:20`, **`53 agents`** are working concurrently and by `25:33`–`26:11` the PC freezes/lags heavily (*"pause pause pause!"*).
  * **Problem:** Unbounded parallel agent/process spawning with **no global concurrency cap or thermal/RAM emergency brake**, nearly bricking a `$10K` streaming rig live on air.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#4`, `#6`, `#7`) | Complexity: `Medium`
  * **Potential solution:** **Local Resource Governor & Emergency Pause Hotkey** (`OPP-601`) enforcing hard limits on active Studio processes, subagent fan-out, and RAM/CPU usage alongside OBS.

* **`OBS-703`**
  * **Timestamp:** `19:20`–`19:30` (audio)
  * **Person:** xQc
  * **Category:** D (Streaming / Privacy & usability)
  * **Evidence:** While logging into the OpenAI Codex Windows desktop app on stream, xQc accidentally exposes his email address: **`"chat has my email in chat, I don't like that."`**
  * **Problem:** Live streamers configuring new dev tools/CLIs frequently expose emails, API keys, account IDs, and billing pages during OAuth/login flows.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Occasional` | Complexity: `Medium`
  * **Potential solution:** **Streamer Privacy Curtain / Auto-Blur OBS Overlay Tool** (hotkey or window-rule plugin that detects login/billing/settings/`.env` windows and automatically blurs sensitive screen regions during live streams).

* **`OBS-704`**
  * **Timestamp:** `20:42`–`20:57` (visual)
  * **Person:** xQc (via Claude diagnostic)
  * **Category:** C (Developer problems) / D (Game performance)
  * **Evidence:** Visually, Claude identifies why the live game lagged: **`"Idle network traffic dropped from 58.9 to 10.9 packets/s per player"` (-81%)** once the showcase display crates stopped continuously animating and replicating across the network for every client.
  * **Problem:** AI-generated game prototypes easily introduce silent server-replication storms (hundreds of animated showcase parts replicating unnecessarily per frame), and developers lack an **automated Roblox network-replication profiler/alert**.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** Reusable **Roblox Replication & Animation Profiler Plugin / Script** flagging high-frequency part updates, `50+ pkt/s` spikes, and always-on client-side ambient animations inside server scripts.

* **`OBS-705`**
  * **Timestamp:** `25:33` (visual)
  * **Person:** xQc (via Blender/comms agent)
  * **Category:** C (Multi-agent reliability)
  * **Evidence:** Verbatim on screen: **`"One note: the 'every crate under 5,000' short note for the comms-log chat was not delivered, because that chat could not be found this time."`**
  * **Problem:** Silent/unacknowledged **ephemeral cross-chat message drops** when chats are closed, renamed, or compacted during long multi-agent runs.
  * **Classification:** `OBSERVED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Persistent **SQLite/JSONL Agent Event Bus** with message acknowledgments, dead-letter queue, and retry semantics (part of `OPP-701`).

* **`OBS-706`**
  * **Timestamp:** `13:10`–`14:35`, `22:00`–`22:25` (audio)
  * **Person:** xQc
  * **Category:** D (Game UX / Design standards)
  * **Evidence:** xQc asks Claude to stop inventing awkward UI/buttons on the ground and instead adopt standardized mobile-friendly Roblox conventions (`"one button E to interact"`, *"copy common Roblox font, colors, font sizes"*).
  * **Problem:** AI UI generators lack a **Platform UX Standards Pack** (e.g., Roblox mobile-first `ProximityPrompt`, single-button interactions, safe-area layout, standard high-contrast typography).
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#4`, `#7`) | Complexity: `Low`
  * **Potential solution:** Reusable **Roblox Mobile-First UI Design System & AI Skill** (`ProximityPrompt` templates, thumb-zone constraints, typography/color tokens).

* **`OBS-707`**
  * **Timestamp:** `15:25`, `19:17`, `21:25`, `25:00` (visual)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (Billing)
  * **Evidence:** `Total Spend` on `Claude Usage` overlay jumps again: **`$4,713`** (`15:25`) → **`$4,771`** (`19:17`) → **`$4,805`** (`21:25`) → **`$4,887`** (`25:00`) — **plus separate OpenAI ChatGPT/Codex subscription & `$500+` credit reloads** (`24:25`) with zero unified cross-provider dashboard.
  * **Problem:** Developers combining Claude + OpenAI/Codex have completely fragmented spend visibility across two separate billing portals.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#7`) | Complexity: `Medium`
  * **Potential solution:** Multi-provider **Unified AI Spend Monitor & Circuit Breaker** (`OPP-02` extended for Anthropic + OpenAI).

---

### PART 3 — SOFTWARE OPPORTUNITY REGISTER (Videos 6 & 7 + Recurring Series IDs)

| ID | Problem | Who Needs It | Evidence Timestamp | Classification | Proposed Solution | Impact | Complexity |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| `OPP-02` | Multi-provider runaway spend (`$4,887+` Claude + `$500+` OpenAI Codex) with no unified dashboard or kill switch | xQc, Victor, multi-LLM devs | `#1`–`#7` (`#6: 34:10 $3,642`; `#7: 25:00 $4,887`) | `CONFIRMED` | **Unified Multi-Provider AI Spend Monitor & Circuit Breaker** (Anthropic + OpenAI) | High | Medium |
| `OPP-601` | Unbounded Studio instances (`8–10+`) + `53` agents + OBS causing overheating & PC freezes | Streamers, multi-instance game devs | `#6: 13:20–13:50`; `#7: 15:25–16:06, 25:20–26:11` | `CONFIRMED` | **Local Resource Governor & Emergency Pause Hotkey** (CPU/RAM/OBS headroom cap) | High | Medium |
| `OPP-701` | Fragile `to_astra.md` / `from_astra.md` cross-model mailbox & dropped comms-log messages | Multi-model AI developers | `#7: 20:28, 25:33` | `OBSERVED` | **Multi-LLM Agent Task Bus / MCP Bridge** (claim/lock/ack queue wrapping Claude + Codex CLI) | High | Medium |
| `OPP-602` | Binary permission UX (`confirm everything` vs `bypass all`) creates security risk for non-devs | Creators, vibe coders, dev teams | `#6: 31:35–33:55` | `CONFIRMED` | **Scoped Permission Policy Templates** (`allow-gamedev-safe.json`) | High | Medium |
| `OPP-06` (v2) | Permanent Roblox asset clutter, wrong scale/color imports, stale Windows folder picker, OBS focus blocking GUI clicks | Roblox devs, technical artists | `#1`, `#2`, `#6: 25:12, 32:46–34:10` | `OBSERVED` | **CLI Pre-Upload Normalizer & Staging Sync Manager** (no file dialogs required) | High | Low–Med |
| `OPP-702` | Live email/billing/OAuth exposure on stream while setting up dev tools | Streamers, live-coding creators | `#7: 19:20–19:30` | `CONFIRMED` | **Streamer Privacy Curtain / Auto-Blur OBS Overlay** | Medium | Medium |
| `OPP-703` | Silent `-81%` network-traffic regressions (`58.9` → `10.9 pkt/s`) from server-animated showcase parts | Roblox developers | `#7: 20:42–20:57` | `OBSERVED` | **Roblox Replication & Animation Profiler Plugin** | High | Medium |
| `OPP-603` | No automated in-world staging showroom for visual QA across model departments | Game dev teams | `#6: 20:05, 29:15` | `CONFIRMED` | **Auto-Populating Roblox Asset Showroom Generator** | Medium | Low |
| `OPP-704` | AI generates non-standard, hard-to-tap desktop UI instead of mobile-first Roblox UX | Roblox devs | `#4`, `#7: 13:10–14:35` | `CONFIRMED` | **Roblox Mobile-First UI Design System & AI Skill** | Medium | Low |
| `OPP-604` | No portable global user rules/command aliases (`swarm`, `checkpoint`, `tell the other guys`) | Multi-project AI coders | `#5`, `#6: 13:25–14:05` | `CONFIRMED` | **Global Agent Playbook / Command Alias Pack** (`CLAUDE.md` + skills bundle) | Medium | Low |

---

### PART 4 — TOP DEVELOPMENT OPPORTUNITIES (Videos 6 & 7)

1. **`OPP-701` — Multi-LLM Agent Task Bus (`Claude Code` + `OpenAI Codex CLI`)**
   * **Why build:** Directly evidenced by Claude literally hacking together `to_astra.md` / `from_astra.md` (`#7: 20:28`) and dropping a cross-chat message (`#7: 25:33`: *"comms-log chat could not be found"*). A compact local SQLite/JSONL task bus with locking, acks, retries, and provider routing solves a bleeding-edge real problem every multi-model developer is hitting right now.

2. **`OPP-601` — Local Resource Governor & OBS-Aware Instance Cap**
   * **Why build:** Both titles literally call out the hardware meltdown—and the frames verify it (`8–10+` Studio windows, `53` concurrent agents, PowerShell memory probe, PC freeze at `#7: 26:00`). Practical desktop utility monitoring CPU/RAM/GPU + OBS encoder headroom and throttling Studio/subagent spawns before a crash happens.

3. **`OPP-02` (Multi-Provider v3) — Unified Anthropic + OpenAI Spend Monitor & Kill Switch**
   * **Why build:** Spend hit **`$4,887+` on Claude alone** (`#7: 25:00`) plus **`$500+` on OpenAI Codex** (`#7: 24:25`). Tracking combined `$/min` across providers with per-agent attribution and hard auto-pause caps is the single most consistently validated pain point across all 7 videos (`#1`–`#7`).

4. **`OPP-06` (v2) — Roblox Pre-Upload Normalizer & Staging Manager CLI**
   * **Why build:** Solves four verified headaches simultaneously: permanent irreversible Roblox asset clutter, import scale/color drift (`#6: 25:12`), wrong Windows folder picker paths (`Desktop\garbage`), and OBS blocking GUI automation clicks (`#6: 33:03`).

5. **`OPP-702` — Streamer Privacy Curtain (OBS Window-Rule Auto-Blur)**
   * **Why build:** Compact, genuinely useful utility for live streamers, educators, and pair-programmers who routinely expose emails (`#7: 19:20`), billing screens, or OAuth dialogs while switching dev tools live.

---

### PART 5 — UNRESOLVED QUESTIONS

1. **`a_developer` absent across all 7 videos (`~5h 30m` total):** Across `uaCyO5FRyyo`, `0uW7fX9J38Y`, `1ZkOhe8zYQw`, `lPRVpqEhjsA`, `fPypzNCJI0Y`, `hchAxhGURCY`, and `MAjejS3xpPk`, no person named `a_developer` appears or is referenced. Only **Victor** (`Vic`/`VictorB`) and one unnamed `"Dev"` (`#4: 27:21`) appear. If `a_developer` appears in a different xQc stream series, provide that VOD link to analyse them directly.
2. **Exact OpenAI Codex / Astra billing spend:** Only spoken references (`$500` top-up at `#7: 24:25`) are available; no OpenAI billing screenshot was captured in the inspected windows.
3. **Final crash root cause at `#7: 26:06`–`26:17`:** Because the YouTube highlight cuts out at `26:17`, whether Windows BSOD'd, OBS dropped frames, or only Roblox Studio / Claude froze is `UNKNOWN` without the uncut Kick VOD.
4. **Remaining 37 car uploads from `#6: 34:10`:** Frames after `34:10` were transcript-only, so actual success rate and scale/color defect frequency across all 38 uploaded cars remain `UNKNOWN`.
