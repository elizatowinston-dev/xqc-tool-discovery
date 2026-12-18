# Report-only observations — STREAM-002

> **Evidence status:** These entries structure claims in the supplied Gemini report. The source video, transcript, and frames were not independently reviewed. “Evidence modality” is what Gemini labels or describes, not an independent observation. Gemini's `CONFIRMED`, `OBSERVED`, and `INFERRED` classifications are preserved as source classifications and do not represent validation by this repository.

## Observation index

| Observation ID | Timestamp(s) as supplied | Person | Reported event / problem | Modality claimed by Gemini | Classification (Gemini) | Related source opportunity ID(s) |
|---|---|---|---|---|---|---|
| OBS-201 | `00:00`–`00:08`, `08:18`–`10:48`, `13:52`–`14:20` | xQc | New-PC setup requires re-authentication and restoring local AI, Git Bash, MCP and upload-folder configuration. | Visual + audio; only portions overlap sampled windows. | CONFIRMED | OPP-01 (reused), possible OPP-03 and OPP-06 |
| OBS-202 | `01:30`–`01:55` | xQc | Wants to generate furniture-like 3D assets from online catalog references instead of buying existing assets. | Audio | CONFIRMED | OPP-203; related OPP-11 |
| OBS-203 | `10:55`–`11:45` | xQc | Finds the reported Meshy/Tripo download-and-import workflow too complicated and abandons it. | Audio | CONFIRMED | OPP-203; related OPP-11 |
| OBS-204 | `12:30`–`13:15`, `21:30`, `28:00`–`29:35`, `35:43`–`36:50`; quotes also at `19:45`, `23:55` | xQc | Repeatedly steers generation and says manual play interaction disrupted a run. | Audio | OBSERVED | Possible relation to OPP-202; mapping is not explicit in Part 3 |
| OBS-205 | `14:00`–`14:15` | xQc | Re-enables `Full access` and approves the `ROTRUN` upload directory. | Visual + audio | CONFIRMED | OPP-06; report's composite OPP-01 |
| OBS-206 | `16:25`–`16:55`, `53:05`–`55:42` | xQc | Uses MS Paint for a second circular spatial-layout sketch. | Visual + audio; only the later interval is in a stated sample window. | OBSERVED | OPP-04 (reused) |
| OBS-207 | `20:32`–`21:25`, `44:25`–`44:50`; `08:28` also cited in evidence | xQc, Victor referenced | Discusses spend limits, credit top-up, and a reported `$170` spend; no bill breakdown is supplied. | Visual + audio per header; some claims are outside the header and/or sampled windows. | CONFIRMED | OPP-02 (reused) |
| OBS-208 | `30:25`–`31:15` | xQc, Victor referenced | Wants to share a private build; reportedly encounters a playtest blocker when applying changes. | Visual + audio; the latter part extends past the sample window. | OBSERVED | OPP-202, OPP-206; related OPP-05 |
| OBS-209 | `31:06`–`55:42` | xQc | Gemini claims an `Untitled Experience` title persisted through the stream and reports a `Save the place now?` prompt at `53:34`. | Visual claim; only selected endpoints and the prompt window were sampled. | OBSERVED | OPP-05 (reused) |
| OBS-210 | `45:11`–`45:45`, `48:00`–`48:30`, `53:05` | xQc | Opens another Claude thread on `ROTRUN`; a later message warns that two sessions are editing the same Studio place. | Visual + audio; the `48:00`–`48:30` interval is outside the stated visual windows. | OBSERVED | OPP-201; possible relation to OPP-10 |
| OBS-211 | `46:53`–`47:15` | xQc | Says lighting will look bad until they provide a good blueprint. | Audio | CONFIRMED | OPP-205; related OPP-05 and OPP-09 |
| OBS-212 | `39:05`–`40:50`, `43:25`–`44:15`; income quote at `51:10`–`51:30` | xQc | Discusses plant varieties and rarity tiers, and asks for income/wave-balance math. | Audio | INFERRED | OPP-204; possible relation to OPP-07 |

## Structured observation records

### OBS-201 — New-PC environment setup

- **Timestamp(s):** `00:00`–`00:08`, `08:18`–`10:48`, `13:52`–`14:20` (header as supplied).
- **Person:** xQc.
- **Problem or event:** The report says switching PCs required re-authentication and reconfiguration of local AI/development settings, including Git Bash and Roblox Studio MCP permissions / approved upload folders.
- **Evidence modality:** Gemini labels the combined range visual + audio. The sampling plan covers `08:20`–`10:37` and `13:46`–`14:20`, not the opening `00:00`–`00:08`, the two-second start edge, or the tail of `08:18`–`10:48`.
- **Supporting details in report:** Git Bash warning at `08:20`; `winget` Git installation discussion at `10:12`–`10:25`; restart reluctance at `10:30`; upload-folder permission configuration at `13:53`–`14:13`.
- **Limitations:** No transcript, UI, install result, exact previous-PC configuration, cause of any reset, or recurrence beyond the two reported videos was independently checked. The source solution combines several different setup concerns.
- **Related opportunity IDs:** Source Part 3 uses existing `OPP-01`; Git Bash is also related to existing canonical `OPP-03`, and folder approval to `OPP-06`. These are possible overlaps, not merged records.

### OBS-202 — Generate 3D assets from web catalog references

- **Timestamp:** `01:30`–`01:55` (audio, per report).
- **Person:** xQc.
- **Problem or event:** The report quotes xQc saying he does not want to buy assets yet and asking about making furniture-like models from online catalog references.
- **Evidence modality:** Audio / transcript claim.
- **Supporting details in report:** A stated interest in generating rather than purchasing assets from scratch or reference imagery.
- **Limitations:** This is not evidence that a suitable service or integration is absent, that the output would be accurate or scaled, or that xQc would use/pay for a pipeline. The quote and context were not checked.
- **Related opportunity IDs:** New `OPP-203`; related but distinct existing `OPP-11` (finding/curating existing assets).

### OBS-203 — Reported friction using third-party 3D generators

- **Timestamp:** `10:55`–`11:45` (audio, per report).
- **Person:** xQc.
- **Problem or event:** The report says chat suggested Meshy/Tripo, Claude provided “download and import” instructions, and xQc found the process too complicated.
- **Evidence modality:** Audio / transcript claim.
- **Supporting details in report:** The reported abandonment of a described manual download/import workflow.
- **Limitations:** No provider, current API, export format, licence, conversion, polycount, or Roblox import capability was tested. The report does not establish that all provider workflows are similarly complicated or that an MCP adapter is technically or commercially viable.
- **Related opportunity IDs:** New `OPP-203`; related but distinct existing `OPP-11`.

### OBS-204 — Human steering during generation and play

- **Timestamp(s):** Header lists `12:30`–`13:15`, `21:30`, `28:00`–`29:35`, `35:43`–`36:50`; quoted anchors include `12:40`, `19:45`, `23:55`, `36:05`, and `36:50`.
- **Person:** xQc.
- **Problem or event:** The report describes scope/position revisions during generation and says xQc attributed a run problem to playing manually.
- **Evidence modality:** Audio / transcript claim.
- **Supporting details in report:** Multiple steering instructions plus the quoted admission at `36:50`.
- **Limitations:** The timestamp header omits the supplied `19:45` and `23:55` anchors; preserve both rather than reconciling. The account does not show that an edit lock or diff stage is the needed response, or that all manual play causes unsafe mutations.
- **Related opportunity IDs:** The source report does not map this observation in Part 3. It may relate to new `OPP-202`, but that mapping is a desk-review hypothesis only.

### OBS-205 — Roblox Studio MCP folder permissions

- **Timestamp:** `14:00`–`14:15` (visual + audio, per report); detailed anchors `13:53` and `14:13`.
- **Person:** xQc.
- **Problem or event:** The report says xQc re-approves `C:\Users\xQC\Desktop\ROTRUN` and changes the access-level setting to `Full access`.
- **Evidence modality:** Visual + audio claimed; this range falls within the `13:46`–`14:20` sample window.
- **Supporting details in report:** The folder path and reported question “where? it was yesterday, it's not here anymore”.
- **Limitations:** The setting change does not establish why prior settings were absent, whether permission state resets across machines or places, or whether `Full access` was necessary. The actual UI and permission model were not independently reviewed.
- **Related opportunity IDs:** Existing `OPP-06`; the source report's composite `OPP-01` also mentions folder approval.

### OBS-206 — Second MS Paint layout sketch

- **Timestamp(s):** `16:25`–`16:55` and `53:05`–`55:42` (visual + audio, per report).
- **Person:** xQc.
- **Problem or event:** The report describes a circular map sketch in MS Paint with an inner island, river, outer ring, bridges, and player plots.
- **Evidence modality:** Gemini labels both intervals visual + audio. Only `53:05`–`55:42` is among the five stated sampled windows; `16:25`–`16:55` is not.
- **Supporting details in report:** It calls this the second consecutive stream using Paint for a spatial layout.
- **Limitations:** No actual image, effort, rework, or structured-layout need was independently checked. Repetition across two reports from the same creator does not establish market demand.
- **Related opportunity IDs:** Existing `OPP-04`; that record is updated with this report-only evidence.

### OBS-207 — Cost and credit visibility

- **Timestamp(s):** Header `20:32`–`21:25`, `44:25`–`44:50`; evidence also cites `08:28` and `08:20`.
- **Person:** xQc; Victor is referenced.
- **Problem or event:** The report describes a spend-limit question, a `$1,000` company-card top-up, a statement that credits dropped to `$100`, and a later `$170` spend check.
- **Evidence modality:** Header says visual + audio. The `44:25`–`44:50` spend-check interval is sampled; `20:32`–`21:25` and `08:28` are not listed among the sample windows. The report says the amount was checked elsewhere/off-screen or briefly flashed outside the sampled visual frames.
- **Supporting details in report:** `08:28` limit question, `20:38` top-up, `21:16` credit remark, and `44:38` spend figure.
- **Limitations:** None of these statements is an invoice or authoritative usage breakdown. Account mode, model-level spend, Fast Mode vs. API/subscription usage, and subagent totals remain unknown.
- **Related opportunity IDs:** Existing `OPP-02`; new evidence is not billing verification.

### OBS-208 — Playtest edit blocker and sharing a test build

- **Timestamp:** `30:25`–`31:15` (visual + audio, per report).
- **Person:** xQc; Victor is referenced.
- **Problem or event:** The report says xQc wants Victor to access a private build, has difficulty locating Team Create/collaborator settings, comments that published games do not update live, and receives a message that Studio is in playtest and must be stopped before changes apply.
- **Evidence modality:** Gemini labels the range visual + audio. The sample window ends at `31:06`; dialogue after that point is transcript-only under the stated method.
- **Supporting details in report:** Reported phrases at `30:25`, `30:55`, `31:05`, and the Studio message at `31:06`.
- **Limitations:** The report combines playtest/edit orchestration with collaborator publishing. They are distinct workflow hypotheses. No current tool capability, Team Create setting, or user need was tested.
- **Related opportunity IDs:** New `OPP-202` (playtest-safe edits) and `OPP-206` (collaboration/test publishing); related to existing `OPP-05` only for playtest/QA context.

### OBS-209 — `Untitled Experience` and save prompt

- **Timestamp:** `31:06`–`55:42`; the report singles out a prompt at `53:34`.
- **Person:** xQc.
- **Problem or event:** Gemini says the Studio title bar remained `Untitled Experience` “through the entire 55-minute stream” and reports a `Save the place now?` prompt.
- **Evidence modality:** Visual claim. The sampling plan includes `30:16`–`31:06` and `53:05`–`55:42`, not continuous inspection throughout `31:06`–`55:42`.
- **Supporting details in report:** The title-bar description and reported save prompt.
- **Limitations:** Selected frames cannot establish a continuous title-bar state. An `Untitled Experience` label and prompt do not by themselves prove no autosave, no cloud state, or a quantified risk of losing all work. The actual place and save state were not inspected.
- **Related opportunity IDs:** Existing composite `OPP-05`; the source report's Part 3 reuses this ID.

### OBS-210 — Multiple Claude sessions on one place

- **Timestamp(s):** `45:11`–`45:45`, `48:00`–`48:30`, and `53:05`.
- **Person:** xQc.
- **Problem or event:** The report says xQc opens a second Claude thread on `ROTRUN` and later sees a warning that two sessions are editing the same Studio place.
- **Evidence modality:** Visual + audio claimed. The `45:11`–`45:40` portion and `53:05` fall in sample windows; `45:41`–`45:45` and `48:00`–`48:30` do not.
- **Supporting details in report:** Thread opening and a reported warning naming overlapping map/flower-motion work.
- **Limitations:** A warning supports a possible concurrency conflict if accurate, not an actual overwrite, corruption, silent data loss, or guaranteed failure. The claimed lock/ownership gap and cross-engine generalization were not tested.
- **Related opportunity IDs:** New `OPP-201`; possible relation, not equivalence, to existing `OPP-10` (visibility/control of concurrent agents).

### OBS-211 — Lighting “blueprint” comment

- **Timestamp:** `46:53`–`47:15` (audio, per report).
- **Person:** xQc.
- **Problem or event:** The report quotes xQc saying lighting will look bad until a good blueprint is provided.
- **Evidence modality:** Audio / transcript claim; this interval is outside the listed visual windows.
- **Supporting details in report:** A stated intention to address lighting later.
- **Limitations:** This does not establish a recurring default-lighting defect, that Studio lacks presets, or that a preset kit is the requested solution. The source classification `CONFIRMED` is retained as Gemini's label but the broader product-gap claim is weakly supported by the supplied description.
- **Related opportunity IDs:** New `OPP-205`; related to existing `OPP-09` (scene-quality checks) and `OPP-05` (lighting-property access), but not merged.

### OBS-212 — Economy and wave-balance discussion

- **Timestamp(s):** `39:05`–`40:50`, `43:25`–`44:15`; a balance request is cited at `51:10`–`51:30`.
- **Person:** xQc.
- **Problem or event:** Gemini says xQc looks up plant varieties, creates rarity labels, and asks for income/wave-balance calculations.
- **Evidence modality:** Audio / transcript claim; listed intervals are not in visual sample windows.
- **Supporting details in report:** Reported exploration of rarity categories and request to work out income for replayability.
- **Limitations:** Asking for design math does not demonstrate that it was improvised instead of using a spreadsheet/simulator, that a dedicated product is missing, or that one model can generalize across game economies. The source classification `INFERRED` is preserved.
- **Related opportunity IDs:** New `OPP-204`; possible, weak relationship to existing `OPP-07` planning/scope calculations, but the problems differ.
