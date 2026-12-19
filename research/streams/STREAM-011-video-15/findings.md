# Report-only findings — STREAM-011, Video 15

The following is an exact extract of this video's observation section from the [shared raw report](gemini-raw-analysis.md). All timestamps, quotes, classifications, frequencies and product-gap claims are **Gemini's**, not independently verified. Classification labels do not validate claims. See the [desk audit](analysis-review.md) for modality conflicts and inferred causes; source-issued rankings are not adopted.

### PART 2 — CHRONOLOGICAL OBSERVATIONS (Video 15)

* **`OBS-1501`**
  * **Timestamp:** `02:53`–`03:20` (audio)
  * **Person:** xQc
  * **Category:** D (AI UX / prompt state loss)
  * **Evidence:** Switching to a new chat tab triggers confusion and apparent lost draft text: *"wait did I uncheck something... wait where's my new chatter no they lose the prompt where is it"*.
  * **Problem:** Agent chat UIs lack **persistent unsent-draft recovery and chat-scope locking**, causing accidental context loss when juggling 3 concurrent game threads.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Extend **`OPP-1001`** (**Context-Budget & Chat-Scope UI**) with per-project draft persistence and undoable chat switching.

* **`OBS-1502`**
  * **Timestamp:** `05:31`–`06:50` (audio)
  * **Person:** xQc
  * **Category:** B (Game tuning / difficulty balance)
  * **Evidence:** CRT terminal mini-game is too easy (*"getting every time which is a problem"*); xQc manually prompts adjustments (*"starts with smaller balls and the requirement to finish is higher"*).
  * **Problem:** No live parameter tuner exposes mini-game difficulty curves (target size, win threshold, speed) for real-time playtest balancing.
  * **Classification:** `CONFIRMED` | Impact: `Low`–`Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Add mini-game preset sliders into **`OPP-1203`** (**`F5` Live Tuner**).

* **`OBS-1503`**
  * **Timestamp:** `08:01`–`10:40`, `21:06`–`22:13`, `31:50`–`32:00`, `51:05`–`51:12` (visual + audio)
  * **Person:** xQc & viewer chat (`Pengywins`)
  * **Category:** C (3D rigging & UI polish)
  * **Evidence:** Visually in `Pongmaster` (`21:06`–`22:13`), the HUD uses generic high-contrast orange/blue bars — chat calls it out at `22:13`: *"Use different colors for UI, this orange and blue color scheme is AI sloppy default @xQc"*. First-person bare arms/hands holding the red paddle look stiff and malformed (`31:50`: *"looks like a snake or a dick"*; `51:05`: *"right elbow is cooked"*). Also, aiming feels *"kind of garbage"*, UI *"way too overcooked"*, and persistent ball aura distracts gameplay.
  * **Problem:** AI-generated game projects routinely ship with (a) cliché default UI palettes (`"AI slop"` orange/blue) and (b) unverified first-person IK arm/elbow deformations.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#11`–`#15`) | Complexity: `Medium`
  * **Potential solution:** Extend **`OPP-902`** (**Hand Anatomy & Rigging Checker**) to flag elbow/wrist IK limits and add a **UI Anti-Cliché Theme Linter** inside **`OPP-1202` / `OPP-1301`**.

* **`OBS-1504`**
  * **Timestamp:** `13:54`–`14:05`, `30:10`–`30:25` (audio + visual)
  * **Person:** xQc
  * **Category:** C (Scope leakage / unintended global mutation)
  * **Evidence:** Requesting a darker basement accidentally dims the entire level globally to **`30%`**: *"heckler said that the lighting is 30% everywhere"*. Visually at `29:35`, Codex also admits green scanner light spilled excessively onto the adjacent hallway wall.
  * **Problem:** Agents apply lighting changes to global directional/post-process actors instead of bounded zone volumes (`PostProcessVolume`), breaking already-approved rooms.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` | Complexity: `Medium`
  * **Potential solution:** **`OPP-1504` — Global-vs-Zone Lighting Scope Guard** (diff-checker warning before modifying global lights/post-process volumes when the prompt names a specific room/zone).

* **`OBS-1505`**
  * **Timestamp:** `15:20`–`15:50`, `46:50` (audio)
  * **Person:** xQc
  * **Category:** A (Missing QA/debug tooling)
  * **Evidence:** xQc requests a **Master Key / Room-Unlock Toggle** inside the debug panel (`15:20`) and later expands the `Smack It` spawn-rate slider to **`500%`** (`46:50`).
  * **Problem:** Playtesters lose time traversing locked doors or waiting on slow default spawn rates because AI builds rarely ship with a standardized QA cheat/debug overlay.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#13`, `#15`, `#16`) | Complexity: `Low`
  * **Potential solution:** Expand **`OPP-1203` / `OPP-1304`** (**Universal Debug Panel Template**) with standard `Master Key / Unlock All`, `Spawn Rate 10%–500%`, and `Room Teleport`.

* **`OBS-1506`**
  * **Timestamp:** `29:35`–`30:12` (visual + audio)
  * **Person:** xQc (via Codex `Build cartoon duck farm game` thread)
  * **Category:** C (External API limit / silent batch truncation)
  * **Evidence:** Visually at **`29:47`**, Codex displays an **ElevenLabs** error alert citing a **`20 entries`** cap while trying to generate `36` duck game audio assets (`"Open in ElevenLabs"` button visible). Audio corroborates: *"why only 20 entries... I saw you had an error about session IDs... chat 11 Labs only has 20 agents max"*.
  * **Problem:** Batching `>20` audio generations in a single pass hits **ElevenLabs concurrency/session/entry limits**, silently dropping or truncating requested SFX variants.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `First observed (recurring risk)` | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1501` — API Concurrency & Session-Cap Batcher** (rate-limited queue with automatic chunking at provider caps — e.g., `<= 20` sessions for ElevenLabs — retry/backoff, and deterministic manifest verification ensuring `36/36` files exist).

* **`OBS-1507`**
  * **Timestamp:** `32:20`–`32:55`, `37:30` (visual + audio)
  * **Person:** xQc
  * **Category:** C (Asset pipeline over-engineering)
  * **Evidence:** Audio: *"overcooked on the model"* — xQc only wanted the same base duck mesh wrapped in 7 PBR material skins (`wood`, `ceramic`, `plastic`, `metal`, `brick`, `glass`, `diamond`), but the agent remodeled distinct geometries. Visually at **`37:30`**, a bulky spiky brown/wood duck appears alongside sleek blue/silver ducks.
  * **Problem:** Without an explicit geometry-freeze constraint, agents regenerate unique 3D meshes instead of reusing a single base mesh with material-instance swaps, wasting time, VRAM, and visual consistency.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `Medium`–`High` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** **`OPP-1502` — Base-Mesh vs. Material-Skin Lock** (prompt flag + asset-diff validator that hashes vertex/poly counts and blocks unrequested mesh regeneration when creating material variants).

* **`OBS-1508`**
  * **Timestamp:** `27:30`–`28:00`, `36:56`–`38:20` (visual + audio)
  * **Person:** xQc
  * **Category:** A (Missing creative QA tool — live prototype!)
  * **Evidence:** xQc requests an audio soundboard (`27:30`: `5` laser sounds, `10` duck hit sounds, `3` per material) plus *"deep search the internet for psychological dopamine rewards"*. Visually at **`36:56`–`38:03`**, Codex builds a bespoke **`Sound lab` | `Gameplay`** overlay (`F1 Close`) with numbered take buttons (`Duck` `1`–`10`; `Wood`, `Ceramic`, `Plastic`, `Metal`, `Brick`, `Glass`, `Diamond` `1`–`3` each), **`Shuffle`**, and **`80%`** volume per row. During live testing (`37:40`–`38:20`), xQc rejects `wood`, `ceramic`, `plastic`, `brick`, and `glass` SFX while approving only `metal` & `diamond`.
  * **Problem:** Evaluating AI-generated SFX variants requires rapid in-context A/B playback inside the game — yet developers must rebuild a custom Soundboard debug widget from scratch on every project.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#13`, `#15`) | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1503` — Drop-In Audio Soundboard Variant Picker** (reusable UE5/Unity/Web overlay reading a JSON manifest of SFX takes with live audition, thumbs-up/reject tagging, `Shuffle`, and instant export of approved takes).

* **`OBS-1509`**
  * **Timestamp:** `38:25`–`44:25`, `48:30`–`48:45`, `51:30`–`51:50` (audio)
  * **Person:** xQc
  * **Category:** D (Spec churn / HUD clarity)
  * **Evidence:** Skill tree redesigned **3 times in 6 minutes** (3 tabs → 3D tree → radial molecule web: `damage`, `income`, `crit`, `attack speed`, `left hand`, `stamina`). Later requests a **persistent on-screen left-hand readiness + remaining-uses counter**.
  * **Problem:** Game systems described verbally undergo rapid structural churn before a single visual wireframe is agreed upon.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Interactive node-graph sketcher inside **`OPP-1205`** (**Game Bible Compiler**) so creators lock UI/skill-tree layout before coding.

* **`OBS-1510`**
  * **Timestamp:** `45:00`, `49:35` (audio)
  * **Person:** xQc
  * **Category:** C (Performance / background contention)
  * **Evidence:** Intermittent playtest lag spikes (*"whoa lag"*, *"when I'm not lagging is it because of this"*).
  * **Problem:** Unthrottled background build/agent tasks degrade foreground playtest frame pacing.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#6`–`#16`) | Complexity: `Medium`
  * **Potential solution:** Reinforces **`OPP-601`** (**Local Resource Governor**).
