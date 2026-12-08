# Mercury

An enterprise-oriented commerce, order, payment, and fulfillment
platform built with Java and Spring Boot.

[![CI](https://github.com/Mestane/mercury/actions/workflows/ci.yaml/badge.svg?branch=main&event=push)](https://github.com/Mestane/mercury/actions/workflows/ci.yaml)
![Java](https://img.shields.io/badge/Java-21-orange)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-4.2.0-6DB33F)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-19-4169E1)
![Maven](https://img.shields.io/badge/Maven-Build-C71A36)
[![License](https://img.shields.io/badge/License-Apache%202.0-blue.svg)](LICENSE)
![Status](https://img.shields.io/badge/Status-In%20Development-yellow)

## Overview

Mercury is a backend platform designed to model the architectural
and operational challenges of modern commerce systems.

The project focuses on domain modeling, transactional consistency,
reliable payment processing, event-driven communication, security,
observability, and production-oriented software engineering practices.

Mercury is being developed incrementally, starting with a modular
monolith and evolving toward a distributed architecture where
justified by concrete requirements.

## Architecture

Mercury initially adopts a modular monolith architecture with
explicit business boundaries and controlled module dependencies.

The architectural principles include:

- Domain-oriented modular design.
- Explicit module contracts and data ownership.
- Separation of business logic from infrastructure concerns.
- Prevention of circular module dependencies.
- Incremental architectural evolution.
- Automated architectural validation.

### Target Architecture

```mermaid
flowchart TB
    Client[Client Applications]

    subgraph Mercury["Mercury - Modular Monolith"]
        direction TB

        API[REST API]

        subgraph Modules["Business Modules"]
            Catalog
            Inventory
            Order
            Payment
            Fulfillment
            Notification
            Identity
            Reporting
        end

        API --> Modules
    end

    Client --> API
    Modules --> DB[(PostgreSQL)]
```

This diagram represents the intended architecture. Business modules
and REST endpoints are not yet implemented.

For the rationale behind the initial architecture, see
[ADR-0001: Adopt a Modular Monolith Architecture](docs/adr/0001-adopt-modular-monolith.md).

## Technology Stack

### Current

| Technology | Purpose |
| --- | --- |
| Java 21 | Application development |
| Spring Boot 4.2.0 | Application framework |
| Spring JDBC | Database connectivity |
| HikariCP | Database connection pooling |
| PostgreSQL 19 | Relational database |
| Maven | Build and dependency management |
| Docker Compose | Local infrastructure |
| Git | Version control |
| EditorConfig | Consistent editor configuration |

### Planned

The following technologies will be introduced incrementally as
their corresponding requirements are implemented.

| Technology | Purpose |
| --- | --- |
| Spring Data JPA and Hibernate | Persistence and ORM |
| Flyway | Database schema migrations |
| Spring Security | Authentication and authorization |
| Keycloak | Identity and access management |
| JUnit and Mockito | Automated testing |
| Testcontainers | Infrastructure-backed integration testing |
| ArchUnit | Architectural validation |
| WireMock | External service simulation |
| Resilience4j | Fault tolerance and resilience |
| Kafka or RabbitMQ | Event-driven communication |
| Redis | Caching and rate limiting |
| Elasticsearch | Search capabilities |
| Micrometer | Application metrics |
| Prometheus and Grafana | Monitoring and visualization |
| OpenTelemetry | Distributed observability |
| GitHub Actions | Continuous integration and delivery |
| Kubernetes and Helm | Container orchestration |
| Terraform | Infrastructure as code |
| React and TypeScript | Frontend application |

## Business Modules

The following modules represent the planned business capabilities.

| Module | Responsibility |
| --- | --- |
| Catalog | Product information and catalog management |
| Inventory | Stock management and inventory reservations |
| Order | Order lifecycle and business workflows |
| Payment | Payment processing, refunds, and provider integration |
| Fulfillment | Shipment and fulfillment workflows |
| Notification | Business and customer notifications |
| Identity | Identity and access management |
| Reporting | Business reporting and analytical queries |

Each module will own its business logic and expose explicitly
defined contracts to other modules.

## Getting Started

### Prerequisites

- Java 21
- Docker
- Docker Compose
- Git

Maven does not need to be installed separately because the
repository includes the Maven Wrapper.

### Environment Configuration

Create a local environment file from the provided template:

```bash
cp .env.example .env
```

Generate a secure database password:

```bash
openssl rand -hex 32
```

Replace the placeholder value of `POSTGRES_PASSWORD` in `.env`
with the generated password.

Restrict access to the local environment file:

```bash
chmod 600 .env
```

The `.env` file contains local configuration and secrets.
It must never be committed to version control.

### Start Infrastructure

Start the PostgreSQL container:

```bash
docker compose up -d
```

Verify the container status:

```bash
docker compose ps
```

The PostgreSQL service should report a healthy status before
starting the application.

### Build the Application

Ensure that Java 21 is selected:

```bash
java -version
```

Build and verify the project:

```bash
./mvnw clean verify
```

### Run the Application

```bash
./mvnw spring-boot:run
```

At the current development stage, Mercury does not expose HTTP
endpoints. The application may exit normally after completing
its startup lifecycle.

### Stop Infrastructure

```bash
docker compose down
```

PostgreSQL data is preserved in a Docker named volume.

## Project Structure

```text
mercury/
├── .mvn/
│   └── wrapper/
├── docs/
│   └── adr/
├── src/
│   └── main/
│       ├── java/
│       │   └── com/
│       │       └── mercury/
│       │           └── MercuryApplication.java
│       └── resources/
│           └── application.yaml
├── .editorconfig
├── .env.example
├── .gitignore
├── compose.yaml
├── mvnw
├── mvnw.cmd
├── pom.xml
└── README.md
```

Business modules will follow a package-by-feature structure.

Each module may introduce the following internal packages
when required:

```text
com.mercury.<module>/
├── api/
├── application/
├── domain/
├── infrastructure/
└── web/
```

Packages will be introduced as their responsibilities emerge
rather than being created prematurely.

## Development Workflow

Mercury follows a trunk-based development approach with
short-lived feature branches.

Development practices include:

- Conventional Commits.
- Small and focused changes.
- Explicit architectural decisions.
- Automated testing and architectural validation.
- Secure configuration and secret management.
- Incremental delivery.

## Roadmap

| Phase | Focus | Status |
| --- | --- | --- |
| 1 | Project foundation and infrastructure | In Progress |
| 2 | Spring fundamentals and REST APIs | Planned |
| 3 | Persistence, testing, and inventory | Planned |
| 4 | Order lifecycle and idempotency | Planned |
| 5 | Security and payment integration | Planned |
| 6 | Transactional outbox and messaging | Planned |
| 7 | Distributed workflows and fulfillment | Planned |
| 8 | CQRS, caching, and search | Planned |
| 9 | Observability and performance | Planned |
| 10 | Service extraction and distributed architecture | Planned |
| 11 | Frontend development | Planned |
| 12 | CI/CD and cloud infrastructure | Planned |
| 13 | Production readiness and final refinements | Planned |

## Architecture Decisions

Significant architectural decisions are documented as
Architecture Decision Records (ADRs).

| ADR | Decision | Status |
| --- | --- | --- |
| [ADR-0001](docs/adr/0001-adopt-modular-monolith.md) | Adopt a Modular Monolith Architecture | Accepted |

## Project Status

Mercury is under active development.

The initial project foundation, local PostgreSQL infrastructure,
and database connectivity have been established.

Business capabilities and production-oriented infrastructure
will be introduced incrementally throughout the project lifecycle.
## License

Mercury is licensed under the [Apache License 2.0](LICENSE).
