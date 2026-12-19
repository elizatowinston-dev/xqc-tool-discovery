# Opportunity mapping — STREAM-005

Part 2 contains six observations. Part 3 is a flattened five-video master register with 13 rows and 15 distinct source IDs; it carries prior-video references alongside two new source IDs, `OPP-501` and `OPP-502`. This mapping preserves those IDs without treating each row or grouped ID as a newly supported opportunity. All evidence below is report-only; no source video or transcript was independently checked.

## Part 2 observations → canonical handling

| Part 2 observation | Part 2 timestamp / modality as supplied | Part 3 mapping | Canonical record and handling |
|---|---|---|---|
| `OBS-501` — spoken game-concept brainstorm / scoped GDD proposal | `00:48`–`06:10`, `04:30`–`04:45` (audio) | New `OPP-502`; Part 3 says `#1`, `#2`, `#5:00:48–04:45`. | [New OPP-502](../../opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md), `DISCOVERED` / `UNVALIDATED`; preserve source classification `INFERRED`. Part 3's `#5` range ends earlier than the Part 2 observation; prior-stream details are not supplied here. Related planning topics OPP-04/07/204 remain distinct. |
| `OBS-502` — reported MCP / Computer Use routing mismatch | `13:36`–`14:12` (visual + audio); Part 1 visual window is `13:36`–`14:10` | New `OPP-501` is grouped with existing `OPP-01`/`OPP-06` in Part 3 row `#1`, `#2`, `#5:13:36–14:12`. | [New OPP-501](../../opportunities/discovered/OPP-501-mcp-fallback-preflight.md), `DISCOVERED` / `UNVALIDATED`; preserve `CONFIRMED` as Gemini's label. The `#5` event supports the routing/fallback candidate only; no matching `#5` evidence is supplied for OPP-01 onboarding, OPP-03 Git Bash, or OPP-06 approved upload folders. |
| `OBS-503` — “swarm” re-explanation / portable alias pack | `14:35`–`15:02` (audio); quote at `14:38` | No distinct Part 3 source ID or row. | [Repository-assigned OP-001](../../opportunities/discovered/OP-001-cross-session-prompt-aliases.md), `DISCOVERED` / `UNVALIDATED`. This is not a source-issued `OPP-*` ID: Part 2 gives it a distinct problem and proposed response, and no existing matching record was found. No `OPP-503` is invented. |
| `OBS-504` — model routing, spend displays, and reported failures | `28:36`–`29:15`, `30:22`–`31:15` (visual + audio); Part 1 includes readings at `13:36`, `28:36`, `30:22`, and `31:06` | Existing `OPP-02`, Part 3 `#1`–`#5`; the `#5` row mentions `+$92` in 44 seconds at `30:22`–`31:06`. | Existing [OPP-02](../../opportunities/discovered/OPP-02-ai-session-cost-monitor.md); append report-only evidence. The widget, remaining balance, arithmetic delta, billing, model tiers, and job-resume behavior are not independently verified. Part 3 also says “wrong card,” but OBS-504 supplies no matching #5 wrong-card observation. |
| `OBS-505` — `Untitled Experience` title-bar claim | `13:36`–`31:28` (visual); actual sampling only in three sparse windows | Existing `OPP-05`, Part 3 `#1`–`#5`. | Existing [OPP-05](../../opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md); append the report claim with the coverage caveat. Title-bar text does not prove save state, absent backups, or data loss. |
| `OBS-506` — “how do you go back to main?” navigation question | `31:20`–`31:35` (audio) | Part 2 explicitly tags `(OPP-302)`; Part 3 omits OPP-302. | Existing [OPP-302](../../opportunities/discovered/OPP-302-multi-agent-session-router.md); append as related report-only navigation evidence, not as proof of wrong-chat sends or ownership confusion. Preserve the Part 2 / Part 3 discrepancy; do not add OPP-302 as a Part 3 row. |

## Part 3 rows and carry-forward audit

| Part 3 row / source ID(s) | `#5` evidence in this report? | Canonical handling |
|---|---|---|
| `OPP-02` — spend, wrong card, model tier, failed-job concerns | Yes: `#5:30:22–31:06` and OBS-504; Part 3 says `+$92` in 44 seconds. | Existing [OPP-02](../../opportunities/discovered/OPP-02-ai-session-cost-monitor.md); append report-only claims and billing/job-resumption caveats. |
| `OPP-401` — voice playtest narration | No; row cites `#4:15:18–21:40`. | Existing record only; no STREAM-005 evidence. |
| `OPP-301` — spatial/UI conflict | No; row cites `#2:53:05`, `#3:35:58`, `#4:48:15`. | Existing record only; no STREAM-005 spatial-conflict observation. |
| `OPP-04` — map sketching / scale calculator | No; row cites `#1`–`#3`. | Existing record only; Part 4 pairing with OPP-502 is a priority grouping, not evidence or a merge. |
| `OPP-303` — playtest deadlock / multi-Studio copies | No; row cites `#2:31:06`, `#3:49:40`, `#4:52:10–53:10`. | Existing record only; no matching STREAM-005 observation. |
| `OPP-05` — unsaved-place claim | Yes: OBS-505; Part 3 carries `#1`–`#5`. | Existing [OPP-05](../../opportunities/discovered/OPP-05-roblox-checkpoint-and-playtest.md); append `#5` report-only claim. |
| `OPP-01` / `OPP-06` / `OPP-501` — composite Windows/MCP setup row | Only OPP-501 has matching `#5` fallback evidence (`13:36`–`14:12`). | New [OPP-501](../../opportunities/discovered/OPP-501-mcp-fallback-preflight.md) for the distinct routing/fallback issue. Do not append `#5` evidence to existing [OPP-01](../../opportunities/discovered/OPP-01-roblox-studio-mcp-onboarding.md) or [OPP-06](../../opportunities/discovered/OPP-06-approved-upload-folders.md); OPP-03 is related but not separately supported by OBS-502. |
| `OPP-304` — performance/biome/geometry linter | No; row cites `#1` and `#3`. | Existing record only; no STREAM-005 evidence. |
| `OPP-402` — UI zone/state visibility | No; row cites `#4`. | Existing record only; no STREAM-005 evidence. |
| `OPP-403` — Blender post-processing | No; row cites `#4`. | Existing record only; no STREAM-005 evidence. |
| `OPP-404` — context-threshold handoff | No; row cites `#1`, `#3`, and `#4`. | Existing record only; no STREAM-005 evidence. |
| `OPP-502` — scoped MVP GDD wizard | Yes: `#5:00:48–04:45`; prior refs `#1`, `#2`. | New [OPP-502](../../opportunities/discovered/OPP-502-scoped-mvp-gdd-wizard.md); prior-video details are not supplied by this report. |
| `OPP-204` — economy / wave balance | No; row cites `#2:40:10–51:30`. | Existing record only; no STREAM-005 economy observation. |
| `OPP-302` — session routing/navigation | Not present in Part 3. | Part 2-only reference in OBS-506; preserve separately in existing [OPP-302](../../opportunities/discovered/OPP-302-multi-agent-session-router.md) as related, limited evidence. |
| `OBS-503` alias bundle | No source ID/row. | Repository-assigned [OP-001](../../opportunities/discovered/OP-001-cross-session-prompt-aliases.md); source did not issue an `OPP-*` ID. |

The raw Part 3 row string and the report's Part 4 ranking remain unchanged in [gemini-raw-analysis.md](gemini-raw-analysis.md). The ranking is not validation or approval. See the [central register](../../opportunities/opportunity-register.md) and [desk review](analysis-review.md).
