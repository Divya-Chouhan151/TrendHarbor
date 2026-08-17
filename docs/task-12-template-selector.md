# Task 12: Template Selector (T12)

## Phase
**3.2 Backend Phase**

## Overview
Implement deterministic selection logic to select optimal report templates based on data characteristics.

## Objectives & Requirements
- Build rule-based (or lightweight model-assisted) template selector scoring available templates from T3 registry.
- Evaluate against report data object characteristics (number of regions, sectors, time range, completeness).
- Provide explainable output by logging explicit rule triggers for debugging and auditability.

## Deliverables
- Template selector module and rule execution logs.

## Status Checklist
- [ ] Implement rule engine matching report data shapes to template requirements
- [ ] Integrate template scoring and ranking mechanism
- [ ] Add explainability logging capturing matched rules per selection
- [ ] Provide fallback default template handling for unusual data distributions
