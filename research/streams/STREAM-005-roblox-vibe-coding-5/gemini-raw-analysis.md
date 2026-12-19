PART 1 — VIDEO COVERAGE REPORT

- **Video Title:** *This Vibe Coded Roblox Game will make me MILLIONS! #5* (Channel: `xQc`, ID: `fPypzNCJI0Y`, published `2026-12-11`)
- **Video Duration:** `38:44` (`2,324` seconds)
- **Chapters:** `00:00` *scouting the competition* | `10:54` *prompting*
- **Actual Footage Examined:** Full spoken transcript from `00:00:00` to `00:38:21` (100% audio-text coverage), plus targeted visual frame inspection across 3 chronological windows.
- **Analysis Method:**
  1. Complete timestamped transcript review (`00:00:00`–`00:38:21`).
  2. Multi-frame visual inspection at low sampling rates (`0.09`–`0.12` fps) for these exact windows:
    - `13:36`–`14:10` (`0.12` fps) — Claude silently bypassing Roblox Studio MCP and invoking desktop Computer Use (`asked House apps on your computer`), `Total Spend: $2,693`.
    - `28:36`–`29:18` (`0.12` fps) — `Total Spend: $2,949`, multi-agent coordination across `DYNO`/garage/blender sessions, subagent model routing.
    - `30:22`–`31:28` (`0.09` fps) — `Settings → Usage` (`$23.29` **remaining**), `Fast mode is off / raise the monthly spend limit` failure toast, `Total Spend: $3,020` **→** `$3,112` **(+**`$92` **in ~44 seconds)**.
- **Inaccessible / Skipped Visual Sections:** Visual frames outside those 3 windows (`00:00`–`13:35`, `14:11`–`28:35`, `29:19`–`30:21`, `31:29`–`38:44`) were **not** frame-inspected; observations inside those spans rely strictly on the spoken transcript. This is **not** full frame-by-frame coverage.
- **Presence of** `a_developer`**:** **UNKNOWN / Not observed.** Across all five videos (`#1`–`#5`, ~4 hours 25 minutes total), anyone named `a_developer` does not appear or get named.

PART 2 — CHRONOLOGICAL OBSERVATIONS

**Observation ID:** `OBS-501`



- **Timestamp:** `00:48`–`06:10`, `04:30`–`04:45` (audio)
- **Person:** xQc
- **Category:** A (Missing functionality) / D (Game design planning)
- **Evidence:** Before restarting a brand-new game (`10:54`), xQc spends ~6 minutes pitching 7 different game concepts verbally (*Purge*, *4-side Tower Defense*, *Footman Frenzy*, *Raft Wars 3D*, *Sand Game Battlebots*, *The Long Drive + Brainrot*, *Steal-a-Crate*). Chat recommends (`04:32`): *"tell it to create a game design document... ask a lot of multiple-choice questions."*
- **Problem:** No lightweight, structured **GDD Interview / Idea-to-Spec** tool that turns rambling spoken brainstorms into a tight, scoped MVP spec (core loop, target player count, monetization, explicit non-goals) before burning AI tokens building.
- **Classification:** `INFERRED` | Impact: `Medium` | Frequency: `Repeated` (`#1`, `#2`, `#5`) | Complexity: `Low`
- **Potential solution:** Interactive **Game Concept → Scoped MVP GDD Wizard** (Vercel free-tier web app or reusable AI skill) asking 8–10 crisp multiple-choice questions and exporting a ready-to-paste `GAME_SPEC.md` + `NON_GOALS.md`.

**Observation ID:** `OBS-502`



- **Timestamp:** `13:36`–`14:12` (visual + audio)
- **Person:** xQc
- **Category:** C (Developer problems) / A (Missing functionality)
- **Evidence:** Visually at `13:36`, even though the right sidebar shows `Connectors: 2 connected` and Roblox Studio `MCP Permissions` is set to `Full access` (`13:53`), Claude skips MCP and instead writes local scripts + invokes desktop Computer Use (`"asked House apps on your computer +212"`). xQc catches it: *"I've never seen you do that before — why is it doing that? It's not using MCP... connect to MCP instead! I enabled it on the thing."*
- **Problem:** **Silent MCP Fallback / Tool-Routing Ambiguity:** AI coding agents can silently bypass an active MCP connector and fall back to slow, brittle local files or GUI Computer Use without verifying whether the primary MCP tool is reachable first.
- **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Occasional` | Complexity: `Low`
- **Potential solution:** Reusable **MCP Pre-Flight Ping Hook / Skill** that verifies live connector health (`ping`/`list_children`) and fails loudly with a clear prompt rather than silently falling back to Computer Use.

**Observation ID:** `OBS-503`



- **Timestamp:** `14:35`–`15:02` (audio)
- **Person:** xQc
- **Category:** B (Repetitive workflow) / C (AI workflow)
- **Evidence:** xQc repeatedly has to re-explain what *"swarm"* means in every new project/thread (`14:38`: *"remember in memory that when I say swarm you actually want... tell the other guys in the other groups as well!"*).
- **Problem:** No portable, cross-session **Prompt Macro / Team Alias Pack** (e.g., `/swarm`, `/preflight`, `/compact-handoff`, `/lint`) shared uniformly across new projects and sub-chats.
- **Classification:** `CONFIRMED` | Impact: `Low` | Frequency: `Repeated` (`#1`–`#5`) | Complexity: `Low`
- **Potential solution:** Shareable **AI Skill / Command Alias Bundle** (`~/.claude/commands/` or project template repo) with standardized shorthand commands (`swarm`, `verify`, `checkpoint`, `budget-safe-mode`).

**Observation ID:** `OBS-504`



- **Timestamp:** `28:36`–`29:15`, `30:22`–`31:15` (visual + audio)
- **Person:** xQc
- **Category:** A (Missing functionality) / C (Developer problems)
- **Evidence:**
  - At `28:48`, xQc realizes his subagents are running on the most expensive model tier: `"they're all on fable — oh my god that's bad!"` (he wanted the coordinator on Fable and workers on Opus).
  - `Claude Usage` overlay jumps visually: `$2,693` (`13:36`) → `$2,949` (`28:36`) → `$3,020` (`30:22`, only `$23.29` remaining in `Settings → Usage`) → `$3,112` (`31:06` — `+$92` **burned in 44 seconds**).
  - At `30:44`, bottom-right toast fires: `"Fast mode is off. Blender hangar and plaza props failed — raise the monthly spend limit, then turn it back on."`
- **Problem:** Two tightly coupled critical gaps:
  1. **No Subagent Model-Tier Policy Enforcement** (cheap worker cap vs. expensive orchestrator model).
  2. **No Failed-Job Resume Queue** when a billing/rate-limit cap trips mid-swarm — running subagents abort mid-task (`Blender hangar and plaza props failed`) and require manual triage after topping up credits.
- **Classification:** `CONFIRMED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#5`) | Complexity: `Medium`
- **Potential solution:** **Subagent Cost-Tier Policy & Resumable Job Queue** (local CLI/wrapper enforcing `orchestrator = Tier 1`, `workers = Tier 2`, hard `$/min` cap, and checkpointed retry queue when rate/credit limits pause execution).

**Observation ID:** `OBS-505`



- **Timestamp:** `13:36`–`31:28` (visual)
- **Person:** xQc
- **Category:** C (Developer problems) / E (File management)
- **Evidence:** Window title bar in Roblox Studio reads `Untitled Experience` continuously across the brand-new game as well—never saved to disk or cloud across **all 5 videos**.
- **Problem:** Persistent zero-auto-save risk across every single project.
- **Classification:** `OBSERVED` | Impact: `High` | Frequency: `Repeated` (`#1`–`#5`) | Complexity: `Low`
- **Potential solution:** Auto-snapshot `.rbxl` backup watchdog before every AI mutation batch.

**Observation ID:** `OBS-506`

- **Timestamp:** `31:20`–`31:35` (audio)
- **Person:** xQc
- **Category:** E (Usability)
- **Evidence:** *"wait how do you go back to main?"* while navigating between multiple projects, folders, and background agent panes.
- **Problem:** Deeply nested multi-session desktop workspaces lack a crisp breadcrumb / global session switcher overlay (`Ctrl+K` quick jump across active projects & owning roles).
- **Classification:** `INFERRED` | Impact: `Low` | Frequency: `Occasional` | Complexity: `Low`
- **Potential solution:** Lightweight session-switcher / dashboard launcher (`OPP-302`).

PART 3 — SOFTWARE OPPORTUNITY REGISTER (5-VIDEO MASTER REGISTER)

**IDProblemWho Needs ItEvidence Across #1–#5ClassificationProposed SolutionImpactComplexity**`OPP-02`Runaway spend (`$0` → `$3,112+`), wrong card, subagents accidentally on top tier (`Fable`), aborted jobs on cap hitxQc, Victor, API-credit devs`#1`–`#5` (peaks at `+$92` **in 44s** in `#5: 30:22–31:06`)`CONFIRMED`**AI Spend Monitor, Model-Tier Policy & Resumable Job Queue**HighMedium`OPP-401`Voice playtest narration lacks coordinates, screenshots & object pathsxQc, QA testers, game devs`#4: 15:18–21:40CONFIRMED`**Voice-to-Spatial Bug Reporter** (Roblox plugin + hotkey speech-to-ticket router)HighMedium`OPP-301`Cross-session spatial/UI conflicts even with `CONTRACT*.md`Multi-agent developers`#2: 53:05`; `#3: 35:58`; `#4: 48:15OBSERVED`**Spatial Contract Validator & MCP Lock Coordinator**HighMedium`OPP-04`Repeated MS Paint sketching & scale thrashing (`8x`, `10x`, `-60%`, `4x`)xQc, level designers`#1`–`#3CONFIRMED`**Spatial Map Sketch & Traversal-Time Calculator** (Vercel-ready)HighLow–Med`OPP-303`Single-instance Playtest deadlock + heavy multi-Studio `.rbxl` cloningRoblox devs, multi-agent setups`#2: 31:06`; `#3: 49:40`; `#4: 52:10–53:10CONFIRMED`**Playtest FIFO Queue & Delta-Sync Runner**HighHigh`OPP-05`Studio stays `Untitled Experience` (unsaved) across all 5 streamsRoblox devs`#1`–`#5OBSERVED`**Auto-Snapshot** `.rbxl` **Backup Watchdog**HighLow`OPP-01`/`06`/`501`Windows MCP setup friction, Git Bash missing, upload-folder mismatch, silent fallback to Computer UseWindows creators & devs`#1`, `#2`, `#5: 13:36–14:12CONFIRMED`**Portable AI Dev Environment Bootstrapper & MCP Preflight Hook**HighLow`OPP-304`Dense procedural vegetation lag, Z-fighting, terrain clipping & protruding rootsRoblox devs, 3D creators`#1`, `#3: 52:30–54:40CONFIRMED`**Studio Performance Budget, Biome & Geometry Linter**HighMedium`OPP-402`Context-blind game UI overlays stay visible in wrong zonesGame devs`#4: 14:35, 39:22, 46:25CONFIRMED`**UI State/Zone Visibility Matrix Spec & Linter**MediumLow`OPP-403`Raw AI Blender models lack smoothing/hard-edge normal rules3D creators`#4: 27:21CONFIRMED`**Blender Export Post-Processing Script/Skill**MediumLow`OPP-404`Context bloat & unlogged compaction lossMulti-session AI coders`#1`, `#3`, `#4CONFIRMED`**Context-Threshold Auto-Checkpoint & Fresh-Session Handoff CLI**MediumLow`OPP-502`Unscoped spoken game brainstorms before spending tokensIndie devs, vibe coders`#1`, `#2`, `#5: 00:48–04:45INFERRED`**Game Concept → Scoped MVP GDD Wizard** (Vercel-ready)MediumLow`OPP-204`Improvised rarity tiers, economy math, & wave DPS curves in chatGame designers`#2: 40:10–51:30INFERRED`**Economy & Wave Balance Simulator** (Vercel-ready, Lua export)MediumLow

PART 4 — FINAL BUILD PRIORITY RANKING (ALL 5 VIDEOS)

1. `OPP-02` **— AI Swarm Spend Monitor, Model-Tier Policy & Resumable Job Queue**
  - *Strongest validated problem across all 5 streams:* spend climbed from `$0` → `$100` → `$170` → `$877` remaining → `$1,783` → `$2,583` → `$3,112+` (hitting `+$92` **in 44 seconds** and aborting Blender jobs mid-flight at `#5: 30:44`). Practical to build as a lightweight local CLI/desktop proxy + tray overlay, universally valuable beyond Roblox.
2. `OPP-01`**/**`06`**/**`501` **— Windows MCP Preflight, Permission Sync & Health-Check CLI**
  - *Highest immediate ROI per line of code:* eliminates Git Bash silent degradation (`#1`, `#2`), opaque `Approved upload directories` (`#1`, `#2`), and silent fallback to Computer Use (`#5: 13:36`). Zero server cost.
3. `OPP-04` **+** `OPP-502` **— Map Sketch-to-JSON & Scoped MVP GDD Studio (Vercel Free-Tier Web App)**
  - *Best pure web/Vercel free-tier project:* zero backend required, directly replaces repeated MS Paint sketching (`#1`–`#3`), endless map scale thrashing, and unfocused 6-minute brainstorming monologues (`#5`).
4. `OPP-301` **— Spatial Contract Validator & MCP Lock Coordinator**
  - *Highest technical moat for multi-agent coding:* prevents `Both sessions editing` overwrites (`#2: 53:05`) and `Village` vs `Forest` coordinate collisions (`#3: 35:58`) deterministically.
5. `OPP-401` **— Voice-to-Spatial Bug Reporter (Roblox Plugin + Local Companion)**
  - *Best niche game-dev product:* turns messy 6-minute playtest voice rants (`#4: 15:18–21:40`) into pinned `CFrame + screenshot + InstancePath` bug tickets.

PART 5 — UNRESOLVED QUESTIONS

1. `a_developer` **absent across all 5 videos (**`~4h 25m`**):** Anyone named `a_developer` never appeared or was named in `#1`–`#5` (`uaCyO5FRyyo`, `0uW7fX9J38Y`, `1ZkOhe8zYQw`, `lPRVpqEhjsA`, `fPypzNCJI0Y`). Only **Victor** (`Vic`/`VictorB`) and one unnamed `"Dev"` (`#4: 27:21`) appeared. If `a_developer` appears in a different xQc video or playlist, share that link next.
2. **Did the** `#5` **aborted Blender jobs resume cleanly?** Between `30:44` and `38:44`, frames were transcript-only; whether the failed `Blender hangar and plaza props` task had to be manually re-prompted after the top-up is `UNKNOWN`.
3. **Final cumulative spend across all 5 sessions:** The `Claude Usage` overlay peaked visually at `$3,112` (`#5: 31:06`), with further prompting continuing until `38:21` and `~7` minutes unread visually—final invoice total is `UNKNOWN`.
