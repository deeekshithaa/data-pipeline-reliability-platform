# Engineering Decisions

## ED-001: Local-First Development

**Decision:** Develop the initial platform locally.

**Reason:** Validate core functionality without cloud costs or unnecessary infrastructure.

**Tradeoff:** Local development does not fully reproduce cloud infrastructure behavior.

**Future consideration:** Introduce AWS after core functionality is validated.

## ED-002: PostgreSQL for Metadata and Incidents

**Decision:** Use PostgreSQL for pipeline metadata, dataset metadata, execution history, quality results, lineage relationships and incidents.

**Reason:** These entities are relational and benefit from SQL, constraints and transactional operations.

**Tradeoff:** PostgreSQL is not intended to replace the data lake or distributed processing storage.

## ED-003: Local Data Lake Initially

**Decision:** Use local filesystem storage for initial data lake development.

**Reason:** Reduce costs and focus on ingestion, data layout, transformation and reliability.

**Tradeoff:** Local filesystem behavior differs from object storage behavior.

**Future consideration:** Introduce S3-compatible storage or AWS S3.

## ED-004: Airflow for Orchestration

**Decision:** Use Apache Airflow to manage scheduling, dependencies, retries and backfills.

**Reason:** Separate orchestration from business logic and learn production workflow management.

**Tradeoff:** Airflow introduces operational complexity and is not needed for every simple workflow.

## ED-005: Deterministic Reliability Detection

**Decision:** Implement reliability checks using deterministic logic rather than AI.

**Reason:** Freshness, schema, volume, null and duplicate checks must be reproducible, testable and predictable.

**Tradeoff:** Rule-based checks require configuration and may need refinement to reduce false positives.

## ED-006: Evidence Before AI

**Decision:** Build deterministic evidence collection before implementing AI-assisted investigation.

**Reason:** AI conclusions must be grounded in actual system information.

**Tradeoff:** Evidence collection and modeling require additional development effort before AI features are available.

## ED-007: AI is Read-Only Initially

**Decision:** The AI assistant will not execute pipeline actions or destructive operations.

**Reason:** The AI is an investigation aid, not an autonomous operational agent.

**Tradeoff:** Recommendations will require an engineer to take action.

## ED-008: Modular Application Design

**Decision:** Organize the platform by logical responsibilities, with clear interfaces between components.

**Reason:** Improve testability, maintainability and the ability to explain architectural boundaries.

**Tradeoff:** Excessive modularity can create unnecessary complexity. Modules will be introduced as needed.

## ED-009: Synthetic Data

**Decision:** Use synthetic data throughout development and demonstrations.

**Reason:** Avoid sensitive data and enable reproducible failure testing.

**Tradeoff:** Synthetic data may not fully represent real-world distributions or edge cases.

## ED-010: Technology Introduction by Need

**Decision:** Introduce technologies incrementally rather than deploying the entire stack upfront.

**Reason:** Reduce complexity, cost and debugging overhead.

**Tradeoff:** Some integrations will be deferred until their supporting components exist.