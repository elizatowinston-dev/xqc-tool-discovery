# Phase 3 — Cross-Stream Opportunity Analysis

**Status:** Analytical synthesis of the 87 `DISCOVERED / UNVALIDATED` opportunity records across STREAM-001–STREAM-013. This is not opportunity validation, prioritisation, approval, deduplication, or a development plan.

## Method and interpretation guardrails

- The opportunity records, stream mappings, archived Gemini reports, register, and [Phase 2 evidence-reconciliation inventory](evidence-reconciliation-inventory.md) were used as the research basis. Gemini observations remain report claims; this document does not independently verify footage or transcripts.
- A relationship between records is an analytical connection, not proof that they are duplicates or have one cause. All permanent IDs are preserved.
- A repeated creator or report mention is not independent-user evidence. Carry-forward citations, mismatched Part 3 mappings, and ambiguous observation-to-ID links are not counted as corroboration.
- “Confidence” below describes how clearly the documented scopes relate to each other, not confidence that an opportunity is real, prevalent, or technically solvable.
- In lists, `OP-` and `OPP-` IDs are kept exactly as recorded. Their canonical files remain in `opportunities/discovered/` and the opportunity register.

## Part 1 — Executive overview

- **Streams analysed:** 13 stream records (STREAM-001–STREAM-013), covering videos 1–17, with STREAM-009's Video 11 addendum treated as supplementary evidence for the already-recorded Video 11 rather than as another video.
- **Opportunity records analysed:** 87 unique discovered records.
- **Main themes:** agent coordination and context; setup/build workflow; game design and spatial authoring; asset lifecycle; game testing and QA; spend/resource management; and live-stream/media workflows.
- **Main cross-stream relationships:** recurring cost/usage visibility concerns; repeated map-sketch and spatial authoring workflows; several distinct forms of agent coordination and observability; recurring reports of local resource strain; and a family of game-test, asset-review, and prompt-translation functions that could be complementary without being interchangeable.
- **Conceptual solution groups:** eight broad product concepts are described in Part 6. They are not ranked or selected for development.
- **Important limitations:** the analysis inherits report-level timestamp and mapping discrepancies recorded in Phase 2. Some “related” citations do not describe the same problem, and some do not have a matching observation block. Same-creator recurrence does not establish broader demand or a common cause. No source-video verification, market research, or feasibility analysis was performed.

**Overall synthesis:** The collection looks less like one product idea and more like several connected work areas around AI-assisted game creation: preparing a project, coordinating agents, authoring a game brief, reviewing assets, testing a build, and managing costs or machine load. A future product could share data and workflow between modules, but the evidence does not justify collapsing all candidates into one system.

## Part 2 — Thematic classification

The following is a **primary-theme index**: every opportunity is listed once. The themes are not exclusive in substance; cross-theme links are explained in Parts 3–6.

| Theme | Description | Associated opportunity IDs |
|---|---|---|
| **1. Agent orchestration, visibility, and context** | Ownership, status, coordination, context, and handoff across agents, chats, projects, or providers. | `OP-001`, `OPP-08`, `OPP-10`, `OPP-201`, `OPP-301`, `OPP-302`, `OPP-404`, `OPP-701`, `OPP-802`, `OPP-901`, `OPP-1001`, `OPP-1002`, `OPP-1105`, `OPP-1201`, `OPP-1205` |
| **2. Development setup, execution, and safeguards** | Connecting tools, selecting the intended workspace/engine, permissions, build/import handling, and safe use of external instructions. | `OPP-01`, `OPP-03`, `OPP-06`, `OPP-501`, `OPP-602`, `OPP-1003`, `OPP-1004`, `OPP-1101`, `OPP-1106` |
| **3. Game design, spatial authoring, and translating intent** | Turning concepts, sketches, natural language, and art/game terms into a scoped design or buildable specification. | `OPP-04`, `OPP-07`, `OPP-204`, `OPP-502`, `OPP-1005`, `OPP-1104`, `OPP-1202`, `OPP-1301`, `OPP-1303`, `OPP-1604`, `OPP-1705` |
| **4. Asset creation, curation, and lifecycle** | Finding, generating, importing, presenting, comparing, versioning, and checking assets. | `OP-003`, `OP-007`, `OPP-11`, `OPP-203`, `OPP-403`, `OPP-603`, `OPP-801`, `OPP-904`, `OPP-1103`, `OPP-1206`, `OPP-1302`, `OPP-1502`, `OPP-1704` |
| **5. Gameplay testing, feedback, and QA** | Playtest coordination, interaction state, QA feedback, geometry/UI/gameplay checks, and test-oriented tools. | `OP-002`, `OP-004`, `OPP-05`, `OPP-09`, `OPP-202`, `OPP-205`, `OPP-206`, `OPP-303`, `OPP-304`, `OPP-401`, `OPP-402`, `OPP-704`, `OPP-803`, `OPP-902`, `OPP-1203`, `OPP-1204`, `OPP-1304`, `OPP-1504`, `OPP-1601`, `OPP-1603` |
| **6. Spend, machine resources, and performance** | Spend/credit visibility, job limits, local storage and compute pressure, and engine performance diagnostics. These concern different resource layers. | `OPP-02`, `OPP-601`, `OPP-703`, `OPP-1501`, `OPP-1602`, `OPP-1701`, `OPP-1702`, `OPP-1703` |
| **7. Live-stream, audience, voice, and media workflows** | Viewer input, privacy, voice recognition/aliases, alerts, sound selection, and AI video/audio production. | `OP-005`, `OP-006`, `OPP-12`, `OPP-702`, `OPP-804`, `OPP-903`, `OPP-1401`, `OPP-1402`, `OPP-1403`, `OPP-1404`, `OPP-1503` |

Some records intentionally sit at a boundary. For example, `OPP-801` is placed under asset lifecycle although its source discusses credit use; `OPP-1105` concerns both context and asset preservation; and `OPP-1304` is a reusable test-room pattern with both audio and lighting content. Those placements are organizational aids, not scope decisions.

## Part 3 — Recurring problem analysis

### 3.1 Spend and usage visibility

- **Core candidate:** `OPP-02` — external AI spend/credit visibility and controls.
- **Report references recorded:** STREAM-001 `OBS-02`; STREAM-002 `OBS-207`; STREAM-003 `OBS-301`; STREAM-004 `OBS-404`; STREAM-005 `OBS-504`; STREAM-006 `OBS-608` and `OBS-707`; STREAM-007 `OBS-806` / `OBS-909`; STREAM-008 `OBS-1009`; STREAM-010 `OBS-1301` and STREAM-010 Video 14 `OBS-1401`.
- **How it recurs:** reports describe spoken spend concerns, client/widget balances or totals, credit reloads, model usage, and in later reports job-level credit questions. The records retain different numbers, account modes, providers, and source classifications; they cannot be normalized into one comparable spend series from the available documentation.
- **Relationship:** This is the clearest same-opportunity multi-stream recurrence in the collection, but it is repeated reporting by one creator, not independent-user evidence. `OPP-1703` (STREAM-013 `OBS-1707`) is a narrower provider/MCP balance and job-cost preflight question. `OPP-1401` and `OPP-1402` concern remote video-job credits and rerolls; `OPP-1501` concerns a reported concurrency/session-cap alert; `OPP-801` concerns comparing 3D generators before spending. These may share a spend-control layer, but they are not the same user problem.
- **Citation caveat:** STREAM-009 Part 3 cites OPP-02 at Video 12 `33:32` and `49:31`, but the stream review records no corresponding Video 12 observation block. That citation is not counted as corroboration. Reported totals are not verified charges.

### 3.2 Map sketching, spatial design, and structured game briefs

- **Core candidate:** `OPP-04` — map sketch/annotation workflow.
- **Report references recorded:** STREAM-001 `OBS-04` (`26:40`–`33:30`); STREAM-002 `OBS-206` (`53:05`–`55:42`, plus a cited interval outside its visual sample); STREAM-003 `OBS-302` (map reuse and scale/traversal discussion).
- **How it recurs:** across the first three reports, map sketches and map-scale discussion are described as part of the creator's Roblox workflow. The STREAM-003 extension is more about scale and travel-time calculations than drawing/annotation. It therefore supports a repeated authoring context, not necessarily one repeated unmet need.
- **Related candidates:** `OPP-07` (scope/world-budget guardrails), `OPP-502` (structured MVP/GDD intake), `OPP-204` / `OPP-1005` (economy and progression planning), `OPP-1604` (long voice prompt to structured game specification), and `OPP-1705` (Paint sketch-to-layer annotation). `OPP-1705` is a possible complementary sketch format, but its report is a single-stream idea and does not establish that the earlier map-annotation issue recurred in the same form.
- **Relationship:** shared pre-production/design inputs; different artifacts and functions. A canvas, scope guardrail, economy model, and long-prompt parser should not be treated as duplicates.

### 3.3 Agent coordination, session ownership, and visibility

- **Relevant candidates:** `OPP-10`, `OPP-201`, `OPP-301`, `OPP-302`, `OPP-701`, `OPP-802`, `OPP-901`, `OPP-1001`, and `OPP-1002`.
- **Report references:** STREAM-001 `OBS-10`; STREAM-002 `OBS-210`; STREAM-003 `OBS-306` and `OBS-303`; STREAM-006 Video 7 `OBS-701` / `OBS-705`; STREAM-007 `OBS-804` / `OBS-901`; STREAM-008 Video 10 `OBS-1002` / `OBS-1003` and Video 11 `OBS-1102`.
- **How the problems differ:** `OPP-10` is a spatial/status view for parallel agents; `OPP-302` is wrong-chat routing and ownership confusion; `OPP-201` is concurrent Studio-session coordination; `OPP-701` is cross-provider work/message routing and file-collision concerns; `OPP-1002` is a hierarchy and worker-scheduling view; `OPP-901` is a live telemetry wall; `OPP-1001` is heartbeat/context-budget visibility; `OPP-802` is headless CLI visibility; `OPP-301` is spatial-contract conflict detection.
- **Relationship:** a meaningful shared operational domain with complementary control-plane modules. Some symptoms may arise from the same multi-agent workflow, but the reports do not show one common cause or one missing product. A combined console could link these modules while retaining separate capabilities.
- **Citation caveat:** STREAM-008 Part 3's OPP-901 Video 11 `32:55` reference has no corresponding Video 11 observation block. STREAM-009 carries an OPP-901 Video 11 `46:40` reference in its addendum; this is an additional report claim about the repeated Video 11, not a new source video. STREAM-010 `OBS-1303` describes a visible agent/status dashboard, which is related to visibility but is not automatically evidence for the specific hacked “Live Agent Wall” problem. STREAM-009 `OBS-1203` is audio-only contextual material for OPP-1001, not confirmation of its heartbeat/context-panel proposal.

### 3.4 Local compute/resource strain and performance symptoms

- **Core candidate:** `OPP-601` — local multi-instance/resource governance.
- **Report references recorded:** STREAM-006 Video 6 `OBS-603` and Video 7 `OBS-702`; STREAM-011 `OBS-1510`; STREAM-012 `OBS-1604`; STREAM-013 `OBS-1703` is mapped in the stream document to the existing resource-governor topic (distinct from new opportunity `OPP-1703`, which maps to `OBS-1707`).
- **How it recurs:** the reports describe lag, multiple Studio/engine instances, background work, and resource readings in different contexts. These are repeated same-creator symptoms across reports, but the records do not establish that the same resource bottleneck caused each event.
- **Related but distinct:** `OPP-304` covers scene/biome placement and reported Studio lag; `OPP-703` covers a reported Roblox network-traffic diagnostic; `OPP-1602` is disk-space visibility; `OPP-1603` is CCTV capture cost; `OPP-1702` is draw-call/performance interpretation; `OPP-1701` is safe repository cleanup. These address host resources, disk, rendering/network diagnostics, or file cleanup at different layers.
- **Not counted:** STREAM-009's OPP-601 Part 3 citation points to prose in `OBS-1209` about cloud VM GPU limits, not a matching OBS timestamp line; STREAM-010's `OPP-601 + OPP-701` composite at `OBS-1305` concerns queued feedback and does not supply new resource-governor evidence.

### 3.5 Translation from creator intent to technical prompts

- **Relevant candidates:** `OP-001`, `OPP-804`, `OPP-1104`, `OPP-1202`, `OPP-1301`, `OPP-1303`, and `OPP-502`.
- **Report references:** STREAM-005 `OBS-503` and STREAM-006 `OBS-604` for cross-session aliases; STREAM-007 `OBS-808` / `OBS-908` for voice recognition/aliases; STREAM-008 `OBS-1105` for visual/art prompting; STREAM-009 `OBS-1202` for an art-term board; STREAM-010 `OBS-1302` for chat-supplied rendering jargon and `OBS-1307` for de-branding/reframing.
- **Relationship:** these share a broad “make intent legible to tools” theme, but the mechanisms differ: reusable personal shorthand, speech-to-text alias correction, art vocabulary, engine-aware prompt checking, lawful-reference rewriting, and scoped game-design intake. They are plausible parts of a creator-facing prompt-assistance toolkit, not a single duplicate feature.
- **Caveat:** STREAM-006 `OBS-604` is a report-level recurrence for `OP-001`; the cited `#5` carry-forward lacks local details in that report. Do not count it as an independently rechecked occurrence.

### 3.6 Playtest and feedback workflows

- **Relevant candidates:** `OPP-05`, `OP-202`, `OP-206`, `OPP-303`, `OPP-401`, `OP-402`, `OPP-803`, `OPP-1203`, `OPP-1204`, and `OP-004`.
- **Report references:** STREAM-001 `OBS-05`; STREAM-002 `OBS-204` / `OBS-208`; STREAM-003 `OBS-304` / `OBS-307`; STREAM-004 `OBS-402` / `OBS-403`; STREAM-007 `OBS-809`; STREAM-008 Video 11 `OBS-1107`; STREAM-009 `OBS-1205` / `OBS-1206`.
- **How the problems differ:** save/checkpoint and test-readiness concerns (`OPP-05`), edits blocked during Play mode (`OPP-202`), collaborator publishing (`OPP-206`), multiplayer spawn/test coordination (`OPP-303`), spatial voice bug reports (`OPP-401`), zone/state UI (`OPP-402`), QA teleport/spawn helpers (`OPP-803`), live tuning (`OPP-1203`), visual/narrated feedback capture (`OPP-1204`), and post-playtest audio/pause-state checks (`OP-004`).
- **Relationship:** these could share a playtest-session record and feedback handoff, while remaining separate tools or modules. Evidence does not show one universal playtest defect or that a single test harness covers all of them.

### 3.7 Asset lifecycle and visual review

- **Relevant candidates:** `OP-003`, `OPP-11`, `OPP-203`, `OPP-403`, `OPP-603`, `OPP-904`, `OP-007`, `OPP-801`, `OPP-1103`, `OPP-1105`, `OPP-1206`, `OPP-1302`, `OPP-1502`, and `OPP-1704`.
- **Report references:** STREAM-001 `OBS-11`; STREAM-002 `OBS-202` / `OBS-203`; STREAM-004 `OBS-405`; STREAM-006 `OBS-605` / `OBS-606`; STREAM-007 `OBS-803` / `OBS-907`; STREAM-008 `OBS-1104` / `OBS-1106`; STREAM-010 `OBS-1304` / `OBS-1309` / `OBS-1310` (mapping conflict for `OBS-1310`); STREAM-011 `OBS-1507`; STREAM-013 `OBS-1708`.
- **Relationship:** a lifecycle view could connect asset discovery, generation/import, staging, gallery review, version history, upload reconciliation, and visual/rig checks. These are stages, not duplicates. For example, a showroom (`OPP-603`) is not an asset catalogue (`OPP-11`); an idempotency manifest (`OPP-904`) is not version comparison (`OP-007`); and a depth/style checker (`OPP-902` / `OPP-1704`) is not a version gallery.
- **Caveat:** STREAM-010's `OBS-1310` is mapped to `OPP-902` in Part 2 but to `OPP-1103 + OBS-1310` in Part 3. It remains a conflicting report mapping and is not used here as corroboration for either record.

### 3.8 Audio, video, and streaming operations

- **Relevant candidates:** `OPP-12`, `OP-005`, `OP-702`, `OPP-804`, `OPP-903`, `OP-1304`, `OPP-1401`–`OPP-1404`, and `OPP-1503`.
- **Report references:** STREAM-001 `OBS-12`; STREAM-006 `OBS-703`; STREAM-007 `OBS-906`; STREAM-008 `OBS-1007`; STREAM-010 Video 13 `OBS-1308` and Video 14 `OBS-1402`–`OBS-1405`; STREAM-011 `OBS-1508`.
- **Relationship:** the broad media/streaming workflow includes audience suggestion triage, privacy, voice naming, alert audio, game sound review, AI video job handling, typed media references, subtitles, and post-mix. Most are distinct product functions. The Video 14 opportunities `OPP-1401`–`OPP-1404` can be considered a related production workflow (job control, storyboard/shot reroll, references, and post-mix), but the source report does not require one integrated product.

## Part 4 — Opportunity relationship matrix

| Opportunity IDs | Relationship classification | Analysis and rationale | Relevant report references | Descriptive confidence |
|---|---|---|---|---|
| `OPP-02`, `OPP-1703`, `OPP-1401`, `OPP-1402`, `OPP-1501`, `OPP-801` | Shared underlying spend/credit concern; functional overlap; distinct controls | Cost visibility, provider balance, job-credit preflight, asynchronous cancellation, concurrency limits, and model-comparison credit use can share a spend data layer. The user actions and underlying controls differ; do not combine into one undifferentiated “cost monitor.” | STREAM-001 `OBS-02`; STREAM-002 `OBS-207`; STREAM-003 `OBS-301`; STREAM-004 `OBS-404`; STREAM-005 `OBS-504`; STREAM-006 `OBS-608` / `OBS-707`; STREAM-007 `OBS-803` / `OBS-806` / `OBS-909`; STREAM-008 `OBS-1009`; STREAM-010 `OBS-1301` / `OBS-1401`; STREAM-011 `OBS-1506`; STREAM-013 `OBS-1707` | **Strong** that the workflows concern spend/credits; **limited** that they are one product or one cause. |
| `OPP-10`, `OPP-901`, `OPP-1001`, `OPP-802` | Functional overlap / complementary observability | Agent status, a live wall, heartbeat/context indicators, and headless CLI visibility all surface work that is otherwise hard to see. They are different clients and telemetry surfaces; the documented problem descriptions are not identical. | STREAM-001 `OBS-10`; STREAM-007 `OBS-804` / `OBS-901`; STREAM-008 `OBS-1002`; STREAM-010 `OBS-1303` (related dashboard evidence only) | **Moderate** for a shared observability layer; **uncertain** for a common feature set. |
| `OPP-302`, `OPP-1002`, `OPP-701`, `OPP-201`, `OPP-301` | Related but distinct coordination; potential complementary modules | Routing to the correct chat, hierarchical ownership/scheduling, cross-provider task routing, concurrent Studio session coordination, and spatial-contract conflict warnings all relate to coordinating parallel work. Different failure mechanisms and system boundaries are reported. | STREAM-002 `OBS-210`; STREAM-003 `OBS-303` / `OBS-306`; STREAM-006 Video 7 `OBS-701` / `OBS-705`; STREAM-008 `OBS-1003` / `OBS-1102` | **Moderate** for the domain; **low** for any duplicate claim. |
| `OP-001`, `OPP-08`, `OPP-404`, `OPP-1105`, `OPP-1205`, `OPP-1201` | Complementary context, memory, and handoff functions | Portable aliases, context visibility, threshold-triggered decision logs, selective reset/asset pinning, persistent game-bible/correction learning, and a repeatable agent-loop launcher may appear in one workflow. They address distinct data types and actions; an alias bundle is not a context manager, and a game bible is not a job launcher. | STREAM-005 `OBS-503`; STREAM-006 `OBS-604`; STREAM-001 `OBS-08`; STREAM-004 `OBS-406`; STREAM-008 `OBS-1106`; STREAM-009 `OBS-1201` / `OBS-1207` | **Moderate** for complementarity; recurrence is **limited** where carry-forward references lack detail. |
| `OPP-04`, `OPP-07`, `OPP-502`, `OPP-204`, `OPP-1005`, `OPP-1604`, `OPP-1705` | Related authoring workflow; possible composable design-to-build pipeline | Map annotation, scope/world budgeting, a scoped GDD, economy/progression math, long voice-spec extraction, and sketch-layer annotation can feed a design pipeline. They produce different artifacts and are not all supported by repeated evidence. | STREAM-001 `OBS-04` / `OBS-07`; STREAM-002 `OBS-212`; STREAM-003 `OBS-302`; STREAM-005 `OBS-501`; STREAM-008 `OBS-1001`; STREAM-012 `OBS-1607`; STREAM-013 `OBS-1711` | **Moderate** for a shared authoring pipeline; **uncertain** for whether one tool is appropriate. |
| `OPP-05`, `OPP-202`, `OPP-206`, `OPP-303`, `OPP-401`, `OPP-402`, `OPP-803`, `OPP-1203`, `OPP-1204`, `OP-004` | Complementary playtest workflow; functional overlap | Checkpointing, safe edits while playing, collaborator access, multiplayer testing, spatial bug reporting, UI zone/state behavior, test teleport/spawn, live parameter tuning, recorded/narrated feedback, and post-test QA are adjacent stages. A shared test-session context might help; functionality should remain modular. | STREAM-001 `OBS-05`; STREAM-002 `OBS-204` / `OBS-208`; STREAM-003 `OBS-304` / `OBS-307`; STREAM-004 `OBS-402` / `OBS-403`; STREAM-007 `OBS-809`; STREAM-008 Video 11 `OBS-1107`; STREAM-009 `OBS-1205` / `OBS-1206` | **Strong** that they belong to playtesting; **low** that they are duplicates. |
| `OPP-09`, `OPP-304`, `OPP-703`, `OPP-902`, `OPP-1103`, `OPP-1302`, `OPP-1603`, `OPP-1702` | Related QA/performance domain; distinct diagnostic targets | Scene placement/quality, Studio performance/biomes, network replication, 3D depth, rig/texture sanity, z-fighting, CCTV capture cost, and draw-call analysis all inspect technical quality but require different inputs and checks. | STREAM-001 `OBS-09`; STREAM-003 `OBS-308` / `OBS-309`; STREAM-006 Video 7 `OBS-704`; STREAM-007 `OBS-902`; STREAM-008 `OBS-1104`; STREAM-010 `OBS-1304`; STREAM-012 `OBS-1608`; STREAM-013 `OBS-1706` | **Moderate** for a QA/diagnostics family; no common cause established. |
| `OP-003`, `OPP-11`, `OPP-203`, `OPP-403`, `OPP-603`, `OPP-904`, `OP-007`, `OPP-801`, `OPP-1502`, `OPP-1704` | Asset-lifecycle relationship; functional complementarity | Discovery, generation, pre-upload staging, export cleanup, visual showroom, upload integrity, version/rollback, fair model comparison, geometry/material preservation, and style-cohesion checks can connect in an asset workflow. They are not interchangeable and have different evidence bases. | STREAM-001 `OBS-11`; STREAM-002 `OBS-202` / `OBS-203`; STREAM-004 `OBS-405`; STREAM-006 `OBS-605` / `OBS-606`; STREAM-007 `OBS-803` / `OBS-907`; STREAM-010 `OBS-1309`; STREAM-011 `OBS-1507`; STREAM-013 `OBS-1708` | **Moderate** for shared pipeline; **low** for duplicate claims. |
| `OPP-1104`, `OPP-1202`, `OPP-1301`, `OPP-1303`, `OPP-502`, `OPP-804` | Related intent translation / communication; separate mechanisms | Art vocabulary, casual-to-pro prompting, engine-jargon checks, clean-room reframing, scoped concept intake, and voice aliases reduce different misunderstandings. A shared language/term layer is conceivable, but moderation, speech recognition, legal reframing, and engine constraints are not one feature. | STREAM-005 `OBS-501`; STREAM-007 `OBS-808` / `OBS-908`; STREAM-008 `OBS-1105`; STREAM-009 `OBS-1202`; STREAM-010 `OBS-1302` / `OBS-1307` | **Moderate** for a shared “intent translation” area; **low** for equivalence. |
| `OPP-02`, `OPP-601`, `OPP-1602`, `OPP-1701`, `OPP-1702`, `OPP-703`, `OPP-1603` | Related resource-management outcomes; distinct layers and causes | Provider billing, host process load, disk use/cleanup, draw calls, network traffic, and render-target capture cost are not the same resource. A dashboard could link specialist diagnostics, but shared remediation should not be assumed. | STREAM-006 `OBS-603` / `OBS-702` / `OBS-704`; STREAM-011 `OBS-1510`; STREAM-012 `OBS-1604` / `OBS-1606` / `OBS-1608`; STREAM-013 `OBS-1703` / `OBS-1705` / `OBS-1706` | **Moderate** for an umbrella resource view; **low** for common root cause. |
| `OPP-903`, `OPP-1503`, `OPP-1304`, `OP-004`, `OPP-1404` | Audio-related but related yet distinct workflows | Chime volume/normalization, in-game sound-variant audition, audio test-room patterns, post-playtest dialogue/pause QA, and anime audio/subtitles share audio production or playback concerns. They have different users, contexts, and outputs. | STREAM-007 `OBS-906`; STREAM-008 Video 11 `OBS-1107`; STREAM-010 `OBS-1308` / `OBS-1405`; STREAM-011 `OBS-1508` | **Moderate** for an audio theme; **low** for consolidation into one tool. |
| `OPP-12`, `OP-005`, `OPP-804`, `OPP-702`, `OP-006`, `OPP-602`, `OPP-1106` | Live creator interaction and safety; several separate risk surfaces | Viewer advice triage, viewer-suggestion intake, voice aliases, screen privacy, safe PR preview, permissions, and untrusted skill scanning occur around live or delegated work. Audience moderation, privacy masking, code review, and permission security should remain distinct. | STREAM-001 `OBS-12`; STREAM-006 `OBS-703` / `OBS-607`; STREAM-008 `OBS-1007` / `OBS-1108`; STREAM-009 `OBS-1209`; STREAM-007 `OBS-808` | **Tentative** as one product; clearer as adjacent live-creator workflow needs. |
| `OPP-205`, `OPP-1504`, `OPP-1304`, `OPP-1704` | Visual/lighting style relationship; distinct application points | Lighting presets, global-versus-zone scope, lighting test strips, and 2D/3D style cohesion can share preview/review concepts, but one changes lighting defaults, another detects scope, one structures test scenes, and one compares asset styles. | STREAM-002 `OBS-211`; STREAM-010 Video 13 `OBS-1308`; STREAM-011 `OBS-1504`; STREAM-013 `OBS-1708` | **Tentative to moderate** for shared visual review; no duplicate finding. |

## Part 5 — Potential software solutions

These are conceptual solution areas derived from documented relationships. They are not requirements, final architecture, or approval to build.

| Conceptual solution | Problem addressed and contributing opportunities | Potentially combined functionality | Functionality to keep distinct / important unknowns |
|---|---|---|---|
| **Agent workspace operations console** (desktop/web dashboard or editor integrations) | Difficulty seeing work, ownership, status, and cross-agent coordination: `OPP-10`, `OPP-201`, `OPP-301`, `OPP-302`, `OPP-701`, `OPP-802`, `OPP-901`, `OPP-1001`, `OPP-1002`. Context tools `OPP-08`, `OPP-404`, `OPP-1105`, and `OPP-1205` could integrate through handoff records. | Shared session/project registry; ownership/status view; notifications; task/message routing; optional queue/lock state; context handoff links. | Spatial-contract validation is not a chat router; provider interoperability, desktop telemetry APIs, concurrency semantics, access control, and context portability are unknown. `OPP-08`/`OPP-404`/`OPP-1105` should not be collapsed into the dashboard without separate scope. |
| **Project setup and safe execution assistant** (CLI, desktop helper, editor/plugin integrations) | Setup and execution mismatches: `OPP-01`, `OPP-03`, `OPP-06`, `OP-501`, `OPP-602`, `OPP-1003`, `OPP-1004`, `OPP-1101`, `OPP-1106`, and the asset-staging candidate `OP-003`. | Preflight checks for intended shell, project path, engine/build target, MCP connection/folder permissions; clear build/import/error state; guarded actions for untrusted instructions. | Shell/engine setup, permissions, path resolution, build recovery, and asset upload are separate failure modes. Client versions and supported APIs are not established by the reports. |
| **Game brief and spatial-authoring workspace** (web/editor canvas with structured export) | Turning loosely stated game concepts and sketches into scoped, reviewable specs: `OPP-04`, `OPP-07`, `OPP-502`, `OPP-204`, `OPP-1005`, `OPP-1604`, `OPP-1705`, with prompt-language aids `OPP-1104` / `OPP-1202`. | Sketch annotation, zones/constraints, question-led concept capture, structured game brief, optional economy/progression sheet, and traceable references. | Map canvas, economy simulation, long-prompt parsing, and concept-sketch layer masks may be separate products. Coordinate systems, design assumptions, and expected export formats remain open. |
| **Playtest feedback and QA workbench** (game/editor plugin plus companion review UI) | Fragmented test feedback and checks: `OPP-05`, `OPP-202`, `OPP-206`, `OPP-303`, `OPP-401`, `OPP-402`, `OPP-803`, `OPP-1203`, `OPP-1204`, `OP-004`. Related analyzers: `OPP-09`, `OPP-304`, `OPP-703`, `OPP-902`, `OPP-1103`, `OPP-1203`, `OPP-1302`, `OPP-1504`, `OPP-1601`, `OPP-1603`, `OPP-1702`, `OPP-205`, `OPP-704`. | Record a playtest, capture spatial/narrated feedback, link issues to build/state, and attach opt-in checks or tuning/QA panels. | Multiplayer publication, safe edit application during Play mode, geometry/rig tests, network profiling, webcam mocap, CCTV profiling, and UI standards require separate integrations and evidence. Automated detection accuracy and engine APIs are unknown. |
| **Asset lifecycle and review pipeline** (asset catalog/showroom plus versioned review tools) | Asset discovery and handoff from source to use: `OPP-11`, `OPP-203`, `OP-003`, `OPP-403`, `OPP-603`, `OPP-904`, `OP-007`, `OPP-801`, `OPP-1103`, `OPP-1105`, `OPP-1206`, `OPP-1302`, `OPP-1502`, `OPP-1704`. | Search/catalog metadata, generation/import records, staging and upload manifest, version snapshots, side-by-side review, optional asset-class checks. | A showroom, catalogue, generation adapter, upload-idempotency guard, version gallery, material/mesh lock, and style/depth analyzers have different scopes. Model provenance and asset identity are not established in every report. |
| **Spend and machine-resource observability** (separable provider and local-resource modules) | Reported uncertainty about provider use and local workload: `OPP-02`, `OPP-1703`, `OPP-1401`, `OPP-1402`, `OPP-1501`, `OPP-601`, `OPP-1602`, `OPP-1603`, `OPP-1701`, `OPP-1702`, `OPP-703`. `OPP-801` is adjacent through credit use. | Provider module: show provider/job usage and estimates with user-set notifications. Local module: display resource telemetry, disk pressure, and measured performance indicators. | Provider charge data is not interchangeable with local CPU/RAM/disk/rendering/network metrics. Billing integrations, latency, permissions, and authority of estimates are unknown. Automatic pause, cleanup, deletion, or relocation should not be assumed safe or desired. |
| **AI video creation and finishing workspace** (web/desktop media workflow) | Video 14's report-only workflow: `OPP-1401`, `OPP-1402`, `OPP-1403`, `OPP-1404`. Related media/audio items include `OPP-903`, `OPP-1503`, and `OPP-1304`, but are not part of the same evidenced workflow by default. | Preflight model/job settings, storyboard/shot-level iteration, typed references, cancellation/status, subtitle and post-mix review. | Job cancellation, prompt/reference management, audio generation, subtitles, and post-mix may require distinct provider integrations. Reported job states/credits are not verified provider records. |
| **Live-stream creator companion** (browser extension or desktop utility; modular) | Audience, voice, privacy, and stream-time friction: `OPP-12`, `OP-005`, `OPP-804`, `OPP-702`, `OPP-903`, and possibly `OP-006`/`OPP-602`/`OPP-1106` for community contributions and safety. | Optional viewer-input tagging, voice-name correction, stream-safe window handling, or audio-level controls. | Moderation, privacy redaction, code/PR sandboxing, voice recognition, and sound generation are different products and risk profiles. The records do not establish that one integrated companion is wanted. |

## Part 6 — Consolidated project concepts

The following are **potential groupings only**. No project is approved, ranked, or selected. A concept can contain separate modules without implying that every listed opportunity should be combined.

### Concept A — Agent Workspace Operations Console

- **Problem statement:** Parallel agents and sessions can be difficult to observe, route, assign, and hand off across tools.
- **Associated opportunities:** `OPP-10`, `OPP-201`, `OPP-301`, `OPP-302`, `OPP-701`, `OPP-802`, `OPP-901`, `OPP-1001`, `OPP-1002`; possible context integrations `OPP-08`, `OPP-404`, `OPP-1105`, `OPP-1205`.
- **Streams:** STREAM-001 (`OBS-10`), STREAM-002 (`OBS-210`), STREAM-003 (`OBS-303`/`OBS-306`), STREAM-006 (`OBS-701`/`OBS-705`), STREAM-007 (`OBS-804`/`OBS-901`), STREAM-008 (`OBS-1002`/`OBS-1003`/`OBS-1102`).
- **Core functionality:** project/session status, owner and task links, cross-agent routing, optional work queue and concurrency warnings, and a context/handoff artifact.
- **Potential modules:** visual monitoring; routing/ownership; cross-provider bridge; spatial-contract checks; handoff/memory.
- **Complementary:** monitoring and routing could share project/session identifiers.
- **Keep separate:** safe file writes, provider billing, game spatial validation, and durable project-memory semantics need distinct scope and permissions.
- **Outstanding questions:** Which clients expose reliable state? What are the safe concurrency boundaries? How are tasks and permissions represented across vendors? Which report citations describe the same workflow versus separate episodes?

### Concept B — Project Setup and Safe Execution Assistant

- **Problem statement:** A creator can have an agent acting in an unintended shell, project directory, engine, or permission context, with unclear build/import state.
- **Associated opportunities:** `OPP-01`, `OPP-03`, `OPP-06`, `OPP-501`, `OPP-602`, `OPP-1003`, `OPP-1004`, `OPP-1101`, `OPP-1106`, plus the separate staging concern `OP-003`.
- **Streams:** STREAM-001 `OBS-01`/`OBS-03`/`OBS-06`; STREAM-005 `OBS-502`; STREAM-006 `OBS-606`/`OBS-607`; STREAM-008 `OBS-1004`/`OBS-1006`/`OBS-1101`/`OBS-1108`.
- **Core functionality:** environment/path/build-target preflight and status, explicit permission context, and clear build/import failure reporting.
- **Complementary:** shell, path, target, and tool-connection checks could form a preflight flow.
- **Keep separate:** permission policy, trusted-skill scanning, build crash recovery, and permanent asset upload staging are separate safeguards.
- **Outstanding questions:** which failure modes recur outside the reported environment; which current client features already cover them; which operations can be safely detected without taking control.

### Concept C — Game Design Brief and Spatial Authoring Workspace

- **Problem statement:** Game concepts, map sketches, scope constraints, and long spoken specifications can be difficult to turn into a stable, reviewable brief.
- **Associated opportunities:** `OPP-04`, `OPP-07`, `OPP-502`, `OPP-204`, `OPP-1005`, `OPP-1604`, `OPP-1705`; possible terminology support `OPP-1104`/`OPP-1202`.
- **Streams:** STREAM-001 `OBS-04`/`OBS-07`; STREAM-002 `OBS-212`; STREAM-003 `OBS-302`; STREAM-005 `OBS-501`; STREAM-008 `OBS-1001`; STREAM-012 `OBS-1607`; STREAM-013 `OBS-1711`.
- **Core functionality:** structured brief capture, spatial sketch annotation, constraints and assumptions, and optional economy/progression worksheets.
- **Complementary:** brief capture and spatial annotation can feed one another.
- **Keep separate:** economy simulation, map-size/traversal calculations, and voice-to-spec extraction should remain optional modules; no shared data model is established.
- **Outstanding questions:** what artifacts the creator actually wants; what assumptions (units, game loop, movement, platform) are needed; whether sketches and spoken prompts represent repeated workflows.

### Concept D — Playtest Feedback and QA Workbench

- **Problem statement:** Test issues and feedback may be hard to capture, reproduce, route, or check across builds and play modes.
- **Associated opportunities:** `OPP-05`, `OPP-202`, `OPP-206`, `OPP-303`, `OPP-401`, `OPP-402`, `OPP-803`, `OPP-1203`, `OPP-1204`, `OP-004`; related analyzers `OPP-09`, `OPP-304`, `OPP-703`, `OPP-902`, `OPP-1103`, `OPP-1302`, `OPP-1504`, `OPP-1601`, `OPP-1603`, `OPP-1702`, `OPP-205`, `OPP-704`.
- **Streams:** STREAM-001 `OBS-05`/`OBS-09`; STREAM-002 `OBS-204`/`OBS-208`; STREAM-003 `OBS-304`/`OBS-307`/`OBS-308`/`OBS-309`; STREAM-004 `OBS-402`/`OBS-403`; STREAM-006 `OBS-704`; STREAM-007 `OBS-809`/`OBS-902`; STREAM-008 `OBS-1107`; STREAM-009 `OBS-1205`/`OBS-1206`; STREAM-010 `OBS-1304`; STREAM-011 `OBS-1504`; STREAM-012 `OBS-1601`/`OBS-1608`; STREAM-013 `OBS-1706`.
- **Core functionality:** playtest session context, narration/screen capture and issue annotation, test-state/build metadata, optional targeted validators and tuning panels.
- **Complementary:** feedback capture and handoff to an agent can share a test-session record.
- **Keep separate:** game-specific test automation, geometry/rig/network analysis, permission-safe edits, and multiplayer publication require separate integrations.
- **Outstanding questions:** which test data is available, what “reproducible” means for each failure, what checks are feasible in each engine, and which mappings are report-only carry-forwards.

### Concept E — Asset Lifecycle and Review Pipeline

- **Problem statement:** Assets can be hard to find, stage, compare, preserve, upload, or assess consistently through a game-content workflow.
- **Associated opportunities:** `OP-003`, `OP-007`, `OPP-11`, `OPP-203`, `OPP-403`, `OPP-603`, `OPP-801`, `OPP-904`, `OPP-1103`, `OPP-1105`, `OPP-1206`, `OPP-1302`, `OPP-1502`, `OPP-1704`.
- **Streams:** STREAM-001 `OBS-11`; STREAM-002 `OBS-202`/`OBS-203`; STREAM-004 `OBS-405`; STREAM-006 `OBS-605`/`OBS-606`; STREAM-007 `OBS-803`/`OBS-907`; STREAM-008 `OBS-1104`/`OBS-1106`; STREAM-010 `OBS-1304`/`OBS-1309` (with `OBS-1310` mapping conflict); STREAM-011 `OBS-1507`; STREAM-013 `OBS-1708`.
- **Core functionality:** asset records, staged import/upload, version snapshots, comparison/review, and optional class-specific QA checks.
- **Complementary:** catalogue, gallery, version history, and upload manifests could share asset identity and metadata.
- **Keep separate:** generation adapters, Blender export processing, depth/style/rig checks, and selective context reset are distinct functions.
- **Outstanding questions:** how assets are uniquely identified across tools, what version history is available, what import/upload guarantees are supported, and whether any existing editor workflow suffices.

### Concept F — Provider Spend and Local Resource Observability

- **Problem statement:** Creators may lack a unified view of provider spend/jobs and local computer/resource pressure, but these are separate data domains.
- **Associated opportunities:** provider-side `OPP-02`, `OPP-1501`, `OPP-1703`, `OPP-801`; job controls `OPP-1401`/`OPP-1402`; local side `OPP-601`, `OPP-1602`, `OPP-1603`, `OPP-1701`, `OPP-1702`, `OPP-703`.
- **Streams:** STREAM-001–STREAM-007 and STREAM-010 for `OPP-02` as explicitly mapped in its record; STREAM-006 `OBS-603`/`OBS-702`/`OBS-704`; STREAM-007 `OBS-801`; STREAM-011 `OBS-1506`/`OBS-1510`; STREAM-012 `OBS-1604`/`OBS-1606`/`OBS-1608`; STREAM-013 `OBS-1703`/`OBS-1705`/`OBS-1706`/`OBS-1707` (resource, cleanup, performance, and provider-cost observations map to different existing/new IDs).
- **Core functionality:** separate provider/job and host/resource panels, configurable alerts, traceable measurements, and explicit user-confirmed actions.
- **Complementary:** a top-level dashboard could show both categories and link to detail.
- **Keep separate:** invoices/credits, CPU/RAM/disk, draw calls, network replication, and capture/render costs; do not merge or compare unlike measurements.
- **Outstanding questions:** provider data access and accuracy, measurement intervals, whether warning/cancel actions are supported, and causes of reported lag. No automatic file deletion or resource intervention is implied.

### Concept G — AI Video Creation and Finishing Workflow

- **Problem statement:** A report describes problems across AI-generated video job selection, long-form storyboard iteration, reference management, audio, and subtitles.
- **Associated opportunities:** `OPP-1401`, `OPP-1402`, `OPP-1403`, `OPP-1404`.
- **Streams:** STREAM-010 Video 14 `OBS-1402`–`OBS-1405` (with the observation-specific timestamp and modality caveats in the STREAM-010 review).
- **Core functionality:** job preflight/status/cancel, shot-level storyboard/reroll workflow, typed reference slots, and optional finishing/mix review.
- **Complementary:** references and storyboards can feed job creation; output review can follow generation.
- **Keep separate:** provider cancellation, prompt/story editing, voice/subtitle work may require different providers and interfaces.
- **Outstanding questions:** which jobs were actually submitted, the exact provider and model behaviors, and the observed-vs-inferred scope of the reported defects.

### Concept H — Live-Stream Creator Companion

- **Problem statement:** Streamers may need distinct tools around audience suggestions, speech recognition, privacy, and audio levels while working live.
- **Associated opportunities:** `OPP-12`, `OP-005`, `OPP-804`, `OPP-702`, `OPP-903`, `OPP-1503`; adjacent community safety items `OP-006`, `OPP-602`, `OPP-1106`.
- **Streams:** STREAM-001 `OBS-12`; STREAM-006 `OBS-703`/`OBS-607`; STREAM-007 `OBS-808`/`OBS-906`; STREAM-008 `OBS-1007`; STREAM-009 `OBS-1209`; STREAM-011 `OBS-1508`.
- **Core functionality:** optional stream-safe overlays, suggestion triage, alias handling, or audio controls.
- **Complementary:** these may share a creator-facing settings surface.
- **Keep separate:** chat moderation, privacy redaction, access policy, software supply-chain scanning, audio variant management, and PR sandboxing have different risk models. The available records do not establish a demand for one integrated product.
- **Outstanding questions:** which stream platform/client and user roles are involved; what can be hidden or intercepted safely; and whether the separate utilities have a common workflow owner.

## Part 7 — Isolated opportunities

“Isolated” here means **no meaningful same-problem recurrence or close functional counterpart is established by the available records**. It does not mean an opportunity is unimportant, or that a broad thematic neighbor is absent. The table highlights the clearest stand-alone or only-loosely-connected cases; it is not a claim that the remaining records form duplicates or that every record outside the table is tightly coupled.

| Opportunity | Why it remains isolated or only loosely connected |
|---|---|
| `OP-006` | Viewer PR preview and cloud-engine capability concern. Related to permissions/sandboxing (`OPP-602`, `OPP-1106`) but combines a hypothetical community contribution flow and cloud GPU capability; no direct matching workflow is documented elsewhere. |
| `OPP-1501` | Reported API concurrency/session-cap alert and batching concern. Spend monitoring is adjacent, but provider rate/concurrency behavior is a separate issue. |
| `OPP-1503` | In-game sound-variant audition panel. Related to audio QA, but not the same as chime normalization (`OPP-903`), test-room patterns (`OPP-1304`), or post-mix (`OPP-1404`). |
| `OPP-1601` | Markerless webcam hand-motion capture. Character/rigging QA is adjacent, but no other record proposes webcam capture and its export workflow. |
| `OPP-1603` | CCTV capture-performance profiling. General performance opportunities exist, but render-target/capture profiling is a distinct technical surface. |
| `OPP-1604` | Long voice prompt to structured game specification. It is adjacent to design brief tools (`OPP-502`) but no other record documents the same long spoken dependency extraction task. |
| `OPP-1702` | Draw-call target/performance auditor. Related to engine-aware prompting (`OPP-1301`) and scene QA, but the performance measurement/diagnosis function is different. |
| `OPP-1705` | Sketch-to-layer game concept annotator. Related to `OPP-04` map annotation, but the 2.75D playable/foreground/shadow-layer format is specific and only appears in STREAM-013. |
| `OPP-702` | Streamer privacy curtain for sensitive windows. Security/permission records are adjacent, but this stream-visible personal-information concern has no matching canonical privacy-curtain record. |
| `OPP-704` | Roblox mobile-first UI conventions. `OPP-402` concerns zone/state visibility, not a standards pack or mobile usability issue. |
| `OPP-903` | Normalized custom chime/per-channel audio control. Other audio records address different tasks; no same-function recurrence is documented. |
| `OPP-1504` | Global-vs-zone lighting scope guard. Lighting presets and test strips are related, but scope detection is distinct. |

## Part 8 — Unresolved questions and preserved discrepancies

These items can affect interpretation of recurrence or which records a claim supports. They are not resolved by assuming a source mapping or counting a carry-forward as a new observation.

1. **STREAM-001 timestamp variants:** Part 2 and Part 3 timestamps differ for `OPP-02`, `OPP-04`, `OPP-05`, `OPP-07`, `OPP-08`, `OPP-09`, `OPP-11`, and `OPP-12`. The discrepancy is retained in the record/review; do not use one variant as if reconciled.
2. **STREAM-003 source identity:** metadata identifies `1ZkOhe8zYQw` as canonical and documents the conflicting intake URL that pointed at STREAM-002. The identity was confirmed from report/provenance documentation; this analysis does not recheck footage.
3. **STREAM-005/006 carry-forwards:** some earlier-video references lack the local evidence detail required to count an occurrence. In particular, STREAM-006 `OBS-604` supplies detail for the current report's event but not the carried-forward `#5` episode; STREAM-006 OBS-606 is a composite with distinct subproblems.
4. **STREAM-007 coverage:** the report's visual sampling is sparse. Transcript-only observations and broad cross-video claims should not be upgraded to visual evidence or independent recurrence.
5. **STREAM-008/009 citations:** STREAM-009 includes an addendum to the already-recorded Video 11. Some Part 3 citations are carry-forward or mismatched; OPP-02 has no Video 12 observation block, and OPP-901's Video 11 citations must be distinguished from its primary STREAM-007 observation.
6. **STREAM-010 mapping conflicts:** `OBS-1309` supports the model-version-gallery lead in Part 2 but Part 3 places the same anchor in an OPP-1201/OPP-1205 row. `OBS-1310` is mapped to OPP-902 in Part 2 and OPP-1103 in Part 3. The OPP-1204 Video 13 citation and OPP-601/OPP-701 composite row also have documented mismatches. None is treated as corroboration here.
7. **STREAM-011:** transcript coverage is shorter than the supplied duration; visual sampling is sparse. `OBS-1504` includes `00:29:35` outside its header. `OBS-1506` does not establish whether an alert is a provider cap or whether outputs were missing. A Part 3 `OPP-1101` Video 15 citation lacks a matching observation.
8. **STREAM-012:** the transcript endpoint is short of supplied duration. `OBS-1606` includes interval edges beyond its sampled visual window; `OBS-1608` omits later parallel-lane detail from its header. Neither the reported disk use nor CCTV causation is established by the report mapping alone.
9. **STREAM-013:** canonical video ID `JkJC8FTo0NQ` and conflicting intake URLs are recorded in metadata; the report's transcript endpoint is 26 seconds short of its supplied duration. Do not mix new `OPP-1703` (`OBS-1707`, provider cost) with existing `OPP-601` evidence mapped from `OBS-1703` (resource observations). `OBS-1702`/`OBS-1704` conclusions also retain attribution/style caveats.
10. **Archive provenance:** some reports were provided inline or lack a recoverable original attachment filename/byte comparison. The `gemini-raw-analysis.md` file is the repository archive target, but its attachment identity should not be overstated where metadata does not establish it.
11. **Relationship scope:** related-opportunity annotations vary in specificity. A linked ID is a lead for comparison, not a finding of duplication. “Repeated” labels and same-creator recurrence are report-supplied, not independent samples.

## Part 9 — Phase 4 readiness

**Ready to proceed to opportunity ranking after Project Director review**, with the following handling rules:

- Keep all 87 opportunities separate and `DISCOVERED / UNVALIDATED` during this phase.
- Treat the relationship matrix as a map of candidates for comparison, not as a merge plan or score.
- Do not count mismatched/carry-forward references as independent support or use them to inflate recurrence.
- Preserve the source-specific uncertainty and cross-reference caveats when comparing opportunities.

This document does **not** rank, validate, approve, reject, merge, delete, or select any opportunity or project. Ranking is a separate Phase 4 decision.
