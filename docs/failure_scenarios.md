# Failure Scenarios

## Purpose

This document defines the initial failure scenarios used to test the Data Pipeline Reliability and AI-Assisted Root Cause Analysis Platform.

Failures must be configurable and reproducible where possible. Each scenario should validate detection, evidence collection, incident creation and recovery behavior.

## Initial Failure Catalog

| ID | Scenario | Expected Detection |
|---|---|---|
| F-01 | API timeout | Ingestion error and pipeline run failure |
| F-02 | API rate limiting | HTTP 429 detection and retry handling |
| F-03 | Duplicate events | Duplicate key validation |
| F-04 | Missing required fields | Schema or required-field validation |
| F-05 | Unexpected schema change | Schema comparison |
| F-06 | Critical null values | Null threshold validation |
| F-07 | Transaction volume drop | Volume anomaly check |
| F-08 | Dataset staleness | Freshness threshold violation |
| F-09 | Invalid timestamps | Timestamp validation |
| F-10 | Missing partition | Partition completeness validation |
| F-11 | Corrupted records | Parsing or record validation failure |
| F-12 | Spark task failure | Processing failure status and logs |
| F-13 | Airflow retry exhaustion | Workflow failure detection |
| F-14 | Upstream pipeline failure | Dependency failure detection |
| F-15 | Partial processing | Input, output and rejected record reconciliation |
| F-16 | PostgreSQL unavailable | Application or metadata persistence error |
| F-17 | AI service unavailable | AI investigation unavailable while core reliability continues |
| F-18 | AI unsupported hypothesis | AI evaluation detects unsupported claims |

## Failure Testing Process

For each implemented failure scenario, document:

1. Failure configuration.
2. Expected behavior.
3. Actual behavior.
4. Detection result.
5. Incident result.
6. Evidence collected.
7. Recovery behavior.
8. Root cause.
9. Prevention or engineering improvement.

## Reproducibility

Failure scenarios should use configuration and deterministic generation where applicable.

Randomized synthetic data should support a reproducible seed.

## Initial Priority

Early implementation will prioritize:

- Volume anomalies.
- Freshness violations.
- Schema changes.
- Duplicate records.
- Missing required fields.
- Pipeline failures.
- Upstream dependency failures.

Other scenarios will be introduced as the platform evolves.