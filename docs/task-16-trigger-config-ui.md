# Task 16: Trigger/Config UI (T16)

## Phase
**3.3 UI Phase**

## Overview
Develop a user interface (Web or CLI) for configuring and triggering report generation runs.

## Objectives & Requirements
- Build interface allowing users to set run parameters:
  - Date range
  - Region / sector filters
  - Template preference (optional override)
  - Source selection
- Interface triggers the top-level Orchestrator entrypoint (T14) and displays initial run status.

## Deliverables
- Trigger/Config UI application (Web interface or CLI tool).

## Status Checklist
- [ ] Create parameter input form / CLI arguments parser
- [ ] Connect inputs to Orchestrator API entrypoint (`generate_report`)
- [ ] Validate user inputs prior to submission
- [ ] Display launch status and return active run ID
