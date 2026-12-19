# OPP-702 — Streamer privacy curtain for sensitive windows

- **Opportunity ID:** OPP-702 (source-assigned ID; preserved)
- **Source opportunity row:** STREAM-006 Part 3
- **Original observation:** OBS-703
- **Source stream:** [STREAM-006 metadata](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED (OBS-703 and Part 3); report-only.
- **Validation status:** UNVALIDATED
- **Created / last updated (UTC):** 2026-12-18
- **Frequency (Gemini estimate):** Occasional; one reported setup episode, not a measured rate.
- **Initial impact (Gemini estimate):** Medium
- **Initial complexity (Gemini estimate):** Medium
- **Related or potentially related opportunity IDs:** OPP-501 (reported developer-tool setup/routing issue) is adjacent context only; no existing privacy/auto-blur record is identified, and no merge is implied.

## Problem description

The report says xQc remarked that an email was visible in chat while logging into the Codex desktop app during a livestream. If accurate, this is a reported concern about personal information becoming visible while configuring a developer tool. The attached report does not reproduce the email address, show a verified screen capture, establish how long it was visible, or demonstrate exposure of API keys, billing data, or other credentials. Generalization to streamers routinely exposing sensitive information is Gemini's hypothesis, not validated demand.

## Person affected

xQc in the reported episode. Streamers, live-coding creators, educators, and pair-programmers are Gemini's proposed broader users; none were interviewed.

## Evidence

| Source stream ID | Timestamp (elapsed, as supplied) | Reported evidence / context | Evidence type or uncertainty | Source link |
|---|---|---|---|---|
| STREAM-006 | OBS-703: `19:20`–`19:30` (audio); Part 3 OPP-702: `#7:19:20`–`19:30` | Report quotes a remark that an email was visible while xQc logged in to the OpenAI Codex Windows app. | Audio/transcript claim per Gemini. The interval is within the claimed `19:17`–`21:25` visual window, but the report supplies no value or independently verified screenshot. No personal email or credential is copied into this record. | [Report-only findings](../../streams/STREAM-006-roblox-vibe-coding-6-and-7/findings.md) |

## Frequency

Gemini labels the event `Occasional`; this report describes one login/setup episode. It supplies no count of exposures or independent streamer sample.

## Impact

Gemini estimates Medium. Exposure could be undesirable, but the report does not establish the content, audience reach, duration, actual disclosure, or resulting harm.

## Complexity

Gemini estimates Medium. Window detection and region blurring would need reliable application identification, correct masking, low false negatives, preview/override controls, and compatibility with OBS and multi-monitor layouts. No prototype or usability test was performed.

## Existing solutions investigated

Not investigated for STREAM-006. No OBS filters, scene transitions, window-capture policies, privacy overlays, or credential-redaction tools were examined.

## Proposed solution (Gemini; not validated)

A streamer privacy curtain / OBS overlay that can be triggered by a hotkey or window rule to obscure sensitive login, billing, settings, or `.env` windows. Automatic sensitive-region detection is a hypothesis and must not be assumed reliable from this report.

## Implementation category

OBS plugin / desktop utility (Gemini proposal); no application or implementation was created or approved.

## Validation notes

- **Plan / checks:** Verify the source moment without retaining unnecessary personal data; determine exactly what was visible and for how long; compare existing OBS masking workflows; test detection accuracy, false negatives, manual control, and multi-monitor behavior; interview streamers before generalizing.
- **Results:** No video, transcript, screen capture, actual disclosure, OBS setup, or existing privacy tool was independently reviewed.

## Outstanding research questions

- What information, if any, was visible to the live audience, and did the remark refer to the video, stream chat, or another display?
- Could a manual scene switch or window-capture workflow address the reported concern more reliably than automatic blur?
- Which sensitive windows/regions can be detected without collecting credentials or exposing user data?
- What false-positive and false-negative rates are acceptable for live use?
- Is the issue recurring for other streamers, and what existing OBS controls already suffice?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED; UNVALIDATED | Preserved source ID OPP-702 and Gemini's CONFIRMED / Medium / Medium labels. The claimed email exposure, extent of disclosure, and broader user need have not been independently verified. |

## STREAM-008 report-only evidence (added 2026-12-19)

- **Source:** [STREAM-008](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/README.md), report Part 2 OBS-1103 (Video 11 `22:55`–`23:50`, `32:40`–`34:00`). Chat posts `LEAKED` / `SENSITIVE INFO` at `33:32`–`33:57` during an ElevenLabs OAuth flow. The report says whether any sensitive value was visible is **unknown** (Part 5, Q2).
- **Part 3 composite:** `OPP-702` + `OPP-1102`. OPP-1102 has no standalone definition and is mapped here; no separate record is created.
- **Report-to-report check:** `#7: 19:20` matches the existing STREAM-006 record. Report claims only.
- **Status:** unchanged (DISCOVERED / UNVALIDATED). Report-only.
