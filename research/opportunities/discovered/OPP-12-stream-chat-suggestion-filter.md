# OPP-12 — Stream chat technical-suggestion filtering

- **Opportunity ID:** OPP-12 (source-assigned ID; preserved)
- **Original observation:** OBS-12
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** INFERRED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** Repeated
- **Initial impact (Gemini estimate):** Low
- **Initial complexity (Gemini estimate):** Medium

## Problem

The report describes conflicting viewer suggestions and xQc responding to chat. That may show noisy or inconsistent advice in this stream if the transcript is accurate. It does not show that a streamer/moderator wants automated technical-tip clustering, that such a tool would outperform ordinary moderation, or that the suggestions were trolling.

## Intended users (Gemini proposal)

Streamers and stream moderators.

## Evidence timestamps and source

- **Part 2 observation:** `00:08:15`, `00:54:00`, `01:09:10`–`01:10:30` (visual + audio, per Gemini); example reactions at `12:55`–`13:15`, `18:00`–`19:40`, `54:48`–`55:02`.
- **Part 3 register:** `12:55`, `18:00`–`19:40`, `54:48`.
- **Evidence status:** Part 2 and Part 3 timestamp lists differ. The late span overlaps a reported visual window; earlier comments are reported as transcript/chat. No source was independently inspected.

## Proposed solution (Gemini; not validated)

Lightweight chat tool that clusters technical tips, flags contradictory advice, and surfaces high-signal suggestions in a moderator panel.

## Existing solutions investigated

No review of stream chat moderation, clipping, Q&A, or suggestion-aggregation tools was completed. The claim of a missing product is not supported by this single report. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Were suggestions truly contradictory or simply different opinions about a changing task?
- Did the streamer or moderator identify chat as a problem and request filtering?
- What existing moderation, chat, Q&A, and summarization tools already serve streamers?
- How would technical correctness be assessed without amplifying misinformation or hiding useful dissent?
- Are latency, privacy, platform APIs, and moderation responsibilities acceptable to likely users?

## Decision history

| Date (UTC) | Status or decision | Rationale and evidence references |
|---|---|---|
| 2026-12-18 | DISCOVERED | Imported from the supplied report; no independent validation or approval. |

## STREAM-008 cross-reference (added 2026-12-19)

- Possible relationship: [OP-005](OP-005-viewer-suggestion-intake-triage.md) (viewer suggestion intake and triage into specs, from [STREAM-008 OBS-1007](../../streams/STREAM-008-unreal-engine-5-vibe-coding-10-and-11/findings.md#obs-1007)). OP-005 concerns structuring suggestions into specifications; this record concerns filtering conflicting advice. Overlap possible; neither record is merged, and no status change is made.
