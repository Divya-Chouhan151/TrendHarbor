# Task 06: Observability Design (T6)

## Phase
**3.1 Design Phase**

## Overview
Define end-to-end tracing schemas, metrics, span attributes, and dashboard requirements for full operational visibility.

## Objectives & Requirements
- Define trace hierarchy: root trace per report generation run; child spans per agent step, tool call, and LLM call.
- Define required span attributes:
  - `source_id`
  - `chunk_id`
  - `token_count_in` / `token_count_out`
  - `latency`
  - `model_name` / `model_version`
  - `cache_hit` / `cache_miss`
  - `error_class`
- Decide OTEL-compatible export target and dashboard specifications (run success rate, per-source latency, SLM token efficiency, template selection distribution).

## Deliverables
- Observability trace schema document and metric definitions.

## Status Checklist
- [ ] Specify root trace and span hierarchy model
- [ ] Define standardized span attributes and context propagation keys
- [ ] Define system metrics and SLA performance targets
- [ ] Draft dashboard layout specs for run metrics and token efficiency
