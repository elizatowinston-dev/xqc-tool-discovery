# OPP-704 — Roblox mobile-first UI standards pack

- **Opportunity ID:** OPP-704 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observation:** OBS-706
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED (OBS-706 and Part 3); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** `Repeated` across `#4` and `#7`; this attachment gives detail for `#7` only and no `#4` timestamp or source evidence. Same-creator recurrence is unverified and not market validation.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Low
- **Related or potentially related opportunity IDs:** OPP-402 (UI zone/state visibility matrix), OPP-09 (scene quality checks), and OP-001 (portable prompt/command aliases). UI interaction conventions and reusable rule packaging are adjacent, distinct concerns; no merge is assumed.

## Problem description

The report says xQc asked for common Roblox UI conventions, including a single `E` interaction and familiar fonts, colors, and sizes, rather than awkward buttons placed on the ground. If accurate, this records a design preference and a request for more platform-conventional, mobile-friendly interactions. It does not show the UI, test device, accessibility outcome, user feedback, or that AI-generated UI generally violates Roblox conventions. The Part 3 frequency reference to `#4` is not substantiated by details in this attachment.

## Person affected

xQc in the reported game-design conversation. “Roblox developers” are Gemini's proposed broader users; no other developers or players were consulted.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-706: `13:10`–`14:35`, `22:00`–`22:25` (audio); Part 3 OPP-704: `#7:13:10`–`14:35` | Report quotes a request to use a single `E` interaction and common Roblox fonts, colors, and sizes instead of ground-placed buttons. | Audio/transcript claims per Gemini. Both intervals are transcript-only under the listed visual windows. The report provides no UI screenshot or mobile-device interaction test for these events. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels the request `Repeated` and Part 3 cites `#4` and `#7`. Only the Video 7 observation is described in this report; no `#4` timestamp, detail, or comparability check is supplied. Do not treat the cross-video label as a verified recurrence count.

## Impact

Gemini estimates Medium. Nonstandard or awkward interactions may affect usability, but no usability test, mobile-device observation, player complaint, accessibility assessment, or gameplay outcome is documented.

## Complexity

Gemini estimates Low. A reusable set of ProximityPrompt/layout/type/color examples may be modest, but defining platform conventions, safe-area behavior, thumb reach, device scaling, and exceptions requires product and accessibility research. No implementation or integration was evaluated.

## Existing solutions investigated

Not investigated for STREAM-006. No Roblox UI guidelines, Studio templates, ProximityPrompt documentation, design systems, plugin marketplace, or mobile-device tests were examined.

## Proposed solution (Gemini; not validated)

A Roblox Mobile-First UI Design System / AI skill with `ProximityPrompt` patterns, single-button interactions, safe-area and thumb-zone constraints, and typography/color tokens. This is a proposal, not an approved skill or implementation specification.

## Implementation category

Design system / workflow / template or AI skill (Gemini proposal); no skill or implementation was created or approved.

## Validation notes

- **Plan / checks:** Inspect the source and UI; identify device(s), game context, and desired interaction; review current Roblox accessibility/platform guidance; test existing ProximityPrompt and safe-area behaviors on supported mobile sizes; gather player feedback; check the earlier `#4` claim before treating frequency as repeated.
- **Results:** No video, transcript, UI, device, platform guidance, skill, or user test was independently reviewed.

## Outstanding research questions

- What specific UI was awkward, and was it visible or tested on mobile?
- Which Roblox interaction patterns and current platform guidelines apply to this game?
- Does one-button interaction fit all objects and accessibility needs?
- Which typography, color, and safe-area choices are measurable conventions rather than preference?
- What prior `#4` evidence supports the Part 3 frequency reference?
- How does this differ from OPP-402's UI-state visibility rules and OP-001's reusable command aliases?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-704 and Gemini's CONFIRMED / Medium / Low labels. The request and usability need are report-only; the `#4` recurrence claim and broader demand are unresolved. |
