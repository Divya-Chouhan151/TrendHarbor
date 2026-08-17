# Task 03: Report Template Taxonomy (T3)

## Phase
**3.1 Design Phase**

## Overview
Establish a fixed set of report templates and their selection rules based on data characteristics.

## Objectives & Requirements
- Decide a fixed set of $N$ report templates (e.g., "Sector Deep-Dive", "Regional Snapshot", "Funding Trend Timeline", "Ecosystem Health Overview", "Comparative Quarter-over-Quarter").
- For each template define:
  - Required data fields
  - Chart types needed (bar / line / heatmap / map)
  - Illustration slots
  - Narrative-block slots
  - Minimum and maximum data volume constraints supported
- Establish Template Selector rules (e.g., "if data spans $\ge 3$ regions $\rightarrow$ Regional Snapshot eligible").

## Deliverables
- `templates/registry.yaml` describing template metadata and selection criteria.

## Status Checklist
- [ ] Define fixed set of template types
- [ ] Specify chart types, narrative blocks, and visual slot layouts per template
- [ ] Define min/max data volume thresholds per template
- [ ] Write selection criteria rules in `templates/registry.yaml`
