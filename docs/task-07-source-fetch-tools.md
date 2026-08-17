# Task 07: Source Fetch Tools (T7)

## Phase
**3.2 Backend Phase**

## Overview
Implement data fetching tools for source tiers, normalizing data into the canonical schema and caching raw payloads.

## Objectives & Requirements
- Implement one fetch tool per source tier, normalizing output to canonical schema (T2).
- Implement source-level caching to prevent re-fetching unchanged data.
- Build a raw-payload staging store with SHA-256 payload hashes for reproducibility and auditability.
- Ensure tools are unit-testable in isolation using mocked source API responses.

## Deliverables
- Source fetch tool implementations, caching layer, and staging store integration.

## Status Checklist
- [ ] Implement fetchers for all source tiers defined in T1
- [ ] Implement schema normalization logic converting raw formats to T2 schema
- [ ] Integrate caching mechanism to reduce redundant network calls
- [ ] Build raw-payload staging persistence with content hashing
- [ ] Write unit tests with mocked API endpoints
