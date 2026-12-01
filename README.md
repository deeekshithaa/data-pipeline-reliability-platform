# Data Pipeline Reliability & AI-Assisted Root Cause Analysis Platform

## Overview

A data reliability and incident intelligence platform designed to monitor pipeline execution and dataset health, detect reliability issues, track data lineage, create incidents, collect evidence and support AI-assisted root cause analysis.

## Problem

Data pipelines may complete successfully while producing incomplete, stale, duplicated or incorrect data.

Diagnosing these problems often requires engineers to manually investigate orchestration logs, source data, quality checks, metadata, dependencies and historical incidents.

This project aims to reduce that investigation complexity through deterministic reliability monitoring, evidence collection and AI-assisted investigation.

## Objectives

- Monitor pipeline execution.
- Detect data quality issues.
- Detect freshness and volume anomalies.
- Track pipeline and dataset metadata.
- Identify downstream impact.
- Automatically create incidents.
- Gather investigation evidence.
- Retrieve relevant historical incidents and runbooks.
- Provide evidence-grounded AI investigation.
- Evaluate reliability and AI investigation quality.

## Initial Technology Stack

- Python
- SQL
- PySpark
- Apache Airflow
- Apache Kafka
- PostgreSQL
- FastAPI
- Streamlit
- Docker
- GitHub Actions
- Terraform
- AWS, introduced incrementally
- Embeddings and pgvector, introduced when appropriate

## Development Approach

The project is developed incrementally, starting locally.

Reliability detection and evidence collection are deterministic. AI is an optional investigation layer and will initially operate read-only.

## Project Status

### Phase 0: Discovery and Architecture

- [x] Problem statement
- [x] Functional and non-functional requirements
- [x] Initial architecture
- [x] Initial engineering decisions
- [x] Initial failure scenario catalog
- [x] Initial reliability metric definitions
- [ ] Repository milestone commit

### Upcoming Phases

- Phase 1: Synthetic Data Environment
- Phase 2: Ingestion
- Phase 3: Processing and Orchestration
- Phase 4: Reliability Engine
- Phase 5: Metadata and Lineage
- Phase 6: Incident Management
- Phase 7: Evidence Collection
- Phase 8: AI Investigation
- Phase 9: AI Evaluation
- Phase 10: Dashboard
- Phase 11: CI/CD
- Phase 12: Infrastructure as Code
- Phase 13: Deployment
- Phase 14: Failure Testing
- Phase 15: Final Polish

## Documentation

- [Problem Statement](docs/problem_statement.md)
- [Requirements](docs/requirements.md)
- [Architecture](docs/architecture.md)
- [Engineering Decisions](docs/engineering_decisions.md)
- [Failure Scenarios](docs/failure_scenarios.md)
- [Reliability Metrics](docs/reliability_metrics.md)

## Data

The platform will use synthetic data. No sensitive production data will be used.

## Disclaimer

This is a learning and engineering portfolio project. The initial architecture is not intended to provide production-grade high availability or autonomous remediation.