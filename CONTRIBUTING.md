# Contributing to Mercury

Thank you for your interest in contributing to Mercury.

This document describes the development practices, architectural
principles, and contribution requirements used throughout the project.

## Getting Started

Before contributing, familiarize yourself with:

- [Project overview and setup instructions](README.md)
- [Architecture decisions](docs/adr/)
- [Project license](LICENSE)

Ensure that your local development environment meets the requirements
documented in the README.

## Development Workflow

Mercury follows a trunk-based development approach with short-lived
branches and incremental delivery.

The `main` branch is the primary integration branch and should remain
in a buildable state.

The expected contribution workflow is:

1. Identify or discuss the proposed change.
2. Create a branch from the latest `main`.
3. Implement a focused change.
4. Add or update relevant tests.
5. Verify the project locally.
6. Commit the changes using Conventional Commits.
7. Open a pull request.
8. Address review feedback.
9. Merge after the applicable checks and reviews pass.

Avoid long-lived feature branches and unrelated changes within
a single pull request.

## Branch Naming

Branch names must use lowercase letters and kebab-case.

Use an appropriate prefix to describe the purpose of the branch.

| Prefix | Purpose | Example |
| --- | --- | --- |
| `feat/` | New functionality | `feat/product-catalog` |
| `fix/` | Bug fixes | `fix/inventory-reservation` |
| `refactor/` | Internal code improvements | `refactor/payment-service` |
| `docs/` | Documentation changes | `docs/payment-api` |
| `test/` | Test additions or improvements | `test/order-service` |
| `chore/` | Maintenance tasks | `chore/update-dependencies` |
| `build/` | Build configuration | `build/configure-maven` |
| `ci/` | CI/CD configuration | `ci/add-build-pipeline` |
| `perf/` | Performance improvements | `perf/catalog-query` |

## Commit Messages

Mercury follows the Conventional Commits specification.

The expected format is:

    type(scope): description

The scope is optional.

Examples:

    feat(catalog): add product creation
    fix(inventory): prevent negative stock
    refactor(order): simplify state transitions
    test(payment): cover duplicate payment requests
    docs: update development instructions
    build: configure postgres connectivity
    ci: add maven verification workflow

Commit messages should:

- Be written in English.
- Use the imperative mood.
- Describe the purpose of the change.
- Remain concise and meaningful.
- Represent a focused and logically coherent change.

Breaking changes must be explicitly documented using the
Conventional Commits breaking change syntax.

## Coding Standards

### General

- Use Java 21 and the project's managed dependency versions.
- Follow the formatting rules defined in `.editorconfig`.
- Use English for identifiers, comments, and documentation.
- Prefer descriptive names over unnecessary abbreviations.
- Keep classes and methods focused on clear responsibilities.
- Prefer readable and maintainable solutions.
- Avoid speculative abstractions and premature optimization.
- Do not introduce unnecessary dependencies.
- Remove unused imports, dead code, and temporary debug statements.

Comments should explain non-obvious decisions and constraints
rather than repeat what the code already expresses.

### Spring Boot

- Prefer constructor injection over field injection.
- Use Spring-managed components where appropriate.
- Prefer framework conventions over unnecessary configuration.
- Keep business logic independent of web and persistence details
  where practical.
- Keep HTTP controllers focused on request handling.
- Define transaction boundaries deliberately.
- Avoid exposing persistence entities directly as public API models.
- Use structured and meaningful logging.
- Never log credentials, access tokens, or sensitive personal data.

### Error Handling

- Use exceptions that communicate meaningful failure conditions.
- Avoid silently swallowing exceptions.
- Preserve the original cause when translating exceptions.
- Do not expose internal implementation details to API consumers.
- Handle expected business failures explicitly.

## Architecture Guidelines

Mercury adopts a modular monolith architecture.

The architecture is described in
[ADR-0001](docs/adr/0001-adopt-modular-monolith.md).

The following rules apply to all business modules:

- Organize packages by business capability.
- Respect explicitly defined module boundaries.
- Access other modules through their exposed contracts.
- Do not depend on another module's internal implementation.
- Do not access another module's repositories directly.
- Avoid circular module dependencies.
- Preserve module-level ownership of business logic and data.
- Introduce shared abstractions only when justified.

Architectural tests will enforce these boundaries as the
corresponding infrastructure is introduced.

Significant architectural changes must be documented through
Architecture Decision Records before implementation.

## Database Guidelines

- Never commit database credentials.
- Use environment-specific configuration.
- Preserve explicit data ownership between modules.
- Define transaction boundaries according to business consistency
  requirements.
- Use parameterized queries instead of concatenating user input
  into SQL statements.
- Consider query efficiency and indexing when introducing new
  database access patterns.

Once database migration infrastructure is introduced:

- Manage schema changes through version-controlled migrations.
- Do not modify migrations that have already been applied to
  shared environments.
- Introduce corrective migrations when changes are required.

## Testing Guidelines

Contributions should include tests appropriate to the behavior
being introduced or modified.

As the testing infrastructure evolves, Mercury will use:

- Unit tests for isolated business behavior.
- Integration tests for persistence and external dependencies.
- Architectural tests for module boundaries.
- Contract tests for service integration where applicable.
- End-to-end tests for critical business workflows.

Tests should:

- Verify observable behavior rather than implementation details.
- Be deterministic and repeatable.
- Use descriptive names.
- Avoid unnecessary mocking.
- Remain independent of execution order.
- Cover relevant failure scenarios and boundary conditions.

Bug fixes should include regression tests whenever practical.

## Local Verification

Before submitting a pull request, ensure that Java 21 is selected.

    java -version

Run the Maven verification lifecycle:

    ./mvnw clean verify

Check the working tree and whitespace:

    git status --short
    git diff --check

When infrastructure-dependent tests are required, start the
necessary local services according to the README.

Do not submit changes with known build or test failures without
explicitly documenting and discussing them.

## Pull Requests

Pull requests should be small, focused, and easy to review.

A pull request should describe:

- The problem being addressed.
- The implemented solution.
- Relevant design decisions.
- Testing and verification performed.
- Known limitations or follow-up work.
- Related issues, when applicable.

Use a Conventional Commit-style pull request title.

Avoid combining unrelated features, refactoring, formatting changes,
and dependency updates in the same pull request.

The preferred merge strategy is squash merging.

## Code Review

Code review is intended to improve correctness, maintainability,
security, and shared understanding.

Reviewers should consider:

- Functional correctness.
- Architectural consistency.
- Business rule enforcement.
- Transactional behavior.
- Error handling.
- Security implications.
- Test coverage.
- Performance implications.
- Readability and maintainability.

Feedback should be constructive, specific, and respectful.

Contributors are expected to address relevant feedback or explain
the reasoning behind an alternative approach.

## Security and Configuration

Never commit:

- Passwords or database credentials.
- API keys and access tokens.
- Private keys and certificates containing private keys.
- Local `.env` files.
- Sensitive customer or personal data.

Use placeholders when documenting configuration examples.

Suspected security vulnerabilities should not be disclosed through
public issues or pull requests.

## Documentation

Update the relevant documentation when a contribution changes:

- Public API behavior.
- Application configuration.
- Development workflows.
- Architectural decisions.
- Infrastructure requirements.
- Operational behavior.

Documentation should be written in clear technical English.

## Contribution Licensing

Unless explicitly stated otherwise, contributions are submitted
under the project's [Apache License 2.0](LICENSE).
