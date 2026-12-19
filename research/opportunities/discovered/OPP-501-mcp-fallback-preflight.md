# OPP-501 — MCP routing mismatch and pre-flight diagnostics

- **Opportunity ID:** OPP-501 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-005 Part 3 grouped row `OPP-01` / `OPP-06` / `OPP-501`
- **Original observation:** OBS-502
- **Source stream:** [STREAM-005 metadata](../../streams/STREAM-005-roblox-vibe-coding-5/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Related or potentially related opportunity IDs:** OPP-01 (MCP onboarding), OPP-03 (Windows shell preflight), and OPP-06 (approved upload folders). These address adjacent setup/configuration concerns; this reported routing mismatch is kept distinct, with no merge or equivalence assumed.

## Problem description

The report says the client sidebar displayed `Connectors: 2 connected` and Roblox Studio MCP permissions were set to `Full access`, while Claude wrote local scripts and invoked desktop Computer Use rather than using MCP. It quotes xQc noticing the behavior and asking why it was not using MCP. If accurate, this is a reported mismatch between expected MCP use and the tool path taken. The report's “silent” label is not established as unnoticed behavior because xQc reportedly noticed it. The connector indicator, permission setting, actual MCP reachability, tool-selection logic, and cause of the fallback were not independently checked.

This is distinct from OPP-01's onboarding/folder setup, OPP-03's reported Git Bash warning, and OPP-06's approved upload-folder permissions. Part 3 combines all four topics in one row; the only matching STREAM-005 observation is the MCP/Computer Use routing claim.

## Person affected

xQc in the reported session. “Windows creators & devs” is the Part 3 row's proposed audience, not an independently assessed user group.

## Evidence

| Source stream ID | Exact timestamp (elapsed) | Direct evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-005 | `00:13:36`–`00:14:12` (report supplies `13:36`–`14:12`) | OBS-502 says the connector sidebar showed `Connectors: 2 connected`, MCP permissions were `Full access` at `13:53`, and Claude used local scripts / Computer Use; quoted response from xQc asks why it is not using MCP. Part 1's visual window ends at `14:10`; Part 3's grouped row cites `#5:13:36–14:12`. | Visual + audio per Gemini, not independently checked. Part 1's visual endpoint and OBS-502/Part 3 differ by two seconds. A displayed setting does not prove connector health or explain the route. | [Report-only findings](../../streams/STREAM-005-roblox-vibe-coding-5/findings.md) |

## Frequency

Gemini labels this `Occasional`. One episode is described in STREAM-005. Part 3's `#1` and `#2` references in the composite OPP-01/06/501 row concern onboarding, Git Bash, and upload-folder issues; they do not establish prior MCP-fallback episodes. No cross-session count for this specific routing issue is supplied or verified.

## Impact

Gemini estimates High. The report suggests local-file / GUI Computer Use as a slower, brittle fallback, but gives no measured delay, failed action, lost work, or consequence beyond xQc's reported reaction. Impact remains an estimate.

## Complexity

Gemini estimates Low. A pre-flight `ping`/`list_children` check and clear error are proposed, but the report does not establish that the client exposes these calls, that a check could distinguish unavailable MCP from intentional tool selection, or that a wrapper/skill can safely intercept routing.

## Existing solutions investigated

Not investigated for this specific candidate. OPP-01's existing record documents earlier first-party MCP setup research; it does not determine whether that setup addresses this reported runtime routing behavior. No current client version, MCP health API, policy setting, or third-party routing tool was tested.

## Proposed solution (Gemini; not validated)

Reusable **MCP Pre-Flight Ping Hook / Skill** that checks connector health (`ping` / `list_children`) and presents an explicit failure instead of falling back to Computer Use. This remains a hypothesis, not an approved design or implementation specification.

## Implementation category

CLI/tool or AI skill (Gemini proposal); no implementation approved.

## Validation notes

- **Plan / checks:** Obtain the source video and verify the cited UI/audio; identify client and MCP versions; test connector reachability independently from permissions; inspect built-in routing/fallback settings; determine whether MCP was available or selected and what user cost the fallback caused; check existing diagnostics before proposing a wrapper or skill.
- **Results:** No source video, client, connector, permission state, MCP call, fallback behavior, or user impact was independently checked. The Part 3 composite does not substantiate OPP-01/OPP-06 for STREAM-005.

## Outstanding research questions

- Were the `Connectors: 2 connected` and `Full access` indicators visible at the relevant moments and what exactly did they mean?
- Was Roblox Studio MCP reachable and correctly configured for the active session?
- Did Claude choose Computer Use deliberately, or did a connector/tool error trigger it?
- Can the client expose reliable MCP health/routing events or enforce a preferred tool without brittle interception?
- Is this separate from setup/onboarding, Windows-shell diagnostics, and folder-permission issues?
- Has this happened to other users, or is it a one-session workflow issue?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-501 from STREAM-005 Part 3. The report describes one routing mismatch, but the active connector state, cause, consequence, and product gap were not independently verified. |
