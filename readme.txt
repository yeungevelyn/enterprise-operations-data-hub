Enterprise Operations Data Hub
==============================

Overview
--------

Enterprise Operations Data Hub is a Java and Spring Boot platform for collecting,
normalising, storing, querying, and reporting operational trade data received from
multiple upstream systems.

The platform is designed to support both batch ingestion, such as end-of-day CSV
files, and event-driven ingestion, such as real-time updates received through a
message broker. Internal operations users will be able to view consolidated data,
maintain permitted operational fields, and generate reports for downstream users
and systems.

This is a learning and portfolio project focused on modern Java backend development,
system design, cloud deployment, testing, and production-oriented engineering.

Current Architecture
--------------------

The project is a Maven multi-module modular monolith. It is built and deployed as a
single Spring Boot application while maintaining compile-time boundaries between
the main business capabilities.

Modules:

1. datahub-core
   - Contains the internal domain model and business rules.
   - Defines internal repository and integration ports.
   - Must not depend on Spring MVC, JPA, PostgreSQL, Kafka, or AWS.

2. datahub-ingestion
   - Handles CSV parsing and source-data normalisation.
   - Will later contain Kafka event-ingestion logic.
   - Depends on datahub-core.

3. datahub-reporting
   - Generates operational reports and CSV exports.
   - Will later support scheduled generation, email delivery, and S3 storage.
   - Depends on datahub-core.

4. datahub-app
   - Contains the Spring Boot application entry point.
   - Contains REST controllers, application services, JPA adapters, and configuration.
   - Provides PostgreSQL, Flyway, validation, health-check, and dependency wiring.
   - Depends on datahub-core, datahub-ingestion, and datahub-reporting.

Dependency Direction
--------------------

datahub-app       -> datahub-core
datahub-app       -> datahub-ingestion -> datahub-core
datahub-app       -> datahub-reporting -> datahub-core

Core MVP Scope
--------------

- Import operational trade records from CSV files.
- Track import-job status and processing results.
- Normalise source-specific data into a common trade-record model.
- Persist records in PostgreSQL.
- Search, filter, paginate, and view records through REST APIs.
- Allow authorised users to update selected operational fields.
- Preserve an audit history of manual changes.
- Export filtered data and generate operational CSV reports.
- Expose application health and operational status.
- Add real-time Kafka ingestion after the batch-ingestion flow is complete.

Out of Scope for the MVP
------------------------

- Microservice deployment.
- Kubernetes.
- AI agents or machine-learning anomaly detection.
- Fraud detection.
- Complex financial settlement or reconciliation logic.

Technology Stack
----------------

- Java 21
- Spring Boot 4.1
- Maven multi-module build
- Spring MVC
- Spring Data JPA / Hibernate
- PostgreSQL
- Flyway
- Spring Boot Actuator
- JUnit and Spring Boot Test
- Docker and Docker Compose (planned)
- Kafka (planned)
- AWS ECR, ECS Fargate, RDS, S3, Secrets Manager, and CloudWatch (planned)
- Terraform and GitHub Actions (planned)

Planned Service-Access Evolution
--------------------------------

The first version will run as one modular monolith. Once a real external consumer is
introduced, the project will add:

- datahub-api: versioned public interfaces, commands, responses, and error contracts.
- datahub-client: a proxy-based Java client that performs remote HTTP or RPC calls.

External services will not depend on datahub-core or datahub-app. They will interact
with the running platform through a documented REST, RPC, or event contract.

Build
-----

After the Maven Wrapper has been added, build all modules from the repository root:

    ./mvnw clean verify

Current Status
--------------

The multi-module Maven structure and initial dependency boundaries have been created.
Business entities, database migrations, ingestion flows, reporting flows, Docker
configuration, and cloud infrastructure are not yet implemented.

