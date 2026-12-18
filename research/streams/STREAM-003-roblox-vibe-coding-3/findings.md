# Report-only findings — STREAM-003

> **Evidence boundary:** This file structures claims from the supplied Gemini report. It does not verify the source video, transcript, frames, quotations, billing values, or Roblox behavior. “Visual + audio” and “audio” below reproduce the report's modality labels and are compared with its own stated sample windows; they do not describe independent inspection by the reviewer.

## OBS-301 — Spend and payment-card concerns

- **Timestamp (as supplied):** `00:01`–`00:25`, `02:33`–`02:58`, `04:15`–`04:22`, `16:17`, `21:15`–`21:38`, `52:10`–`52:25` (visual + audio)
- **Person:** xQc
- **Category (Gemini):** A (Missing functionality) / C (Developer problems) / E (Billing & guardrails)
- **Problem or event (report claim):** Gemini describes a visible usage balance changing from `$877.26` at `02:33` to `$617.53` at `16:17`, and xQc saying he had thought the card belonged to Victor. It also reports Fast mode price/speed remarks, per-minute estimates, and a further `$1,000` credit purchase.
- **Evidence modality:** Visual + audio per report. `02:33`–`02:58` and `16:17` fall within the `02:26`–`03:13` and `16:17`–`17:24` sample windows. The other listed ranges, including the `$1,000` purchase at `52:22`, are outside the stated visual windows and are transcript-only under Part 1.
- **Supporting details (as reported):** At `02:50`: “I forgot it's my credit card on this, I thought it was Victor's.” At `02:42`, Fast mode is estimated as “1.2–1.5x faster, 40x the price”; at `04:18`, “$50 per minute”; at `21:35`, “$70 in almost 1 minute.” Gemini calculates a `$259.73` balance difference over approximately 13 minutes 44 seconds (described as “~14 minutes”).
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Repeated` (`#1`, `#2`, `#3`); complexity `Medium`.
- **Proposed solution (Gemini):** External AI Spend Monitor & Circuit Breaker showing active billing profile and live `$/min`, with auto-pause thresholds.
- **Limitations:** Balances, charges, payment profile, mode, account type, and usage scope were not independently checked. A balance change is not an invoice or necessarily a per-project charge. The report's visible Settings → Usage panel does not establish that no other cost display exists. The `$50`/`$70` remarks, Fast-mode multiplier, card assignment, and extra credit purchase are report claims; per-model, subscription, and subagent breakdowns are absent. “Repeated” means recurrence asserted across the same creator's reports, not independent-user prevalence.
- **Related opportunity IDs:** Existing [OPP-02](../../opportunities/discovered/OPP-02-ai-session-cost-monitor.md).

## OBS-302 — Map sketching and world-scale changes

- **Timestamp (as supplied):** `00:40`–`01:35`, `02:00`–`02:25`, `03:40`–`03:50`, `24:03`–`26:50`, `41:32`–`42:05` (visual + audio); supporting anchors in the evidence include `02:20`, `02:40`, `03:45`, `25:00`, `26:35`, `41:40`, `41:52`, and `49:35`.
- **Person:** xQc
- **Category (Gemini):** B (Repetitive workflow) / A (Missing functionality)
- **Problem or event (report claim):** Gemini says xQc reused the STREAM-002 MS Paint screenshot and repeatedly revised island/world scale, then inferred a need for an interactive pre-build scale and traversal-time visualizer.
- **Evidence modality:** Visual + audio per report. The stated sample window `02:26`–`03:13` overlaps the `02:40` estimate, but not the `02:20`, `03:45`, `24:03`–`26:50`, `41:32`–`42:05`, or `49:35` anchors. Most cited changes are therefore transcript-only under the stated method.
- **Supporting details (as reported):** Changes include `8x`, `10x`, `-30%`, `-60%`, `+50%`, a `+1,000%` backup, and `4x`. At `02:40`, Claude is said to estimate “2.5 minutes to walk across.”
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Repeated` (`#1`, `#2`, `#3`); complexity `Low`.
- **Proposed solution (Gemini):** “World Scale & Traversal Time Calculator” / “Spatial Map Sketch & Traversal-Time Calculator,” described as a zero-backend, Vercel free-tier web app plotting walk/bike/car time, player density, and stud dimensions.
- **Limitations:** Revisions may reflect exploration, changing requirements, or generated output rather than a demonstrated missing tool. No credit waste, rebuild count, time saved, world dimensions, movement speed, travel route, or player-density calculation is measured. A map-annotation workflow (existing OPP-04) and a world-budget/scope calculator (possibly related to OPP-07) are different hypotheses; no equivalence is established. “Exact” travel-time output and zero-cost hosting claims were not tested.
- **Related opportunity IDs:** Existing [OPP-04](../../opportunities/discovered/OPP-04-map-annotation-bridge.md); possibly related but distinct [OPP-07](../../opportunities/discovered/OPP-07-map-scope-guardrails.md).

## OBS-303 — Multi-session prompt routing and ownership

- **Timestamp (as supplied):** `06:10`, `16:30`, `17:56`, `19:20`, `20:15`, `23:05` (visual + audio)
- **Person:** xQc
- **Category (Gemini):** E (Usability) / C (Multi-session workflow)
- **Problem or event (report claim):** While using `MAIN`, `FUNCTIONALITY`, `ISLAND`, and `CARS` sessions, xQc reportedly sent a prompt to the wrong chat, forgot which agent owned a bug, asked about renaming/organizing sessions, and misclicked targets.
- **Evidence modality:** Visual + audio per report. `16:30` is within the `16:17`–`17:24` sample window. The other timestamps are outside the four stated visual windows and are transcript-only by the coverage statement.
- **Supporting details (as reported):** At `06:10`, “I'm in the wrong chat”; at `17:56`, “who was working on that? I forgot”; at `16:30`, “change titles for each session.” The report also lists misclicks at `19:20`, `20:15`, and `23:05`.
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `Medium`; frequency `Repeated`; complexity `Low`.
- **Proposed solution (Gemini):** Multi-Agent Session Router & Ownership Dashboard with color-coded domain/folder ownership and a warning before a mismatched prompt is sent.
- **Limitations:** The account describes one user's workflow; no error rate, resulting damage, UI feature inventory, or repeated-user sample is supplied. The report's claim that desktop UIs “lack” persistent ownership labels and routing warnings is an absence-of-feature generalization, not established by the stated sample windows. One event at `16:30` cannot establish all the other reported interactions visually.
- **Related opportunity IDs:** New [OPP-302](../../opportunities/discovered/OPP-302-multi-agent-session-router.md); related but distinct existing [OPP-10](../../opportunities/discovered/OPP-10-spatial-agent-dashboard.md).

## OBS-304 — Team Test plot and spawn problems

- **Timestamp (as supplied):** `09:51`–`10:35` (audio)
- **Person:** xQc and an unidentified friend, described as off-stream
- **Category (Gemini):** C (Developer problems) / D (Game QA)
- **Problem or event (report claim):** During a live Team Test, xQc reportedly spawned at the wrong house plot, encountered un-interactable plots, and manually stopped/restarted the test session several times.
- **Evidence modality:** Audio per report. This interval is outside every visual window listed in Part 1; it is transcript-only under the stated method. The friend is not identified.
- **Supporting details (as reported):** At `09:55`, “I'm at the wrong house”; at `10:08`, plots are described as un-interactable; at `10:31`, the report says the test session was stopped/restarted.
- **Classification / estimates (Gemini):** `OBSERVED`; impact `Medium`; frequency `Occasional`; complexity `Medium`.
- **Proposed solution (Gemini):** Reusable Roblox Multi-Player Plot & Spawn Smoke Test Script simulating 2–9 client joins and asserting unique plot ownership, interaction prompts, and valid spawn coordinates.
- **Limitations:** No footage, place, client count, spawn configuration, reproducible failure, or test output was reviewed. The report does not establish whether the plot assignment was a game defect, temporary test setup, or a user error. A multi-player smoke test is a proposal, not a demonstrated missing capability.
- **Related opportunity IDs:** New [OPP-303](../../opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md); possibly related to existing [OPP-05](../../opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md) QA work, but not assumed equivalent.

## OBS-305 — Unsaved-place and snapshot claims

- **Timestamp (as supplied):** `02:26`, `17:35`, `31:13`, `36:31` (visual + audio)
- **Person:** xQc; the reported unsaved notice is attributed to the `ISLAND` agent
- **Category (Gemini):** C (Developer problems) / E (File management)
- **Problem or event (report claim):** Gemini says the Studio title remained `Untitled Experience` in all three streams and that at `36:31` the agent printed `The place is not saved.` It infers a need for local `.rbxl` snapshots before large changes.
- **Evidence modality:** Visual + audio per report. `02:26` coincides with the start of a sample window and `36:31` with the end of one. `17:35` and `31:13` are outside the stated windows. Sparse endpoint sampling cannot establish a title-bar state “across all three streams” or continuously throughout this video.
- **Supporting details (as reported):** Scale changes and forest swaps are named as examples of large AI rebuilds; an automated Studio plugin/watchdog is proposed to save timestamped `.rbxl` backups before mutation batches.
- **Classification / estimates (Gemini):** `OBSERVED`; impact `High`; frequency `Repeated` (`#1`, `#2`, `#3`); complexity `Low`.
- **Limitations:** No local/cloud save state, autosave behavior, Version History, backup, unsaved changes, data loss, or recovery was checked. The explicit agent text is still a report-level claim; `Untitled Experience` alone does not establish that the place was not saved or that no versioning existed. “Repeated” is same-creator report recurrence, not general demand.
- **Related opportunity IDs:** Existing composite [OPP-05](../../opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md).

## OBS-306 — Cross-session spatial specification conflict

- **Timestamp (as supplied):** `35:20`–`36:35` (visual + audio); quoted warning reported at `35:58`
- **Person:** xQc, through `FUNCTIONALITY` and `ISLAND` agents
- **Category (Gemini):** C (Developer problems) / A (Missing functionality)
- **Problem or event (report claim):** `ISLAND` reportedly received a message from `FUNCTIONALITY` warning that a proposed boss arena / corrupted centre at island centre conflicted with a village and gardeners' lodge near that location. The report says `CONTRACT.md` and versions 2–4 existed, yet the sessions had conflicting spatial specifications until the issue was caught.
- **Evidence modality:** Visual + audio per report. The `35:50`–`36:31` window overlaps part of the observation and includes the quoted `35:58` anchor; `35:20`–`35:49` and `36:32`–`36:35` are outside the stated window.
- **Supporting details (as reported):** The agent message refers to island radius `882`, a village extending to around `440`, and potential overlap with Clearing, Overgrown, Deepwood, and part of Thicket. It says plants and monsters would not spawn in those zones.
- **Classification / estimates (Gemini):** `OBSERVED`; impact `High`; frequency `Repeated`; complexity `Medium`.
- **Proposed solution (Gemini):** Spatial Contract Validator CLI/MCP Hook using JSON/YAML schema for zone radii/bounding boxes, with validation or locks before Studio mutation.
- **Limitations:** The agent's warning is not independent confirmation that code/build writes occurred, coordinates collided in the live place, spawns failed, work was overwritten, or Markdown was the only source of shared state. The existence of contract files does not establish that no schema/tool/check existed elsewhere. No coordinates, file history, schema, locking boundary, or conflict-prevention feasibility was tested. The phrase “overwrites” in Part 3 / Part 4 is stronger than the specific warning described.
- **Related opportunity IDs:** New [OPP-301](../../opportunities/discovered/OPP-301-spatial-contract-validator.md); possible overlap with existing [OPP-201](../../opportunities/discovered/OPP-201-mcp-session-lock-coordinator.md), which concerns concurrent-session coordination, but no equivalence or merge is assumed.

## OBS-307 — Playtest unavailable while agents build

- **Timestamp (as supplied):** `49:40`–`50:15` (audio)
- **Person:** xQc
- **Category (Gemini):** C (Developer problems)
- **Problem or event (report claim):** The report quotes xQc: “I can't stop the player now because obviously the island guys are working on cooking the forest so you cannot use playtest — so no play for now.”
- **Evidence modality:** Audio per report; no visual sample window covers this interval.
- **Supporting details (as reported):** The report infers a single-instance “Playtest Mutex Contention” problem, manual queueing/deadlocks, and proposes a FIFO playtest queue or a separate headless build/verify instance.
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Repeated` (`#2` and `#3`); complexity `High` in Part 2. Part 3 gives a combined `Med–High` estimate for OPP-202 / OPP-303.
- **Limitations:** The quote may describe deliberate work sequencing or a human decision to defer testing; it does not alone demonstrate a software mutex, deadlock, lack of a separate Studio instance, or that the Playtest process was technically locked. No Studio/MCP instance, coordinator, playtest API, or headless workflow was tested. Keep this concern separate from OBS-304's spawn/plot test and from STREAM-002's edit-application blocker.
- **Related opportunity IDs:** New composite [OPP-303](../../opportunities/discovered/OPP-303-playtest-and-multiplayer-smoke-tests.md); related but distinct existing [OPP-202](../../opportunities/discovered/OPP-202-playtest-safe-ai-edits.md) and [OPP-05](../../opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md).

## OBS-308 — Vegetation-related performance concern

- **Timestamp (as supplied):** `52:30`–`53:18`, `54:40`–`54:55` (visual + audio); tree generation anchor `52:38`
- **Person:** xQc
- **Category (Gemini):** C (Developer problems) / A (Missing functionality)
- **Problem or event (report claim):** After dense procedural forest generation across a `4x` island, Studio reportedly became very laggy; xQc is quoted saying, “it is so laggy — my machine is on fire right now — optimize LOD scaling.”
- **Evidence modality:** Visual + audio per report. `52:30`–`53:03` overlaps the `52:21`–`53:03` sample window; `53:04`–`53:18` and `54:40`–`54:55` are outside it.
- **Supporting details (as reported):** Gemini attributes the issue to thousands of un-instanced, un-LOD'd meshes/parts and proposes a Performance Budget & LOD Gate Plugin with part/triangle budgets, mesh reuse, `StreamingEnabled`, and collision-fidelity checks.
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Repeated`; complexity `Medium`.
- **Limitations:** No FPS, frame-time, memory, part count, triangle count, device specification, streaming configuration, profiler trace, or before/after comparison is supplied. The report's causal explanation (un-instanced/un-LOD'd content) and proposed universal gate are not established by a lag remark. The second timestamp range is outside the sample windows.
- **Related opportunity IDs:** New composite [OPP-304](../../opportunities/discovered/OPP-304-studio-performance-biome-validator.md); possibly related to existing [OPP-09](../../opportunities/discovered/OPP-09-roblox-scene-quality-checks.md), without assuming a linter or the same defect class.

## OBS-309 — Biome placement and protruding roots

- **Timestamp (as supplied):** `53:35`–`54:40`, `58:00`–`58:40` (audio); quote anchor `54:15`
- **Person:** xQc
- **Category (Gemini):** A (Missing functionality) / C (Developer problems)
- **Problem or event (report claim):** Agents reportedly scattered trees without respecting biome boundaries and placed baobab/mangrove roots above ground where they interfered with player movement. At `54:15`, xQc is quoted: “those roots are bugging out the gameplay”.
- **Evidence modality:** Audio per report. Both time ranges are outside the four stated visual windows and rely on the transcript under Part 1.
- **Supporting details (as reported):** Gemini proposes allowed-asset lists by biome polygon, trunk/clearance limits, root-ground-penetration checks, and a JSON schema plus Luau placement validator.
- **Classification / estimates (Gemini):** `CONFIRMED`; impact `Medium`; frequency `Repeated`; complexity `Medium`.
- **Limitations:** No frames, saved project, geometry, collision query, biome specification, asset provenance, test, or reproducer was independently examined. The quote supports a reported gameplay concern if accurate, not the absence of existing placement controls or the feasibility of a single validator for all asset/terrain cases. The Part 3 OPP-304 row cites `54:15`–`54:40`, while Part 2 also lists `53:35`–`54:40` and `58:00`–`58:40`; preserve all ranges.
- **Related opportunity IDs:** New composite [OPP-304](../../opportunities/discovered/OPP-304-studio-performance-biome-validator.md); possibly related to existing [OPP-09](../../opportunities/discovered/OPP-09-roblox-scene-quality-checks.md), but performance budgets and biome/placement rules are separate components.

## Cross-observation mapping note

Part 3 consolidates across three videos and does not assign every row exclusively to a single observation. The mapping in [opportunities.md](opportunities.md) preserves its row-level IDs and timestamps. No observation or opportunity has been independently verified.
