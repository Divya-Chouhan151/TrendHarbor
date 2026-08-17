# Task 05: Agent Role & Tool Contract Design (ADK) (T5)

## Phase
**3.1 Design Phase**

## Overview
Architect Google ADK agent roles, tool interfaces, typed schemas, and error handling policies.

## Objectives & Requirements
- Define distinct ADK agents/roles: Orchestrator, Fetcher(s), Extractor (map), Synthesizer (reduce), Template Selector, Renderer-invoker.
- Define typed, versioned input/output schemas per tool to keep components swappable.
- Establish retry/backoff policies and failure-escalation contracts per tool (e.g., graceful degradation on partial source failure by annotating data gaps).

## Deliverables
- Agent role definitions and tool schema contracts.

## Status Checklist
- [ ] Define roles and responsibilities for all ADK agents
- [ ] Create typed I/O schemas for every agent tool
- [ ] Formulate retry, backoff, and fallback escalation rules
- [ ] Document partial-failure handling policy across orchestrator and tool boundaries
