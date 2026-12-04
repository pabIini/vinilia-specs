# ADR-0002: Backend architecture and API style

- **Status**: Accepted
- **Date**: 2026-12-04 (revised after the user's backend stack decision and accepted the same day)

## Context
The mobile app needs a backend that stores accounts and private collections, enforces the business rules and sends emails. Several business rules are specific and security sensitive (`openspec/changes/add-vinyl-collection-core/specs/business/user-accounts/spec.md`): lockout after exactly 5 consecutive failed attempts for 15 minutes, a generic sign-in error, password must not equal the email, recovery message valid for a limited time and a single use, the same response whether or not an account exists for recovery, email change confirmed on the new address with a notification to the old one, and account deletion erasing the whole collection. Collection rules include a private per-user collection, a duplicate warning (artist + title + catalog number) and a sorted list with a total count.

The user decided to build the backend "services" with Java + Spring Boot (ADR-0003). This ADR keeps the recommendation of a modular monolith **built so that each module can later be split into its own Spring Boot service**; the user then explicitly chose a single Spring Boot service (see Decision).

## Decision drivers
- Exact control over the business rules above (especially lockout and enumeration-safe responses).
- Strict per-user privacy enforced server side.
- Low operational load for a small team at pilot stage.
- Ability to split modules into independent services later without rewriting them.
- Ability to absorb likely extensions (sharing, search and filters, multiple photos, purchase price/value, grade history, third-party sign-in, an Android client).
- Client-agnostic API (iOS now, Android later).

## Options considered
### Option A – Backend-as-a-Service (Firebase or Supabase) with client-side logic
- Pros: fastest to start; managed auth, database, storage and email templates.
- Cons: built-in auth products do not offer exactly the required lockout and enumeration behavior; rules split between client, security rules and functions; strong vendor lock-in; does not fit the user's Java + Spring Boot decision.
### Option B – Modular monolith (one Spring Boot application) with modules designed to be split later, exposing a versioned REST/JSON API (OpenAPI)
- Pros: all rules in one tested codebase; one deployment, one database instance; module boundaries verified by tests; cross-module communication through module APIs and domain events, so a module can be extracted into its own service by replacing in-process calls with HTTP calls and in-process events with a message broker.
- Cons: one deployable unit (modules scale together); the extraction path must be kept honest (no shortcuts across module boundaries).
### Option C – Separate Spring Boot microservices from day one (accounts, collection, media)
- Pros: independent deployment and scaling; matches a literal reading of "services".
- Cons: three deployables, service-to-service authentication, a message broker and distributed consistency (for example account deletion across services, attaching a photo while saving a record) from the first release; roughly 2-3 times the infrastructure and operational cost; no scaling need justifies it for a private-collection pilot.
### Option D – GraphQL API instead of REST (orthogonal to B and C)
- Pros: flexible queries.
- Cons: extra complexity with no current need.

## Decision
**Option B – a modular monolith `vinilia-api` (one Spring Boot application) exposing a versioned REST/JSON API (`/v1`) described by OpenAPI 3.1**, with modules `accounts`, `collection` and `media` built to be split later:
- Each module owns its own database schema; **no foreign keys or joins across module schemas**; other modules reference its entities only by id.
- Modules call each other only through a published module API (Java interfaces in the module's API package) and communicate state changes through domain events (for example `AccountDeleted`, `RecordDeleted`), persisted transactionally (outbox, ADR-0003).
- Module boundaries are verified by automated architecture tests in CI.
- Each module has its own configuration prefix, Flyway migration location (ADR-0009) and test suite, so it can be moved to its own repository and Spring Boot application.
- The API path layout (`/v1/auth`, `/v1/me`, `/v1/records`, `/v1/photo-uploads`) maps one-to-one to modules, so a future split can be routed at the load balancer without client changes.

**User decision (2026-12-04)**: the user explicitly chose **one Spring Boot service** (this modular monolith) rather than separate services from day one (Option C), keeping the modules splittable later as described above. Rationale: lower cost and operational load during the pilot, with a documented path to separate services when scale or team structure requires it.

## Consequences
- Positive: business rules explicit and testable in one place; one deployable to operate during the pilot; a documented, low-cost path to separate services.
- Negative: account deletion and record deletion clean up other modules' data through events (eventually consistent within minutes) instead of a single cross-schema transaction; the team owns the auth flows (ADR-0005).
- Follow-up: architecture tests for module boundaries; the OpenAPI document is versioned in `vinilia-api` and published by CI; breaking changes require `/v2` or additive evolution.
