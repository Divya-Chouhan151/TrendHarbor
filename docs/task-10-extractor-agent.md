# Task 10: Extractor Agent (Map Step) (T10)

## Phase
**3.2 Backend Phase**

## Overview
Build the ADK Extractor Agent responsible for performing structured Map-step extraction per chunk.

## Objectives & Requirements
- Build ADK Extractor Agent that processes individual data chunks via SLM map prompts.
- Validate structured JSON outputs against target extraction schema.
- Implement bounded retries for malformed model outputs, flagging chunks as degraded if retries exhaust.
- Attach provenance metadata (`source_id`, `chunk_id`) to every extracted fact for downstream citation.

## Deliverables
- ADK Extractor Agent module with schema validation and provenance tracking.

## Status Checklist
- [ ] Construct Map step agent using Google ADK
- [ ] Implement JSON output validation against schema
- [ ] Implement retry loop with exponential backoff on parsing failures
- [ ] Attach provenance metadata to extracted facts
- [ ] Handle degraded chunk fallback cleanly
