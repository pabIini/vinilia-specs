# ADR-0011: Backend build tool

- **Status**: Proposed
- **Date**: 2026-12-10

## Context
ADR-0003 chose Java 25 with Spring Boot 4.2 for `vinilia-api` and left the build tool open. The service is a modular monolith (ADR-0002) with module boundary tests, Flyway migrations per module (ADR-0009), an OpenAPI document used to generate the iOS client (ADR-0001) and ARM64 container images built in CI (ADR-0007). The product owner chose Gradle on 2026-12-10.

## Decision drivers
- Fast local and CI builds (small team, frequent builds).
- First-class Spring Boot support (bootJar, buildpacks image, AOT).
- Easy custom tasks: OpenAPI document export, Testcontainers integration tests, ARM64 images.
- Readable, type-checked build scripts.

## Options considered
### Option A – Gradle with the Kotlin DSL
- Pros: incremental builds, build cache and configuration cache make CI and local builds faster; default in Spring Initializr; Spring Boot Gradle plugin (`bootJar`, `bootBuildImage`); type-checked build scripts with IDE completion; version catalog (`libs.versions.toml`) for dependency versions; Gradle wrapper pins the version.
- Cons: more flexible, so builds can drift into custom logic; Kotlin DSL first-run configuration is slower than Maven's.
### Option B – Maven
- Pros: declarative, conventional and widely known; very predictable builds; Spring Boot Maven plugin with the same features.
- Cons: slower builds without an external cache; custom steps need plugins or profiles; verbose XML.

## Decision
**Option A – Gradle with the Kotlin DSL** for `vinilia-api`, using the Gradle wrapper, a version catalog (`gradle/libs.versions.toml`), the Spring Boot and dependency-management plugins, the build cache in CI, and the configuration cache when the plugins support it. A single Gradle project; the `accounts`, `collection` and `media` modules are Java packages verified by Spring Modulith (ADR-0002), not separate Gradle subprojects, until a module is extracted.

## Consequences
- Positive: faster builds and CI; one place for dependency versions; simple tasks for the OpenAPI export and the ARM64 image.
- Negative: build logic must be kept simple (no custom plugins unless needed); the team must know the Kotlin DSL.
- Follow-up: the `vinilia-api` scaffold and CI workflow use `./gradlew build`; extracting a module later may turn it into a Gradle subproject or a separate repository.
