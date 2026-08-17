# Task 25: Contract Tests (T25)

## Phase
**3.5 Testing Phase**

## Overview
Implement contract tests validating SLM prompts and tool schema compliance against edge-case inputs.

## Objectives & Requirements
- **SLM map/reduce prompts:** Validate structured output schema compliance across representative and adversarial (truncated/ambiguous) inputs; measure retry rates.
- **Tool I/O schemas:** Run contract tests between the Orchestrator and individual tools to prevent breaking schema changes.

## Deliverables
- Automated contract testing suite for model prompts and agent tool interfaces.

## Status Checklist
- [ ] Build prompt contract test harness with adversarial input battery
- [ ] Evaluate model output schema adherence and retry frequency under stress
- [ ] Build tool I/O contract tests between Orchestrator and agent tools
- [ ] Establish failure thresholds for contract test execution
