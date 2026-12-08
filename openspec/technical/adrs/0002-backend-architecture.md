# ADR-0002: Backend architecture and API style

- **Status**: Proposed
- **Date**: 2026-12-08

## Context
The app needs a backend that stores accounts and private collections, enforces security-sensitive rules (5-attempt / 15-minute lockout, generic sign-in errors, single-use expiring recovery links, enumeration-safe recovery, email change confirmation, account deletion erasing the collection) and sends emails (`openspec/changes/add-vinyl-collection-core/specs/business/`).

Requested by the product owner: backend services in Java + Spring Boot (ADR-0003), as **one Spring Boot service** for now.

## Decision drivers
- Exact control over the business rules and per-user privacy enforced server side.
- Low operational load and cost during the pilot.
- Ability to split modules into separate services later without rewriting them.
- Client-agnostic API (iOS now, Android later).

## Options considered
### Option A – Backend-as-a-Service (Firebase, Supabase)
- Cons: lockout and enumeration rules not configurable exactly; rules split across client and functions; vendor lock-in; does not fit Java + Spring Boot.
### Option B – Modular monolith: one Spring Boot service with splittable modules, REST/JSON + OpenAPI
- Pros: one deployable and one database; rules in one tested codebase; documented path to separate services.
- Cons: modules scale together; boundaries must be enforced.
### Option C – Separate Spring Boot microservices from day one
- Cons: service-to-service auth, a message broker and distributed consistency from the first release; 2-3 times the infrastructure cost; no scaling need.
### Option D – GraphQL instead of REST
- Cons: extra complexity with no current need.

## Decision
Recommended: **Option B – one Spring Boot service, `vinilia-api`, exposing REST/JSON under `/v1` described by OpenAPI 3.1**, with modules `accounts`, `collection` and `media` built to be split later:
- Each module owns its own database schema; no foreign keys or joins across schemas.
- Modules call each other only through published module APIs and exchange domain events (`AccountDeleted`, `RecordDeleted`) stored in the same transaction (transactional outbox, ADR-0003), processed in-process.
- Module boundaries are verified by architecture tests in CI.
- API paths map one-to-one to modules (`/v1/auth`, `/v1/me` → accounts; `/v1/records`, `/v1/reference` → collection; `/v1/photo-uploads` → media), so a later split is a routing change.

## Consequences
- Positive: one deployable during the pilot; a clear path to separate services.
- Negative: cross-module clean-up (account and record deletion) is eventually consistent (minutes).
- Follow-up: OpenAPI document published by CI; breaking changes need `/v2`.
