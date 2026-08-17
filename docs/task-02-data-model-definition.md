# Task 02: Data Model Definition (T2)

## Phase
**3.1 Design Phase**

## Overview
Define canonical internal schemas for normalizing data across all ingestion sources, ensuring provenance and auditing capability.

## Objectives & Requirements
- Define canonical internal schema that all sources normalize into:
  - `{entity, sector, region, funding_round, amount, date, employee_count, source_id, confidence}`
- Define provenance tracking fields for traceability and later auditing:
  - `source`
  - `fetch_timestamp`
  - `raw_payload_hash`

## Deliverables
- Canonical data model specification / schema definitions (e.g., JSON Schema / Pydantic models / Protobuf).

## Status Checklist
- [ ] Draft canonical schema fields for entity attributes
- [ ] Include confidence scores and metadata attributes
- [ ] Define provenance schema fields (source, fetch timestamp, raw payload hash)
- [ ] Validate schema extensibility across different data source types
