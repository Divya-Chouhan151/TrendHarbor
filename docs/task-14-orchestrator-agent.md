# Task 14: Orchestrator Agent (ADK Top-Level) (T14)

## Phase
**3.2 Backend Phase**

## Overview
Build the top-level Google ADK Orchestrator Agent coordinating the end-to-end report generation pipeline.

## Objectives & Requirements
- Coordinate workflow execution: Fetch (T7) $\rightarrow$ Chunk (T8) $\rightarrow$ Extract Map (T10) $\rightarrow$ Synthesize Reduce (T11) $\rightarrow$ Select Template (T12) $\rightarrow$ Render (T13).
- Manage overall run state, error aggregation, and partial-failure handling (e.g., proceed with available data, annotate gaps).
- Expose a single entrypoint (e.g., `generate_report(config)`) for API, scheduler, and UI triggers.

## Deliverables
- ADK Orchestrator workflow implementation and public `generate_report` API.

## Status Checklist
- [ ] Construct top-level workflow in Google ADK
- [ ] Implement error handling and state persistence across pipeline steps
- [ ] Implement partial-failure annotation handling
- [ ] Expose clean entrypoint function `generate_report(config)`
