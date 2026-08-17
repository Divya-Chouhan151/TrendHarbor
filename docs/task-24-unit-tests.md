# Task 24: Unit Tests (T24)

## Phase
**3.5 Testing Phase**

## Overview
Implement unit tests verifying component-level contracts across fetchers, chunkers, selectors, and renderers.

## Objectives & Requirements
- **Fetch tools:** Test mocked source responses for valid normalization and error handling on malformed/missing data.
- **Chunker:** Verify deterministic chunk boundary calculation, token-budget compliance, and recursive sub-chunk triggers.
- **Template Selector:** Test rule evaluation accuracy against synthetic report data shapes and verify explainability logging.
- **Renderer:** Execute snapshot testing verifying byte-stable and structurally-stable output from fixed (template, data) pairs.

## Deliverables
- Unit test suite covering all backend services and helper utilities.

## Status Checklist
- [ ] Write unit tests for Source Fetch tools (T7)
- [ ] Write unit tests for Preprocessing & Chunking service (T8)
- [ ] Write unit tests for Template Selector logic (T12)
- [ ] Write snapshot unit tests for Report Renderer (T13)
