# OPP-602 — Scoped permissions for desktop and coding agents

- **Opportunity ID:** OPP-602 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observation:** OBS-607
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED (OBS-607 and Part 3); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Repeated; the attachment gives one reported permission-choice episode with several remarks, not an independent user/session count.
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-06 (Roblox approved upload-folder configuration), OPP-501 (reported MCP/Computer Use routing mismatch), OPP-03 (Windows environment preflight), and OPP-01 (MCP onboarding). These concern related setup/security surfaces, not the same proposed capability policy; no merge is assumed.

## Problem description

The report says chat suggested switching from an `Auto mode` to `bypass all permissions`, while xQc expressed concern about agents reaching payment, filesystem, or other sensitive actions. If accurate, this is a user's stated uncertainty about the scope and consequences of a permission choice. It does not demonstrate that a specific agent could access a card, incur a charge, delete files, change OS settings, or that the exact client offered only two modes. The report's proposed capability sandbox is a hypothesis, not evidence that current policy controls are absent.

## Person affected

xQc in the reported episode. “Creators, vibe coders, dev teams” are Gemini's proposed audience; no wider user sample was assessed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-607: `25:15`–`26:45`, `31:30`–`32:15`, `33:35`–`34:15` (visual + audio per report); Part 3 OPP-602: `#6:31:35`–`33:55` | Chat reportedly urged full permission bypass; the report quotes concerns about internet/card access and spoken prompts causing unauthorized spending. | First Part 2 interval extends beyond the `25:12`–`26:15` visual window; `31:30`–`32:15` and `33:35`–`34:10` overlap the `31:06`–`34:10` window, while `34:11`–`34:15` does not. Part 3 gives a different, continuous range. No policy UI, permission state, or action was independently checked. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels the concern `Repeated`, but the detailed report supplies one episode and several quoted concerns, not a count of separate permission prompts or users. The Part 3 timestamp `31:35`–`33:55` does not match the Part 2 interval grouping exactly; both are retained in the stream mapping.

## Impact

Gemini estimates High. The concern is about possible misuse of broad agent permissions; no harmful action or financial loss is reported as having occurred. Impact and likelihood remain unmeasured.

## Complexity

Gemini estimates Medium. Scoped policies would depend on the agent, MCP, OS, and application permission surfaces, policy enforcement boundaries, and safe handling of network/billing/file operations. None were inspected or tested.

## Existing solutions investigated

Not investigated for STREAM-006. No current client permission modes, OS sandbox, MCP capability model, policy file, or security product was examined. The prior OPP-06 record concerns approved upload directories, not general agent permissions.

## Proposed solution (Gemini; not validated)

Scoped permission policy templates (example name `allow-gamedev-safe.json`) granting only specified Studio/workspace and Blender-export capabilities while blocking destructive shell, payment/network, email/browser, filesystem-delete, or OS-settings actions. The exact allow/block list and enforcement mechanism require threat modeling and implementation-specific testing.

## Implementation category

Security policy / local agent tooling (Gemini proposal); no implementation was created or approved.

## Validation notes

- **Plan / checks:** Identify the exact agent/client and permission state; determine which tools and actions were available; verify whether a scoped policy mechanism exists; review threat models and bypass paths; test policy enforcement in a sandbox before considering user-facing templates.
- **Results:** No source video, transcript, application setting, MCP policy, payment capability, file access, or security boundary was independently checked.

## Outstanding research questions

- What did `Auto mode` and `bypass all permissions` mean in the exact client/version?
- Which tools could reach the internet, payment pages, credentials, filesystem, or OS settings?
- Was xQc considering a specific action or reacting to chat advice only?
- Can proposed allowlists be enforced reliably across tool calls and child processes?
- How should users review, revoke, and understand a scoped grant, and what current alternatives exist?
- How does this differ from folder-specific approvals in OPP-06 and the runtime routing issue in OPP-501?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-602 and Gemini's CONFIRMED / High / Medium labels. The expressed fear is report-only; no unsafe action, actual permission boundary, or product gap was checked. |

## STREAM-008 cross-reference (added 2026-12-19)

- Related: [OPP-1106](OPP-1106-untrusted-prompt-skill-sandbox-scanner.md) (pasting unverified prompts into privileged agents; [STREAM-008 OBS-1108](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1108)). The Part 3 timestamp `#6: 31:35` cited for OPP-1106 is recorded in this record's range; the two problems are distinct and are not merged.
