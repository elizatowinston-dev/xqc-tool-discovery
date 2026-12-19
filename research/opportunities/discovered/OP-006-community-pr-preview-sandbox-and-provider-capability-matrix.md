# OP-006 — Community PR preview sandbox & provider capability matrix

- **Opportunity ID:** OP-006 (repository-assigned; the report gives this observation no Part 3 source ID)
- **Source stream:** [STREAM-009](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/README.md) — Video 12 `C3nuKQN_JUE`
- **Supporting observations:** OBS-1209 (Video 12)
- **Lifecycle status:** DISCOVERED
- **Validation status:** UNVALIDATED
- **Evidence classification (Gemini):** INFERRED (report-only; not verified)
- **Initial impact estimate (Gemini):** Medium
- **Initial complexity estimate (Gemini):** Medium
- **Frequency (Gemini):** Occasional. In this stream: `28:05`–`28:35`, `32:30`–`33:15`, plus prose interval `35:15`–`36:55` that is absent from the observation's timestamp line.
- **Created (UTC):** 2026-12-19
- **Last updated (UTC):** 2026-12-19
- **Related opportunities:** [OPP-602](OPP-602-scoped-agent-permission-policies.md) (scoped permissions; adjacent), [OPP-1106](OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) (untrusted input scanning; adjacent), [OPP-601](OPP-601-local-resource-governor.md) (local vs cloud resource expectations; adjacent), [OPP-1004](OPP-1004-ue5-live-coding-crash-recovery-wrapper.md) (build-environment preflight; weak relation). None merged.
- **ID note:** this is a repository-assigned ID, consistent with the convention used for STREAM-005's `OP-001`, STREAM-006's `OP-002`/`OP-003`, and STREAM-008's `OP-004`/`OP-005`. No `OPP-1207` was invented.

## Problem description

At `28:05`–`28:35` the report records Thariq suggesting the game be open-sourced so viewers can open pull requests; at `32:30`–`33:15` xQc worries that with streaming "everything will go wrong". The observation's prose also cites `35:15`–`36:55`, where Thariq is reported to note that cloud coding VMs lack GPUs for Unreal Engine work.

The report combines two problems in one solution line: a safe preview gate for viewer-submitted code and assets, and a capability matrix showing which AI coding environments can run GPU-bound engines. Neither is demonstrated: no viewer submission is merged, and no cloud-VM limitation is tested on screen. The report classifies the block `INFERRED`, which is appropriate.

## Person affected

Live-coding streamers who accept audience contributions, and developers choosing between local and cloud agent environments. Observed: one streamer and one practitioner discussing a hypothetical.

## Evidence (report-only)

| Source stream | Timestamp (elapsed) | Context | Evidence type | Link |
|---|---|---|---|---|
| STREAM-009 · Video 12 | `28:05`–`28:35` | Suggestion to open-source the project for viewer PRs | Audio (outside any visual window) | [OBS-1209](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1209) |
| STREAM-009 · Video 12 | `32:30`–`33:15` | xQc's concern about live suggestions going wrong | Audio (outside any visual window) | [OBS-1209](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1209) |
| STREAM-009 · Video 12 | `35:15`–`36:55` (prose only) | Claim that cloud coding VMs lack GPUs for Unreal | Audio; **not listed in the observation's timestamp line** and not in any visual window | [OBS-1209](../../streams/STREAM-009-unreal-engine-5-vibe-coding-12-and-11-addendum/findings.md#obs-1209) |

## Frequency

Gemini: Occasional. One discussion; no incident.

## Impact

Gemini estimates Medium. The consequence is hypothetical: no malicious or broken contribution occurred, and no user was blocked by a cloud-GPU limitation in this video.

## Complexity

Gemini estimates Medium. A sandboxed preview gate for arbitrary code and asset submissions is much harder in practice — build isolation, engine licensing, asset scanning, and compute cost all apply. The report does not discuss them.

## Existing alternatives (not investigated)

- CI systems with preview environments are common for web projects; Unreal asset PR previews are a different problem and were **not** investigated.
- Provider documentation on GPU availability in cloud coding environments was **not** checked.
- No claim is made that no solution exists.

## Proposed solution (Gemini; unvalidated)

An automated PR safety and asset preview sandbox, plus an updated provider capability reference.

## Implementation category

TBD. The two halves would be different categories (sandbox service/CI integration; reference data). Implementation would belong in a separate repository, and none is approved.

## Preliminary assessment

Two unrelated, unobserved problems bundled into one INFERRED record — the weakest grounding in the register for this stream, and a candidate for splitting or rejection at review. The one assertion with real potential value is the GPU-capability gap, which is verifiable from provider documentation and does not depend on stream footage at all.

## Unresolved questions and validation requirements

- Re-check `28:05`–`28:35`, `32:30`–`33:15`, and the prose-only `35:15`–`36:55`.
- Verify the cloud-VM GPU claim against provider documentation rather than the stream.
- Decide whether to split the record: PR preview sandbox (product) vs. capability matrix (reference/checklist).
- Establish whether anyone was actually harmed or blocked; without that, the problem is a hypothesis.
- Check whether OPP-602 or OPP-1106 already covers the safety half.

## Decision history

| Date (UTC) | Status / decision | Basis |
|---|---|---|
| 2026-12-19 | DISCOVERED / UNVALIDATED | Imported from the STREAM-009 report (OBS-1209, INFERRED). Repository-assigned ID because the report supplies no Part 3 source ID. Combined problem flagged for split decision, not split here. |
