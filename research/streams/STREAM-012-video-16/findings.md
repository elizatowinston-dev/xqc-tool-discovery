# Report-only findings — STREAM-012, Video 16

The following is an exact extract of this video's observation section from the [shared raw report](gemini-raw-analysis.md). All timestamps, quotes, classifications, frequencies and product-gap claims are **Gemini's**, not independently verified. Classification labels do not validate claims. See the [desk audit](analysis-review.md) for modality conflicts and inferred causes; source-issued rankings are not adopted.

### PART 2 — CHRONOLOGICAL OBSERVATIONS (Video 16)

* **`OBS-1601`**
  * **Timestamp:** `00:00`–`00:15`, `03:00`–`08:10` (visual + audio)
  * **Person:** xQc & viewer chat
  * **Category:** A (Missing creator workflow tool)
  * **Evidence:** Visually (`05:50`–`06:40`), xQc tapes ~15 bright red circular stickers onto a black glove/sleeve on his left hand, grabs a white coffee mug, and tries to record animation reference on his phone. Audio reveals cascading failures: **wrong hand recorded** (`00:00`, `05:15`: *"invert it and do this on the other hand"*), camera can't see red dots (`00:10`, `06:14`), stickers peel off (`04:12`), aborts (`07:05`: *"lowkey sucks"*). Chat notes markerless webcam AI hand-tracking exists (`08:10`).
  * **Problem:** Solo creators lack a simple **one-click webcam hand-capture → FBX/UE5 animation exporter** with live skeletal overlay and one-click left/right mirroring.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `First observed (major creator gap)` | Complexity: `Medium`
  * **Potential solution:** **`OPP-1601` — Markerless Webcam Hand-Mocap → FBX/UE5 Exporter** (MediaPipe Hands / OpenCV local tool or lightweight WebGPU app: live preview skeleton, record/trim clip, auto-mirror left↔right hand, export UE5/Blender `.fbx` or `.bvh`).

* **`OBS-1602`**
  * **Timestamp:** `01:25`–`02:08`, `07:25`–`07:40` (audio)
  * **Person:** xQc
  * **Category:** C (Placeholder leakage / vague agent confirmation)
  * **Evidence:** Ominous/nonsensical placeholder interaction prompt (`"you can open yourself up to stuff..."`), unmapped placeholder voice names (`"who's Tony and Thomas? oh placeholder voices"`), and vague agent status claim (`"we already do that"` without detailing what was built).
  * **Problem:** Unlabeled placeholder strings and voice IDs leak into playable builds without a pre-playtest audit checklist.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Add placeholder-string & unmapped-voice scan to **`OPP-1202` / `OPP-1301`** preflight linter.

* **`OBS-1603`**
  * **Timestamp:** `14:04`–`17:20`, `35:00`–`35:35`, `37:53`–`38:05` (audio)
  * **Person:** xQc
  * **Category:** B / C (Multi-defect playtest QA batch)
  * **Evidence:** Rapid narrated QA dump: material-specific locked door knob-rattle SFX, NPC proximity stare/aggression ramp (`3m` → `1m`), **teleporting mug physics** (needs snap-to-shelf), missing lip-sync, abrupt audio cut after Hank cutscene (`35:00`), **oversized vents** (`35:18`: *"leprechaun village"*), and **visible CCTV cameras** when prompt requested hidden cameras (`37:53`).
  * **Problem:** Unstructured verbal playtest notes span scale, physics, audio, and visibility rules with no automated conversion into typed bug tickets.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#12`–`#16`) | Complexity: `Medium`
  * **Potential solution:** Reinforces **`OPP-1204`** (**Playtest Recorder & Annotator**) with timestamped voice-to-ticket extraction.

* **`OBS-1604`**
  * **Timestamp:** `28:35`–`28:55`, `39:15`–`39:35` (audio)
  * **Person:** xQc
  * **Category:** C (System resource saturation)
  * **Evidence:** Live playtest lags severely while **`15` concurrent agent/Blender workers** run in the background (*"too many agents working... because he was doing blender shit"*).
  * **Problem:** No automatic process pause/throttle triggers when a UE5 playtest window gains foreground focus.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#6`, `#7`, `#10`, `#15`, `#16`) | Complexity: `Medium`
  * **Potential solution:** Reinforces **`OPP-601`** (**Local Resource Governor** with foreground-game auto-pause).

* **`OBS-1605`**
  * **Timestamp:** `29:55`–`31:35` (audio)
  * **Person:** xQc
  * **Category:** C (Silent version regression)
  * **Evidence:** Remodeling overwrites an approved character build: **`"somewhere along the lines it completely decooked it... this is old Hank 0.2! what happened with Hank?"`** (`"thighs the size of an ant"`). xQc pivots toward `Tripo 3D` / `Meshy` / `MetaHuman`.
  * **Problem:** AI pipelines lack **pinned asset version locks**, allowing background passes to overwrite approved character iterations with older or broken meshes.
  * **Classification:** `CONFIRMED` | Impact: `Critical` | Frequency: `Repeated` (`#11`, `#13`, `#16`) | Complexity: `Low`–`Medium`
  * **Potential solution:** Add **Approved-Asset Pinning & Version Manifest Diff** to **`OPP-1003` / `OPP-1103`** (`Asset Lock`: refuse build merges that downgrade a pinned mesh version).

* **`OBS-1606`**
  * **Timestamp:** `42:55`–`44:30` (visual + audio)
  * **Person:** xQc & viewer chat
  * **Category:** C (Critical local disk exhaustion)
  * **Evidence:** xQc initially suspects a RAM `"memory leak"` (chat repeats `"Memory leak @xQc"` at `43:36`), then discovers **`6 GB` free out of `2 TB`**: **`"what's taking so much space on my computer? it's not RAM guys, my disc is full — there was 6 gigs left out of two terabytes!"`** Visually at `43:03`, a package extraction dialog stalls over Codex; at `43:36`–`43:53`, xQc manually opens Steam to uninstall *Backyard Baseball* while complaining about login-gated uninstallers (`44:20`). Needs to route future builds to his empty **second SSD** (`43:15`–`43:30`).
  * **Problem:** Repeated AI-generated UE5 packaged builds, `DerivedDataCache`, `Intermediate`, and `v1..vN` rollback snapshots silently consume **terabytes** of C: drive space with zero proactive warning or secondary-SSD routing.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `Critical` | Frequency: `First observed (guaranteed repeat for heavy AI builders)` | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1602` — AI Build Artifact Disk-Usage Auditor & SSD Router** (CLI/tray utility scanning UE5 `Saved/`, `Intermediate/`, `DerivedDataCache/`, and `v*` checkpoints; one-click prune of old unpinned builds, threshold alerts at `<15%` free disk, and symlink/junction routing to a secondary SSD).

* **`OBS-1607`**
  * **Timestamp:** `46:15`–`01:07:35` (audio)
  * **Person:** xQc
  * **Category:** D (Long unstructured voice-to-game spec)
  * **Evidence:** A **~21-minute continuous narrated `"ONE-SHOT PROMPT"`** describing the entire remaining narrative graph: one-way vent → Archive/Security CCTV → Floppy Disc → Basement → Ben → Vault B2 → cascading neon lights → wired mind-controlled workers → Linux terminal + `Emergency Release` → 3 minigames (Detangle / Guitar Hero side-click / 5s Memory grid) → Metal Shutter → Chase → Elevator → Sewer → Manhole Ending.
  * **Problem:** Long spoken prompts bury hard dependency gates (keycards, floppies, door states, cutscene triggers) inside walls of conversational text, leading to misinterpreted details (like visible vs. hidden cameras).
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#12`, `#13`, `#16`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-1604` — Long-Voice-Prompt → Structured Game Spec Compiler** (Vercel web app / CLI taking raw audio transcripts and outputting a structured Markdown/JSON **Scene Graph**, **Door/Key Dependency DAG**, **Asset Checklist**, and **Dialogue Table** with ambiguity flags before handing off to Codex/Claude).

* **`OBS-1608`**
  * **Timestamp:** `52:00`–`53:35` (visual + audio)
  * **Person:** xQc (via Codex `Darkness · Command Center`)
  * **Category:** C (Silent job halt + live RenderTarget FPS drop)
  * **Evidence:**
    1. **Playtest FPS collapse:** *"lagging really bad... ever since the CCTV update"* (`52:55`–`53:35`) — likely multiple active UE5 `SceneCapture2D` / live `RenderTarget` feeds rendering simultaneously.
    2. **Silent background halt (`53:03`–`53:20`, visual):** When xQc checks status (*"did you stop working on all the models and stuff?"*), Codex admits: **`"I stopped after the V6.34 checkpoint, and no model jobs are running now... Blender builds are separate, and the full MetaHuman, Tripo, and Meshy rebuilds remain pending."`**
    3. **Parallel lanes requested (`54:20`–`54:45`):** *"stop stopping cooking on whatever because of new prompts — run it in tandem"*.
  * **Problem:** (a) Agents silently stop queued model jobs at rollback checkpoints without alerting the user; (b) adding live CCTV feeds tanks UE5 FPS with no RenderTarget cost warning.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `Critical` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:**
    * **`OPP-1603` — CCTV / Multi-Camera `SceneCapture2D` FPS Profiler** (detects always-on `RenderTarget` captures in UE5 and suggests frustum/distance culling, lowered capture FPS `10–15 Hz`, or render-on-demand when viewing the security monitor).
    * Extend **`OPP-701` / `OPP-901`** with an **Active-Job Ledger & Checkpoint Non-Interruption** banner showing `Paused / Halted` jobs in red whenever a checkpoint finishes.
