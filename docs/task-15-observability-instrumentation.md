# Task 15: Observability Instrumentation (T15)

## Phase
**3.2 Backend Phase**

## Overview
Instrument all backend components with OpenTelemetry tracing, structured logs, and run summary metrics.

## Objectives & Requirements
- Instrument tool calls, agent steps, and SLM inference calls with trace spans per T6 schema.
- Add structured JSON logging correlated with active trace IDs.
- Emit a lightweight run summary at pipeline completion (sources used, chunks processed, template selected, token totals, wall-clock duration, degraded steps).

## Deliverables
- Telemetry instrumentation module and run-summary logger.

## Status Checklist
- [ ] Instrument agent tools and steps with OTEL span wrappers
- [ ] Inject trace context into SLM inference client calls
- [ ] Configure correlated structured logger
- [ ] Build end-of-run summary generation module
