# Independent desk review — STREAM-010

> **Review boundary:** This is an internal audit of the supplied Gemini report, not independent verification of either source video. The reviewer did not watch the videos, inspect frames, receive the underlying transcript/caption files, access provider accounts, or test the named software. Quotes, UI states, visual defects, timestamps, credit amounts, and technical claims below remain report-level claims unless explicitly identified as a calculation from the report's own values. No external documentation or market research was performed for this review.

- **Source report:** `xqc_forensic_analysis_videos_13_and_14.md`, archived unchanged as [gemini-raw-analysis.md](gemini-raw-analysis.md); byte comparison and SHA-256 are recorded in [metadata.md](metadata.md).
- **Review date:** 2026-12-19 (UTC).
- **Review statuses:** `PARTIALLY SUPPORTED` means the report supplies a timestamped account that could support a narrow event if accurate; it is not source verification. `INFERRED` marks an interpretation or product-gap hypothesis. `REQUIRES VERIFICATION` means a material claim cannot be assessed from the report or its stated coverage. No item is marked accepted as independently verified evidence.

## A. Coverage

### What the report says it inspected

The report claims complete spoken transcripts for both videos and targeted multi-frame visual inspection at low rates. It explicitly says full 60 fps frame-by-frame inspection was not performed. The transcript method (platform captions versus audio transcription), speaker diarisation method, and frame-extraction procedure are not stated.

| Video | Claimed transcript interval | Claimed visual windows and rates | Visual windows as a share of supplied duration | Approximate samples at stated rates |
|---|---|---|---:|---:|
| 13 (`U2OC2o0ecRI`) | `00:00:00`–`02:21:40` | `12:46`–`14:10` at `0.06` fps; `50:50`–`55:00` at `0.04` fps; `02:09:10`–`02:13:20` at `0.04` fps | `584 / 8,518.466 s` = **6.86%** | roughly **25** |
| 14 (`de6EZdLnBkU`) | `00:00:00`–`01:23:10` | `02:22`–`03:20` at `0.07` fps; `22:40`–`25:00` at `0.05` fps; `45:50`–`48:45` at `0.04` fps | `373 / 5,008.933 s` = **7.45%** | roughly **18** |

These percentages and sample counts are desk-review arithmetic from the report's own durations, windows, and rates. Endpoint inclusion can change a frame count by one; they are not claims that the frames were actually viewed here. Across the two videos, the windows total `957` seconds of `13,527.399` seconds (about **7.07%**) and roughly **43** samples.

The report lists the following non-sampled visual spans:

- **Video 13:** `00:00`–`12:45`, `14:11`–`50:49`, `55:01`–`02:09:09`, `02:13:21`–`02:21:58`.
- **Video 14:** `00:00`–`02:21`, `03:21`–`22:39`, `25:01`–`45:49`, `48:46`–`01:23:29`.

“Inaccessible / Skipped” is therefore not evidence of an external access failure; the report describes intervals outside its sampling plan. Low-rate sampling also leaves gaps *inside* each window, so it cannot establish continuous UI state, a persistent defect, or that something was absent between frames.

### Transcript endpoint discrepancies

- **T-1 — Video 13:** The supplied decimal duration is `8,518.466` seconds (`2:21:58`), while the claimed transcript ends at `02:21:40` (`8,500` seconds), a difference of `18.466` seconds. The report's skipped-span list nevertheless runs through `02:21:58`. Using the displayed rounded timestamps, the shortfall is about 18 seconds. The report's “100%” transcript claim and its endpoint list cannot both be read as exact full-duration coverage.
- **T-2 — Video 14:** The supplied decimal duration is `5,008.933` seconds (`1:23:29`), while the claimed transcript ends at `01:23:10` (`4,990` seconds), a difference of `18.933` seconds. The skipped-span list runs through `01:23:29`. Using displayed rounded timestamps, the shortfall is about 19 seconds. This is preserved rather than rounded away.

### Modality versus the report's own windows

The following comparison uses only the report's labels and coverage plan; it does not establish what the source contains.

| Observation group | Desk-review coverage assessment |
|---|---|
| OBS-1301, OBS-1302, OBS-1304, OBS-1305, OBS-1307, OBS-1308, OBS-1309, OBS-1405, OBS-1406, OBS-1407 | All listed timestamps are outside the stated visual windows. Their evidence is transcript/audio-based, even where a general problem statement sounds visual or technical. |
| OBS-1303, OBS-1306, OBS-1402 | The complete observation interval lies inside a stated visual window. This supports only the report's claim of sampled visual inspection; it does not prove continuous state or independent accuracy. OBS-1306's reset claim is nevertheless reported through speech without before/after state evidence. |
| OBS-1310 | The main visual claims through `02:13:20` are inside the third Video 13 window, but the observation header continues to `02:14:00`; `02:13:21`–`02:14:00` is transcript-only under the report's skipped-span list. |
| OBS-1401 | `02:00`–`02:21` is transcript-only; `02:22`–`03:20` is inside the first Video 14 window. The block's combined “visual + audio” label must not be applied to the opening interval. |
| OBS-1403 | Most header timestamps are transcript-only. Only `46:00` in the header overlaps a stated visual window. Evidence anchors `47:55` and `48:45` are inside that window but absent from the header; `01:13:50` is outside all windows and also absent from the header. |
| OBS-1404 | Only `22:40`–`25:00` of the `22:15`–`25:55` header interval overlaps a stated visual window. The remaining listed intervals are transcript-only. |

Thus the report does not claim full visual coverage, but several observation blocks and Part 3 phrases (“visual verified!”) give stronger coverage than the sampling plan supports. The detailed per-observation modality notes are in [findings.md](findings.md).

### Wider scope claims

The header's assertions about all 14 videos, `~13h 53m` combined runtime, and absence of `a_developer` are not derivable from these two videos alone. Earlier stream records exist, but this import did not independently inspect their footage or recompute the full series total. Those claims remain open and unverified.

## B. Evidence quality

### Timestamp and quotation assessment

Every one of the 17 observation blocks has a timestamp, which is a useful baseline. However, timestamps are not consistently aligned with the stated visual windows, and some evidence anchors occur outside the observation header. Part 3 often selects a subset of Part 2 anchors; those subsets are retained in [findings.md](findings.md), not treated as corrections.

Quote attribution must remain differentiated:

- **xQc speech:** OBS-1301, OBS-1302, OBS-1304, OBS-1305, OBS-1307, OBS-1309, OBS-1401, OBS-1403–OBS-1407, among others.
- **Reported agent/Codex responses:** OBS-1310 and especially OBS-1402. A quoted agent statement is not an independent job-system record or proof of the underlying technical event.
- **Viewer chat:** OBS-1302 explicitly describes chat-supplied rendering terms. Chat suggestions are not confirmed technical problems or authoritative feature documentation.
- **On-screen UI/text:** OBS-1303, OBS-1306, OBS-1401, and OBS-1402 are described as visually inspected, but only sparse samples are claimed. UI text read from a sample is not equivalent to a continuous screen recording or a practical test.

No other observation should be promoted from a chat comment or spoken aesthetic judgement to a confirmed technical defect without source review.

### Observation-by-observation support assessment

| Observation | Desk-review assessment | Reason |
|---|---|---|
| OBS-1301 | PARTIALLY SUPPORTED | A reported cost-policy concern is timestamped, but no token/billing record or hard-stop behaviour is supplied; estimates differ from Part 3. |
| OBS-1302 | REQUIRES VERIFICATION | The report relies on chat suggestions and spoken characterisations; technical validity of the named terms and the claimed missing linter are not established. |
| OBS-1303 | PARTIALLY SUPPORTED | A bespoke dashboard is described within a sampled window; the claim that coding tools inherently lack dashboards is an inference, and the dashboard is an existing workaround. |
| OBS-1304 | REQUIRES VERIFICATION | Z-fighting is discussed in audio-only intervals with no inspected defect frames or saved scene. |
| OBS-1305 | PARTIALLY SUPPORTED | A reported interruption and unwanted carpet result are described, but actual queue behaviour and causality are not shown. |
| OBS-1306 | REQUIRES VERIFICATION | Firewall and reset issues are separate; the reset claim lacks before/after evidence and Part 2/Part 3 classifications differ. |
| OBS-1307 | INFERRED | Manual de-branding is described, but legal compliance and the need for an automated rights scanner are hypotheses. |
| OBS-1308 | PARTIALLY SUPPORTED | Two custom test-room patterns are reported; the absence of reusable templates and the proposed bundling are not demonstrated. |
| OBS-1309 | PARTIALLY SUPPORTED; MAPPING REQUIRES REVIEW | A version-comparison request is reported, not an actual overwrite; Part 2 and Part 3 name different existing opportunity IDs. |
| OBS-1310 | REQUIRES VERIFICATION | Visual claims are sparsely sampled, the header extends beyond the window, and Part 2/Part 3 map the observation to different existing records. |
| OBS-1401 | PARTIALLY SUPPORTED | A credit error and credit cards are reported, but no invoice, USD conversion, or verified plan pricing is supplied; the opening interval is transcript-only. |
| OBS-1402 | REQUIRES VERIFICATION | The agent's quoted response is specific, but final job state, credit consumption, cancellation, and refunds are unknown. |
| OBS-1403 | PARTIALLY SUPPORTED | A storyboard/shot-splitting preference is expressed, but modality and timestamp mismatches weaken the visual-defect account; the product pipeline goes beyond it. |
| OBS-1404 | PARTIALLY SUPPORTED | Reference-forgetting and manual `yt-dlp` are reported, with only partial visual overlap; the existence of a board/clipper gap is not established. |
| OBS-1405 | PARTIALLY SUPPORTED | Spoken audio/subtitle complaints are timestamped, but no stems, subtitle file, or generator output is supplied. |
| OBS-1406 | REQUIRES VERIFICATION | One audio-only fullscreen complaint does not identify a player or reproduce the defect; “keeps” conflicts with “One-time.” |
| OBS-1407 | REQUIRES VERIFICATION | The poker example lacks the actual hand/rules context and is audio-only; it overlaps OBS-1403 with a different classification. |

### Direct observations versus inferences

The report sometimes does separate a reported action from Gemini's interpretation, but the “Problem” lines frequently generalise beyond that action:

- A dashboard being built does not prove that all coding tools lack native observability (OBS-1303).
- A spoken z-fighting complaint does not prove coplanar geometry or that a `< 1 mm` detector will work (OBS-1304).
- Manual de-branding does not prove DMCA compliance or the reliability of automated logo/color detection (OBS-1307).
- A request for version galleries does not demonstrate overwritten models or rollback loss (OBS-1309).
- A credit display does not establish a USD price or actual charge (OBS-1401).
- An agent saying jobs may continue does not establish that cancellation failed or that credits were consumed (OBS-1402).
- A preference for shorter shots does not establish that automatic splitting, re-rolling, or FFmpeg stitching is feasible or preferred (OBS-1403).

These distinctions are why the original Gemini classifications are preserved but are not treated as repository validation.

## C. Opportunity quality

### New source-issued records

- **OPP-1301 (OBS-1302):** The chat-advice episode logically motivates a reality-check/linter hypothesis. It does not establish which terms are invalid, which UE5/Blender versions apply, or that a linter would improve prompts. The proposed extension to OPP-1202 is a related relationship, not proof of duplication or demand.
- **OPP-1302 (OBS-1304):** The z-fighting discussion is a plausible lead for a mesh preflight check. The report supplies no visual confirmation at the cited times, no mesh data, and no basis for the `< 1 mm` threshold. Blender and UE5 detection are separate technical problems.
- **OPP-1303 (OBS-1307):** Manual de-branding supports a workflow lead, but the proposal goes well beyond the footage by promising asset/text/logo/color scanning and “compliant” substitutions. Legal review and recognition accuracy are unresolved; names, logos, palette, and signage should not be assumed to have one cause.
- **OPP-1304 (OBS-1308):** The two custom test-room patterns support a reusable-template hypothesis. Audio foley and lighting behaviour are distinct workflows, and bundling them with OPP-1203 is a product-design assumption rather than an observed requirement.
- **OPP-1401 (OBS-1402):** The quoted remote-job message is a strong verification lead, but the report does not show the jobs' outcome or a failed cancellation request. Exact model/resolution/duration/USD confirmation and `job_id` tracking require provider-specific API support; Low complexity is not established.
- **OPP-1402 (OBS-1403, with OBS-1406/OBS-1407 as components):** The preference for storyboards and per-shot re-rolls is a coherent workflow lead. Automatic splitting, cheap drafts, selective re-rolls, final stitching, a preview modal, and domain-rule checking are proposed extensions, not observed capabilities. Part 4's market and “directly validated” language is unsupported.
- **OPP-1403 (OBS-1404):** Typed reference slots address a reported organisation problem. The proposal's *Camera* slot versus the problem's *Environment* slot, timestamp clipper behaviour, required-field rules, and `yt-dlp` rights/terms need review. Pairing with OPP-1402 is a proposal, not evidence of integration demand.
- **OPP-1404 (OBS-1405):** The audio/subtitle complaints support a post-production lead, but clean-stem extraction, dub replacement, music ducking, and ASS styling are not shown to be available or necessary in the exact workflow. Audio and subtitle formatting may need separate validation.

### Repository-assigned OP-007 (OBS-1309)

The versioned `v1`…`vN` gallery/rollback idea is related to, but not identical with, OPP-603's asset showroom, OPP-904's upload manifest, and OPP-1105's selective asset pinning. Because Part 2 names OPP-603/OPP-904 while Part 3 cites OPP-1201/OPP-1205 at `01:22:00`, the import preserves both mappings and records OP-007 as a repository-assigned candidate rather than inventing `OPP-1309` or silently choosing a mapping. Its distinctness and any possible duplicate relationship require human review; it remains DISCOVERED / UNVALIDATED.

### Existing records and composite rows

- **OPP-02:** OBS-1301 and OBS-1401 add report-only spend-policy and credit-conversion leads. They do not verify the Part 3 `$8,708+` total, `470`/`1,680` credit figures, or a universal notification policy.
- **OPP-701 / OPP-1001 / OPP-601:** OBS-1305 explicitly proposes queued feedback inside OPP-701/OPP-1001. It supports only a related task-queue hypothesis for OPP-701. OPP-1001's heartbeat/context-budget scope is not demonstrated, and OPP-601's RAM/USB resource governor receives no new resource evidence from this observation.
- **OPP-901:** OBS-1303 is a direct report-only example of a bespoke local dashboard. It does not prove the claimed four-video recurrence or absence of alternatives.
- **OPP-1203 / OPP-1004 / OPP-03:** OBS-1306's reset aspect relates to OPP-1203; its firewall aspect relates to OPP-1004 and, more generally, Windows preflight OPP-03. Part 3's combination of tuner, reset, and firewall in one OPP-1203 row is not treated as a single technical problem.
- **OPP-1103 / OPP-902:** OBS-1310 is mapped to OPP-902 in Part 2 but appears in a malformed `OPP-1103 + OBS-1310` Part 3 row. Both existing records are cross-referenced without choosing a mapping or creating `OPP-1310`.
- **OPP-1202 / OPP-1104:** OBS-1302 explicitly names OPP-1202 as an extension target; OPP-1104 remains a possible overlap from prior records. No new OPP-1202 corroboration is inferred from Part 3's broad `#8`–`#13` citation.
- **OPP-1204:** Part 3's `#13: 01:18:00` anchor coincides with OBS-1304's z-fighting discussion, not an observation of visual playtest recording. It is not counted as new OPP-1204 evidence.
- **OPP-1201 / OPP-1205:** Part 3's `#13: 01:22:00` citation belongs to OBS-1309's model-version request and does not support loop installation or forgotten corrections. It is flagged, not appended as corroboration.
- **OPP-1003 / OPP-1101, OPP-702 / OPP-1106:** Their Part 3 citations refer only to earlier videos (`#10`–`#12`, `#7`, `#11`); no STREAM-010 evidence is attributed to them.

### Market-demand and solution-scope claims

Part 4 says Video 14's views “directly validate” a market, calls OPP-901 “most validated,” and claims “zero GPU/backend costs” for a proposed web app. View counts measure neither user need nor willingness to pay, and hosting choice does not establish zero infrastructure cost. Recurrence across one creator's stream series is not market validation. All proposed solutions remain unvalidated, and no application or skill is approved.

## D. Technical context

### Features and alternatives mentioned by the report

The following are **report-mentioned tools, workflows, or proposed components only**. Their capabilities, current versions, availability, and suitability were not independently checked.

| Named item | What the report says / why it matters to the audit |
|---|---|
| `MDR · Production monitor` at `127.0.0.1:4761` | A bespoke localhost dashboard with asset cards, counts, Blender previews, and activity feed (OBS-1303). It is an existing workaround and a counterexample to any blanket claim that no dashboard tooling exists. |
| UE5 `Visual controls` overlay and Blender prop previews | Report describes camera/grade/light/render controls and live previews (OBS-1303/OBS-1306). Native debug/tuning alternatives and the exact engine version were not checked. |
| Windows Defender Firewall | A popup reportedly interrupts gameplay at `51:15` (OBS-1306). Publisher/network-scope behaviour and any launch-preflight remedy require practical testing. |
| ElevenLabs SFX waveform player | Report identifies `sfx_room_hum_v1_sound_18` at `02:09:35` (OBS-1310). No provider capability or audio outcome was tested. |
| Kling 4.5 / Kling 4.0 and credit UI | Report describes plan errors, credit prices, remote jobs, and a possible dashboard/refund outcome (OBS-1401/OBS-1402 and Part 5). Official plan terms, model identifiers, async cancellation APIs, and invoices remain unchecked. |
| YouTube and `yt-dlp` | Report describes manually extracting frames from a YouTube motion reference (OBS-1404). Timestamp precision, terms, rights, and reliability were not tested. |
| FFmpeg | Proposed for final stitching in OPP-1402 and audio/subtitle wrapping in OPP-1404. Codec/filter support and the actual pipeline were not tested. |
| MediaPipe / OpenPose | Proposed for hand/finger keypoint validation in OBS-1310/OPP-902. Keypoint count alone may not establish anatomical correctness; practical rendered-view testing is required. |
| Vercel | Named as a hosting choice for proposed web apps and as “free-tier” in Part 4. No deployment, pricing, or backend-cost assessment was performed. |
| `Gauntlet Loop`, `Pstack` | Appear only in carried-forward Part 3 material, not as new STREAM-010 observations. No new licence, installation, or capability claim is made here. |

Prior repository records contain some earlier documentation research, but this review did not re-check those external sources. They are not represented as a current competitor or official-documentation survey.

### Potentially incorrect or overly broad claims to keep open

- “Coding tools ship none natively” (OBS-1303) is broader than the report's own bespoke-dashboard example.
- “Reset all fails” (OBS-1306) is a spoken report of a state problem, not a demonstrated before/after test; the firewall popup is a separate issue.
- “Cancelling chat did not stop remote jobs” (OBS-1402) is based on an agent message; actual remote cancellation and final job state are unknown.
- “DLSS 5,” “8K micro textures,” “non-reciprocal BSDF,” and similar terms require version-specific official documentation before being labelled nonexistent, obsolete, or FPS-destroying (OBS-1302).
- A `< 1 mm` coplanar-face threshold (OPP-1302) is an untested technical parameter, not an established UE5/Blender rule.
- “DMCA De-Branding” tooling (OPP-1303) cannot be assumed to produce legal compliance from names, colors, logos, or textures alone.
- Hand keypoint count / silhouette validation (OPP-902 extension) does not by itself prove correct anatomy, rigging, or PBR realism.
- Credits-to-USD conversion (OPP-02/OPP-1401) requires provider-specific, time-dependent pricing and account context; displayed credit totals are not invoices.
- “Zero GPU/backend costs,” “directly validated,” and “most validated” in Part 4 are unsupported marketing/technical conclusions.

### Questions requiring official documentation or practical testing

1. What exact UE5 and Blender versions were used, and which rendering terms/features exist in those versions?
2. Does the generated `Visual controls` panel expose working reset/default-state behaviour, and can snapshot/restore defaults be verified automatically?
3. What Windows Firewall publisher/network-scope behaviour occurred, and would a launch preflight prevent the interruption without weakening security?
4. Can the target UE5/Blender scene be inspected for coplanar geometry, and what threshold and false-positive rate are acceptable?
5. What provider APIs expose Kling model versions, prices, job IDs, cancellation status, and refunds? What happened to the four reported jobs?
6. Can an AI-video workflow split, draft, re-roll, and stitch shots while preserving references and audio? What FFmpeg codecs/filters and rights are involved?
7. Can MediaPipe/OpenPose or another validator reliably assess rendered hands without false passes, and what does an adversarial critic add?
8. What existing engine debug menus, live-editing tools, asset browsers, version-control systems, audio/subtitle tools, and screen-recording workflows already meet each narrow need?
9. What do provider invoices and plan terms actually show for the reported credit and dollar amounts?

No official documentation was consulted for this review; these are validation questions, not answers.

## E. Consistency and cross-stream research

### IDs and mappings

- The 17 observation IDs are unique: `OBS-1301`–`OBS-1310` and `OBS-1401`–`OBS-1407`. No observation ID is duplicated or renumbered.
- The eight new source-issued opportunity IDs `OPP-1301`–`OPP-1304` and `OPP-1401`–`OPP-1404` were absent from the pre-import register. They are preserved exactly.
- `OP-007` is the next unused repository-assigned ID after OP-001–OP-006 and is used only for the distinct OBS-1309 candidate. It is explicitly not represented as a source-issued `OPP-1309`.
- No `OPP-1310`, `OPP-1406`, or `OPP-1407` opportunity is invented. `OBS-1310` appears inside a malformed Part 3 label; OBS-1406 and OBS-1407 are components of OPP-1402.
- Existing IDs are not renumbered or merged. Part 3 contains 18 consolidated rows, including earlier-stream IDs; it is not interpreted as 18 new opportunities.

### Timestamp and reference discrepancies retained

- **T-3 — OBS-1310 coverage tail:** Header ends `02:14:00`; visual window ends `02:13:20`, and the report declares `02:13:21`–`02:21:58` transcript-only.
- **T-4 — OBS-1401 opening:** Header begins `02:00`; first visual window begins `02:22`.
- **T-5 — OBS-1403 header/evidence:** Header omits evidence anchors `47:55`, `48:45`, and `01:13:50`; only `46:00` in the header overlaps a visual window. Part 3 includes `47:55`, which is not in the header.
- **T-6 — OBS-1404 range:** Header ends the reference interval at `25:55`; evidence/Part 3 use `25:45`. Only `22:40`–`25:00` is visually sampled.
- **T-7 — OBS-1308 / OPP-1304:** Part 2 lists three separate audio intervals; Part 3 presents `01:18:30`–`01:54:50` as one range. The gaps are not filled in as evidence.
- **T-8 — OBS-1309 mapping:** Part 2 proposes OPP-603/OPP-904; Part 3 cites OPP-1201/OPP-1205 at `#13: 01:22:00`. Both are retained; OP-007 is repository-assigned pending review.
- **T-9 — OBS-1310 mapping:** Part 2 names OPP-902; Part 3 uses `OPP-1103 + OBS-1310`. No consistent single mapping is supplied.
- **T-10 — OBS-1310 internal times/outcome:** Coverage places the agent self-audit claim at `02:11:15`, while the observation quotes xQc at `02:10:55`; Part 1 mentions a `V5` note at `02:13:20`, while Part 5 says the final `V6` outcome is unknown. None is silently reconciled.
- **T-11 — OBS-1306 / OPP-1203:** Part 2 labels the combined observation `OBSERVED`, impact `Medium`; Part 3 labels OPP-1203 `CONFIRMED`, impact `High`. Reset and firewall are also separate technical topics.
- **T-12 — OBS-1301 / OPP-02:** Part 2 gives impact `Medium`, complexity `Low`; consolidated OPP-02 gives impact `High`, complexity `Medium`.
- **T-13 — OBS-1402 / OPP-1401:** Part 3 says “visual verified!” and Part 2 says `Repeated`/`Low` complexity, but the report supplies no final job outcome, second instance, or provider cancellation test.
- **T-14 — OBS-1403 / OBS-1407:** The poker event overlaps around `13:10`–`13:20`, but OBS-1403 is `CONFIRMED` and OBS-1407 is `OBSERVED`; the actual poker rules context is unspecified.
- **T-15 — OBS-1406:** The quote says “keeps bugging out,” while frequency is `One-time`.
- **T-16 — OPP-1202:** Part 3 cites `#8`–`#13` but gives a specific `#12` anchor and no distinct new #13 observation for this row. OBS-1302 is related-only here.
- **T-17 — OPP-1204:** Part 3's `#13: 01:18:00` aligns with OBS-1304's z-fighting discussion, not a visual-playtest-recorder observation.
- **T-18 — OPP-601 + OPP-701:** The #13 `45:20` citation belongs to OBS-1305's chat-feedback/queue issue. It is not resource-governor evidence for OPP-601.
- **T-19 — Part 4:** “Directly validated,” “most validated,” market-size, and zero-cost statements are not supported by the report's observations or by this desk review.
- **T-20 — series scope:** The all-14-video runtime, `a_developer` absence, and cumulative spend statements are not independently derived from this two-video attachment.
- **T-21 — OBS-1307 / OPP-1303:** Part 3 says `Severance`→`Annex`/`Hank`; Part 2 gives the manual name/palette actions but does not supply the same `Annex` wording.
- **T-22 — OBS-1404 scope:** The problem lists an *Environment* reference while the proposed slot list says *Camera*. This is retained as an unresolved scope difference, not corrected.

### Comparison with existing repository records

Only comparisons against records that actually exist were made:

- **OPP-901** already covers bespoke live-agent dashboards from STREAM-007/008/009. OBS-1303 adds a report-only Video 13 example; it does not prove the claimed four-video pattern or market demand.
- **OPP-02** already covers spend visibility across earlier streams. OBS-1301 and OBS-1401 add notification-policy and credit-conversion leads, not verified invoices or a universal total.
- **OPP-701** already covers multi-provider task coordination; OBS-1305 adds a checkpoint-queue lead. OPP-1001 and OPP-601 remain related but are not silently assigned the same evidence.
- **OPP-1103** and **OPP-902** already cover character/3D QA from earlier streams. OBS-1310 adds a related hand/anatomy/self-audit lead with an unresolved source mapping.
- **OPP-1203** already covers live tuning from STREAM-009; OBS-1306 adds a reset-defaults lead. The firewall aspect is related to OPP-1004, not merged into the tuner.
- **OPP-1202** and **OPP-1104** already cover prompt terminology/style translation. OPP-1301 is a related but distinct buzzword-linter candidate; no duplicate is created.
- **OPP-1204** and **OPP-401** already cover visual/voice playtest feedback. OPP-1304's sensory test strips are related workflow tools, not assumed duplicates.
- **OPP-603**, **OPP-904**, and **OPP-1105** already cover asset showcases, upload manifests, and asset pinning. OP-007 is cross-linked to all three and to the conflicting OPP-1201/OPP-1205 reference; no record is merged.
- The new AI-video opportunities **OPP-1401–OPP-1404** have no equivalent canonical records in the pre-import repository. That is a repository uniqueness observation, not evidence of a market gap.
- **OPP-1003/OPP-1101**, **OPP-702/OPP-1106**, and other earlier-only Part 3 rows receive no new STREAM-010 evidence.

No existing opportunity status was changed, and recurrence across these records is not treated as proof of demand.

## F. Source unresolved questions and review limits

The report's four Part 5 questions remain open and are reproduced in [metadata.md](metadata.md):

1. Whether `a_developer` appears in another xQc stream series or older VOD archive.
2. Whether the four reported `1,680`-credit remote Kling jobs completed, failed, or were manually refunded.
3. Whether the final `Glock 19` / hand anatomy iteration fixed or superseded the reported defect.
4. The actual cumulative provider/invoiced total across all 14 streams.

### Checks not performed

- No source footage, transcript, captions, frames, or provider/account records were independently inspected.
- No official documentation, competitor/market survey, legal review, software test, prototype, or practical feasibility test was performed.
- No existing opportunity was validated, approved, merged, deleted, or moved lifecycle folder.
- Link, ID, raw-file, diff, and repository checks are reported separately after the import validation run.

All newly created opportunity records remain **DISCOVERED / UNVALIDATED**. The desk review's internal consistency findings do not constitute footage verification or product validation.
