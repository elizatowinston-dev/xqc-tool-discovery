# Project plan template

Create one project record only after the related opportunity or opportunities are explicitly approved. Use `PROJECT-NNN-short-name.md` in `research/projects/` and link the approved opportunity records. This file is a research/planning artifact; implementation belongs in the separate destination repository.

```markdown
# PROJECT-NNN — <short project name>

- **Project ID:** PROJECT-NNN
- **Related opportunity IDs:** OP-NNN[, OP-NNN]
- **Product type:** <web app / mobile app / desktop app / browser extension / AI skill / workflow / other>
- **Project status:** PLANNING | READY_FOR_HANDOFF | IN_PROGRESS | ON_HOLD | COMPLETE | CANCELLED
- **Development status:** NOT_STARTED | IN_PROGRESS | BLOCKED | COMPLETE
- **Testing status:** NOT_STARTED | PLANNED | IN_PROGRESS | BLOCKED | PASSED | FAILED | NOT_APPLICABLE
- **Destination repository URL:** TBD — separate implementation repository
- **Created (UTC):** YYYY-MM-DD
- **Last updated (UTC):** YYYY-MM-DD

## Requirements

| ID | Requirement | Rationale / opportunity link | Acceptance criteria | Priority |
|---|---|---|---|---|
| REQ-001 | <user or system need> | <OP-NNN and evidence> | <observable condition> | <Must / Should / Could> |

## Technical specification

<Describe behavior, inputs and outputs, integrations, constraints, data handling, privacy/security needs, and non-functional requirements. Mark open questions explicitly.>

## Architecture

<Describe proposed components, responsibilities, data flow, interfaces, dependencies, and trust boundaries. This is a plan until implemented elsewhere.>

## Planning notes

- **Open questions / risks:** <items or None recorded>
- **Decisions:** <date, decision, rationale, and related opportunity evidence>
- **Handoff notes:** <implementation repository or team context, if known>
```

Update development and testing status from the implementation repository as appropriate; do not place implementation code or credentials in this research record.
