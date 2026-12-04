# ADR-0003: Backend language and framework

- **Status**: Accepted
- **Date**: 2026-12-04 (proposed and accepted the same day)

## Context
ADR-0002 defines the backend as a modular monolith (`vinilia-api`) exposing a REST API, built so that modules can be split into separate services later. A language and framework must be chosen for the HTTP API and the background processing (outbox: emails, photo object deletion). The first proposal recommended TypeScript with NestJS to share a language with a React Native app; that driver disappeared when the user chose a native iOS app (ADR-0001). The user decided on **Java + Spring Boot**.

Versions verified on 2026-12-04: Java 25 is the current LTS release (GA September 2025; the next LTS is expected in September 2027); Spring Boot 4.2.0 is the latest release (released 2026-11-30, open-source support until 2027-12-31 per endoflife.date / spring.io).

## Decision drivers
- User decision and team skills (Java + Spring Boot).
- Structure for a modular monolith whose modules can become separate services.
- Mature, maintained libraries for Argon2id, JWT, S3, image processing, PostgreSQL, transactional outbox and OpenAPI.
- Long-term support of the runtime.

## Options considered
### Option A – Java 25 (LTS) + Spring Boot 4.2
- Pros: very mature ecosystem; Spring Security provides `Argon2PasswordEncoder` and JWT resource server support (Nimbus JOSE); Spring Modulith verifies module boundaries and provides an event publication registry that works as a transactional outbox; springdoc-openapi generates the OpenAPI document; AWS SDK for Java v2 for S3 and SES; virtual threads for simple, scalable blocking I/O; each module maps naturally to a future standalone Spring Boot service.
- Cons: higher memory footprint than Node/Go (larger Fargate task sizes); slower cold start (irrelevant for always-on tasks); image processing in pure Java needs care (ImageIO with TwelveMonkeys plugins; HEIC is not supported, which is acceptable because the app uploads JPEG).
### Option B – Kotlin + Spring Boot 4.2
- Pros: same ecosystem with more concise, null-safe code.
- Cons: not what the user asked for; mixed-language skills in the team.
### Option C – TypeScript + NestJS (first proposal)
- Pros: lighter runtime.
- Cons: its main driver (sharing a language with a React Native app) no longer applies; not the user's choice.

## Decision
**Option A – Java 25 (LTS) with Spring Boot 4.2.x** (latest patch at implementation time), decided by the user on 2026-12-04. Additional constraints:
- Spring Modulith for module boundary verification and the event publication registry (transactional outbox, ADR-0002).
- Spring Security for authentication (`Argon2PasswordEncoder`, JWT resource server).
- springdoc-openapi to generate the OpenAPI 3.1 document from the code.
- Build with Gradle or Maven (decided in the first backend story); container image built with Spring Boot buildpacks or a Dockerfile on a Java 25 base image.
- Data access and migrations: Spring Data JPA (Hibernate) + Flyway (ADR-0009, Accepted).

## Consequences
- Positive: a mature, long-supported stack; modules map directly to future Spring Boot services; outbox and module checks are provided by the framework.
- Negative: larger memory per task than the first proposal; the team must track Spring Boot minor releases (each supported for about 13 months) and plan upgrades.
- Follow-up: upgrade to Spring Boot 4.3 / next minor within its support window; revisit the Java version at the next LTS (expected 2027).
