# OPP-01 — Roblox Studio MCP onboarding

- **Opportunity ID:** OPP-01 (source-assigned ID; preserved)
- **Original observation:** OBS-01
- **Source stream:** [STREAM-001 metadata](../../streams/STREAM-001-roblox-vibe-coding-1/metadata.md)
- **Lifecycle status:** DISCOVERED
- **Evidence classification (Gemini):** CONFIRMED
- **Validation status:** UNVALIDATED
- **Frequency (Gemini estimate):** One-time per setup/machine
- **Initial impact (Gemini estimate):** High
- **Initial complexity (Gemini estimate):** Low

## Problem

Gemini describes xQc struggling to connect Roblox Studio's local MCP server to Claude Code/Desktop and locate a project folder, then attributes the friction to manual CLI setup. The direct problem claim is limited to this reported setup episode; the generalization to non-CLI users is not established.

## Intended users (Gemini proposal)

xQc, non-developer creators, and Roblox builders.

## Evidence timestamps and source

- **Part 2 observation:** `02:40`–`03:40` (Gemini labels this visual + audio); reported questions include “how do I connect this shit to Roblox?” and questions about setting up/selecting a folder.
- **Part 3 register:** `02:40`–`03:40`.
- **Evidence status:** Report-only. No source video or transcript was independently inspected.

## Proposed solution (Gemini; not validated)

One-click Windows MCP setup wizard / GUI installer; the observation also suggests a PowerShell script or CLI wizard that detects Studio, sets the project directory, registers MCP configuration, and checks the connection.

## Existing solutions investigated

A narrow first-party documentation check found Roblox Studio's built-in MCP Quick Connect for supported clients and an official Roblox Studio agent plugin that guides setup. These may cover some of the proposed onboarding; their exact availability in the stream's installed versions and their ability to resolve xQc's specific folder/client confusion were not tested. No broad product-market scan was performed. See [analysis-review.md](../../streams/STREAM-001-roblox-vibe-coding-1/analysis-review.md).

## Outstanding research questions

- Which Roblox Studio and Claude Code/Desktop versions and connection path were actually in use?
- Would current Quick Connect or Roblox's official setup plugin have handled this exact Windows workflow at the time?
- Which step remained confusing after the instructions, and do target users still need a separate wizard?
- What comparable third-party onboarding tools exist, and what gaps remain after using the first-party flow?

## Decision history

| Date (UTC) | Decision | Rationale |
|---|---|---|
| 2026-12-18 | Imported as DISCOVERED; UNVALIDATED | Preserved Gemini's ID, classification, and initial estimates. Evidence and product gap have not been independently validated. |
