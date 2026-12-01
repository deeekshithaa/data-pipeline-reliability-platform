# Reliability Metrics

## Purpose

Define measurable indicators for pipeline reliability, data quality, incident management and AI investigation.

Metrics will be implemented and measured as the platform evolves. No results are assumed in advance.

## Operational Metrics

| Metric | Definition |
|---|---|
| Pipeline Success Rate | Successful runs divided by total runs |
| Pipeline Failure Rate | Failed runs divided by total runs |
| Detection Latency | Time between failure occurrence and detection |
| Incident Creation Latency | Time between detection and incident creation |
| Mean Time to Detect (MTTD) | Average time to detect incidents |
| Mean Time to Resolve (MTTR) | Average time from incident detection to resolution |
| Pipeline Duration | Time taken by a pipeline run |
| Retry Rate | Percentage of runs or tasks requiring retries |

## Data Quality Metrics

| Metric | Definition |
|---|---|
| Freshness Lag | Difference between expected and actual data availability |
| Quality Check Pass Rate | Passed checks divided by total checks |
| Volume Deviation | Difference between observed and expected volume |
| Duplicate Rate | Duplicate records divided by total records |
| Rejected Record Rate | Rejected records divided by received records |
| Schema Change Count | Number of unexpected schema changes |

## AI Evaluation Metrics

| Metric | Definition |
|---|---|
| Evidence Citation Accuracy | Whether citations support the claims made |
| Hypothesis Relevance | Whether proposed causes are relevant to the scenario |
| Retrieval Relevance | Whether retrieved context is useful |
| Unsupported Claim Rate | Claims not supported by available evidence |
| Recommendation Usefulness | Whether investigation steps are relevant and actionable |

## Measurement Principles

- Metrics must be derived from actual system data.
- Definitions must remain consistent.
- Measurements must be documented.
- Evaluation scenarios must be reproducible.
- Results must not be fabricated.
- AI metrics must be evaluated independently of operational detection metrics.