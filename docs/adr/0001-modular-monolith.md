# ADR-0001: Adopt a Modular Monolith Architecture

- **Status:** Accepted
- **Date:** 2026-12-08

## Context

Mercury is a commerce platform designed to support catalog management,
inventory, orders, payments, fulfillment, notifications, identity,
and reporting.

The system requires clear business boundaries, maintainability,
testability, and the ability to evolve as business requirements grow.

Starting with a distributed architecture would introduce operational
complexity, network failures, distributed data consistency challenges,
and additional infrastructure before these concerns are justified.

The initial architecture should support incremental development while
preserving the possibility of extracting independently deployable
services when necessary.

## Decision

Mercury will initially adopt a modular monolith architecture.

The application will run as a single Spring Boot deployable unit,
using Java 21, Maven, and PostgreSQL.

The planned business modules are:

- Catalog
- Inventory
- Order
- Payment
- Fulfillment
- Notification
- Identity
- Reporting

The codebase will follow a package-by-feature structure.

Each module may organize its internal responsibilities into the
following packages as needed:

- `api`: Public contracts exposed to other modules.
- `application`: Use cases and application orchestration.
- `domain`: Business rules and domain models.
- `infrastructure`: Persistence and external integrations.
- `web`: HTTP endpoints and request/response models.

The following architectural rules will apply:

- Each module owns its business logic and data access.
- Modules must not access another module's repositories directly.
- Cross-module dependencies must target explicitly exposed contracts.
- Modules must not depend on another module's internal implementation.
- Circular dependencies between modules are prohibited.
- Domain events may be used where asynchronous communication or
  reduced coupling is beneficial.
- Shared abstractions must be introduced only when justified by
  concrete requirements.

Module boundaries will be enforced through architectural tests
using ArchUnit.

Initially, modules will share a PostgreSQL instance while maintaining
logical ownership of their respective data.

## Alternatives Considered

### Traditional Layered Monolith

Organize the application primarily around technical layers such as
controllers, services, and repositories.

This approach provides a simple initial structure but may make
business boundaries harder to maintain as the application grows.

It was not selected because Mercury requires explicit module ownership
and controlled dependencies between business capabilities.

### Microservices Architecture

Implement business capabilities as independently deployable services
from the beginning.

This approach provides independent deployment and scaling but
introduces distributed communication, data consistency challenges,
service discovery, and additional operational requirements.

It was not selected for the initial implementation because the
additional complexity is not currently justified.

## Consequences

### Positive

- Simpler development, deployment, and operational workflows.
- Explicit business boundaries within a single application.
- Reduced initial infrastructure requirements.
- Local transactions where appropriate.
- Easier debugging and integration testing.
- A foundation for potential future service extraction.

### Negative

- Modules share a deployment lifecycle.
- Individual modules cannot be independently scaled.
- A failure in one module may affect the entire application.
- Architectural boundaries require continuous enforcement.
- Shared database infrastructure may introduce coupling if data
  ownership rules are violated.

## Evolution Strategy

The architecture will be reviewed as the system evolves.

Service extraction may be considered when justified by:

- Independent scaling requirements.
- Different deployment or release lifecycles.
- Fault isolation requirements.
- Security or compliance requirements.
- Clear business and data ownership boundaries.

Any significant architectural change will be documented in a
subsequent Architecture Decision Record.
