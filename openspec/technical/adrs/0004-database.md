# ADR-0004: Primary database

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
The backend must store accounts, one-time tokens (confirmation, recovery, email change), sign-in attempt counters, sessions, records and photo metadata. Key needs from the business specs: unique email per account, a list sorted alphabetically by artist and title with a total count, a duplicate check on artist + title + catalog number, enumerated values (format, speed, size, grades), and account deletion that erases the whole collection. Likely extensions: search and filters, purchase price and value, grade history, sharing.

## Decision drivers
- Strong consistency and transactions (account deletion, single-use tokens, lockout counters).
- Constraints in the database (uniqueness, check constraints, foreign keys with cascade).
- Language-aware, case- and accent-insensitive sorting and matching.
- Room for search (full text, trigram) and reporting without adding a second store.
- Managed offering on the chosen cloud (ADR-0007).

## Options considered
### Option A – PostgreSQL (managed)
- Pros: ACID transactions; unique and check constraints; `ON DELETE CASCADE`; ICU nondeterministic collations for case/accent-insensitive comparison and sorting; full-text search and `pg_trgm` for future search; JSONB if flexible attributes are needed; widely available managed service; optional row-level security as defence in depth.
- Cons: schema migrations must be managed; vertical scaling limits (far beyond expected load).
### Option B – MongoDB (document store)
- Pros: flexible schema; a record maps naturally to a document.
- Cons: weaker relational guarantees for cross-entity rules (unique email plus tokens, cascading deletion); the data is naturally relational; future aggregation/search needs extra work.
### Option C – Amazon DynamoDB
- Pros: serverless, scales without management, pay per request.
- Cons: access patterns must be designed up front; sorting by collated artist/title, total counts and future ad-hoc filters are awkward; strong vendor lock-in.

## Decision
Recommended: **Option A – PostgreSQL (version 17 or the latest major supported by the managed service at implementation time)**, one database owned by `vinilia-api`, with one schema per module (`accounts`, `collection`, `media`).

## Consequences
- Positive: business invariants are enforced by the database as well as the code; future search and filters can use indexes, full-text search and trigrams in the same store.
- Negative: requires a migrations discipline and backup/restore drills.
- Follow-up: define the collation used for sorting and duplicate matching (see the collection technical spec); enable point-in-time recovery.
