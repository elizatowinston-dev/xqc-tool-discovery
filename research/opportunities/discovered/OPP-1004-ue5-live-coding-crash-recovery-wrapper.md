# OPP-1004 — UE5 build, auto-import & crash-recovery wrapper

- **Opportunity ID:** OPP-1004 (source-assigned; preserved)
- **Source stream:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md)
- **Supporting observations:** OBS-1006 (Video 10)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** OBSERVED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Repeated. In this stream: `#10` `29:05`, `39:02`–`40:14`.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** None close. Possibly related to [OPP-303](OPP-303-playtest-and-multiplayer-smoke-tests.md) (playtest automation) and [OPP-202](OPP-202-playtest-safe-ai-edits.md) (playtest-safe edits); not assumed equivalent.

## Problem description

The report says that during a UE5 build the editor closed silently (`29:05`). It also says a `4 changes to source content files have been detected. Would you like to import them?` prompt appeared at `39:02`, `40:00`, and `40:14`. It says the user expected the import to happen automatically. Finally, after a Live Coding C++ patch, the editor showed `An Unreal process has crashed: UE-GOTY` at `39:17`.

The report bundles three problems: Live Coding crashes, manual import prompts, and crash-log capture. The desk review keeps them together because the report defines one ID.

## Person affected

UE5 developers using Live Coding and automated pipelines. Only the reporting user is observed.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-008 · Video 10 | `29:00`–`29:20` | Silent editor close during build | Labelled visual; outside the report's visual windows | [OBS-1006](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1006) |
| STREAM-008 · Video 10 | `39:02`–`41:11` | Import prompt, Live Coding patch, `UE-GOTY` crash dialog | Visual (0.07 fps) + audio | [OBS-1006](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1006) |

## Frequency

Gemini: Repeated. One session in this stream. The crash cause is not established.

## Impact

Gemini estimates High. Consequence described: automated pipelines stall, and the agent loop loses crash context. Not measured.

## Complexity

Gemini estimates Medium. Dependencies: UE build tooling and editor log access.

## Existing alternatives investigated

- Community and tutorial guidance: Live Coding does not reliably patch UPROPERTY, UFUNCTION, struct, or class-layout changes, and the recommended workflow is to close the editor and build from the IDE ([Bugnet](https://bugnet.io/blog/how-to-fix-unable-to-build-while-live-coding-is-active-in-unreal); [Unreal Community Wiki](https://unrealcommunity.wiki/live-compiling-in-unreal-projects-tp14jcgs); [Algosyntax](https://store.algosyntax.com/tutorials/unreal-engine/ue5-unable-to-build-while-live-coding-is-active/)). These are secondary sources, not Epic documentation.
- The report's proposed wrapper, the auto-import behaviour, and crash-log capture were **not evaluated**.

## Proposed solution (Gemini; unvalidated)

A CLI wrapper that detects header, struct, or settings diffs requiring a full UBT build (rather than Live Coding), triggers a headless asset reimport, and captures crash logs into the agent loop.

## Implementation category

CLI or tool (proposal only). Implementation would belong in a separate repository, and none is approved.

## Validation notes

- **Plan / checks:** Recheck `29:00`–`29:20` and `39:02`–`41:11`. Check Epic's current Live Coding documentation for the project's engine version. Locate the `Saved/Crashes` logs for a reproduction before accepting any cause.
- **Results:** Not performed.

## Unresolved questions

- What was the crash cause? The report's `.log` and callstack were not visible (report Part 5, Q3).
- Does the `4 changes` prompt appear for every asset change, or only for some?
- Is the silent close at `29:05` the same failure as the crash at `39:17`?

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from STREAM-008 report (OBS-1006). No footage or crash-log verification. |

## STREAM-009 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md), report Part 3 row `OPP-1004`, citing `#11: 48:03` (inside this report's new Video 11 window `45:16`–`48:53`, 0.06 fps) plus the carried-forward `#10: 39:02`–`40:14`.
- At `48:03` the report describes a UE5 `Missing Project Settings!` toast naming `r.Substrate` and `r.MegaLights` with `Enable Missing` / `Dismiss` actions. This extends the record's scope from crashes and import prompts to a **project-settings preflight**.
- Desk-review external context (secondary, not verification): `r.MegaLights` is a real console-variable family — experimental in UE 5.5, beta in 5.7, production-ready in UE 5.8 (June 2026), enabled via Project Settings → Rendering → Direct Lighting — so a preflight prompt of this form is plausible. `r.Substrate` was not checked. The report's own Part 5, Q4 asks for the full flag list to be verified against UE 5.9 documentation.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).

## STREAM-010 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), OBS-1306 at `50:50`–`55:00`; a Windows Defender Firewall popup is reported at `51:15` for `Macrodata Refinement / Sift Studios`.
- Part 2 proposes a local **Dev-Firewall / Launch Preflight** check inside this record. This is a related launch-preflight lead, not evidence of a UE5 crash, import failure, or a shared cause with the reset issue in [OPP-1203](OPP-1203-f5-live-physics-gameplay-tuner.md).
- **Related record:** [OPP-03](OPP-03-windows-agent-preflight.md) (Windows preflight context only).
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only; no Windows, UE5, or footage testing.
