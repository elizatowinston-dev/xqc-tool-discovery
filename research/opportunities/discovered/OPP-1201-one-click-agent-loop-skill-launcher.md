# OPP-1201 — One-click agent loop & skill launcher

- **Opportunity ID:** OPP-1201 (source-assigned; preserved)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`; supplementary Video 11 window `45:16`–`48:53` (already held by [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md))
- **Supporting observations:** OBS-1201 (Video 12); the report's Video 11 addendum bullet at `45:33` (no observation ID)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** CONFIRMED (report-only; not verified)
- **Initial impact estimate (Gemini):** High
- **Initial complexity estimate (Gemini):** Low–Medium
- **Frequency (Gemini):** Repeated (`#11`, `#12`). In this stream: one conversation at `00:35`–`01:25`, one visual run at `02:13`–`03:53`, and one on-screen repository read at `45:33` (Video 11).
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-01](OPP-01-roblox-studio-mcp-onboarding.md) (one-click setup onboarding; adjacent, not merged), [OPP-1106](OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) (installing third-party skills safely; not merged), [OPP-802](OPP-802-headless-cli-usage-visibility.md) (agent-run visibility; weak relation), [OPP-1205](OPP-1205-learn-from-correction-game-bible-compiler.md) (same session, different problem).

## Problem description

The report describes a workflow it calls a "gauntlet loop": builders and critics are paired, compared blind against a reference, and repeated until a quality bar is met. Lauren recommends it and xQc repeatedly asks how to use it — `"how do I plug that in? How do I type that into context?"` (`00:55`–`01:15`). At `02:13`–`03:53`, Codex is reported to run `gauntlet loop against resident evil 7` with two reviewer rounds and a pass result. At `45:33` in the Video 11 window, a GitHub repository page for `/gauntlet-loop` is reported on screen.

The report's problem statement is that reusable agent workflows of this kind are distributed as "raw GitHub folders/prompts" with "zero one-click installation, onboarding, or visual quality-bar loop tracker for non-developers".

What the footage is reported to show: a practitioner recommending a workflow and a user not knowing how to invoke it. What it does not show: that the same barrier affects a broader population, or that a catalogue-and-runner product is the remedy.

## Person affected

Non-technical creators using agentic coding tools. In evidence: one streamer, plus two experienced guests giving advice. No broader user sample.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `00:35`–`01:25`; quote `00:55`–`01:15` | Lauren describes the loop; xQc asks how to plug it in | Audio (outside any visual window) | [OBS-1201](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1201) |
| STREAM-009 · Video 12 | `02:13`–`03:53` | Codex runs `gauntlet loop against resident evil 7`; reviewer log text quoted | Visual, 0.06 fps (roughly 6 sampled frames) | [OBS-1201](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1201) |
| STREAM-009 · Video 12 | `06:50`–`07:20` | Continued discussion of the loop | Audio (outside any visual window) | [OBS-1201](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1201) |
| STREAM-009 · Video 11 (addendum) | `45:33` | GitHub repository `/gauntlet-loop` on screen | Visual, 0.06 fps (window `45:16`–`48:53`, no observation ID) | [Findings, Video 11 table](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#video-11--zee-bwv6lh4-supplementary-visual-claims-no-observation-ids-in-the-report) |
| STREAM-009 · Part 3 | `#11: 45:33` | Carried into the report's consolidated row | Report claim only | [Opportunity mapping](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/opportunities.md) |

## Frequency

Gemini: Repeated (`#11`, `#12`). The `#11` instance is a single on-screen repository read; the `#12` instances are one conversation and one reported run inside one session. Two videos, one creator, one session each.

## Impact

Gemini estimates High. The observed consequence is a user who cannot act on advice he has just been given. Token or time waste is asserted in the report but not measured; no failed run is shown.

## Complexity

Gemini estimates Low–Medium. A catalogue plus runner is not a small build if it must execute third-party prompts safely, but the report's own scope (a gallery of templates and a parameter form) is modest. Feasibility, distribution licences, and agent-vendor portability are unassessed.

## Existing alternatives (investigated at repository-metadata level only)

- **`robonuggets/gauntlet-loop`** is a public repository whose description matches the report's quote verbatim; it is licensed **CC-BY-4.0**, not MIT as the report states, and its root contains `.claude`, `LICENSE`, `README.md`, and `assets` with no installer ([GitHub API](https://api.github.com/repos/robonuggets/gauntlet-loop), checked 2026-12-19).
- Public forks ship an installer and document per-agent skill paths, for example `install.sh` into `~/.claude/skills/gauntlet-loop` ([fork](https://github.com/duolahypercho/gauntlet-loop)) and a copy-based install with a Codex path ([fork](https://github.com/jovd83/gauntlet-loop)).
- This narrows the report's "zero one-click installation" claim: upstream has no installer, but the ecosystem already produces one-command installs, and at least four public variants exist.
- A catalogue product would need to handle CC-BY-4.0 attribution for redistribution. Not analysed.
- No other product was checked. Absence of a UI catalogue is **not** established.

## Proposed solution (Gemini; unvalidated)

A GUI / hosting catalogue with structured builder-vs-critic loop templates (`Gauntlet Loop`-style) and sliders for maximum rounds, pass criteria, and blind image comparison.

## Implementation category

Web application (catalogue) or desktop application (runner), per the report. Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

The stated confusion is plausible and directly evidenced by one quote; the "non-developers cannot install skills" generalisation is not. The proposal bundles two different problems — discovery/onboarding of third-party skills, and visibility of loop progress — which the report combines in one ID. Licensing and sandboxing are unaddressed in the proposal despite the report's own OPP-1106 concern about blindly ingesting third-party skill content.

## Unresolved questions and validation requirements

- Re-check `00:35`–`01:25` and `02:13`–`03:53` at source; confirm whether the quoted loop description is speech or on-screen repository text.
- Establish whether the `45:33` repository is `robonuggets/gauntlet-loop` or a different owner; the report's `robinmaggots` string does not resolve.
- Check licences of any skills a catalogue would list or redistribute.
- Determine whether the problem is discovery, installation, invocation, or progress visibility — the record assumes all four.
- Survey whether existing agent vendors' skill marketplaces already solve onboarding (not investigated).
- Do not treat this record as demand evidence until at least one non-stream user is observed hitting the same barrier.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1201); report-only evidence, no footage or product verification. |

## STREAM-010 mapping note — no new evidence asserted (added 2026-12-19)

- **Source:** [STREAM-010](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/README.md), Part 3's composite `OPP-1201 + OPP-1205` row cites `#13: 01:22:00`. OBS-1309 at that time concerns model-version galleries, not loop/skill installation.
- The conflicting reference is preserved in the [STREAM-010 mapping](../../streams/STREAM-010-xqc-vibe-coding-13-and-14/opportunities.md) and related to [OP-007](OP-007-model-version-gallery-and-rollback.md). It is **not** appended as corroborating evidence for this record.
- **Status:** unchanged (DISCOVERED / UNVALIDATED).
