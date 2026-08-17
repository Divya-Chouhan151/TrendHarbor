# Task 1 — National Startup Data Sources

India-focused source registry for the autonomous startup-ecosystem reporting system.

## Included

- 10 relevant national startup/ecosystem sources
- access method
- refresh cadence
- reliability tier
- licensing/ToS notes
- expected raw schema
- Java/Spring Boot storage architecture
- verified public source snapshot

## Important licensing rule

This repository should contain:

- source registry
- schemas
- ingestion code
- transformation code
- documentation
- small public sample data where permitted

It should NOT contain proprietary raw datasets from commercial providers such as Crunchbase, Tracxn, or Dealroom unless the applicable license explicitly permits repository storage/redistribution.

## Primary sources

1. DPIIT / Startup India
2. data.gov.in DPIIT dataset
3. MoSPI e-Sankhyiki
4. MCA

## Commercial intelligence

5. Tracxn
6. Crunchbase
7. Dealroom

## News / sector intelligence

8. GDELT
9. EY-IVCA
10. NASSCOM

## Current public verification snapshot

DPIIT's official OGD catalog describes the startup dataset as year/sector/state-wise and lists annual granularity; the catalog page currently shows an update date of 18-Feb-2025.

EY-IVCA's 1H2026 report states US$20.5B of PE/VC investment across 604 deals in India.

## Next implementation step

Create provider-specific Spring Boot adapters and scheduled ingestion jobs, then persist canonical facts and provenance into PostgreSQL.
