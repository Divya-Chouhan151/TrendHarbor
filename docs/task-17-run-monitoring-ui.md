# Task 17: Run Monitoring UI (T17)

## Phase
**3.3 UI Phase**

## Overview
Build a live/near-live monitoring interface visualizing pipeline execution progress.

## Objectives & Requirements
- Build progress dashboard displaying:
  - Current pipeline stage
  - Sources fetched
  - Chunks processed vs. remaining
  - Degraded / failed execution steps
- Consume telemetry streams from observability layer (T6/T15) without duplicating internal state tracking.

## Deliverables
- Live run monitoring view integrated with OTEL/observability metrics.

## Status Checklist
- [ ] Build stage progress indicator UI components
- [ ] Connect monitoring view to observability trace/event streams
- [ ] Display chunk processing counters and degraded step alerts
- [ ] Provide auto-refresh or WebSocket update mechanism
