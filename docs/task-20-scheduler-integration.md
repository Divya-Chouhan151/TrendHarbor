# Task 20: Scheduler Integration (T20)

## Phase
**3.4 Integration Phase**

## Overview
Integrate automated recurring triggers for regular report generation runs.

## Objectives & Requirements
- Wire recurring schedules (e.g., weekly national trend digest) into the Orchestrator API.
- Ensure strict run idempotency so re-executing for an identical timeframe does not duplicate or corrupt stored reports.

## Deliverables
- Cron/scheduler integration module with idempotency guards.

## Status Checklist
- [ ] Configure cron / workflow scheduler triggers
- [ ] Wire trigger parameters into Orchestrator entrypoint
- [ ] Implement idempotency checks using period hashes and lock keys
- [ ] Test scheduled job recovery and failure alerts
