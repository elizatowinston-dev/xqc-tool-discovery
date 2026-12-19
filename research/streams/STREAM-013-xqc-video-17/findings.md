# Report-only findings — STREAM-013, Video 17

Exact observation blocks copied from the supplied raw report; all details, classifications, and timestamps remain unverified. See [desk review](analysis-review.md).

* **`OBS-1701`**
  * **Timestamp:** `01:30`–`01:55` (audio)
  * **Person:** xQc
  * **Category:** D (AI UX / non-destructive inspection)
  * **Evidence:** While waiting on a massive `"world record"` prompt, xQc notices `Fork`, `Dictionary`, and `Edit` buttons and freezes: *"is it going to fuck it up? it's going to stop it right?"*
  * **Problem:** Agent UIs give no clear visual guarantee whether inspecting/forking/editing an in-flight prompt is read-only or aborts active generation.
  * **Classification:** `CONFIRMED` | Impact: `Low`–`Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Read-only **`Inspect Prompt` / `Safe Fork`** badge states inside **`OPP-1001`** (**Context-Budget & Chat-Scope UI**).

* **`OBS-1702`**
  * **Timestamp:** `06:10`–`11:10` (audio)
  * **Person:** xQc & viewer chat
  * **Category:** A (Compliance guardrail) / E (Tool confusion)
  * **Evidence:** xQc initially asks the agent to *"dissect decomp and reverse engineer"* *Hades*, then reverses course after chat warns decompilation is illegal/unethical (`11:05`: *"don't decomp it, just use it as a reference"*). Separately asks chat what `3JS` is vs. `Blender` and `3D Max` (`10:10`–`10:30`).
  * **Problem:** Non-technical creators lack a **clean-room reference guardrail** inside vibe-coding prompts separating legal inspiration/mechanics specs from IP/decompilation requests.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Occasional` | Complexity: `Low`
  * **Potential solution:** Extend **`OPP-1303`** (**IP De-Branding Audit**) with a **Clean-Room Prompt Rewriter** (strips decomp/rip instructions and converts named games into genre/mechanics primitives).

* **`OBS-1703`**
  * **Timestamp:** `11:10`–`12:00`, `23:03`–`23:20` (visual + audio)
  * **Person:** xQc
  * **Category:** C / E (System resource saturation & input interference)
  * **Evidence:** At `11:15`: *"I'm starting to lag bad, my mouse moving by itself... it's not taking control of my computer"*. Task Manager visually confirms an **`AMD Ryzen 9 9950X3D 16-Core`** machine consuming **`64.8 / 125.6 GB` RAM (`52%`)**, **`65%` CPU**, **`419` processes**, and **`10,536` threads** (`11:56`) while compiling **3 simultaneous UE5 projects** (`FOSSIL`, `SMACK IT`, `DARKNESS`). At `23:03`: `61.8 / 125.6 GB` RAM (`49%`) and `379` processes.
  * **Problem:** Running 3 concurrent UE5 + Blender agent pipelines pushes even a `128 GB` / 16-core flagship workstation past `50%` RAM and causes foreground cursor/frame stutters.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#6`–`#17`) | Complexity: `Medium`
  * **Potential solution:** Reinforces **`OPP-601`** (**Local Resource Governor** with per-project RAM/CPU budgets & foreground auto-pause).

* **`OBS-1704`**
  * **Timestamp:** `12:40`–`13:45` (audio)
  * **Person:** xQc
  * **Category:** B (Build version launcher confusion)
  * **Evidence:** Opens an outdated `Smack It` build, then asks: *"launch the latest version that had all the sheep and whatnot... I miss it, I think it's a better game"*.
  * **Problem:** No visual launcher tags playable builds by feature milestone (`v3: Ducks` vs. `v5: Sheep + Wolves`).
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` (`#12`, `#16`, `#17`) | Complexity: `Low`
  * **Potential solution:** Feature-tagged **Build Switcher** inside **`OPP-1201` / `OPP-1003`** showing Git tag, date, thumbnail, and one-sentence feature diff.

* **`OBS-1705`**
  * **Timestamp:** `15:30`–`17:15` (audio)
  * **Person:** xQc
  * **Category:** C (Destructive cleanup risk & performance engineering)
  * **Evidence:** Requests two parallel `DARKNESS` builds (static PNG CCTV vs. optimized), then tries to free disk space and **nearly triggers cross-project deletion**: *"delete everything related to the game — actually don't do that, scrap that part about the other games"*. Expresses fear of breaking Git history (*"what if some of the builds we need them because they're gidded"*). Also asks whether `C++` / `Python` beats slow MCP Blueprint nodes (`17:05`).
  * **Problem:** Natural-language cleanup prompts carry **catastrophic blast radius** without a dry-run preview showing which files are Git-tracked vs. safe-to-prune caches.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#16`, `#17`) | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1701` — Safe Dry-Run Repo & Build Cleaner** (extension to **`OPP-1602`**: classifies `SAFE CACHE` vs. `UNPINNED BUILD` vs. `GIT-TRACKED SOURCE`, shows recoverable GB, and requires explicit checkbox confirmation before deleting).

* **`OBS-1706`**
  * **Timestamp:** `23:20`–`24:05`, `26:50`–`27:45` (visual + audio)
  * **Person:** xQc & viewer chat
  * **Category:** C (Draw-call bottleneck & vague optimization prompts)
  * **Evidence:** Visually at `23:20`, Codex reports cutting office **draw calls from `~16,000` to `~10,000`** (`"still too many"`) and removing `36` unused assets. At `23:36`, Codex halts to ask **`"When you say 'the drawers' what do you want to fix?"`**. Viewer chat feeds buzzword prompts (`"occlusion culling"`, `"frustum culling"`, `"HLOD"`, `"high Z buffer"`, `"optimize it 100x with no quality loss"`).
  * **Problem:** (a) Non-technical users can't tell which scene actors drive `10,000+` draw calls; (b) `"optimize 100x"` prompts waste cycles without concrete target metrics.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#13`, `#15`, `#16`, `#17`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-1702` — UE5 Draw-Call & Performance Target Auditor** (parses `stat unit` / RenderDoc CSV into top-10 worst meshes/materials/lights and auto-generates concrete optimization tickets instead of `"optimize 100x"`).

* **`OBS-1707`**
  * **Timestamp:** `28:31`–`28:50`, `33:35`–`34:30`, `36:51`–`37:20` (visual + audio)
  * **Person:** xQc
  * **Category:** A (Third-party MCP billing blindspot)
  * **Evidence:** xQc buys a **`30,000` credits Pro** plan mid-stream while confusing `Tripo 3D` and `Meshy` (`34:15`). Visually at **`36:56`–`37:13`**, Codex warns:
    * **`"Before generating the next mesh, Tripo lists 15 base credits per H2.5 model plus texturing. The connector can't verify your account's exact charge."`**
    * **`"The Tripo H3.1 docs list 20 base credits per generation plus texture costs."`**
    xQc snaps: *"you're telling me costs like I care — look at the account, I have the credits!"*
  * **Problem:** MCP connectors for paid media APIs (`Tripo`, `Meshy`, `ElevenLabs`) **cannot query live account balance or exact per-job billing**, causing either silent overspend or annoying static disclaimer prompts.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#1`, `#13`, `#15`, `#17`) | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1703` — MCP Live Balance & Pre-Flight Cost Estimator** (plugin/extension to **`OPP-02`**: wraps `Tripo`/`Meshy`/`ElevenLabs` MCP calls with cached account balance, per-model unit cost, batch total estimate, and silent auto-approve under a user-set threshold).

* **`OBS-1708`**
  * **Timestamp:** `36:40` vs. `46:40`–`47:30` (visual + audio)
  * **Person:** xQc & viewer chat
  * **Category:** C (Art-style coherence failure!)
  * **Evidence:** Stunning visual regression between **`36:40`** (`FOSSIL` crisp cel-shaded outlined 2D/hand-drawn art on `SUNSCAR MESA`) and **`47:13`–`47:30`** (flat 2D sandy map overlaid with a tiny mismatched polygonal 3D caveman from `Tripo`). Audio: *"went from this which is nice with nice outlines... to this dog shit"*. Chat spams: `"BETTER. STOP TRIPO. USE OLD MODELS"`, `"SLOP3D"`.
  * **Problem:** Mixing generated 3D meshes (`Tripo`) directly onto a 2D illustrated/outlined background breaks silhouette, lighting, and shader cohesion immediately — with **no automated style-compatibility check** before overwriting the playable build.
  * **Classification:** `OBSERVED` + `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#15`, `#16`, `#17`) | Complexity: `Medium`
  * **Potential solution:** **`OPP-1704` — 2D/3D Art-Style Cohesion & Blind A/B Rollback Gate** (extends **`OPP-801`**: enforces side-by-side before/after screenshots with viewer/user approval before swapping a stylized character pipeline to photoreal/polygonal AI meshes).

* **`OBS-1709`**
  * **Timestamp:** `42:28`–`43:15` (audio)
  * **Person:** xQc
  * **Category:** A / B (Basic playtest UX defect)
  * **Evidence:** Pressing `Esc` immediately kills the game demo: *"I click escaped so I exited the game without being done with the demo... give me a escape menu entirely so that I don't close the game out by accident"*. Also requests debug volume sliders because voice lines sound *"like ASMR in my face"*.
  * **Problem:** AI-generated game prototypes bind `Esc` directly to `QuitGame` instead of a pause/resume/audio menu, causing accidental lost playtest progress.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Repeated` | Complexity: `Low`
  * **Potential solution:** Add **`Safe Pause/Esc Menu` + `VO/SFX/Music Mixer`** as mandatory default widgets inside **`OPP-1203` / `OPP-1304`**.

* **`OBS-1710`**
  * **Timestamp:** `45:21`–`46:31`, `49:25`–`49:40` (audio)
  * **Person:** xQc
  * **Category:** C (Chronic skeletal/wrist orientation bug)
  * **Evidence:** Recurring complaint across `DARKNESS` and `FOSSIL`: *"using a key card, using a screwdriver, etc. it's like backwards... why do I have to give it terms that they use at NASA to get the hands to wrist forward properly?"* Later in `FOSSIL`: *"why is he hands free? why is he levitating [the spear]? why does he have two spears?"*
  * **Problem:** AI 3D rigs repeatedly attach props with inverted palm/wrist axes (`180°` roll) or orphaned floating sockets.
  * **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#9`, `#13`, `#15`, `#16`, `#17`) | Complexity: `Medium`–`High`
  * **Potential solution:** Reinforces **`OPP-902`** (**Hand/Wrist Orientation & Weapon-Socket Validator**: verifies palm normal points toward grip cylinder and prop distance to hand bone `< 3 cm`).

* **`OBS-1711`**
  * **Timestamp:** `47:20`–`50:50` (audio)
  * **Person:** xQc
  * **Category:** A (Creative sketch-to-engine workflow)
  * **Evidence:** Invents **`2.75D` Canopy Shadow Mapping** (a 2D playable floor with elevated off-screen 3D tree canopies casting moving shadows overhead) and offers: *"I will make a model on Paint and you need to figure out what the fuck I'm doing and make that come to life"*.
  * **Problem:** Creators have no structured **MS Paint / Sketch → Spatial Layer Spec** tool separating playable ground, parallax props, and shadow-casting canopy planes for game agents.
  * **Classification:** `CONFIRMED` | Impact: `Medium` | Frequency: `Occasional` | Complexity: `Low`–`Medium`
  * **Potential solution:** **`OPP-1705` — Sketch-to-Layer Game Concept Annotator** (Vercel free-tier web app: upload quick MS Paint sketch, paint layer masks for `Playable`, `Foreground Occluder`, `Shadow Caster`, `Parallax BG`, and export annotated PNG + JSON prompt spec).

---
