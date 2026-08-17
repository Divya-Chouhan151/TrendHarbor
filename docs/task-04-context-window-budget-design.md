# Task 04: Context-Window Budget Design (SLM-Specific) (T4)

## Phase
**3.1 Design Phase**

## Overview
Design token budgeting, chunking strategies, and map-reduce contracts optimized for small language models (SLMs).

## Objectives & Requirements
- Define token budget per SLM call (fixed ceiling, leaving headroom for system prompt + output).
- Design chunking strategy: split raw data by natural boundaries (per-sector, per-region, per-week) sized to fit budget.
- Design map-reduce prompt contracts:
  - **Map prompt:** strict schema-in, schema-out (JSON) so partial summaries are machine-mergeable.
  - **Reduce prompt:** takes $N$ compact partial summaries + produces final structured synthesis.
- Define a "compression ladder": raw data $\rightarrow$ per-chunk structured extraction $\rightarrow$ per-topic rollup $\rightarrow$ final synthesis.
- Define fallback behavior for chunk overflow (recursive sub-chunking).

## Deliverables
- `context_policy.md` specifying chunk size limits, overlap rules, max hierarchy depth, and fallback rules.

## Status Checklist
- [ ] Establish per-call token budget ceiling and headroom allocations
- [ ] Design natural boundary chunking strategies
- [ ] Draft strict JSON-in/JSON-out prompt contracts for Map step
- [ ] Draft hierarchical synthesis prompt contracts for Reduce step
- [ ] Formulate compression ladder layers
- [ ] Publish `context_policy.md` document
