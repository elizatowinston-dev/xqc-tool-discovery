# OPP-703 — Roblox network replication and animation profiler

- **Opportunity ID:** OPP-703 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observation:** OBS-704
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBSERVED (OBS-704 and Part 3); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; one diagnostic episode is described, without a recurrence count or other-user sample.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-304 (Studio scene/asset performance and placement checks), OPP-09 (scene quality checks), and OPP-603 (asset showroom). Network replication, scene-level performance/placement, and gallery creation are different scopes; no merge is assumed.

## Problem description

The report says a Claude diagnostic associated a change in idle traffic per player—from `58.9` to `10.9` packets per second—with showcase crates no longer continuously animating/replicating. If accurate, this is a reported example of a possible network-traffic problem in a Roblox prototype. The report does not supply a network trace, profiler output, player count, replication configuration, independent measurement, or causal test. A general replication profiler and the proposed `50+ pkt/s` alert threshold are hypotheses, not validated product gaps or standards.

## Person affected

xQc in the reported game. “Roblox developers” are Gemini's proposed broader audience; no wider sample was assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-704: `20:42`–`20:57` (visual); Part 3 OPP-703: `#7:20:42`–`20:57` | Report describes a diagnostic comparison: `58.9` to `10.9` idle packets/s/player after showcase crate animations/replication stopped. | The interval lies inside the claimed `19:17`–`21:25` visual window. The metric, display, game, network conditions, and causal attribution were not independently checked. It is a report of a diagnostic, not a validated Roblox profiler result. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels OBS-704 `Repeated`; the attachment details one before/after diagnostic episode. It does not establish how often such traffic occurs or that the proposed class of bug is common among Roblox developers.

## Impact

Gemini estimates High. Excessive replication might affect network or gameplay performance if the stated measurement and cause are correct; no latency, frame rate, server load, player count, failure, or user consequence was independently measured.

## Complexity

Gemini estimates Medium. A profiler would need reliable server/client instrumentation, event attribution, useful thresholds across game types, and accurate identification of unnecessary replication. No Studio API or plugin feasibility was examined.

## Existing solutions investigated

Not investigated for STREAM-006. No Roblox network statistics, Developer Console, MicroProfiler, API, plugin, or current profiling workflow was tested. OPP-304 addresses reported scene/asset performance and placement, not this particular network-replication claim.

## Proposed solution (Gemini; not validated)

A Roblox Replication & Animation Profiler Plugin / Script that flags high-frequency part updates, possible `50+ pkt/s` spikes, and always-on ambient animations running on the server. Metrics, thresholds, and detection logic require independent technical evaluation.

## Implementation category

Roblox Studio plugin / Luau diagnostics (Gemini proposal); no plugin or code was created or approved.

## Validation notes

- **Plan / checks:** Obtain the source and diagnostic context; reproduce the scene; inspect actual network-stat tools and server/client behavior; collect repeatable traces before and after disabling animations; separate network traffic from CPU/rendering effects; test thresholds across representative games.
- **Results:** No source video, transcript, project, network trace, profiler, game server, or plugin was independently examined.

## Outstanding research questions

- What instrument produced the reported packets-per-second values and what exactly was counted?
- Were the comparison conditions identical and how many players/clients were connected?
- Did server-side animation cause the change, or did another code/state change occur at the same time?
- What native Studio/Roblox diagnostics expose comparable metrics?
- Can a plugin reliably attribute traffic to specific parts/scripts and distinguish useful replication from waste?
- How does this differ from OPP-304's general performance/LOD and placement concerns?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-703 and Gemini's OBSERVED / High / Medium labels. The reported diagnostic values and proposed threshold are unverified. |
