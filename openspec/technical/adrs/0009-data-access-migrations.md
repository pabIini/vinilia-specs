# ADR-0009: Data access and database migrations for the Spring Boot backend

- **Status**: Accepted
- **Date**: 2026-12-04 (proposed and accepted the same day)

## Context
`vinilia-api` is a Java 25 + Spring Boot 4.2 modular monolith (ADR-0002, ADR-0003) on PostgreSQL (ADR-0004), with one schema per module and no cross-schema foreign keys, so that modules can later become separate services. It needs a data access approach and a versioned schema migration tool. Queries are mostly simple CRUD by owner, plus a keyset-paginated, collation-sorted list, a normalized duplicate lookup and a few counter updates (lockout).

## Decision drivers
- Productivity for CRUD-heavy modules.
- Control over the few SQL-specific queries (ICU collation ordering, keyset pagination, normalized duplicate matching, atomic counter updates).
- Versioned, reviewable migrations per module (each module must be able to carry its migrations when extracted).
- Team familiarity and Spring Boot auto-configuration support.

## Options considered
### Data access
#### Option A – Spring Data JPA (Hibernate)
- Pros: the most common Spring stack, high team familiarity; repositories remove boilerplate; optimistic locking with `@Version` maps directly to the record `version` field; native queries available for the collation and keyset cases.
- Cons: ORM complexity (lazy loading, flush timing, N+1 risks); entity mapping must not cross module boundaries (enforced by Spring Modulith tests).
#### Option B – Spring Data JDBC
- Pros: simpler aggregate-oriented model with no lazy loading or session magic; fits "one aggregate per module" well; `@Version` support.
- Cons: fewer features (no dirty checking, limited derived queries); less familiar to most teams.
#### Option C – jOOQ
- Pros: type-safe SQL generated from the schema; full control over PostgreSQL features (collations, window functions).
- Cons: code generation step tied to the database schema; more verbose for plain CRUD; commercial licence needed only for commercial databases (PostgreSQL is covered by the open-source edition).
### Migrations
#### Option D – Flyway
- Pros: plain SQL versioned migrations, easy to review; Spring Boot auto-configuration; one migration location per module schema is straightforward.
- Cons: some advanced features (undo migrations) are in paid editions (not needed).
#### Option E – Liquibase
- Pros: database-agnostic changelogs (XML/YAML/SQL), rollback support.
- Cons: more verbose; database agnosticism is not needed (PostgreSQL only).

## Decision
**Spring Data JPA (Hibernate) + Flyway**, accepted by the user on 2026-12-04 (rationale: the most familiar Spring stack for CRUD-heavy modules, with plain SQL migrations that can move with each module):
- JPA repositories for CRUD; native SQL (or the JPA Criteria API) for the collation-sorted keyset list, the normalized duplicate lookup and the atomic lockout counter update.
- `@Version` for optimistic concurrency on records.
- Flyway with one migration location and one schema per module (`db/migration/accounts`, `db/migration/collection`, `db/migration/media`), SQL migrations only, run at application start in dev and as a separate deployment step in staging and production.
- Integration tests against real PostgreSQL (Testcontainers).

## Consequences
- Positive: familiar stack, minimal boilerplate, reviewable SQL migrations that can move with a module.
- Negative: ORM pitfalls must be watched (query logging in tests, no cross-module entity relations).
- Follow-up: if JPA proves awkward for a module, that module may switch to Spring Data JDBC or jOOQ independently (new ADR).
