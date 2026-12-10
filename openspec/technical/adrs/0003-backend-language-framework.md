# ADR-0003: Backend language and framework

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
`vinilia-api` is one Spring Boot service with splittable modules (ADR-0002). Requested by the product owner: **Java + Spring Boot**. Versions checked on 2026-12-04: Java 25 is the current LTS (GA September 2025); Spring Boot 4.2.0 was released on 2026-11-30 with open-source support until 2027-12-31 (endoflife.date, spring.io).

## Decision drivers
- Team skills and the product owner's preference.
- Support for a modular monolith with an outbox.
- Mature libraries for Argon2id, JWT, S3, SES, image processing, PostgreSQL and OpenAPI.

## Options considered
### Option A – Java 25 + Spring Boot 4.2
- Pros: mature ecosystem; Spring Security (`Argon2PasswordEncoder`, JWT resource server); Spring Modulith (module checks and an event publication registry usable as a transactional outbox); springdoc-openapi; AWS SDK for Java v2; virtual threads.
- Cons: higher memory than Node or Go (matters on a 2 GiB host); pure-Java image processing needs ImageIO with TwelveMonkeys and does not read HEIC (the app uploads JPEG).
### Option B – Kotlin + Spring Boot 4.2
- Cons: not the requested language; mixed skills.
### Option C – TypeScript + NestJS
- Cons: not the requested stack; no client to share a language with (the app is Swift).

## Decision
Recommended: **Option A – Java 25 (LTS) with Spring Boot 4.2.x**, plus Spring Modulith, Spring Security and springdoc-openapi. Container image built with buildpacks or a Dockerfile for ARM64. Data access and migrations: ADR-0009. Build tool (Gradle or Maven) still open.

## Consequences
- Positive: long-supported stack; modules map to future Spring Boot services.
- Negative: JVM memory must be capped on the pilot host (ADR-0007); Spring Boot minors are supported about 13 months, so upgrades must be planned.
