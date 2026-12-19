# Report-only findings — STREAM-007

The following 19 entries reproduce the report’s observation blocks verbatim as report claims; no source video, transcript, logs, or technical claims were independently checked. Source classifications and impact/frequency/complexity estimates remain Gemini labels, not validation. The raw report is the authoritative complete original.

## OBS-801

* **`OBS-801`**
  * **Timestamp:** `01:12`–`02:45`, `05:05` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (System performance & hardware recovery)
  * **Evidence:** Following a hard crash, xQc reports `"my USBs are just starting to come back in — my actual devices just exploded"` (`01:12`–`01:25`). Visually at `01:30`, the agent reports **`"RAM on the computer is almost out of memory (0.6 GB free of 96!), so I'm holding what's eating it before starting anything else."`** plus `Failed to message: Blender nature biome props`. xQc explicitly requests gradual hardware-aware startup (`02:15`–`02:35`: *"monitor my computer usage and make sure to open things... more gradually instead of abruptly"*). Studio instances are manually capped at max `4` (`01:35`), leaving `~28 GB` free (`05:05`).
  * **Problem:** Unthrottled parallel launch of Roblox Studio, Blender, MCP workers, and OBS exhausts `96 GB` RAM down to `0.6 GB` free, triggering USB/peripheral dropouts and crashed agent threads with no gradual ramp-up governor.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#4`, `#6`, `#7`, `#8`) | Complexity: `Medium`
  * **Potential solution:** Extend `OPP-601` (**Local Resource Governor**) with **Staggered Launch Ramp-Up** (start 1 Studio/worker at a time, wait for RAM/CPU stabilization above configurable headroom floor before spawning the next) and post-crash dead-thread resume checks.

## OBS-802

* **`OBS-802`**
  * **Timestamp:** `03:00`–`04:50`, `39:30`–`40:30` (audio)
  * **Person:** xQc
  * **Category:** E (Infrastructure / multi-PC setup)
  * **Evidence:** xQc discusses plugging `"more PCs all plugged into the main PC"` (`03:00`), notes a second rig has a `5090`, raises UPS/power concerns (`03:30`), and later runs Astra through Codex cloud/separate app out of fear of crashing his PC — resulting in sluggish relay latency (`39:30`–`40:30`: *"is he sending a pigeon voyager?"*).
  * **Problem:** No consumer-friendly **Multi-PC Worker Pool / LAN Offload Setup** allowing creators/indie devs to delegate Blender rendering or Studio builds to a secondary GPU PC without high-latency cloud round-trips or complex networking/power setup.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#8`, `#9`) | Complexity: `High`
  * **Potential solution:** Lightweight **LAN Worker Daemon (`dev-worker`)** pairing a main streaming PC with a secondary render/build PC via local RPC queue (zero cloud upload latency, auto-reconnect, GPU/RAM reporting).

## OBS-803

* **`OBS-803`**
  * **Timestamp:** `05:20`–`06:05`, `12:57`–`14:48` (visual + audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / D (Game QA & model evaluation)
  * **Evidence:** xQc designs an explicit **Blind A/B 3D Asset Evaluation** (`5` crates from `Magnific` vs. `5` crates from `Astra`, placed unlabeled inside the Roblox Studio showroom). Visually at `14:04`–`14:48`, the reveal scores both vendors: **`"About 5,000 credits were spent on the ten [Magnific crates]... Magnific looked more like foam/clay from previous games; Astra builds clean pieces with sharp colours."`** `Astra` is promoted; `Magnific` is fired except for the Volcano crate (`14:35`–`14:48`).
  * **Problem:** AI-3D/asset-gen users have **no standardized Blind A/B Evaluation Workbench** to compare vendors (`Magnific`, `Tripo`, `Meshy`, `Astra`/Blender procedural) fairly on visual fidelity, triangle count, credit cost, and blind human preference before committing thousands of credits.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-801` — Blind A/B 3D Model Evaluator** (Vercel-deployable web viewer using Three.js/GLB + optional Roblox Studio showroom plugin: randomized unlabeled slots, cost/credit-per-model metadata hidden until vote reveal, exportable winner matrix).

## OBS-804

* **`OBS-804`**
  * **Timestamp:** `07:20`–`09:05`, `10:50`–`11:25`, `25:01`–`25:15` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems / observability) / E (Billing)
  * **Evidence:** At `08:20`, the OpenAI ChatGPT/Codex desktop app shows an empty `"What should we build?"` screen and `100%` unused quota in chat UI, causing xQc to suspect Claude is lying (`09:00`: `"prove to me that you're not lying"`). Verbatim on-screen explanation (`07:55`–`08:07`): **`"I run it through Codex in the background, with no window, so nothing shows up in your ChatGPT chat list... About 25,000 tokens in astra_jobs_wave1.json... I noticed medium thinking effort — that's why it looked unused."`** Later at `08:57`: **`"315,000 tokens across seven helpers"`**. At `10:50`–`11:25`, xQc is also confused because the Codex app fails to indicate which model/version (`6.3` vs. `6.2`) is executing.
  * **Problem:** **Invisible headless CLI agent activity** breaks user trust: background `codex` CLI runs don't surface in the desktop app's chat history, don't clearly display active model version/thinking effort (`low`/`medium`/`high`), and leave separate token logs inside local JSON files (`astra_jobs_wave1.json`).
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#7`, `#8`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-802` — Headless CLI Usage & Subagent Visibility Tracker** (parses local `claude` + `codex` session/job logs to show active model version, reasoning effort, token burn per job file, and live status even when desktop UIs appear empty).

## OBS-805

* **`OBS-805`**
  * **Timestamp:** `09:10`–`09:22` (visual)
  * **Person:** xQc (via Astra output)
  * **Category:** A (Missing functionality / positive pattern observed)
  * **Evidence:** Visually, Astra produces a structured **cinematic storyboard / camera sheet** titled `Legendary | The box blinks first` with explicit `Time`, `Camera`, `Action`, and `Sound` columns.
  * **Problem:** Most coding/game-dev prompts lack a repeatable **Cutscene Storyboard Spec Format** bridging AI design into Roblox TweenService/Camera/SFX code; ad-hoc prose descriptions lead to inconsistent cinematics.
  * **Classification:** `OBSERVED` | Impact: `Low` | Frequency: `Occasional` | Complexity: `Low`
  * **Potential solution:** Reusable **Game Cutscene Storyboard Template & AI Skill** outputting structured `Time | Camera | Action | Sound` tables directly convertible into Roblox Luau cutscene scripts.

## OBS-806

* **`OBS-806`**
  * **Timestamp:** `07:30`, `08:07`, `12:57` (visual)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (Billing)
  * **Evidence:** `Claude Usage` overlay continues climbing: **`$4,989`** (`01:30`, `Session: 63%`) → **`$5,039`** (`07:30`, `Session: 69%`) → **`$5,065`** (`08:07`) → **`$5,114`** (`12:57`). At `25:01`–`25:15`, xQc notes Astra consumes only `~1%` per `10`–`30` min on the `$500` max plan.
  * **Problem:** Continuing lack of unified cross-provider spend visibility and automatic cost-per-asset efficiency tracking (`Magnific` credits vs. `Claude` spend vs. `OpenAI Codex` plan utilization).
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#8`) | Complexity: `Medium`
  * **Potential solution:** Extend `OPP-02` to include **Cost-per-Asset Benchmarking** (`$/crate` across vendors and LLMs).

## OBS-807

* **`OBS-807`**
  * **Timestamp:** `18:00`, `28:40`–`29:15`, `31:00`–`31:30`, `38:20`–`39:05` (audio)
  * **Person:** xQc
  * **Category:** B (Repetitive workflow) / C (AI observability)
  * **Evidence:** xQc repeatedly complains about silent long-running work: *"sometimes you work for an hour I haven't seen shit... add progress reports every like five models of any kind into the room and categorize them."*
  * **Problem:** Long autonomous batch runs lack **configurable milestone heartbeats** (e.g., auto-post thumbnail contact sheet + room placement every `N` completed assets).
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** **Automated Milestone Heartbeat Hook** (`every N items` → categorize, place in showroom, emit visual contact sheet + 3-line summary). Directly validated by the `Live wall` built in Video 9 (`OPP-901`).

## OBS-808

* **`OBS-808`**
  * **Timestamp:** `23:50`–`24:30`, `27:30`–`28:05` (audio)
  * **Person:** xQc
  * **Category:** B (Repetitive workflow) / D (Voice UX)
  * **Evidence:** Repeated speech-to-text alias collisions during voice-driven coding: `"Sonnet"` transcribed as `"son set"`, `"Astra"` transcribed as `"Astrid"` / `"Astrad"`.
  * **Problem:** General-purpose STT engines mis-transcribe custom agent names, model codenames, and Roblox/dev jargon, causing misrouted commands and repeated corrections.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#5`, `#8`, `#9`) | Complexity: `Low`
  * **Potential solution:** **`OPP-804` — Voice-Alias & Custom Phonetic Dictionary** (lightweight pre-prompt normalizer mapping phonetic variants like `Astrid`/`Astrad` → `Astra`, `son set` → `Sonnet`, plus global banned-filler-phrase config surfaced in Video 9).

## OBS-809

* **`OBS-809`**
  * **Timestamp:** `36:45`–`37:25` (audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / D (Game QA)
  * **Evidence:** xQc requests an in-game **Admin/QA Teleport & Spawn Panel** inside the test room so he can jump straight to specific crates, rarities, or cutscenes instead of manually navigating or restarting.
  * **Problem:** No standardized, auto-generated **In-Game QA Debug Menu** bundled into AI-generated Roblox test rooms.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** **`OPP-803` — In-Game QA / Admin Spawn & Teleport Test Panel** (drop-in Luau module auto-wired to every showroom category, rarity tier, and cutscene trigger, gated to Studio/owner IDs).

## OBS-810

* **`OBS-810`**
  * **Timestamp:** `39:05` (audio)
  * **Person:** xQc (via chat)
  * **Category:** C (Developer problems / version control)
  * **Evidence:** Chat flags: `"every agent is editing the same file — set up GitHub"`. Also aligns with Video 7's `to_astra.md` / `from_astra.md` warning and Video 9's `27` diverged model files (`01:00:25`).
  * **Problem:** Multi-agent swarms edit shared project files directly on disk with no git worktree isolation, branch locking, or PR/diff checkpointing.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#7`, `#8`, `#9`) | Complexity: `Medium`
  * **Potential solution:** Extend `OPP-701` with **Automated Git Worktree Isolation** per agent worker + conflict-free merge gate (local CLI wrapper requiring zero manual git commands from non-dev creators).

---

## OBS-901

* **`OBS-901`**
  * **Timestamp:** `01:25`–`01:50`, `08:20`–`13:45`, `22:20`–`23:40`, `25:15`–`26:45` (audio)
  * **Person:** xQc (with Astra explanation)
  * **Category:** C (Developer problems) / E (System hardware & cloud sandbox confusion)
  * **Evidence:** MCP + Blender + Codex Astra 6.3 crashed the PC again (`01:25`–`01:50`: `"I need more PCs, I'm upgrading as we speak"`). xQc asks if 1,000 Astra agents will catch his PC on fire; Astra clarifies (`10:45`–`12:25`) that **reasoning/code runs on OpenAI cloud servers**, whereas **Blender rendering runs locally** (`1`–`2` heavy jobs max; `6+` contend for GPU/RAM). At `13:10`–`13:25`, xQc realizes his rig has a `4090` rather than a `5090` (*"Victor I thought they were both 5090s"*). Later (`22:20`–`26:45`), attempting to offload Blender renders to cloud sandbox hits `"cannot write to disc"` (`26:31`).
  * **Problem:** **Zero visual distinction between cloud-executed vs. local-GPU workloads**, plus sandboxed cloud render attempts failing silently on filesystem write restrictions.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#7`, `#8`, `#9`) | Complexity: `Medium`
  * **Potential solution:** Display explicit **`[CLOUD]` vs `[LOCAL GPU]`** execution badges + local concurrency limits inside `OPP-601` / `OPP-901` (preventing users from launching 40 local Blender renders thinking they run in the cloud).

## OBS-902

* **`OBS-902`**
  * **Timestamp:** `02:30`–`03:00`, `04:20`–`05:50`, `18:20`–`20:12`, `40:50`–`42:46` (visual + audio)
  * **Person:** xQc (via Claude-built prototype)
  * **Category:** A (Missing functionality — proven live demand!) / C (Agent observability)
  * **Evidence:** xQc asks for `"live visualization of what Astra is doing — can I see them draw?"` (`02:30`–`03:00`). In response, Claude dynamically builds and opens **`Live wall`** (`localhost:8177`). Visually inspected across 3 windows:
    * `04:20`–`05:50`: `41`–`45` working, `172` finished, `211`–`214` jobs, live per-worker model previews (`wild 12 backyard`, `centipede / hiss`, `cute void fire`, `edge of arcade`), and tri-count budget diagnostics (`2,940 triangles against the 3,000 limit`).
    * `18:20`–`20:12`: `28` working / `3` failed / `31` started.
    * `40:50`–`42:46`: `37` working / **`34` jobs failed** / `94`–`95` jobs started!
  * **Problem:** AI coding/3D agent suites ship **no built-in live visual telemetry wall** — Claude had to write a disposable `localhost:8177` dashboard mid-stream just so the user could see worker progress, previews, poly-count checks, and mass failure spikes (`34` failed jobs).
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#5`, `#8`, `#9`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-901` — Live Agent Wall / Telemetry Dashboard** (reusable open-source local web app + optional Vercel-hosted read-only share link displaying `active / finished / failed` counters, live rendered thumbnails, poly-count limit badges, failure reason tags, and one-click retry).

## OBS-903

* **`OBS-903`**
  * **Timestamp:** `18:10`–`20:20` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Developer problems) / D (3D asset QA)
  * **Evidence:** Inside Roblox Studio (`18:32`), titan models look imposing from the front view, but rotating reveals flat, cardboard-like side geometry (*`"like he's wearing a chocolate bar"`*). Arena VFX also overload the viewport (`19:35`).
  * **Problem:** Single-angle preview renders hide **"cardboard / 2D slab" 3D generation defects** (thin Z-depth silhouettes, clipping, unmodeled backs) until models are already uploaded into Studio.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** **`OPP-902` — Multi-Angle 3D Orthographic Depth Checker** (automated headless Blender step rendering a 4-panel turntable: front, side, back, ¾ view + computing bounding-box `Z/X` thickness ratio & triangle budget before marking any asset ready for upload).

## OBS-904

* **`OBS-904`**
  * **Timestamp:** `28:10`–`28:55` (audio)
  * **Person:** xQc
  * **Category:** D (AI UX / communication style)
  * **Evidence:** *"I'm not a dev, stop talking to me like I'm Bill Gates, just execute the code."*
  * **Problem:** Coding agents default to verbose, jargon-heavy engineering explanations instead of terse, action-first updates suited to non-technical directors/creators.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#6`, `#8`, `#9`) | Complexity: `Low`
  * **Potential solution:** Add a **"Director Mode (Zero Jargon)"** preset to `OPP-604` (Global Agent Playbook / Command Pack) enforcing max 2-line plain-English status updates and silent autonomous execution.

## OBS-905

* **`OBS-905`**
  * **Timestamp:** `32:44`–`39:35`, `40:16`–`45:16` (visual + audio)
  * **Person:** xQc (relaying between `Claude` and `Maple` / ChatGPT Codex Voice)
  * **Category:** B (Repetitive workflow) / C (Multi-agent handoff)
  * **Evidence:** xQc manually relays context back and forth in voice mode between `Claude` and `Maple` (ChatGPT Codex Voice) for ~7 minutes to establish a direct handoff. Visually at `40:16`–`40:33`, **Computer Use captures the wrong window** (`"Claude Desktop is running, but the first capture showed a different app. I haven't sent anything"`). By `43:03`, Codex Voice finally prints `Handoff verified` (`Uploads: 71/180`, `100` missing confirmations, `Armored monster 20/40`, `Progress: 12 lines`, `Direct contact` set up).
  * **Problem:** Cross-vendor voice agent handoffs rely on fragile human verbal relay and brittle OS screenshot/Computer-Use targeting rather than a structured direct state-transfer API.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#7`, `#9`) | Complexity: `Medium`
  * **Potential solution:** **Signed Session Handoff Capsule** integrated into `OPP-701` (one-click JSON/Markdown snapshot containing active jobs, `uploaded/missing` reconciliation counts, locked files, and pending confirmations).

## OBS-906

* **`OBS-906`**
  * **Timestamp:** `00:00`–`00:35`, `39:40`–`50:35`, `52:50`–`01:01:40` (visual + audio)
  * **Person:** xQc
  * **Category:** A (Missing functionality) / D (Desktop UX & audio)
  * **Evidence:** **15-minute live UX crisis:** The Codex desktop app has **no independent notification volume slider** — alert chimes share the exact same Windows audio mixer channel as AI voice output. xQc navigates `Settings → Notifications` (`44:26`–`45:16`) and compares the app to a **1990s Game Boy Pocket** (`46:11`–`46:35`: *"a device from the 1900s had a volume slider — how come this trillion-dollar company 30 years later can't add a goddamn slider for the notification?"*). He tries two workarounds:
    1. Asking AI to verbally say `"boop"` → delayed/out-of-sync chime (`47:20`–`49:05`).
    2. Asking AI to export a clean MP3 of its own voice saying `"boop"` to the Desktop for Codex's `Custom notification sound` slot (`53:31`–`59:45`) → blocked by Windows permissions, wrong syllable clipped by audio worker, AI cannot capture its own clean TTS stream.
    3. Result: **xQc manually records his own `"boop boop"` into his microphone at `01:01:23`.**
  * **Problem:** Desktop AI voice apps couple loud notification chimes with spoken TTS on a single OS audio channel and lack built-in volume-normalized custom chime generators.
  * **Classification:** `CONFIRMED` | Impact: `Medium`–`High` | Frequency: `Repeated` (`#9`) | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-903` — Independent App Notification Audio Mixer & Custom Chime Exporter** (Windows audio-utility / tiny Vercel web app generating normalized `-18 dB` / `-24 dB` soft MP3/WAV notification chimes so users never have to record `"boop"` into a mic; plus feature-request spec for separate OS chime channels).

## OBS-907

* **`OBS-907`**
  * **Timestamp:** `42:13`, `43:03`, `55:31`–`55:50`, `01:00:25`–`01:00:55` (visual + audio)
  * **Person:** xQc (via `Live wall` + Codex Voice)
  * **Category:** C (Data integrity / upload reliability)
  * **Evidence:** Four compounding asset-pipeline inconsistencies surface within 20 minutes:
    1. `Live wall` (`40:50`–`42:46`): **`34` failed jobs out of `94`–`95` started** (`~36%` failure rate).
    2. Handoff summary (`43:03`): **`Uploads: 71/180` completed, `100` missing confirmations**.
    3. Duplicate submission (`55:31`–`55:50`): **`"the three Ultimate forms were each submitted twice"`**.
    4. Version drift (`01:00:25`–`01:00:55`): **`27` model files diverged from latest builds**.
  * **Problem:** Non-idempotent batch upload pipelines cause silent duplicate permanent Roblox assets, unconfirmed upload counts, high retry churn, and silent drift between source `.blend`/`.glb` files and uploaded asset IDs.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#6`, `#9`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-904` — Upload Idempotency & Content-Hash Manifest Guard** (SQLite/JSON manifest keyed by `sha256(file_bytes)` tracking `local_version → upload_status → roblox_asset_id → verified_at`, blocking duplicate uploads, flagging diverged local files, and reconciling missing confirmations automatically).

## OBS-908

* **`OBS-908`**
  * **Timestamp:** `56:14`–`57:25`, `01:03:00`–`01:04:45` (audio)
  * **Person:** xQc
  * **Category:** D (Desktop AI / Voice UX)
  * **Evidence:** Three distinct desktop-agent UX friction points at the end of the session:
    1. Live voice conversation interrupts/stalls background status checks and adds noisy commentary (`56:14`–`57:25`).
    2. Codex hides silently inside the **Windows system tray** (`01:03:00`–`01:03:45`: *"I don't see you anymore — what tab are you on?"*).
    3. Extreme frustration with **hardcoded voice filler phrases (`"I'll check that"`)** (`01:03:45`–`01:04:45`) — asks how to globally ban filler phrases across all sessions/projects.
  * **Problem:** Desktop AI assistants lack silent-status polling modes, predictable tray/window-focus behavior, and user-editable **global voice response-style filters** (e.g., banned filler phrases).
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#9`) | Complexity: `Low`
  * **Potential solution:** Merge **Global Banned-Filler-Phrase & Concise-Voice Rules** into `OPP-804` / `OPP-604` (system-prompt profile preset), plus lightweight desktop pinned floating HUD / quick-summon hotkey.

## OBS-909

* **`OBS-909`**
  * **Timestamp:** `04:20`, `05:20`, `18:20`, `19:35`, `41:06` (visual)
  * **Person:** xQc
  * **Category:** C (Developer problems) / E (Billing)
  * **Evidence:** `Claude Usage` / `AI Usage` overlay reaches a series high: **`$7,784.84`** (`04:20`, `Session: 90%`) → **`$7,789.55`** (`05:20`, `Session: 91%`) → **`$7,891.88`** (`18:20`, `Session: 100%`, `Weekly: 21%`) → **`$7,895.01`** (`19:35`) → **`$8,031.20`** (`41:06`) — plus separate OpenAI Codex/Astra `$500` max plan and `Magnific` credits (`~5,000` credits in Video 8).
  * **Problem:** Total observed Claude spend crossed **`$8,031.20+`** with zero automated hard-stop circuit breaker or combined multi-provider cost ledger.
  * **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#9`) | Complexity: `Medium`
  * **Potential solution:** `OPP-02` (**Unified Multi-Provider AI Spend Monitor & Circuit Breaker**).

---
