# OPP-1003 — Editor-to-agent workspace path preflight

- **Opportunity ID:** OPP-1003 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1004 (Video 10)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low
- **Frequency (Gemini):** Repeated (`#6`, `#10`, `#11`). In this stream: `#10` `24:26`–`25:50`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-06](OPP-06-approved-upload-folders.md) (folder path and configuration; related only), [OPP-03](OPP-03-windows-agent-preflight.md) (Windows preflight; related only), [OPP-1101](OPP-1101-explicit-tech-stack-build-target-lock.md) (Part 4 groups it with OPP-1101 as one solution; not merged).

## Problem description

The report says the user opened the UE 5.9 project in `Documents`, but the agent built the game in `Desktop\GOTY`. The user saw no changes. On screen, the agent later says it should have made the location clearer.

The report calls this a silent divergence. The on-screen disclosure happened only after the user raised the mismatch, so the claim of silence is partly supported.

## Person affected

Game developers and IDE users who open one project folder while an agent writes to another. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `24:26`–`25:50` | Editor shows `Documents`; agent wrote to `Desktop GOTY` | Visual (0.06 fps) + audio | [OBS-1004](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1004) |

The report also cites `#6: 32:46` as a repeat. That reference is recorded in the existing [OPP-06](OPP-06-approved-upload-folders.md) record as an approved-folder path issue. It is not confirmed here as the same workspace divergence.

## Frequency

Gemini: Repeated (`#6`, `#10`, `#11`). Only the `#10` instance is described for this stream.

## Impact

Gemini estimates High. Consequence described: work in the wrong location, and time spent confused about what was built. Not measured.

## Complexity

Gemini estimates Low. Dependencies: the editor's open-project path and the agent's write target would both need to be available to a preflight check. Not assessed.

## Existing alternatives investigated

Not investigated. Current editors' project-path indicators and agent workspace settings were not checked.

## Proposed solution (Gemini; unvalidated)

A single-source-of-truth preflight check: before compiling or launching, verify that the open project path matches the agent's write target, and show a hard warning on mismatch.

## Implementation category

CLI or preflight tool (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `24:26`–`25:50` against source. Check whether the editor exposes the open-project path in a way a preflight could read. Confirm the `#6` relationship before linking it to this problem.
- **Results:** Not performed.

## Unresolved questions

- Did the agent have a stated workspace setting, and was it known to the user?
- Is the `#6` recurrence the same problem as the `Desktop` / `Documents` split?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1004). No footage or product verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-1003`, citing `#12: 35:00` alongside carried-forward `#6`/`#10` references.
- **`#12: 35:00` is not supported by any Video 12 observation**: OBS-1202 ends at `34:55`, and the report declares `35:01`–`39:16` transcript-only. `35:00` is exactly the boundary of the visual window `33:32`–`35:00`, which suggests a window edge was read as a finding (desk review T-9).
- No new attribution is made from this citation. The `#6: 32:46` relation noted in this record remains unconfirmed.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-012 report-only reference (2026-12-19)

[OBS-1605 at 00:29:55–00:31:35; character version regression is related to workspace path preflight, not established as the same problem.](../../streams/STREAM-012-video-16/opportunities.md) This is an unverified source claim or related mapping; it does not change this record’s status.
