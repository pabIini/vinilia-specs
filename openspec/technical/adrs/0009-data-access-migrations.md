# ADR-0009: Data access and database migrations

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
`vinilia-api` (Java 25 + Spring Boot 4.2, ADR-0003) uses PostgreSQL (ADR-0004) with one schema per module and no cross-schema foreign keys (ADR-0002). Queries are mostly owner-scoped CRUD plus a collation-sorted keyset list, a normalized duplicate lookup and atomic lockout counter updates. Requested by the product owner: Spring Data JPA (Hibernate) + Flyway.

## Decision drivers
- Productivity for CRUD-heavy modules; control over the few PostgreSQL-specific queries.
- Versioned, reviewable migrations per module (movable with the module).
- Team familiarity and Spring Boot auto-configuration.

## Options considered
### Option A – Spring Data JPA (Hibernate)
- Pros: most familiar Spring stack; repositories; `@Version` for optimistic locking; native queries where needed.
- Cons: ORM pitfalls (lazy loading, N+1); entities must not cross module boundaries.
### Option B – Spring Data JDBC
- Pros: simpler aggregate model.
- Cons: fewer features; less familiar.
### Option C – jOOQ
- Pros: type-safe SQL, full PostgreSQL features.
- Cons: code generation step; verbose for plain CRUD.
### Option D – Flyway (migrations)
- Pros: plain SQL migrations; Spring Boot auto-configuration; one location per module.
### Option E – Liquibase (migrations)
- Cons: more verbose; database agnosticism not needed.

## Decision
Recommended: **Spring Data JPA (Hibernate) + Flyway**:
- JPA repositories for CRUD; native SQL for the collated keyset list, the duplicate lookup and the lockout counter.
- `@Version` for record optimistic concurrency.
- Flyway SQL migrations, one location and schema per module (`db/migration/accounts`, `collection`, `media`), run at start-up in development and as a deployment step in production.
- Integration tests against real PostgreSQL (Testcontainers).

## Consequences
- Positive: familiar stack; reviewable migrations that move with a module.
- Negative: ORM pitfalls must be watched (query logging in tests).
