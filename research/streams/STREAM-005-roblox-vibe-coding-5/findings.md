# Report-only findings — STREAM-005

> **Status:** The entries below reproduce or summarize Gemini's claims, not verified observations. No source video, frame, or transcript was independently reviewed. Preserve the complete supplied report in [gemini-raw-analysis.md](gemini-raw-analysis.md); the supplied classifications, impact, frequency, and complexity are Gemini's labels/estimates.

## OBS-501 — Spoken game-concept brainstorming and scoped specification

- **Timestamp / modality (as supplied):** `00:48`–`06:10`, `04:30`–`04:45` (audio); Part 3 narrows its `#5` OPP-502 reference to `00:48`–`04:45`.
- **Report claim:** Before a new game is started at `10:54`, xQc pitches seven game concepts. At `04:32`, chat suggests asking for a GDD and multiple-choice questions.
- **Problem interpretation (Gemini):** No lightweight structured GDD interview / idea-to-spec tool before spending tokens on a build.
- **Classification and estimates (Gemini):** `INFERRED`; impact `Medium`; frequency `Repeated` (`#1`, `#2`, `#5`); complexity `Low`.
- **Proposed response (Gemini):** Interactive 8–10-question concept-to-scoped-MVP wizard exporting `GAME_SPEC.md` and `NON_GOALS.md`, as a Vercel free-tier web app or reusable AI skill.
- **Caveat:** The report's product-gap claim and prior-video recurrence are unverified; exploratory brainstorming does not by itself prove a user problem or wasted tokens.

## OBS-502 — Reported MCP / Computer Use routing mismatch

- **Timestamp / modality (as supplied):** `13:36`–`14:12` (visual + audio); Part 1's stated visual window ends at `14:10`.
- **Report claim:** A `Connectors: 2 connected` sidebar and Roblox Studio MCP `Full access` setting are described. Claude reportedly writes local scripts and invokes Computer Use instead of MCP; xQc asks why and says to connect to MCP.
- **Problem interpretation (Gemini):** “Silent MCP Fallback / Tool-Routing Ambiguity.”
- **Classification and estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Occasional`; complexity `Low`.
- **Proposed response (Gemini):** MCP pre-flight ping / skill that checks connector health and fails loudly.
- **Caveat:** The report itself says xQc noticed the routing behavior, so “silent” is not established as an undetected event. A connected indicator and permission setting do not independently prove MCP was reachable or explain the chosen tool. The exact UI, connector state, and cause are unverified.

## OBS-503 — Re-explaining “swarm” and proposed portable aliases

- **Timestamp / modality (as supplied):** `14:35`–`15:02` (audio); the report quotes xQc at `14:38`.
- **Report claim:** xQc has to re-explain what “swarm” means across projects/threads.
- **Problem interpretation (Gemini):** No portable cross-session prompt-macro / team-alias pack.
- **Classification and estimates (Gemini):** `CONFIRMED`; impact `Low`; frequency `Repeated` (`#1`–`#5`); complexity `Low`.
- **Proposed response (Gemini):** Shareable command/skill aliases such as `swarm`, `verify`, `checkpoint`, and `budget-safe-mode`.
- **Caveat:** Part 3 supplies no source opportunity ID for this candidate. The stated recurrence across earlier videos is not independently checked and does not establish market demand.

## OBS-504 — Model routing, spend displays, and reported failed jobs

- **Timestamp / modality (as supplied):** `28:36`–`29:15` and `30:22`–`31:15` (visual + audio); Part 1's corresponding visual windows are `28:36`–`29:18` and `30:22`–`31:28`. The report also places an earlier `$2,693` overlay reading at `13:36`.
- **Report claims:** At `28:48`, xQc says subagents are on “fable” and that he wanted the coordinator on Fable and workers on Opus. The report lists `Total Spend` readings `$2,693` (`13:36`), `$2,949` (`28:36`), `$3,020` (`30:22`), and `$3,112` (`31:06`); it separately says `Settings → Usage` showed `$23.29 remaining` at `30:22`. A toast at `30:44` reportedly says Fast mode is off and Blender hangar/plaza props failed, with a request to raise the monthly limit and turn Fast mode back on.
- **Problem interpretation (Gemini):** Model-tier policy enforcement and a failed-job resume queue, bundled into OPP-02.
- **Classification and estimates (Gemini):** `CONFIRMED`; impact `High`; frequency `Repeated` (`#1`–`#5`); complexity `Medium`.
- **Proposed response (Gemini):** Local wrapper/policy with coordinator/worker tiers, a spend cap, and checkpointed retry queue.
- **Caveat:** `$3,112 − $3,020 = $92` over the stated 44 seconds only if the readings are comparable; this is arithmetic on report-supplied displays, not a verified charge. The relationship between the `Total Spend` widget and `$23.29 remaining` is not established. Model identity/pricing, account mode, billing period, whether work stopped, and whether jobs resumed are unknown. Part 4 calls jobs “aborted,” while Part 5 asks whether they resumed cleanly and says that is `UNKNOWN`.

## OBS-505 — “Untitled Experience” title-bar claim

- **Timestamp / modality (as supplied):** `13:36`–`31:28` (visual).
- **Report claim:** The Studio title bar reads `Untitled Experience`; the report generalizes this to a place never saved to disk or cloud and says the state continued across all five videos.
- **Classification and estimates (Gemini):** `OBSERVED`; impact `High`; frequency `Repeated` (`#1`–`#5`); complexity `Low`.
- **Proposed response (Gemini):** Automatic `.rbxl` snapshots before AI mutation batches.
- **Caveat:** Only sparse windows are claimed, not continuous inspection from `13:36` to `31:28`; a title-bar string does not prove local/cloud save state, absence of backups, or data loss. The cross-video continuity claim is unverified.

## OBS-506 — Question about returning to “main”

- **Timestamp / modality (as supplied):** `31:20`–`31:35` (audio).
- **Report claim:** xQc asks, “wait how do you go back to main?” while navigating projects, folders, and agent panes.
- **Problem interpretation (Gemini):** Deeply nested workspaces lack a clear breadcrumb / global session switcher.
- **Classification and estimates (Gemini):** `INFERRED`; impact `Low`; frequency `Occasional`; complexity `Low`.
- **Proposed response (Gemini):** Session-switcher / dashboard launcher, explicitly tagged `(OPP-302)` in Part 2.
- **Caveat:** The question, context, and client navigation are unverified. It does not by itself demonstrate wrong-chat sends, forgotten ownership, or a missing built-in switcher. Part 3 omits OPP-302; see [opportunities.md](opportunities.md).

## Part 5 unresolved questions (all open)

1. Is `a_developer` absent across all five videos? The supplied report asserts this and lists prior video IDs, but no cross-video review was performed.
2. Did the reported Blender hangar and plaza-prop jobs resume cleanly after the Fast-mode / monthly-limit event? The report says `UNKNOWN`.
3. What was the final cumulative spend? The report says the `$3,112` overlay peak was at `31:06`, prompting continued through `38:21`, and the final invoice total is `UNKNOWN`.
