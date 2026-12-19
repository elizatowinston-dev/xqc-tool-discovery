# OPP-1005 — Game economy & progression curve simulator

- **Opportunity ID:** OPP-1005 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1001 (Video 10)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated. In this stream: `#10` `02:30`–`02:42` (quote); observation block `00:40`–`05:10`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-204](OPP-204-game-economy-wave-balance.md) (STREAM-002; game-economy and wave-balance modelling; possible overlap, not merged), [OPP-07](OPP-07-map-scope-guardrails.md) (planning guardrails; weak relation).

## Problem description

The report quotes xQc reviewing his earlier Roblox game: `"the math is all bad... upgrade the car oh the math is terrible on all this"` (`02:30`–`02:42`). It generalises from this to a claim that AI-generated game economies consistently ship with broken upgrade and progression math.

The quote is about one game. It does not establish that AI-generated economies are broken in general, or that a simulator would find the faults.

## Person affected

Indie game developers. Only one creator's remark is recorded here.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `00:40`–`05:10`; quote `02:30`–`02:42` | Review of an earlier Roblox game before the UE5 pivot | Audio (transcript) | [OBS-1001](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1001) |

## Frequency

Gemini: Repeated. In this stream: one quote. No other instance is cited.

## Impact

Gemini estimates Medium. Consequence described: broken rewards or upgrade costs in a shipped game. Not measured.

## Complexity

Gemini estimates Low. The report proposes a web app or CLI reading JSON balance tables. Feasibility not assessed.

## Existing alternatives investigated

Not investigated. Spreadsheet-based balancing and existing economy-simulation tools were not checked.

## Proposed solution (Gemini; unvalidated)

A lightweight web app or CLI that reads JSON balance tables and checks time-to-upgrade curves, softlocks, and reward scaling before shipping.

## Implementation category

Web application or CLI (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `02:30`–`02:42` against source and context. Identify whether the game in question is the same as any reviewed in STREAM-002 (OPP-204). Test with a real balance file.
- **Results:** Not performed.

## Unresolved questions

- Is the reported problem the same as OPP-204's wave-balance need, or a separate economy-math problem?
- Does the earlier game's data exist, and would a simulator have caught the reported issue?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1001). No footage or game-data verification. |
