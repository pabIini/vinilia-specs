# technical/api-platform Specification

## Purpose

Cross-cutting rules of the `vinilia-api` backend: REST contract and errors, request authentication, security, security event log, observability, performance, availability and backups, the transactional outbox, module boundaries ready for service extraction, data hosting and privacy compliance, and testing.

## Requirements

### Requirement: Versioned REST API contract
The `vinilia-api` service SHALL expose a JSON-over-HTTPS REST API under the path prefix `/v1`, described by an OpenAPI 3.1 document that is generated from the code, versioned in the `vinilia-api` repository and used to generate the iOS client (ADR-0001, ADR-0002, ADR-0003); the API MUST stay client-agnostic so an Android client can be added later. Changes within `/v1` MUST be additive only; breaking changes require a new version prefix.

#### Scenario: Contract published
- **WHEN** a change to the API is merged
- **THEN** CI publishes the updated OpenAPI document as a build artifact
- **AND** contract tests fail the build if an existing `/v1` operation, field or enum value was removed or changed incompatibly

#### Scenario: Unknown fields
- **WHEN** a client sends a request body with a field the operation does not define
- **THEN** the API rejects it with status 422 and code `VALIDATION_FAILED`, naming the unknown field

### Requirement: Uniform error format
The API SHALL return errors as RFC 9457 problem details (`application/problem+json`) containing `type`, `title`, `status`, a stable machine-readable `code` and, for validation failures, an `errors` array of `{ field, code, message }` covering every invalid field at once. Error responses MUST NOT include stack traces, SQL, or internal identifiers other than the request id.

#### Scenario: Several invalid fields
- **WHEN** a request omits `artist` and sends `discCount` = 0
- **THEN** the response has status 422, code `VALIDATION_FAILED` and two entries in `errors`: `artist`/`REQUIRED` and `discCount`/`OUT_OF_RANGE`

#### Scenario: Unexpected failure
- **WHEN** an unhandled error occurs while processing a request
- **THEN** the response has status 500 and code `INTERNAL_ERROR` with the request id
- **AND** the full error is logged server side with the same request id

### Requirement: Authenticated requests
Every API operation except sign-up, sign-in, token refresh, email confirmation, password recovery request and completion, email change confirmation, the grading scale reference and the genre list reference SHALL require a valid access token in the `Authorization: Bearer` header (ADR-0005). The account id used for every data access MUST be taken from the verified token, never from the request path, query or body.

#### Scenario: Missing or expired token
- **WHEN** a request to `/v1/records` has no token or an expired token
- **THEN** the API responds 401 with code `UNAUTHENTICATED`

#### Scenario: Unconfirmed email
- **GIVEN** an access token whose account has not confirmed its email
- **WHEN** it calls any `/v1/records` or `/v1/photo-uploads` operation
- **THEN** the API responds 403 with code `EMAIL_NOT_CONFIRMED`
- **AND** account operations (`/v1/me`, resend confirmation, sign-out) remain available

### Requirement: Transport and platform security
The API SHALL be reachable only over HTTPS through Caddy (TLS 1.2 or later, HSTS); secrets and signing keys SHALL live in SSM Parameter Store `SecureString` parameters read through the instance role (ADR-0007), never in code or images; PostgreSQL SHALL be reachable only on the internal Docker network; buckets SHALL be private; backups SHALL be encrypted client-side; and per-IP rate limiting SHALL apply to all unauthenticated operations.

#### Scenario: Plain HTTP
- **WHEN** a client connects over plain HTTP
- **THEN** the connection is redirected or refused and no API operation is executed

#### Scenario: Database not exposed
- **WHEN** a connection to port 5432 of the server is attempted from the Internet
- **THEN** it is refused by the security group and PostgreSQL publishes no host port

#### Scenario: Rate limit exceeded
- **WHEN** a single IP address exceeds the configured limit for an unauthenticated operation
- **THEN** the API responds 429 with code `RATE_LIMITED` and a `Retry-After` header

### Requirement: Security event log
The API SHALL record security events (sign-up, email confirmed, sign-in success and failure, lockout, password reset requested and completed, password changed, email change requested and confirmed, account deletion scheduled and cancelled, account deleted) with the account id or a keyed email hash, the source IP and the time, retained for 1 year.

#### Scenario: Password change recorded
- **WHEN** a user changes their password
- **THEN** a `password.changed` event is recorded with the account id, IP and time

### Requirement: Observability
The API SHALL emit structured JSON logs with a request id (`X-Request-Id`), operation, status and duration (shipped to CloudWatch Logs, kept 30 days), and SHALL expose Actuator metrics for request rate, error rate, latency, event backlog and email failures. Logs and events MUST NOT contain passwords, tokens, full email addresses (a keyed hash is used instead) or photo URLs.

#### Scenario: Security event without personal data
- **WHEN** an account is locked after 5 failed attempts
- **THEN** a `sign_in.locked` event is recorded with a keyed hash of the email, the source IP and the time
- **AND** no plaintext email or password appears in any log

#### Scenario: Alerting
- **WHEN** the health endpoint is down, the 5xx error rate exceeds 2% over 5 minutes, or the oldest pending event is older than 10 minutes
- **THEN** the health check reports unhealthy and the uptime monitor or a CloudWatch alarm alerts the team within 2 minutes

### Requirement: Performance targets
The API SHALL answer, under the expected pilot load of 10 requests per second on the pilot EC2 instance (ADR-0007), with a server-side latency at the 95th percentile of at most 300 ms for reads and 500 ms for writes, except saving a record with a new cover photo (at most 2 s) and password hashing operations (sign-up, sign-in, password change, at most 800 ms). Collections of up to 1,000 records per account (pilot scale) MUST meet these targets.

#### Scenario: Large collection list
- **GIVEN** an account with 1,000 records
- **WHEN** it requests the first page of its collection
- **THEN** the response is returned within 300 ms at the 95th percentile, including the total count

### Requirement: Availability, backup and recovery
The pilot SHALL target 99.0% monthly availability on a single EC2 instance without high availability (ADR-0007); the database SHALL have daily base backups plus continuous WAL archiving to S3 (ADR-0004; recovery point objective at most 15 minutes, recovery time objective at most 4 hours including server rebuild), retained 35 days, with a restore drill before inviting pilot users.

#### Scenario: Database restore
- **WHEN** the production database is lost
- **THEN** it can be restored to a point at most 15 minutes before the incident within 4 hours

#### Scenario: Server lost
- **WHEN** the pilot server is destroyed
- **THEN** a new instance is provisioned with Terraform and the database restored from S3 within 4 hours

#### Scenario: Backup missing
- **WHEN** no successful base backup has completed for 26 hours
- **THEN** a CloudWatch alarm alerts the team

#### Scenario: Erased data in backups
- **GIVEN** an account was deleted at the end of its grace period
- **WHEN** 35 days have passed
- **THEN** no backup containing that account's data remains

### Requirement: Transactional outbox for side effects
Side effects that must not run inside the request (sending emails, deleting photo objects, cross-module clean-up) SHALL be recorded as events in the same database transaction as the state change (Spring Modulith event publication registry, ADR-0003) and processed asynchronously with at-least-once delivery, exponential backoff retries (at most 10 attempts) and idempotent handlers.

#### Scenario: Email provider temporarily unavailable
- **GIVEN** a confirmation email is queued in the outbox
- **WHEN** the email provider returns a temporary error
- **THEN** the worker retries with backoff and the sign-up response was not delayed or failed by it

#### Scenario: Exhausted retries
- **WHEN** an outbox item fails 10 times
- **THEN** it is marked failed, kept for inspection and counted in the failure metric

### Requirement: Testing strategy
The `vinilia-api` service SHALL have unit tests for domain rules, integration tests against a real PostgreSQL instance (containers) for every endpoint, OpenAPI contract tests, and an authorization test suite proving that every collection and media operation returns 404 for resources of another account. The CI pipeline MUST run all of them on every pull request, and coverage of the domain modules MUST be at least 80% of lines.

#### Scenario: Cross-account access test
- **WHEN** the authorization suite runs
- **THEN** for every operation that takes a record or upload id, a request made by account B for a resource of account A returns 404 and the resource is unchanged

### Requirement: Module boundaries ready for service extraction
The `accounts`, `collection` and `media` modules of `vinilia-api` SHALL each own a separate database schema with no foreign keys, joins or entity relations across schemas, SHALL call each other only through published module APIs, and SHALL propagate state changes through domain events (ADR-0002), so that any module can be extracted into its own Spring Boot service without changing the public API.

#### Scenario: Boundary violation
- **WHEN** code in `collection` imports an internal class of `accounts` or a migration adds a foreign key to another module's schema
- **THEN** the architecture tests in CI fail

#### Scenario: Cross-module clean-up by event
- **WHEN** a record is deleted
- **THEN** a `RecordDeleted` event is published and the `media` module deletes that record's photos when handling it

### Requirement: Data hosting and privacy compliance
Personal data SHALL be stored in the United States (AWS `us-east-1`, ADR-0007), and the service SHALL support Mexico's LFPDPPP: a privacy notice accepted at sign-up that discloses international storage and processors (AWS, Sentry if chosen), and ARCO rights served through account details, deletion and a support channel. An EU deployment with GDPR is future work.

#### Scenario: Data location
- **WHEN** the production infrastructure is inspected
- **THEN** the instance, volumes, buckets, SES identity and parameters are in `us-east-1` and every processor is listed in the privacy notice

### Requirement: Error reporting
The API and the iOS app SHALL report unhandled exceptions and crashes to the error reporting service chosen in ADR-0010, with personal data scrubbed (no emails, tokens, `Authorization` headers, presigned URLs or IP addresses).

#### Scenario: Unhandled exception reported
- **WHEN** an endpoint throws an unhandled exception
- **THEN** an issue with the stack trace and request id is reported and contains no email address or token

### Requirement: Cloud cost guardrails
The AWS account SHALL have a monthly cost budget of USD 30 and a 6-month credit-consumption budget of USD 100, both alerting at 50%, 80% and 100%, a billing alarm when estimated charges not covered by credits exceed USD 5, and EC2 CPU credits in `standard` mode; the account SHALL be upgraded to the paid plan before the free plan ends (ADR-0007 runbook).

#### Scenario: Credit consumption alert
- **WHEN** consumed credits reach USD 80 of the USD 100 budget
- **THEN** the team is alerted and starts the paid-plan upgrade step of the runbook

#### Scenario: Free plan end approaching
- **GIVEN** the account is still on the free plan at the start of month 5
- **WHEN** the monthly operations review runs
- **THEN** the account is upgraded to the paid plan before month 6 ends, so it is not closed
