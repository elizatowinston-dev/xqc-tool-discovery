# Opportunities linked from STREAM-008

Source IDs, labels, estimates and timestamps are retained as reported. "Related" means cross-reference only; no records were merged. Every new record is `DISCOVERED / UNVALIDATED`. The "as supplied" column reproduces the report's Part 3 and Part 2 references, including earlier-stream (`#1`–`#9`) citations that are not STREAM-008 evidence.

## Report Part 3 rows attributed to STREAM-008

| Opportunity ID | Report observations | Evidence timestamps (as supplied) | Handling |
|---|---|---|---|
| OPP-1001 | OBS-1002 | `#10: 14:35–17:20` | New record. Report combines three UX problems (status ambiguity, context composition, restart requirement); not split. |
| OPP-1002 | OBS-1003; OBS-1102 | `#10: 13:40, 20:10–21:20`; `#11: 21:55, 24:20` | New record. Report combines a hierarchy UI and a work-stealing queue. OBS-1102 is also proposed as an extension of OPP-701 in Part 2; see [analysis-review.md](analysis-review.md). |
| OPP-1003 | OBS-1004 | `#10: 24:26–25:50`; report also cites `#6: 32:46` | New record. The `#6` reference is a carry-forward to a different approved-folder path issue recorded under existing [OPP-06](../../opportunities/discovered/OPP-06-approved-upload-folders.md). |
| OPP-1004 | OBS-1006 | `#10: 29:05, 39:02–40:14` | New record. Report combines Live Coding crashes, import prompts, and crash-log capture. |
| OPP-1005 | OBS-1001 | `#10: 02:30–02:42` | New record. Possible overlap with [OPP-204](../../opportunities/discovered/OPP-204-game-economy-wave-balance.md) (STREAM-002). Not merged. |
| OPP-1101 | OBS-1101 | `#11: 15:25–16:52` | New record. Distinct from OPP-1003 (workspace path) although the report groups them as one solution in Part 4. |
| OPP-1103 | OBS-1104 | `#11: 33:20, 43:00–43:20, 46:08, 48:50` | New record. Report combines three sub-problems (Epic sign-in, animated skin, skin-tone mismatch). |
| OPP-1104 | OBS-1105 | `#11: 27:20, 35:25, 37:21, 50:25` | New record. Report bundles a style extractor, a prompt compiler, and an asset-search step. |
| OPP-1105 | OBS-1106 | `#11: 37:40, 47:05–47:40` | New record. Possible overlap with OPP-08 and OPP-404 (context and handoff). |
| OPP-1106 | OBS-1108 | `#6: 31:35`; `#11: 45:25, 50:25–51:20` | New record. The `#6: 31:35` reference matches the time range in [OPP-602](../../opportunities/discovered/OPP-602-scoped-agent-permission-policies.md) (a different aspect of chat-driven permission changes). |
| OPP-02 | OBS-1009 | `#10: 14:35, 24:26`; `#11: 33:07` | Existing record; report-only evidence added. `#11: 33:07` has no Part 2 observation. |
| OPP-901 | OBS-1005 | `#10: 28:03`; `#11: 32:55` | Existing record; report-only evidence added. Report proposes a "Virtual Studio Floor" upgrade. `#11: 32:55` has no Part 2 observation. |
| OPP-702 + OPP-1102 | OBS-1103 | `#11: 33:20–34:00` | Existing OPP-702 record; report-only evidence added. OPP-1102 is mapped here (no standalone record). |
| OPP-804 + OPP-604 | OBS-1008 | `#10: 37:20` | Existing OPP-804 record; report-only evidence added and flagged as a possible distinct problem (terminology mapping vs. speech-to-text errors). OPP-604 is read through the repository mapping to [OP-001](../../opportunities/discovered/OP-001-cross-session-prompt-aliases.md). |

## Observations without a Part 3 source ID

| Observation | Report timestamps | Handling |
|---|---|---|
| OBS-1007 (viewer "heckler alert" intake) | `34:20`–`34:50` | Repository-assigned [OP-005](../../opportunities/discovered/OP-005-viewer-suggestion-intake-triage.md). Related [OPP-12](../../opportunities/discovered/OPP-12-stream-chat-suggestion-filter.md); not merged. |
| OBS-1107 (post-playtest audio and pause-state checks) | `41:40` | Repository-assigned [OP-004](../../opportunities/discovered/OP-004-post-playtest-audio-state-qa-checklist.md). |

## Series carry-forwards (not STREAM-008 evidence)

The report's Part 3 also lists rows whose cited timestamps belong to earlier videos only. These are **not** attributed to STREAM-008: `OPP-601` (`#4`–`#9`), `OPP-701` (`#7`–`#9`), `OPP-904` + `OPP-06` (`#1`, `#2`, `#6`, `#9`), `OPP-801`, `OPP-802`, `OPP-803` (`#8`), `OPP-902`, `OPP-903` (`#9`), and `OPP-703` (`#7`).

## Report-internal source-ID notes

- `OPP-1102` appears in OBS-1103 and in a Part 3 composite, but has no Part 2 definition of its own. It is mapped to [OPP-702](../../opportunities/discovered/OPP-702-streamer-privacy-curtain.md).
- `OPP-604` is referenced by OBS-1008 and OBS-1107 without a definition in this report. The repository maps it to `OP-001` (STREAM-006).
- `OPP-1101` and `OPP-1003` are presented as one solution in Part 4, item 3, but remain separate records in Part 3.
