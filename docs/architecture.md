# Architecture

## 1. Overview

The Data Pipeline Reliability and AI-Assisted Root Cause Analysis Platform is designed as a modular data platform that monitors pipeline execution and dataset health, detects reliability issues, tracks dependencies, creates incidents, gathers evidence and supports AI-assisted investigation.

The initial implementation will be developed locally and incrementally using Docker where appropriate.

## 2. Architecture Layers

### Layer 1: Sources and Ingestion

Sources include simulated REST APIs, CSV files, database extracts and Kafka events.

The ingestion layer is responsible for:
- Receiving data from source systems.
- Handling retries and timeouts.
- Capturing ingestion metadata.
- Managing idempotent ingestion.
- Landing raw data.

### Layer 2: Storage and Processing

The platform uses a medallion-style data architecture.

- Bronze: Raw ingested data.
- Silver: Standardized, validated and deduplicated data.
- Gold: Analytics-ready datasets.

PySpark and SQL will be used for transformation, validation, deduplication and aggregation.

### Layer 3: Orchestration and Reliability

Apache Airflow manages pipeline execution, task dependencies, retries, scheduling and backfills.

The reliability engine evaluates:
- Freshness.
- Volume.
- Schema.
- Null values.
- Duplicate records.
- Invalid records.
- Pipeline execution status.

Reliability detection is deterministic and testable.

### Layer 4: Metadata, Lineage and Incident Management

PostgreSQL will initially store:
- Pipeline metadata.
- Dataset metadata.
- Pipeline run history.
- Quality results.
- Dataset dependency relationships.
- Incident records.
- Incident status history and evidence references.

The lineage engine identifies relationships between datasets and supports downstream impact analysis.

The incident engine creates and tracks incidents based on reliability events.

### Layer 5: Evidence and AI Investigation

The evidence engine gathers structured information relevant to an incident, including pipeline run history, logs, quality results, freshness, volume, schema changes, dependencies, downstream impact, historical incidents and runbooks.

The AI investigation layer retrieves relevant information and generates evidence-grounded investigation summaries, hypotheses and recommended investigation steps.

AI is read-only during the initial implementation.

### Layer 6: API and User Interface

FastAPI provides application endpoints for core platform functionality.

Streamlit provides the initial user interface for pipeline health, quality monitoring, incident investigation, lineage and reliability analytics.

## 3. Initial Data Flow

1. Data is received from simulated source systems.
2. The ingestion layer captures source data and execution metadata.
3. Raw data is stored in the Bronze layer.
4. PySpark transforms and standardizes data.
5. Validated data is stored in Silver.
6. Analytics-ready datasets are produced in Gold.
7. Reliability checks evaluate data and pipeline health.
8. Metadata and dependency information are recorded.
9. Detected issues generate reliability events and incidents.
10. The evidence engine gathers information relevant to an incident.
11. The AI investigation layer retrieves supporting context and proposes hypotheses.
12. The API and dashboard expose the results to users.

## 4. Technology Decisions

| Component | Technology | Purpose |
|---|---|---|
| Core application | Python | Platform logic |
| Querying and modeling | SQL | Data processing and metadata queries |
| Distributed processing | PySpark | Data transformations |
| Orchestration | Apache Airflow | Workflow execution |
| Event ingestion | Kafka | Streaming ingestion |
| Metadata and incidents | PostgreSQL | Relational application storage |
| Data lake | Local filesystem initially | Raw and transformed data storage |
| API | FastAPI | Backend interfaces |
| Dashboard | Streamlit | Initial user interface |
| Containerization | Docker | Reproducible environment |
| Version control | Git and GitHub | Source control |
| CI/CD | GitHub Actions | Automated validation |
| Infrastructure | Terraform | Infrastructure provisioning |
| Cloud | AWS, introduced later | Cloud deployment and storage |
| Retrieval | Embeddings and pgvector, introduced later | Incident and runbook retrieval |

## 5. Architectural Principles

- Reliability detection must be deterministic.
- Evidence collection must be independent of AI interpretation.
- AI investigation must be evidence-grounded.
- Pipeline execution logic must be separate from orchestration logic.
- Data processing must support idempotent execution.
- Failure scenarios must be reproducible and testable.
- Local development must remain cost-conscious.
- Technologies must be introduced only when justified.
- Architecture should remain modular and maintainable.

## 6. Initial Deployment Strategy

The platform will initially run locally.

Local development will be used to validate ingestion, processing, orchestration, reliability checks, incident management and evidence collection.

Docker will be introduced as components require consistent environments.

AWS deployment will be considered after the core platform is working locally.

## 7. Limitations of the Initial Architecture

- The platform will not initially support high availability.
- The system will use synthetic data.
- AI will not automatically repair pipelines.
- Cloud infrastructure will not be required for initial development.
- The initial architecture will prioritize learning, testability and reproducibility over enterprise-scale deployment.