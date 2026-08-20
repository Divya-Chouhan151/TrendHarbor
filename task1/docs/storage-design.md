# Task 1 — Storage design for Java/Spring Boot

## Recommended architecture

Use a hybrid model:

1. **Object storage / data lake** for immutable raw payloads.
2. **PostgreSQL** for normalized canonical data, provenance, source registry, and report-ready aggregates.
3. **OpenSearch/Elasticsearch (optional)** for news/event text search.
4. **Git** only for source configuration, schemas, transformation code, documentation, and small public sample datasets.

Do NOT commit proprietary raw data from Crunchbase, Tracxn, or Dealroom to Git.

## Raw layer

Partition by source and retrieval date:

```text
raw/
  dpiit/
    2025-02-18/
      startups.csv
      manifest.json
  mospi/
    2026-08-17/
      response.json
  gdelt/
    2026/08/17/10/
      events.jsonl
```

Each raw object should have a manifest:

```json
{
  "source_id": "dpiit_startup_registry",
  "retrieved_at": "2026-08-17T10:00:00Z",
  "source_url": "...",
  "content_type": "text/csv",
  "sha256": "...",
  "schema_version": "1.0",
  "license": "...",
  "record_count": 1234
}
```

## PostgreSQL canonical model

Recommended core tables:

```text
source
source_license
ingestion_run
raw_object
company
company_identifier
startup
funding_round
investor
startup_event
metric_observation
report
report_fact
fact_provenance
```

### Important relationships

```text
source
  └── ingestion_run
        └── raw_object
              └── normalized records

company
  ├── company_identifier
  ├── startup
  ├── funding_round
  ├── startup_event
  └── metric_observation

metric_observation
  ├── company
  └── fact_provenance
        └── source
```

## Java/Spring Boot access

Use:

- Spring Boot
- Spring Data JPA
- PostgreSQL
- Jackson
- Flyway
- Spring Batch for scheduled ingestion
- WebClient for HTTP APIs
- S3-compatible SDK for object storage
- Resilience4j for retries/circuit breakers
- Micrometer + OpenTelemetry for observability

Suggested package structure:

```text
com.startupdata
├── source
│   ├── SourceRegistryService
│   ├── SourceClient
│   └── SourcePolicy
├── ingestion
│   ├── IngestionJob
│   ├── RawDataStore
│   └── IngestionRun
├── normalization
│   ├── StartupNormalizer
│   ├── FundingNormalizer
│   └── EventNormalizer
├── entityresolution
│   └── CompanyResolutionService
├── analytics
│   └── StartupAnalyticsService
├── provenance
│   └── ProvenanceService
└── api
    └── StartupDataController
```

## Recommended API

```http
GET /api/v1/startups
GET /api/v1/startups/{id}
GET /api/v1/startups?country=IN&state=KA
GET /api/v1/funding?country=IN&year=2026
GET /api/v1/metrics/startups
GET /api/v1/events?companyId=...
GET /api/v1/sources
GET /api/v1/provenance/{factId}
```

## Key rule

The SLM should consume **normalized, validated, provenance-linked facts**, not raw provider payloads.
