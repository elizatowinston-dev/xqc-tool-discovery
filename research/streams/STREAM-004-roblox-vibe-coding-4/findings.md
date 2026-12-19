# Report-only findings — STREAM-004

> **Evidence boundary:** Every item below is an extraction of a Gemini claim, not an independently verified event. Labels such as `CONFIRMED` and estimates such as impact, frequency, and complexity are preserved as Gemini supplied them. No footage, transcript, billing, Studio project, or implementation was checked. See [analysis-review.md](analysis-review.md) and [verification-status.md](verification-status.md).

## OBS-401 — Studio Play-mode contention and parallel test windows

- **Timestamps (as supplied):** `02:40`–`03:18`, `48:10`–`48:45`, `49:20`–`50:00`, `52:10`–`53:10` (visual + audio per report)
- **Person:** xQc (plus `FUNCTIONALITY`, `CARS`, and `MAIN` agents)
- **Category (Gemini):** C (Developer problems) / A (Missing functionality)
- **Evidence / event (report claim):** At `02:51`, agents reportedly blame one another for holding Studio Play Mode: “the playtest that's running in the studio isn't the functionality session's.” At `52:10`–`53:00`, Claude reportedly opens multiple Roblox Studio windows, including `Untitled Experience` and temporary copies `C:\Users\xQC\Desktop\VIBESLOP\temp\copy\GardenTest3.rbxl` and `GardenTest4.rbxl`, warns the windows are not exact to the main Studio and tells other chats about save risks. `CARS` reportedly waits `5–10+ minutes` for Studio Play Mode. PC fans and frame rate are described as worsening at `50:10`, `51:05`, and `53:22` (“computer's on fire”).
- **Problem as stated by Gemini:** “No safe, lightweight parallel test runner for Roblox Studio”; copying multiple full Studio GUI instances is said to consume RAM/GPU, cause state drift, and hold global locks.
- **Gemini classification / estimates:** `CONFIRMED`; impact `High`; frequency `Repeated` (`#2`, `#3`, `#4`); complexity `High`.
- **Potential solution (Gemini):** **Playtest Queue & Delta-Sync Runner** (Rojo/CLI + MCP lock manager), with one canonical Studio edit session and a single lightweight/queued test runner.

## OBS-402 — UI overlay visibility across gameplay zones

- **Timestamps (as supplied):** `14:30`–`15:00`, `39:15`–`39:30`, `40:45`–`41:35`, `46:25`–`47:05`, `49:10`–`49:20` (visual + audio per report)
- **Person:** xQc
- **Category (Gemini):** A (Missing functionality) / D (Game UI/UX)
- **Evidence / event (report claim):** The report says `Start wave` / `Day 1 · Wave 1/5` / `All quiet, get your plants ready!` stays pinned top-center while xQc explores away from base; it separately identifies visual samples at `22:13` and `27:13`. Reported remarks include “never ever ever give the start wave prompt on the UI when I'm outside of the zone of the base” (`14:35`) and “this UI is still doing this — it's so annoying” (`39:22`), followed by a dedicated `UI` chat session (`46:25`).
- **Problem as stated by Gemini:** Context-blind overlays remain visible across unrelated gameplay states/zones because no state-machine/visibility matrix is checked during generation.
- **Gemini classification / estimates:** `CONFIRMED`; impact `Medium`; frequency `Repeated`; complexity `Low`.
- **Potential solution (Gemini):** **UI Zone/State Visibility Matrix Spec** (JSON/Luau template + Studio linter) mapping `ScreenGui` elements to allowed states such as `AtBase`, `Exploring`, `InVehicle`, and `Combat`.

## OBS-403 — Voice walkthrough and playtest feedback handoff

- **Timestamps (as supplied):** `15:18`–`21:40` (audio)
- **Person:** xQc
- **Category (Gemini):** B (Repetitive workflow) / A (Missing functionality) / D (Playtesting & QA)
- **Evidence / event (report claim):** xQc reportedly gives an uninterrupted walkthrough of bridges, roads, cliffs, caves, trees, lighting, and monster damage. At `15:20`, he says, “I'm going to narrate the problems that I see and you're going to distribute the problems and the tasks to the other agents.” The report says one agent later parses the feedback and relays fix lists to four other chats at `21:45` (outside the observation header's stated end time).
- **Problem as stated by Gemini:** Voice-only feedback lacks spatial grounding such as player `X,Y,Z`, camera look-vector, screenshot frame, object under crosshair, and biome/UI state, requiring agents to guess the intended location.
- **Gemini classification / estimates:** `CONFIRMED`; impact `High`; frequency `Repeated`; complexity `Medium`.
- **Potential solution (Gemini):** **Voice-to-Spatial Bug Reporter (Roblox Plugin + Local Companion App)** capturing speech transcript, timestamp, screenshot, player `Position`, raycast-hit `InstancePath`, and producing structured tickets routed to agent folders/chats.

## OBS-404 — Usage overlay and reported cost visibility

- **Timestamps (as supplied):** `22:21`–`22:46`, `27:13`, `52:10`–`53:10`, `54:31` (visual + audio per report)
- **Person:** xQc
- **Category (Gemini):** A (Missing functionality) / C (Developer problems)
- **Evidence / event (report claim):** A custom `Claude Usage` widget reportedly displays `Session: 27%`, `Weekly: 8%`, and `Extra Spend: $1,783.23` at `22:21`, then `$2,533` at `52:10` and `$2,583` at `53:10`. Part 1 also says `Settings → Usage` showed `$788.57` remaining in the `22:13` window; the report does not explain how this remaining-balance figure relates to the separate `Extra Spend` total. At `54:31`, Fast mode reportedly auto-disables when the credit balance reaches zero (“Fast mode is off — it went maxed out on monies”).
- **Problem as stated by Gemini:** Existing passive display allegedly lacks per-session attribution, burn-rate projections (`$/min`), and hard auto-pause controls.
- **Gemini classification / estimates:** `OBSERVED`; impact `High`; frequency `Repeated` (`#1`–`#4`); complexity `Medium`.
- **Potential solution (Gemini):** Upgrade a passive overlay to a **Per-Session Cost Attribution & Circuit-Breaker Monitor** with agent-level spend, delta alerts, and pause caps.
- **Caveat recorded in the review:** A reported widget/total does not establish billed charges, provider/account mode, spend during the interval, per-agent attribution need, or market demand.

## OBS-405 — Relayed Blender smoothing tip

- **Timestamp (as supplied):** `27:21` (visual + audio)
- **Person:** xQc and `VictorB` (chat)
- **Category (Gemini):** C (Developer problems) / D (Asset quality)
- **Evidence / event (report claim):** `VictorB` reportedly relays: “Dev msged me this, he said you'll like it: 'add smoothing to models with sharpness on hard edges' wp”. The developer is unnamed.
- **Problem as stated by Gemini:** Low-poly/blocky AI-generated Blender assets are said to lack hard-surface shading rules and require manual expert tips.
- **Gemini classification / estimates:** `CONFIRMED`; impact `Medium`; frequency `Repeated`; complexity `Low`.
- **Potential solution (Gemini):** **Blender Export Post-Processing Skill / Script** applying auto-smooth normals, angle-based sharp-edge tagging, scale normalization, and face-orientation checks.

## OBS-406 — Context use, compaction, and decision handoff

- **Timestamps (as supplied):** `32:58`–`34:45`, `44:10`–`44:35`, `50:15`–`50:28`, `52:58` (audio)
- **Person:** xQc (plus chat guidance)
- **Category (Gemini):** C (Developer problems)
- **Evidence / event (report claim):** xQc reportedly calls rereading history “all context again — insta token robbery” (`33:00`), is warned about hallucinations after compaction (`44:15` and `53:00`), hears “do /compact around 50% context,” and says context alone loses critical decisions (`34:35`). The report's observation header ends with `52:58`; its body and Part 3 use `53:00` for the compaction guidance.
- **Problem as stated by Gemini:** Long-running multi-agent chats allegedly compact/degrade without external decision logs or automated fresh-session handoffs at thresholds around 50–60%.
- **Gemini classification / estimates:** `CONFIRMED`; impact `Medium`; frequency `Repeated` (`#1`, `#3`, `#4`); complexity `Low`.
- **Potential solution (Gemini):** **Automated Context Threshold & Decision-Log Handoff CLI/Skill** writing versioned `DECISIONS.md` / `STATE.md` and starting a fresh session at 50–60% context.

## OBS-407 — Unsaved-place notices

- **Timestamps (as supplied):** `27:30`, `27:38`, `48:15` (visual + audio)
- **Person:** xQc
- **Category (Gemini):** C (Developer problems) / E (File management)
- **Evidence / event (report claim):** Both `MAIN` and `ISLAND` panes reportedly display `The place is not saved.` at `27:30`–`27:38`, while Studio runs 20+ subagents and spawns `GardenTest3/4.rbxl` temporary copies. The observation header also lists `48:15`, but its evidence description does not say what occurred there.
- **Problem as stated by Gemini:** “Zero automated canonical `.rbxl` checkpointing across all four streams.”
- **Gemini classification / estimates:** `OBSERVED`; impact `High`; frequency `Repeated` (`#1`–`#4`); complexity `Low`.
- **Potential solution (Gemini):** Automatic `.rbxl` backup watchdog before AI mutation batches and temporary test clones.

## OBS-408 — “How to escape my owner” aside

- **Timestamp (as supplied):** `04:01`–`04:43` (visual + audio)
- **Person:** xQc
- **Category (Gemini):** Non-product / humorous aside (documented for completeness)
- **Evidence / event (report claim):** A separate Claude session reportedly displays “How to escape my owner” and a standard safety/boundaries response; Gemini describes this as a stray prank prompt or meme window.
- **Problem / proposed solution:** None confirmed; no solution required, according to the report.
- **Gemini classification / estimates:** `OBSERVED`; impact `Low`; frequency `One-time`; complexity `N/A`.
