# OPP-601 — Local multi-instance resource governor

- **Opportunity ID:** OPP-601 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observations:** OBS-603 (Video 6), OBS-702 (Video 7)
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** OBS-603 `OBSERVED`; OBS-702 `CONFIRMED`; Part 3 OPP-601 `CONFIRMED`. These are report labels, not verified findings.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** OBS-603 and OBS-702 each cite `#4`, `#6`, and `#7`; Part 3 details only `#6` and `#7`. No `#4` event or count is supplied here. Same-creator recurrence claims, not independent or market evidence.
- **Initial impact (Gemini estimate):** High (Part 3)
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-304 (Studio scene/asset performance and placement checks), OPP-303 (playtest coordination and multiple Studio copies), and OPP-201 (concurrent-session write coordination). These address different scopes; no merge is assumed.

## Problem description

The attached report says a PowerShell resource probe and multiple Roblox Studio windows appeared alongside OBS in Video 6, and describes 8–10+ Studio instances, concurrent agents, and severe PC lag/freeze in Video 7. It interprets these as evidence of uncontrolled process spawning and a need for a host-level safety governor. If accurate, the episodes suggest possible resource pressure; they do not establish measured CPU/RAM/GPU/thermal limits, the cause of a freeze, a missing product feature, or that agents caused the reported symptoms. The final crash/root cause is explicitly unresolved in the report.

## Person affected

xQc in the reported streams. Streamers and developers running multiple Studio instances are Gemini's proposed broader audience; no other users were assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-603: `12:42`–`13:45`, `13:50`, `24:45`–`25:05`; Part 3 OPP-601: `#6:13:20`–`13:50` | Report describes a PowerShell resource probe, extra `GardenTest*.rbxl` Studio windows alongside OBS, an overheating remark, and says `20–50` agents contribute to load. | The `12:42`–`13:45` window is in the claimed visual sample. `13:50` and `24:45`–`25:05` are outside the listed visual windows and are transcript-only by the report. No telemetry or causal test was checked. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |
| STREAM-006 | OBS-702: `15:25`–`16:06`, `17:15`–`18:10`, `25:15`–`26:11`; Part 3 OPP-601: `#7:15:25`–`16:06`, `25:20`–`26:11` | Report describes 8–10+ Studio windows alongside OBS/Claude/Codex, an instruction to close extra instances, `53` concurrent agents, and PC lag/freeze near the end. | The first and last OBS-702 intervals overlap claimed visual windows; `17:15`–`18:10` is transcript-only. Part 2 begins the last interval at `25:15`; Part 3 uses `25:20`. Neither source nor process state was independently checked. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels the Video 6 instance/resource issue and Video 7 stability issue `Repeated`, with earlier/later series references `#4`, `#6`, and `#7`. This report supplies detailed claims for Videos 6 and 7 only; it does not give a count for `#4` or a reproducible count of overload events. Same-creator recurrence is not market validation.

## Impact

Gemini estimates High. Reported overheating, freezes, and too many windows could interrupt work or streaming if accurate, but no hardware readings, crash dump, OBS encoder statistics, lost work, duration, or causal evidence is supplied. Preserve the source estimate as an unvalidated estimate.

## Complexity

Gemini estimates Medium. A resource governor would need reliable process identification, OS/hardware metrics, OBS headroom, configurable limits, and safe pause/termination behavior; no feasibility test or compatibility review was done.

## Existing solutions investigated

Not investigated for STREAM-006. No operating-system resource controls, process managers, Studio limits, OBS monitoring tools, or existing agent-concurrency controls were tested. OPP-304's Roblox scene/asset profiling is not evidence of host-level CPU/RAM/thermal governance.

## Proposed solution (Gemini; not validated)

A local resource governor / emergency pause control watching CPU, RAM, GPU, thermals, and OBS encoder headroom, then limiting or pausing extra Studio instances and subagent fan-out below configurable thresholds. This is a report proposal, not a validated requirement or implementation plan.

## Implementation category

Desktop utility / local automation (Gemini proposal); no application or implementation was created or approved.

## Validation notes

- **Plan / checks:** Verify the cited source moments; inspect task/process counts and hardware telemetry; obtain OS/OBS/Studio logs if available; test whether resource pressure preceded or caused the reported lag; distinguish Studio process load from agent count, game network load, and other causes; compare existing native controls.
- **Results:** No video, transcript, PC telemetry, crash report, OBS session, Studio process, or tool was independently inspected.

## Outstanding research questions

- What exactly froze: Windows, OBS, Studio, a game client, or an agent UI?
- Were 8–10+ Studio instances and `53` agents simultaneously active, and how were they counted?
- What were CPU/GPU/RAM/thermal readings and OBS encoder load at the cited moments?
- Did the reported resource probe influence any spawning decision?
- What concurrency controls or safe pause mechanisms already exist in the relevant agent/Studio/OS versions?
- Are the earlier `#4` references based on comparable evidence, and is this problem distinct from OPP-303's playtest coordination or OPP-304's in-game performance concerns?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-601 and source labels/estimates. Resource pressure and reported instability are not independently verified; causal mechanism and broader need remain unknown. |


## Additional report-only evidence — STREAM-007

STREAM-007 report-only: OBS-801 describes crash recovery, `0.6 GB` free of `96 GB`, peripheral dropouts, and a request for gradual startup. The supplied report labels OBS-801 OBSERVED and proposes staggered ramp-up. No telemetry or footage independently checked; status remains DISCOVERED / UNVALIDATED.

[STREAM-007 findings](../../streams/STREAM-007-roblox-vibe-coding-8-and-9/findings.md).

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-601`, which cites `#12: 35:15`–`36:55` alongside the carried-forward `#4`–`#9` ranges.
- `35:15`–`36:55` appears **only inside OBS-1209's prose** (a claim that cloud coding VMs lack GPUs for Unreal), not in that observation's timestamp line, and it straddles the visual-window boundary at `35:00` (desk review T-6).
- Video 12 provides no local memory, CPU, or GPU telemetry. The sampled window `33:32`–`35:00` shows a `Ridge Rush` scene and the `AI Stats` overlay, not a resource monitor.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). No STREAM-009 evidence is attributed beyond this unsupported citation.

## STREAM-010 mapping note — no new resource evidence (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), Part 3's composite `OPP-601 + OPP-701` row cites `#13: 45:20`. OBS-1305 at that time concerns chat feedback and checkpoint-queued work, which Part 2 maps to OPP-701 / OPP-1001.
- No RAM, USB, host-load, or resource-governor event is supplied by OBS-1305. The #13 citation is therefore **not** appended as new OPP-601 evidence; see [OPP-701](OPP-701-multi-provider-agent-task-bus.md).
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-011 report-only reference (2026-12-19)

[OBS-1510 at 00:45:00 and 00:49:35; lag is reported but background causation is not demonstrated.](../../streams/STREAM-011-video-15/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.

## STREAM-012 report-only reference (2026-12-19)

[OBS-1604 at 00:28:35–00:28:55, 00:39:15–00:39:35; reported lag and background workers, causation unmeasured.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
