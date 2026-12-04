# ADR-0002: Backend architecture and API style

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
The mobile app needs a backend that stores accounts and private collections, enforces the business rules and sends emails. Several business rules are specific and security sensitive (`openspec/changes/add-vinyl-collection-core/specs/business/user-accounts/spec.md`): lockout after exactly 5 consecutive failed attempts for 15 minutes, a generic sign-in error, password must not equal the email, recovery message valid for a limited time and a single use, the same response whether or not an account exists for recovery, email change confirmed on the new address with a notification to the old one, and account deletion erasing the whole collection. Collection rules include a private per-user collection, a duplicate warning (artist + title + catalog number) and a sorted list with a total count.

## Decision drivers
- Exact control over the business rules above (especially lockout and enumeration-safe responses).
- Strict per-user privacy enforced server side.
- Low operational load for a small team; one deployable unit at the start.
- Ability to absorb likely extensions (sharing, search and filters, multiple photos, purchase price/value, grade history, third-party sign-in) without re-architecture.
- Portability: avoid deep lock-in to a single vendor's proprietary data model.

## Options considered
### Option A – Backend-as-a-Service (Firebase or Supabase) with client-side logic
- Pros: fastest to start; managed auth, database, storage and email templates; little server code.
- Cons: the built-in auth products do not offer exactly the required per-account lockout (5 attempts / 15 minutes) and enumeration behavior, so custom functions or hooks are needed anyway; business rules split between client, security rules and functions; harder to test end to end; stronger vendor lock-in (especially Firebase/Firestore data model).
### Option B – Custom modular monolith exposing a versioned REST/JSON API (OpenAPI)
- Pros: all rules live in one tested codebase; one deployment and one database; clear internal modules (`accounts`, `collection`, `media`) with enforced boundaries that can be extracted later if needed; REST with an OpenAPI document is simple to cache, debug and generate clients from.
- Cons: more code to write and operate than a BaaS (auth flows, email, file handling); the team owns security of the auth flows.
### Option C – Microservices (separate accounts, collection and media services)
- Pros: independent scaling and deployment.
- Cons: distributed transactions (e.g. account deletion across services), more infrastructure, more operational cost; no scaling need justifies it for a private-collection app.
### Option D – GraphQL API instead of REST (orthogonal to B)
- Pros: flexible queries for future screens.
- Cons: extra complexity (schema, caching, authorization per field) with no current need; the screens map directly to a few resources.

## Decision
Recommended: **Option B – a custom modular monolith (`vinilia-api`) exposing a versioned REST/JSON API (`/v1`) described by an OpenAPI 3.1 document**, with internal modules `accounts`, `collection` and `media` that communicate only through module interfaces and own their tables. Asynchronous side work (emails, photo object deletion) is done through a transactional outbox table processed by a worker running from the same codebase.

## Consequences
- Positive: business rules are explicit, testable and in one place; a single transaction can delete an account and its collection; the OpenAPI document is the contract for the mobile app and for contract tests.
- Negative: the team implements and maintains the auth flows (mitigated by ADR-0005's constraints and security tests).
- Follow-up: module boundaries enforced by lint rules; OpenAPI document versioned in the `vinilia-api` repository and published as a CI artifact; breaking changes require `/v2` or additive evolution.
