# Task 11: Synthesizer Agent (Reduce Step) (T11)

## Phase
**3.2 Backend Phase**

## Overview
Develop the ADK Synthesizer Agent to merge per-chunk extractions into topic rollups and a canonical report data object.

## Objectives & Requirements
- Merge validated extractions into topic-level rollups and cross-topic syntheses using hierarchical reduction.
- Respect token budgets at every reduction stage (hierarchical merge rather than flat concatenation).
- Output a single canonical "report data object" consumed directly by the rendering pipeline without LLM formatting dependencies.

## Deliverables
- ADK Synthesizer Agent implementation producing structured report data objects.

## Status Checklist
- [ ] Implement topic-level rollup logic respecting context budget
- [ ] Build cross-topic hierarchical reduce engine
- [ ] Define canonical report data object output format
- [ ] Verify synthesis retains fact provenance and handles degraded inputs
