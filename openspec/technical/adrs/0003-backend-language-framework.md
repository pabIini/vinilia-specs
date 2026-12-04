# ADR-0003: Backend language and framework

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
ADR-0002 recommends a modular monolith exposing a REST API. A language and framework must be chosen for `vinilia-api` (HTTP API and outbox worker). ADR-0001 recommends TypeScript for the mobile app.

## Decision drivers
- Shared language and tooling with the mobile app (generated API types, validation rules, developer mobility).
- Structure for a modular monolith (modules, dependency injection, testability).
- Mature libraries for Argon2id, JWT, S3, image processing, PostgreSQL and OpenAPI generation.
- Ease of hiring and operating.

## Options considered
### Option A – TypeScript on Node.js LTS with NestJS (Fastify adapter)
- Pros: same language as the mobile app; NestJS modules map directly to `accounts`, `collection`, `media`; built-in DI and testing utilities; OpenAPI generation; mature libraries (`argon2`, `jose`, AWS SDK v3, `sharp` for images).
- Cons: framework conventions add some boilerplate; Node.js CPU-bound work (image re-encoding) must be bounded to avoid blocking requests (`sharp` runs on a native thread pool, which mitigates it).
### Option B – TypeScript on Node.js with a minimal framework (Fastify/Hono)
- Pros: lighter, fewer abstractions, very fast.
- Cons: the modular structure, DI and conventions must be built and policed by hand.
### Option C – Kotlin with Spring Boot
- Pros: very mature ecosystem (Spring Security), strong typing, excellent performance.
- Cons: different language from the mobile app; heavier runtime; no type sharing with the client.
### Option D – Go
- Pros: small binaries, low memory, simple deployment.
- Cons: different language; more hand-written plumbing for validation and OpenAPI; smaller ecosystem for this kind of CRUD/auth app.

## Decision
Recommended: **Option A – TypeScript on the current Node.js LTS with NestJS on the Fastify adapter.** Request validation is declared once and exported in the OpenAPI document, from which the mobile client types are generated. The data access library and migration tool will be chosen when the first backend story is refined (constraint: versioned, reviewable SQL migrations).

## Consequences
- Positive: one language across the stack; a framework that enforces module structure.
- Negative: NestJS major upgrades must be tracked; CPU-heavy image processing must stay bounded (size limits in the media spec).
- Follow-up: pick the data access/migrations library (open technical question); set up linting rules that forbid cross-module imports except through module interfaces.
