# ADR-0004: Primary database

- **Status**: Superseded by ADR-0012
- **Date**: 2026-12-04 (proposed and accepted the same day)

## Context
The backend must store accounts, one-time tokens (confirmation, recovery, email change), sign-in attempt counters, sessions, records, photo metadata and the outbox/event publication registry. Key needs from the business specs: unique email per account, a list sorted alphabetically by artist and title with a total count, a duplicate check on artist + title + catalog number, enumerated values (format, speed, size, grades), and account deletion that erases the whole collection. Likely extensions: search and filters, purchase price and value, grade history, sharing.

## Decision drivers
- Strong consistency and transactions (single-use tokens, lockout counters, outbox).
- Constraints in the database (uniqueness, check constraints, foreign keys within a module).
- Case-insensitive, language-aware sorting and matching.
- Room for search (full text, trigram) without a second store.
- Managed offering in the chosen region (ADR-0007: AWS `mx-central-1`, where Amazon RDS is available).
- Pilot cost.

## Options considered
### Option A – PostgreSQL (Amazon RDS)
- Pros: ACID transactions; unique and check constraints; ICU collations for case/accent-insensitive comparison and sorting; full-text search and `pg_trgm` for future search; JSONB if flexible attributes are needed; one schema per module supports the future split into services (ADR-0002); first-class support in Spring and Flyway.
- Cons: schema migrations to manage; vertical scaling limits far beyond expected load.
### Option B – MongoDB (document store)
- Pros: flexible schema.
- Cons: weaker relational guarantees; the data is naturally relational; no managed first-party service in the region (would require a third-party provider).
### Option C – Amazon DynamoDB
- Pros: serverless, pay per request.
- Cons: access patterns fixed up front; collated sorting, totals and ad-hoc filters are awkward; strong lock-in.

## Decision
**Option A – PostgreSQL on Amazon RDS** (PostgreSQL 17 or the latest major RDS offers in `mx-central-1` at provisioning time), one database instance for `vinilia-api` with one schema per module (`accounts`, `collection`, `media`) and no foreign keys across schemas (ADR-0002).

**Deployment: Single-AZ for the pilot**, decided by the user on 2026-12-04. Rationale: lower cost while the product is validated.
- Risk: an Availability Zone or instance failure makes the API unavailable until RDS recovers the instance or it is restored from backup (typically minutes, up to the 4-hour recovery time objective); planned maintenance causes short downtime. This puts the 99.5% monthly availability target at risk.
- Mitigations: automated backups with point-in-time recovery (RPO at most 15 minutes), a documented and rehearsed restore procedure, maintenance windows at low-traffic hours.
- **Trigger to move to Multi-AZ** (any of): the pilot opens to the general public or exceeds 1,000 monthly active users; a database outage breaches the 99.5% monthly availability target; the product starts charging users or signs an availability commitment. The change is an in-place RDS modification (no application change).

## Consequences
- Positive: business invariants enforced by the database as well as the code; future search and filters in the same store; low pilot cost.
- Negative: single point of failure during the pilot (accepted risk above); migrations discipline required.
- Follow-up: define the collation for sorting and duplicate matching (collection spec); restore drill before the first public release; data access and migration tooling in ADR-0009.
