# Report-only findings — STREAM-010

> **Evidence status:** These entries structure claims in the supplied Gemini report. Neither source video, its transcript, nor any frame was independently reviewed. “Evidence modality” describes what the report says was used, not what this reviewer observed. Gemini's `CONFIRMED`, `OBSERVED`, and `INFERRED` labels and its impact/frequency/complexity estimates are preserved as **source classifications and estimates**, not repository validation.

The raw, unchanged report is [gemini-raw-analysis.md](gemini-raw-analysis.md). The coverage audit is [analysis-review.md](analysis-review.md); the canonical opportunity mapping is [opportunities.md](opportunities.md).

## Observation index

| Observation | Video | Timestamp(s) as supplied | Person | Related opportunity ID(s) / handling |
|---|---|---|---|---|
| OBS-1301 | 13 | `00:00`–`00:08`, `11:30`–`11:48`, `02:20:15`–`02:20:35` (audio) | xQc | Existing OPP-02; related OPP-1401/OPP-1402 |
| OBS-1302 | 13 | `06:40`–`08:50`, `23:40`–`24:15`, `36:20`–`37:45`, `43:10`–`44:45` (audio) | xQc | New OPP-1301; related existing OPP-1202/OPP-1104 |
| OBS-1303 | 13 | `12:46`–`14:10` (visual + audio) | xQc | Existing OPP-901; related OPP-1001/OPP-10 |
| OBS-1304 | 13 | `31:35`–`31:55`, `34:40`, `01:07:20`, `01:17:50`–`01:18:10`, `01:25:25` (audio) | xQc | New OPP-1302; related OPP-09/OPP-1204 |
| OBS-1305 | 13 | `41:08`, `45:20`–`45:45` (audio) | xQc | Existing OPP-701; related OPP-1001/OPP-601 (not resource evidence) |
| OBS-1306 | 13 | `50:50`–`55:00` (visual + audio) | xQc | Existing OPP-1203 (reset) and OPP-1004 (firewall); related OPP-03 |
| OBS-1307 | 13 | `59:10`–`01:01:40` (audio) | xQc | New OPP-1303; related OPP-1104/OPP-205 |
| OBS-1308 | 13 | `01:18:30`–`01:19:50`, `01:31:40`–`01:36:30`, `01:41:40`–`01:54:50` (audio) | xQc | New OPP-1304; related OPP-1203/OPP-1204/OP-004 |
| OBS-1309 | 13 | `01:22:00`–`01:23:40` (audio) | xQc | Repository-assigned OP-007; related OPP-603/OPP-904/OPP-1105/OPP-1201/OPP-1205 |
| OBS-1310 | 13 | `02:09:10`–`02:14:00` (visual + audio) | xQc | Existing OPP-1103 and OPP-902; mapping conflict preserved |
| OBS-1401 | 14 | `02:00`–`03:20` (visual + audio) | xQc | Existing OPP-02; related OPP-1401/OPP-1402 |
| OBS-1402 | 14 | `22:40`–`25:00` (visual + audio) | xQc | New OPP-1401; related OPP-02/OPP-1402 |
| OBS-1403 | 14 | `00:30`, `04:15`, `13:10`–`14:50`, `36:40`, `40:00`–`40:30`, `42:33`–`42:45`, `46:00`, `49:03`, `01:12:02`, `01:19:40`–`01:23:10` (visual + audio) | xQc | New OPP-1402; related OPP-1403/OPP-02; overlaps OBS-1407 |
| OBS-1404 | 14 | `15:40`–`15:55`, `22:15`–`25:55`, `37:22`, `40:00` (visual + audio) | xQc | New OPP-1403; related OPP-1402/OPP-1202 |
| OBS-1405 | 14 | `21:30`, `26:10`, `30:50`, `41:55`–`42:05`, `57:50`–`58:05` (audio) | xQc | New OPP-1404; related OPP-1402/OP-004 |
| OBS-1406 | 14 | `09:20` (audio) | xQc | Component of new OPP-1402; no separate source opportunity ID |
| OBS-1407 | 14 | `13:10`–`13:25`, `29:20` (audio) | xQc | Component of new OPP-1402; overlaps OBS-1403 |

## Video 13 — `U2OC2o0ecRI`

## OBS-1301

- **Timestamp (as supplied):** `00:00`–`00:08`, `11:30`–`11:48`, `02:20:15`–`02:20:35` (audio); evidence also cites `00:00`, `11:30`, and `02:20:20`.
- **Person involved:** xQc.
- **Category (Gemini):** D (AI UX / budget control).
- **Problem or event:** The report says xQc objects to an agent monitoring tokens as though it were managing his finances, then later admits that maximum persistent mode used far more than lower settings. Gemini interprets this as a lack of configurable spend-interrupt policies (`silent-burn`, `warn-at-threshold`, `hard-stop`).
- **Evidence modality:** Audio / transcript claim. All three timestamp groups are outside Video 13's stated visual windows; the report does not supply a billing record.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Quote: *"stop pocket watching my tokens, I didn't ask you to do my finances, I didn't hire you to be my accountant"* (`00:00`, `11:30`). Later admission at `02:20:20` that maxed-out persistent mode burned far more than lower settings.
- **Potential solution (as reported):** Add a **`Spend Notification Policy`** (`Silent` / `Digest` / `Warn` / `Hard-Stop`) to existing **OPP-02** (Multi-Provider Spend Monitor).
- **Limitations:** No token usage, invoice, account mode, threshold, or actual hard-stop behaviour is shown. “Repeated” is not independently counted. Part 3's consolidated OPP-02 row instead labels the opportunity `CONFIRMED`, impact `High`, complexity `Medium`; that difference is retained rather than reconciled. The listed intervals are transcript-only under the report's own coverage plan.
- **Related opportunity IDs:** Existing OPP-02; related new OPP-1401 and OPP-1402 for async-job and video-cost controls, without assuming they are the same problem.

## OBS-1302

- **Timestamp (as supplied):** `06:40`–`08:50`, `23:40`–`24:15`, `36:20`–`37:45`, `43:10`–`44:45` (audio); evidence also cites `24:10` and `44:40`.
- **Person involved:** xQc; viewer chat is described as the source of the suggested terms.
- **Category (Gemini):** A (Missing functionality) / E (Prompt quality & misinformation).
- **Problem or event:** The report says chat feeds xQc fake, obsolete, or jargon-stuffed rendering advice, including `"DLSS 5"`, `"nanotechnology"`, `"8K micro textures"`, `"non-reciprocal BSDF"`, `"T3 to 0"`, and `"triple S micro"`. xQc reportedly calls one outdated tip *"a dusty book from the Library of Alexandria"* and catches a gibberish prompt. Gemini infers a need for an automated buzzword/hallucination linter.
- **Evidence modality:** Audio / transcript claim, including reported chat content. None of the listed intervals overlaps a stated visual window.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `High` · Frequency `Repeated` (`#11`, `#12`, `#13`) · Complexity `Low`.
- **Supporting details (as reported):** The listed buzzwords and two xQc quotations; Part 3 selects `06:40`–`08:50`, `23:40`–`24:15`, `36:20`, and `44:40` for OPP-1301.
- **Potential solution (as reported):** **`OPP-1301` — Engine-Aware Prompt Buzzword & Reality-Check Linter**, described as an extension to existing OPP-1202 / a Vercel web app that flags nonexistent features and replaces gibberish with verified UE5/Blender flags.
- **Limitations:** Viewer chat is not proof that a technical problem occurred or that a term is invalid. No engine version, official feature list, token count, or linter accuracy is supplied. The claim that non-technical creators generally lack such a linter is an inference. All listed intervals are transcript-only; the `#11`/`#12` recurrence is not independently checked here.
- **Related opportunity IDs:** New OPP-1301; existing OPP-1202 (explicitly named as an extension target) and OPP-1104 (possible overlap, not merged).

## OBS-1303

- **Timestamp (as supplied):** `12:46`–`14:10` (visual + audio).
- **Person involved:** xQc, via the reported `MDR · Production monitor` at `127.0.0.1:4761`.
- **Category (Gemini):** A (Missing functionality — 4th independent prototype!) / C (Agent observability).
- **Problem or event:** The report describes Codex building a bespoke localhost production dashboard and interprets this as the fourth consecutive video in which an agent invented a throwaway dashboard because coding tools supposedly ship none natively.
- **Evidence modality:** Visual + audio claimed; the complete interval falls inside the report's first Video 13 visual window (`12:46`–`14:10`, `0.06` fps).
- **Evidence classification (Gemini):** `OBSERVED` · Impact `High` · Frequency `Repeated` (`#9`–`#13`) · Complexity `Medium`.
- **Supporting details (as reported):** Dashboard text `Active 4 | Done 1 | Blocked 0 | Queued 0`; asset cards `Desk layout`, `Doors & locks`, `Carpet`, `Wall clock`, `Workstation desks`, `Task chairs`, `CRT terminals`; live Blender prop previews and a Codex prompt window labelled `GPT-6.3 Astra Extra High`.
- **Potential solution (as reported):** Further validates existing **OPP-901** (Live Agent Wall + Production Monitor) as a recurring local-app build opportunity.
- **Limitations:** Sparse frames cannot establish a continuous dashboard state or prove that no native alternative exists. The existence of a bespoke dashboard is itself an existing workaround, not proof of a market gap. The model label and all UI text remain report claims. Earlier `#9`–`#12` recurrence is not independently verified.
- **Related opportunity IDs:** Existing OPP-901; related OPP-1001 (heartbeat/context panel), OPP-10 (spatial agent dashboard), and OPP-802 (headless usage visibility), without merging them.

## OBS-1304

- **Timestamp (as supplied):** `31:35`–`31:55`, `34:40`, `01:07:20`, `01:17:50`–`01:18:10`, `01:25:25` (audio); evidence also cites `01:18:00` and `01:25:25`.
- **Person involved:** xQc.
- **Category (Gemini):** C (Developer problems / 3D rendering QA).
- **Problem or event:** The report says z-fighting/flickering meshes recur on vents, metal panels, blue counters, and ceiling grates, and interprets this as coplanar overlapping faces going undetected until human playtesting.
- **Evidence modality:** Audio / transcript claim. None of these times falls in a stated visual window; the report does not provide inspected frames at the cited defect times.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium`–`High` · Frequency `Repeated` · Complexity `Medium`.
- **Supporting details (as reported):** Quote at `31:35`: *"the wall and the back of the metal panel is at the same exact Z location"*; further references at `01:18:00` and `01:25:25`.
- **Potential solution (as reported):** **`OPP-1302` — Automated Coplanar / Z-Fighting Mesh Detector**, a Blender/UE5 preflight script flagging near-zero-offset overlapping faces `< 1 mm` before scene export.
- **Limitations:** This is a spoken visual assessment in the report, not independent visual confirmation. The cause (coplanar faces), the `< 1 mm` threshold, and detection before export are technical hypotheses. No saved scene, mesh, export log, or reproducible test is supplied. “Repeated” is not independently counted.
- **Related opportunity IDs:** New OPP-1302; existing OPP-09 (scene-quality checks) and OPP-1204 (visual playtest feedback) are related but distinct; no equivalence is assumed.

## OBS-1305

- **Timestamp (as supplied):** `41:08`, `45:20`–`45:45` (audio); quote interval `45:20`–`45:35`.
- **Person involved:** xQc.
- **Category (Gemini):** C (Multi-agent focus / queue management).
- **Problem or event:** The report says giving feedback to one chat can distract it from finishing important tasks and produces defects such as scuffed swirly carpets. Gemini interprets this as mid-flight messages interrupting active multi-step agent passes instead of queueing at a checkpoint.
- **Evidence modality:** Audio / transcript claim; both listed times are outside the stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Quote: *"every time you give feedback to one chat only you risk distracting it from finishing important tasks... you end up with scuffed swirly carpets"* (`45:20`–`45:35`).
- **Potential solution (as reported):** **Queued Feedback Mode (`Wait Until Checkpoint`)** inside existing OPP-701 / OPP-1001, so notes append to the next iteration without derailing an active build.
- **Limitations:** The report describes a perception and an outcome, not a measured interruption or proof that a queue is absent. No checkpoint, agent message log, or reproduced defect is supplied. OPP-1001's existing heartbeat/context-budget scope is only a related reference. Part 3's composite OPP-601 + OPP-701 row must not be read as new resource-governor evidence: this observation describes chat feedback, not RAM/USB resource pressure.
- **Related opportunity IDs:** Existing OPP-701 (direct report-proposed extension); related OPP-1001 and OPP-302; OPP-601 is related only through Part 3's composite label, not corroborated by this observation.

## OBS-1306

- **Timestamp (as supplied):** `50:50`–`55:00` (visual + audio); firewall popup at `51:15`; reset claim at `54:50`–`55:00`.
- **Person involved:** xQc.
- **Category (Gemini):** A (Missing functionality — visual proof!) / E (Windows UX).
- **Problem or event:** The report describes a clean UE5 `Visual controls` overlay, a Windows Defender Firewall popup for `Macrodata Refinement / Sift Studios`, and a reported failure of `Reset all` to restore default slider values. It combines two distinct problems: debug-panel reset state and unexpected firewall interruption.
- **Evidence modality:** Visual + audio claimed; the whole interval is inside the second Video 13 visual window (`50:50`–`55:00`, `0.04` fps). The reset failure is reported through speech; no before/after slider-state evidence is supplied.
- **Evidence classification (Gemini):** `OBSERVED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Tabs `Camera`, `Grade`, `Light`, `Render`; controls `FOV`, `Path tracing`, `Parallax`, `Depth gain`, `Lumen`, `Temperature`, `Vignette`, `Reset all`, `Capture`, `Exit`; firewall text `Do you want to allow public and private networks to access this app? Macrodata Refinement / Sift Studios`; quote *"reset all didn't reset it to the correct value"*.
- **Potential solution (as reported):** Include **Snapshot/Restore Defaults verification** in existing OPP-1203 (`F5 Live Tuner`) and add a local **Dev-Firewall / Launch Preflight** check inside existing OPP-1004 (`Safe UE5 Build Wrapper`).
- **Limitations:** A sampled firewall popup does not establish recurrence or that it was unexpected in every run. The reset claim does not independently prove a state bug. Part 3's OPP-1203 row labels the combined issue `CONFIRMED`, impact `High`, complexity `Low`, whereas Part 2 labels OBS-1306 `OBSERVED`, impact `Medium`; the difference is preserved. Firewall and reset behaviour should not be treated as one technical cause.
- **Related opportunity IDs:** Existing OPP-1203 (reset/default-state aspect) and OPP-1004 (firewall/launch-preflight aspect); OPP-03 is a related Windows preflight record, not merged.

## OBS-1307

- **Timestamp (as supplied):** `59:10`–`01:01:40` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** A (Missing functionality) / E (IP / DMCA safety).
- **Problem or event:** After replicating the *Severance* office, the report says xQc manually requests an IP de-branding pass: remove proprietary logos/names such as Lumon, shift the green/orange palette, rename `Milchick` to `Hank`, and break apart cubicles. Gemini infers a need for a structured IP/DMCA checklist and re-skinner.
- **Evidence modality:** Audio / transcript claim; the interval is outside all stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Occasional` · Complexity `Low`–`Medium`.
- **Supporting details (as reported):** Quote: *"remove the logos and things that are proprietary to the show like Lumon"*; palette and name changes as listed above.
- **Potential solution (as reported):** **`OPP-1303` — Game Asset De-Branding & Palette-Shift Audit Tool**, a CLI/agent skill scanning asset names, text/logo textures, and color tokens against a user-supplied banned-IP list and generating compliant substitutions.
- **Limitations:** Manual de-branding does not establish legal compliance or that an automated scanner can make a reliable DMCA determination. Logo/text/color recognition, substitutions, and rights clearance require separate testing and possibly legal review. Part 3 describes `Severance`→`Annex`/`Hank`, while Part 2 does not supply the same `Annex` wording; that discrepancy is retained. The interval is transcript-only.
- **Related opportunity IDs:** New OPP-1303; related existing OPP-1104 (style/prompt compilation) and OPP-205 (lighting/atmosphere presets), without assuming equivalence.

## OBS-1308

- **Timestamp (as supplied):** `01:18:30`–`01:19:50`, `01:31:40`–`01:36:30`, `01:41:40`–`01:54:50` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** A (Missing functionality) / D (Audio & lighting iteration UX).
- **Problem or event:** The report describes two custom test-room patterns: an audio foley corridor and a lighting behaviour gallery. Gemini infers a lack of standardized A/B sensory test corridors in AI-built games.
- **Evidence modality:** Audio / transcript claim; all three intervals are outside the stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Audio corridor: `10` solid floor surfaces × `5` shoe types + `5` carpet weaves + `F4` switcher + `35 Hz` sub-bass rumble knob + `5` escalating ominous tracks. Lighting gallery: `5` side-by-side rooms testing instant-off, fade, motion-sensor, neon flicker, and total darkness with instant revert.
- **Potential solution (as reported):** **`OPP-1304` — Reusable UE5 Audio Foley & Lighting Test-Strip Template**, a drop-in sample corridor with `F4` switcher and 35 Hz/reverb sliders, bundled with OPP-1203.
- **Limitations:** This is a reported manual workflow, not proof that no reusable template exists. Audio foley and lighting behaviour are separate technical workflows bundled under one source ID. UE5 input bindings, audio/reverb controls, template compatibility, and the claimed time saving require practical testing. Part 3 collapses the three intervals into `01:18:30`–`01:54:50`; that continuous-looking range is not treated as continuous evidence.
- **Related opportunity IDs:** New OPP-1304; related OPP-1203 (live tuner), OPP-1204 (playtest recording), and OP-004 (post-playtest audio/pause QA), not merged.

## OBS-1309

- **Timestamp (as supplied):** `01:22:00`–`01:23:40` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** C (Asset version control).
- **Problem or event:** The report says xQc wants earlier intermediate `Hank` character iterations (`v1`/`v2`/`v3`) lined up side by side, rather than having rejected/intermediate models overwritten by an AI pipeline.
- **Evidence modality:** Audio / transcript claim; the interval is outside all stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium`–`High` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Quote: *"I liked it better when he looked like a killer... I like when AI starts to come up with it, just right there, not anything better."*
- **Potential solution (as reported):** Integrate a **Model Version Gallery (`v1`…`vN`)** into existing OPP-603 (Auto-Populating Asset Showroom) and OPP-904 (Content-Hash Manifest).
- **Limitations:** The report shows a request/preference in transcript form, not an actual overwrite, lost rollback, or measured gallery failure. A showroom, upload manifest, and versioned comparison/rollback gallery are related but not automatically the same problem. Part 3 instead places `#13: 01:22:00` in a composite `OPP-1201 + OPP-1205` row, which conflicts with Part 2's OPP-603/OPP-904 proposal. This import preserves both mappings and assigns **OP-007** as a repository-assigned candidate for the distinct version-gallery/rollback workflow; it does not invent a source `OPP-1309` ID or merge any existing record.
- **Related opportunity IDs:** Repository-assigned OP-007; related OPP-603, OPP-904, OPP-1105 (asset pinning/context reset), and the Part 3-only OPP-1201/OPP-1205 mapping conflict.

## OBS-1310

- **Timestamp (as supplied):** `02:09:10`–`02:14:00` (visual + audio); visual details at `02:10:00`–`02:13:20`; ElevenLabs waveform at `02:09:35`; self-audit references at `02:10:55` and `02:11:15`; recovery note at `02:13:20`.
- **Person involved:** xQc and the reported coding agent.
- **Category (Gemini):** C (Self-audit failure / 3D anatomy QA).
- **Problem or event:** The report describes a Glock 19 / first-person hand with a `"thumb tumor"`, fused fingers, flat fingernails, and plastic-like reflections, while the agent reportedly claims a self-audit passed until xQc objects. It also describes an embedded ElevenLabs SFX waveform player.
- **Evidence modality:** Mixed, but only the portion through `02:13:20` lies in the third Video 13 visual window (`02:09:10`–`02:13:20`, `0.04` fps). The header's `02:13:21`–`02:14:00` tail is transcript-only under the report's own skipped-span list.
- **Evidence classification (Gemini):** `OBSERVED` · Impact `High` · Frequency `Repeated` (`#9`, `#11`, `#13`) · Complexity `Medium`–`High`.
- **Supporting details (as reported):** Visual defect descriptions; quote at `02:10:55`: *"why did I have to tell him that your work is shit if he's self auditing?"*; coverage separately places the agent's self-audit claim at `02:11:15`; waveform identifier `sfx_room_hum_v1_sound_18`; `V5 build` recovery note at `02:13:20`.
- **Potential solution (as reported):** Enhance existing **OPP-902** (3D QA Checker) with **Hand/Finger Landmark & Silhouette Validation** using MediaPipe/OpenPose keypoint count checks and a mandatory close-up crop sent to a separate adversarial critic.
- **Limitations:** Sparse frames cannot establish a complete anatomy or material assessment, and the agent's claim is not independent proof of a false pass. The two self-audit timestamps (`02:10:55` and `02:11:15`) are preserved without reconciliation. Part 2 names OPP-902, while Part 3 uses the malformed row `OPP-1103 + OBS-1310`; both are retained. Part 5 says the final `V6` hand outcome is unknown, so the `V5` note does not resolve the final iteration. No `OPP-1310` opportunity ID is invented.
- **Related opportunity IDs:** Existing OPP-1103 (Part 3 character-pipeline mapping) and OPP-902 (Part 2 proposed extension); related OPP-1104 only as a general 3D/style workflow, not merged.

## Video 14 — `de6EZdLnBkU`

## OBS-1401

- **Timestamp (as supplied):** `02:00`–`03:20` (visual + audio); error at `02:22`; question at `03:02`; credit cards at `03:20`.
- **Person involved:** xQc.
- **Category (Gemini):** E (Billing / onboarding friction).
- **Problem or event:** The report says an expired card blocks generation, then xQc upgrades to `57,000` credits and asks what `20` credits costs in money. Gemini infers a need for live USD equivalents beside opaque provider credit counts.
- **Evidence modality:** Mixed. `02:00`–`02:21` is transcript-only; `02:22`–`03:20` falls inside the first Video 14 visual window (`02:22`–`03:20`, `0.07` fps).
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** Quote at `02:22`: *"Kling blocked the generation because your account has 0 credits remaining and 4.5 Preview is unavailable on your current plan."* At `03:02`, xQc asks *"20 credits — how much is that?"* At `03:20`: `10s 480p = 20 credits`, `45s 1080p = 450 credits`, `470 credits total`.
- **Potential solution (as reported):** Extend existing **OPP-02** (Spend Monitor) with **Credits-to-USD Conversion** for video generation APIs (`Kling`, `Runway`, `Veo`, `Sora`).
- **Limitations:** The quoted error, plan state, upgrade, and credit cards are report claims, not an invoice or verified provider pricing. `20 + 450 = 470` is arithmetic on the displayed numbers only; it does not establish USD value or actual charges. The opening interval is not visually inspected. Provider plan terms and price conversion require official documentation and account verification.
- **Related opportunity IDs:** Existing OPP-02; related new OPP-1401 (pre-flight/cancellation) and OPP-1402 (draft/final cost estimation), without merging their distinct controls.

## OBS-1402

- **Timestamp (as supplied):** `22:40`–`25:00` (visual + audio); stop order at `23:00`; quoted agent response at `23:20`–`25:00`.
- **Person involved:** xQc and the reported Codex agent.
- **Category (Gemini):** C (Costly async job cancellation hazard!).
- **Problem or event:** The report says the agent used older `Kling 4.0` instead of `4.5`; after xQc orders a stop, Codex says four jobs were already submitted remotely and consumed `1,680` credits. Gemini infers missing model-version/cost confirmation and remote-cancellation controls.
- **Evidence modality:** Visual + audio claimed; the entire interval is inside the second Video 14 visual window (`22:40`–`25:00`, `0.05` fps). No independent job-system or account inspection was performed.
- **Evidence classification (Gemini):** `OBSERVED` · Impact `High` · Frequency `Repeated` · Complexity `Low`.
- **Supporting details (as reported):** The stop order at `23:00` is *"stop whatever you're doing"*; the problem statement also proposes the confirmation gate *"Confirm 4 × Kling 4.0 = 1,680 credits?"*. Quote at `23:20`–`25:00`: *"Stopped all active work. The four Kling 4.0 video jobs were already submitted and may continue rendering remotely. They consumed 1,680 credits."*
- **Potential solution (as reported):** **`OPP-1401` — Async Video/Render Job Pre-Flight & Remote-Cancel Guard**, with mandatory confirmation of exact model version, resolution, duration, and USD cost before remote APIs, plus tracking returned `job_id`s for real remote cancellation.
- **Limitations:** The report does not show the four jobs' final state, actual credit consumption, a refund, or a successful/failed remote cancellation request. The `1,680` figure is a quoted agent response, not an invoice. “Repeated” has no second instance in this report, and Low complexity is doubtful across provider-specific async APIs. Part 3's phrase “visual verified!” means only that the report claims sampled visual inspection, not independent verification.
- **Related opportunity IDs:** New OPP-1401; related OPP-02 (spend visibility) and OPP-1402 (shot-level cost/workflow), not merged.

## OBS-1403

- **Timestamp (as supplied):** `00:30`, `04:15`, `13:10`–`14:50`, `36:40`, `40:00`–`40:30`, `42:33`–`42:45`, `46:00`, `49:03`, `01:12:02`, `01:19:40`–`01:23:10` (visual + audio). Evidence additionally cites `47:55`, `48:45`, and `01:13:50`; these are preserved even though they are absent from the header.
- **Person involved:** xQc.
- **Category (Gemini):** A (Missing functionality — major AI-video workflow!).
- **Problem or event:** The report says requesting 2–5 minute anime episodes in one giant prompt produces stitched five-second hallucinations and visual/script defects, and that xQc concludes long prompts should be split into shorter shots for surgical re-rolling.
- **Evidence modality:** The block is labelled visual + audio, but most header intervals are transcript-only. Only `46:00` in the header overlaps a stated visual window (`45:50`–`48:45`). The evidence's `47:55` and `48:45` also lie in that window but are absent from the header; `01:13:50` is outside every stated visual window and absent from the header.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `High` · Frequency `Repeated` · Complexity `Medium`.
- **Supporting details (as reported):** Defects include impossible poker hands (`13:10`–`13:20`), vertical split-frame glitch (`47:55`), fisheye distortion (`01:13:50`), and padded crop bars (`48:45`). Quotes: at `42:33`, *"anytime the prompt is long... it would have to be every like 15 seconds."*; at `46:00`, *"if you cut it into more pieces then you can fix the problem."*; at `01:22:43`, *"it's like you make a storyboard... most of these that are bad is because I didn't tell it."*
- **Potential solution (as reported):** **`OPP-1402` — AI Video Storyboard Splitter & Shot-by-Shot Re-Roll Studio** (Vercel web app): paste a 1–5 minute script rant, auto-split into 5–15 second shots with duration/camera/framing/dialogue, preview cheap `480p` drafts, re-roll only broken shots, and stitch a final `1080p` cut with FFmpeg.
- **Limitations:** The report does not establish that one prompt caused all listed defects, that credits were wasted by a measured amount, or that the proposed provider integrations/FFmpeg pipeline are feasible. The `02:55` clip label in Part 1 is not clarified as a clip duration versus an elapsed timestamp. The poker event overlaps OBS-1407 with a different classification; both are retained. Part 3 selects `00:30`, `13:10`, `42:33`, `46:00`, `47:55`, and `01:22:43`, which is a subset/different timestamp set rather than a reconciliation.
- **Related opportunity IDs:** New OPP-1402; related OPP-1403 (typed references), OPP-02 (cost conversion), and components OBS-1406/OBS-1407; no separate OPP-1406 or OPP-1407 opportunity ID is invented.

## OBS-1404

- **Timestamp (as supplied):** `15:40`–`15:55`, `22:15`–`25:55`, `37:22`, `40:00` (visual + audio); evidence also cites `22:15`, `23:30`–`25:45`, and `40:00`.
- **Person involved:** xQc.
- **Category (Gemini):** B (Repetitive workflow) / D (Reference organization).
- **Problem or event:** The report describes juggling four reference types—art style image, combat/motion YouTube timestamp, monster scale reference, and real-world character photo—and forgetting which link belongs in which slot. It also reports manually invoking `yt-dlp` to grab YouTube frames.
- **Evidence modality:** Mixed, but only the `22:40`–`25:00` portion of `22:15`–`25:55` overlaps a stated visual window (`22:40`–`25:00`, `0.05` fps). `15:40`–`15:55`, `22:15`–`22:39`, `25:01`–`25:55`, `37:22`, and `40:00` are transcript-only.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `High` · Frequency `Repeated` · Complexity `Low`–`Medium`.
- **Supporting details (as reported):** Quote at `22:15`: *"I forgot to give the references... awful"`; further reference discussion at `23:30`–`25:45`; manual `yt-dlp` invocation at `40:00`.
- **Potential solution (as reported):** **`OPP-1403` — Multi-Reference Video Prompt Builder (Typed Slots + Timestamp Clipper)** (Vercel web app), pairing with OPP-1402 and providing drag-and-drop slots for *Style*, *Character*, *Action Clip Start–End*, and *Camera*, with required-reference validation before exporting prompt/JSON.
- **Limitations:** A forgotten-reference complaint does not prove that no visual board or clipper exists. The problem statement names *Environment* while the proposed slots name *Camera*; both are preserved as a scope question. YouTube frame extraction, rights/terms, timestamp precision, and prompt/JSON compatibility were not tested. Part 3 cites `22:15`–`25:45`, while the observation header ends at `25:55`; the difference is retained.
- **Related opportunity IDs:** New OPP-1403; related OPP-1402 (shot workflow) and OPP-1202/OPP-1104 (prompt translation), without merging them.

## OBS-1405

- **Timestamp (as supplied):** `21:30`, `26:10`, `30:50`, `41:55`–`42:05`, `57:50`–`58:05` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** A (Missing functionality) / D (Post-production audio & subtitles).
- **Problem or event:** The report lists complaints about generated SFX, missing music, bad English dub, and subtitle placement/spoiler friction. It asks for subtle bottom-overlay English subtitles over Japanese audio rather than thick black-bar subtitles, and infers a need for post-generation audio mixing and subtitle formatting.
- **Evidence modality:** Audio / transcript claim; all listed intervals are outside the stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Medium` · Frequency `Repeated` · Complexity `Low`–`Medium`.
- **Supporting details (as reported):** Terrible generated SFX at `21:30`; quote at `41:55`: *"without music is tough"*; bad English dub at `26:10` (*"maybe the dub is ruining it"*); subtitle concerns at `30:50` and `57:50`.
- **Potential solution (as reported):** **`OPP-1404` — AI Anime Post-Mix & Styled Subtitle Tool**, a local FFmpeg wrapper / web companion adding background music ducking, SFX mute/replace, and clean bottom-margin ASS subtitles over Japanese audio.
- **Limitations:** No source stems, separated audio tracks, subtitle file, or generator output is supplied. Audio mixing and subtitle styling are distinct workflows combined under one source ID. Clean-stem extraction, dub replacement, FFmpeg codec/filter support, rights, and usability require practical testing. The report does not establish that raw generators universally lack these post-production options.
- **Related opportunity IDs:** New OPP-1404; related OPP-1402 (AI-video workflow) and OP-004 (audio/pause QA), without assuming equivalence.

## OBS-1406

- **Timestamp (as supplied):** `09:20` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** D (Player UX).
- **Problem or event:** The report quotes xQc saying *"it keeps bugging out when I go full screen"* and interprets this as an embedded AI-app preview-player fullscreen glitch.
- **Evidence modality:** Audio / transcript claim; `09:20` is outside all stated visual windows.
- **Evidence classification (Gemini):** `CONFIRMED` · Impact `Low` · Frequency `One-time` · Complexity `Low`.
- **Supporting details (as reported):** The single fullscreen quote; no player name, browser, error message, or reproduced frames are supplied.
- **Potential solution (as reported):** A minimal standalone preview player modal **included in OPP-1402**; there is no separate Part 3 opportunity ID for OBS-1406.
- **Limitations:** The report does not identify the player or establish a reproducible fullscreen defect. The word “keeps” suggests recurrence while the classification says `One-time`; this is preserved rather than corrected. No `OPP-1406` opportunity ID is invented.
- **Related opportunity IDs:** New OPP-1402 as a component; no independent canonical opportunity record.

## OBS-1407

- **Timestamp (as supplied):** `13:10`–`13:25`, `29:20` (audio).
- **Person involved:** xQc.
- **Category (Gemini):** C (Script logic QA).
- **Problem or event:** The report says a poker anime hand violates Texas Hold'em rules and that xQc catches the error only after spending credits on a two-minute video. Gemini infers a need for pre-generation script/domain logic checks.
- **Evidence modality:** Audio / transcript claim; both intervals are outside all stated visual windows.
- **Evidence classification (Gemini):** `OBSERVED` · Impact `Low`–`Medium` · Frequency `Occasional` · Complexity `Low`.
- **Supporting details (as reported):** The report describes `top two pairs` + `full house` + `straight` + `quads` as simultaneously impossible in a standard five-card community board and says the error was caught after generation.
- **Potential solution (as reported):** A lightweight **Pre-Render Script Sanity Checker inside OPP-1402** flagging impossible continuity/props/rules before dispatching renders; no separate Part 3 opportunity ID is assigned.
- **Limitations:** The precise poker hand, hole cards, community cards, and rules interpretation are not supplied, so the technical rules assertion requires domain verification rather than silent correction. No script, render log, or credit receipt is supplied. This event overlaps OBS-1403 at `13:10`–`13:20`, but the two observations use different classifications (`CONFIRMED` versus `OBSERVED`); both are preserved. No `OPP-1407` opportunity ID is invented.
- **Related opportunity IDs:** New OPP-1402 as a component; related to the same observation's storyboard/domain-check scope, not a separate opportunity.

## Part 3 source register — field preservation and repository handling

Part 3 is a consolidated Videos 1–14 register, not a list of 18 new STREAM-010 records. The table below retains its source IDs, problem wording, evidence timestamps, classifications, proposed solutions, and estimates. **Recurrence estimates are preserved in the observation sections above because Part 3 has no recurrence column.** Implementation categories are proposals only; where the report does not state one, the canonical existing record remains authoritative. Per-opportunity unresolved questions and validation requirements are retained in the linked records and [analysis-review.md](analysis-review.md).

| Original opportunity ID | Problem / title as reported | Evidence timestamp(s) as supplied | Classification (Gemini) | Proposed solution / implementation category as reported | Impact | Complexity | Supporting observations and repository handling |
|---|---|---|---|---|---|---|---|
| OPP-1402 | Long single-prompt AI videos hallucinate & waste credits with no per-shot re-roll; **AI Video Storyboard Splitter & Shot Re-Roll Studio** | `#14: 00:30, 13:10, 42:33, 46:00, 47:55, 01:22:43` | CONFIRMED | Vercel web app; split into shots, draft/re-roll, FFmpeg stitch | High | Medium | OBS-1403; components OBS-1406/OBS-1407. New DISCOVERED / UNVALIDATED record. |
| OPP-1401 | Cancelling chat didn't stop remote `Kling 4.0` jobs (`1,680` credits burned!) | `#14: 22:40–25:00` (report says “visual verified!”) | OBSERVED | Async Render Job Pre-Flight & Remote-Cancel Guard; local daemon / CLI in Part 4 | High | Low | OBS-1402. New DISCOVERED / UNVALIDATED record; job outcome and cost remain unknown. |
| OPP-1403 | Mixing up/forgetting 4 reference types + manual `yt-dlp`; **Typed Multi-Reference Prompt Builder** | `#14: 15:40, 22:15–25:45, 40:00` | CONFIRMED | Vercel web app; typed reference slots and timestamp clipper | High | Low–Med | OBS-1404. New DISCOVERED / UNVALIDATED record; related OPP-1402. |
| OPP-901 | **4th straight video** requiring custom localhost monitor | `#9`–`#13` (`#13: 12:46–14:10`) | OBSERVED | Live Agent Wall + Production Monitor + Virtual Studio Floor; local web app in Part 4 | High | Medium | OBS-1303. Existing record receives report-only evidence; earlier `#9`–`#12` claims are carry-forward, not reverified. |
| OPP-1301 | Fake/outdated buzzwords waste tokens; **Engine-Aware Prompt Buzzword & Reality-Check Linter** | `#13: 06:40–08:50, 23:40–24:15, 36:20, 44:40` | CONFIRMED | Engine-aware linter; extension to OPP-1202 / Vercel web app | High | Low | OBS-1302. New DISCOVERED / UNVALIDATED record; chat claims and feature validity remain unverified. |
| OPP-1202 | Non-devs lack art/dev terminology; **Casual-to-Pro Prompt Translator & Visual Art Glossary** | `#8`–`#13` (`#12: 31:45–32:15`) | CONFIRMED | Existing translator/glossary; Vercel web app in prior record | High | Low | OBS-1302 is explicitly a related extension target. Part 3 supplies no specific new #13 observation for this row; related-only, not new corroboration. |
| OPP-1203 | Slow re-compiles; `Reset all` bug; Windows Firewall popup; **Drop-In `F5` Live Physics & Visual Tuner** | `#12: 46:05`, `#13: 50:50–55:00` | CONFIRMED | UE5 tuner / verified reset; firewall is separately related to OPP-1004 | High | Low | OBS-1306 supports the reset aspect at report level; Part 2 says OBSERVED/Medium, conflicting with Part 3 CONFIRMED/High. Existing record; no merge of firewall and tuner. |
| OPP-1204 | Text/STT loses precision on animation frames & physics feel; **Visual Playtest Recorder & Annotator** | `#12: 47:20–50:57`, `#13: 01:18:00` | OBSERVED | Visual playtest recorder / annotator; existing desktop/web companion proposal | High | Medium | The #13 `01:18:00` anchor belongs to OBS-1304's z-fighting discussion, not an OBS-1308 visual-recorder observation. Related-only / unresolved mapping; no new evidence asserted. |
| OPP-02 | `$8,708+` multi-provider spend + opaque video credits + nagging; **Unified Spend Monitor, Credits→USD Converter & Notification Policy** | `#1`–`#14` (`#13: 00:00`, `#14: 02:22–03:20`) | CONFIRMED | Local daemon / CLI in Part 4; spend monitor, credits-to-USD, notification policy | High | Medium | OBS-1301 and OBS-1401. Existing record receives report-only evidence; amounts/credits are not invoices and Part 2 estimates differ for OBS-1301. |
| OPP-1302 | Recurring Z-fighting/flickering coplanar meshes; **Automated Coplanar / Z-Fighting Mesh Detector** | `#13: 31:35, 34:40, 01:07:20, 01:18:00, 01:25:25` | CONFIRMED | Blender/UE5 preflight script; `< 1 mm` threshold proposed | Med–High | Medium | OBS-1304. New DISCOVERED / UNVALIDATED record; spoken defect claims and feasibility remain unverified. |
| OPP-1303 | Manual IP/logo/color de-branding before shipping; **Game Asset De-Branding & Palette-Shift Audit Tool** | `#13: 59:10–01:01:40` | CONFIRMED | CLI/agent skill; asset/text/logo/color scanning and substitutions | Medium | Low–Med | OBS-1307. New DISCOVERED / UNVALIDATED record; legal compliance and scanner reliability are not established. |
| OPP-1304 | No reusable test strip for shoes/floor acoustics or lighting modes; **UE5 Audio Foley & Lighting Test-Strip Template** | `#13: 01:18:30–01:54:50` | CONFIRMED | UE5 template / plugin bundled with OPP-1203 | Medium | Low | OBS-1308. New DISCOVERED / UNVALIDATED record; Part 3's continuous range is not treated as continuous evidence. |
| OPP-1404 | Bad generated SFX/music & thick black-bar subtitles; **AI Anime Post-Mix & Styled Subtitle Tool** | `#14: 21:30, 26:10, 30:50, 41:55, 57:50` | CONFIRMED | Local FFmpeg wrapper / web companion | Medium | Low–Med | OBS-1405. New DISCOVERED / UNVALIDATED record; audio and subtitle needs may require separation. |
| OPP-1103 + OBS-1310 | MetaHuman errors, dark face / white hands, Glock `"thumb tumor"` false self-audit pass | `#11: 46:06, 48:20`, `#13: 02:10:00–02:13:20` | OBSERVED | Anatomy/Texture Sanity Checker; hand landmark + albedo delta | High | Med–High | OBS-1310. Existing OPP-1103 receives the Part 3 report reference; Part 2 instead names OPP-902. The row is malformed and the mapping conflict is unresolved; no OPP-1310 ID created. |
| OPP-1201 + OPP-1205 | Raw GitHub loop/skill setup; forgotten corrections | `#11`, `#12`, `#13: 01:22:00` | CONFIRMED | One-click loop launcher & auto-learn-from-correction compiler; existing web/workflow proposals | High | Low–Med | The #13 `01:22:00` anchor is OBS-1309's model-version request, not a loop-launcher/correction observation. Carry-forward/mismatched reference only; see OP-007 and OPP-603/OPP-904. |
| OPP-1003 + OPP-1101 | Dual-workspace mismatch & silent WebGL swap | `#10`, `#11`, `#12` | CONFIRMED | Editor ↔ Agent Path Lock & Build-Target Contract | High | Low | Earlier-stream carry-forward only; no STREAM-010 observation supports this row. Existing records unchanged. |
| OPP-702 + OPP-1106 | Live stream credential leaks & unverified chat prompts | `#7`, `#11` | CONFIRMED | OBS Auto-Blur & Prompt Sandbox Scanner | High | Medium | Earlier-stream carry-forward only; no STREAM-010 observation supports this row. Existing records unchanged. |
| OPP-601 + OPP-701 | RAM/USB crashes, `live` stalls, parallel chat interruptions (`#13: 45:20`) | `#4`–`#13` | CONFIRMED | Local Resource Governor & Checkpoint-Queued Task Bus | High | Medium | OBS-1305 supports only the queued-feedback aspect of OPP-701. No new resource evidence for OPP-601; earlier references are carry-forward. |

The report's footnote also says: “Earlier permanent IDs `OPP-01`, `OPP-04`–`06`, `OPP-201`–`206`, `OPP-301`–`304`, `OPP-401`–`404`, `OPP-501`–`502`, `OPP-602`–`604`, `OPP-703`–`704`, `OPP-801`–`804`, `OPP-902`–`904`, `OPP-1001`–`1005`, `OPP-1104`–`1105`, and `OPP-1206` remain preserved in prior reports.” These are carry-forward identifiers, not new STREAM-010 evidence or instructions to create duplicate records.

## Part 4 claims requiring caution

Part 4 ranks combinations of opportunities and uses language such as “directly validated,” “most validated,” “massive non-game-dev market,” and “zero GPU/backend costs.” Those are Gemini's proposals and marketing-style conclusions, not independent validation. In particular, the reported view counts do not establish market demand, and grouping `OPP-1402` + `OPP-1403`, `OPP-1202` + `OPP-1301`, or `OPP-1203` + `OPP-1304` does not prove that their problems share one cause or solution. See [analysis-review.md](analysis-review.md) for the itemized audit.
