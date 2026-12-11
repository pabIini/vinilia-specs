# Design: Vinilia core

## Context
Business source of truth: `openspec/changes/add-vinyl-collection-core/specs/business/` (`user-accounts`, `vinyl-collection`, `vinyl-record-data`, `condition-grading`) and `openspec/business/overview.md`. The business change is still under review (PR #1); this design follows its current text.

Technical specs approved by the product owner on 2026-12-10. ADR-0001 to ADR-0011 are Accepted. Preferences from the product owner reflected in them: native iOS first with a minimum of iOS 26 (ADR-0001), one Spring Boot service with splittable modules (ADR-0002), Java + Spring Boot (ADR-0003), Spring Data JPA + Flyway (ADR-0009), no original photos kept (ADR-0006), and low-cost US hosting on AWS Free Tier credits (ADR-0007) with self-managed PostgreSQL (ADR-0004).

## Architecture overview
- **`vinilia-ios`**: native iPhone app in Swift + SwiftUI (ADR-0001), minimum iOS 26 (confirmed). Android is deferred to a later phase (future `vinilia-android`).
- **`vinilia-api`**: a single Spring Boot service (user decision), Java 25 + Spring Boot 4.2 modular monolith exposing REST `/v1` (ADR-0002, ADR-0003), with modules built to be split into separate Spring Boot services later:
  - `accounts`: identity, sessions, one-time tokens, lockout (ADR-0005).
  - `collection`: records, duplicate detection, list/detail, grading scale reference.
  - `media`: upload slots, image validation and derivatives, private delivery (ADR-0006).
  - shared platform: event publication registry / outbox (emails, object deletion, cross-module clean-up), errors, security, observability.
- **PostgreSQL** self-managed in Docker on the EC2 instance with WAL-G backups to S3 (ADR-0004), one schema per module and no cross-schema foreign keys; data access and migrations with Spring Data JPA + Flyway (ADR-0009, accepted).
- **Hosting** (ADR-0007): one EC2 `t4g.small` (Graviton, 2 GiB, CPU credits `standard`) in `us-east-1` running Docker Compose with Caddy (HTTPS), the `api` container and PostgreSQL on a 20 GiB gp3 volume; one Elastic IP; no ALB, NAT Gateway or Fargate; no high availability for the pilot; secrets in SSM Parameter Store; Terraform (AWS provider) and scripts in `vinilia-infra`. About USD 19-22 per month, about USD 115-130 for 6 months of Free Tier credits.
- **Amazon S3** private buckets for photos (ADR-0006) and database backups (ADR-0004); no CloudFront in the pilot; **email** via Amazon SES `us-east-1` (ADR-0008).
- **Error and crash reporting**: Sentry (ADR-0010); logs and alarms in CloudWatch (agent, 30-day retention), Actuator health, AWS Budgets and a billing alarm.

Diagrams: `openspec/technical/diagrams/architecture-context.md`, `data-model.md`, `account-lifecycle.md`, `flow-sign-up-email-confirmation.md`, `flow-sign-in-lockout.md`, `flow-add-record-cover-photo.md`.

## Module split readiness
Each module can become its own Spring Boot service:
| Concern in the monolith | After extraction |
|-------------------------|------------------|
| Own schema, no cross-schema foreign keys | Own database (or schema) per service |
| Synchronous call `collection` -> `media` module API to attach a photo | HTTP call to the media service (with an idempotency key) |
| Domain events (`AccountDeleted`, `RecordDeleted`) in the event publication registry | Events published to a message broker |
| `/v1/auth`, `/v1/me` -> accounts; `/v1/records`, `/v1/reference` -> collection; `/v1/photo-uploads` -> media | Path routing in Caddy (or a load balancer); clients unchanged |
| JWT verified in-process | Each service verifies the same JWT with the accounts public key |

## API summary (`/v1`)
| Operation | Auth | Spec |
|-----------|------|------|
| `POST /auth/sign-up` | none | api-accounts |
| `POST /auth/email-confirmations`, `POST /auth/email-confirmations/resend` | none / token | api-accounts |
| `POST /auth/sessions`, `POST /auth/sessions/refresh`, `DELETE /auth/sessions/current` | none / refresh / token | api-accounts |
| `POST /auth/password-resets`, `POST /auth/password-resets/complete` | none | api-accounts |
| `GET /me`, `PATCH /me`, `PUT /me/password`, `POST /me/email-change`, `DELETE /me`, `POST /me/deletion/cancel` | token | api-accounts |
| `POST /auth/email-changes/confirm` | none | api-accounts |
| `GET /records` (search, filters, sort), `POST /records`, `GET/PUT/DELETE /records/{id}` | token + confirmed email | api-collection |
| `GET /reference/grading-scale` | none | api-collection |
| `GET /reference/genres` | none | api-collection |
| `POST /photo-uploads` | token + confirmed email | api-media |

## Key design choices (beyond the ADRs)
- **Unconfirmed accounts can sign in** but every collection/media operation returns `EMAIL_NOT_CONFIRMED`; this lets the app show the reminder and the resend option required by the business spec.
- **Lockout keyed by normalized email**, not by account, so behavior is identical for existing and non-existing emails, complemented by per-IP rate limiting.
- **Sign-up reveals that an email is registered** because the business spec requires it; accepted enumeration risk mitigated by rate limiting.
- **Duplicate detection is server side** (409 `POSSIBLE_DUPLICATE` + `confirmDuplicate`), so it holds for any future client (Android).
- **Optimistic concurrency** (`If-Match` / `version`) on record updates.
- **Photo processing is synchronous on save** (bounded by 10 MB / 16 MP / 4096 px and 2 concurrent images to fit the 2 GB server, target p95 at most 2 s); it can move to asynchronous processing later.
- **Hard deletion of records** (business: not recoverable). **Account deletion has a 15-day grace period** (business decision): `DELETE /me` schedules it, revokes sessions and blocks the collection; the user can cancel it by signing in; a job then deletes the account and erases records (within 15 minutes) and photos (within 24 h) through events; backups expire 35 days after the final deletion.
- **Search and filters run in PostgreSQL** (`unaccent` + `pg_trgm` for text, B-tree indexes for filters) with keyset pagination per sort; enough for up to 1,000 records per account.

## Traceability matrix
| Business requirement | Technical coverage |
|----------------------|--------------------|
| user-accounts / Account sign-up | api-accounts: Account data ownership, Sign-up operation; mobile-app: Account screens behavior |
| user-accounts / Secure password | api-accounts: Account identity and password rules, Password storage |
| user-accounts / Email confirmation | api-accounts: Email confirmation; api-platform: Authenticated requests (unconfirmed email); mobile-app: Application structure, Deep links |
| user-accounts / Sign-in | api-accounts: Sign-in with lockout, Sign-in timing does not reveal accounts, Session refresh and sign-out; mobile-app: Secure session handling, Account screens behavior, Account error messages |
| user-accounts / Sign-out | api-accounts: Session refresh and sign-out; mobile-app: Secure session handling |
| user-accounts / Password recovery | api-accounts: Password recovery; mobile-app: Deep links |
| user-accounts / Account details management | api-accounts: Account details management; mobile-app: Account screens behavior, Deep links |
| user-accounts / Account deletion | api-accounts: Account deletion, Account in the deletion grace period, Cancel account deletion, Final account deletion; api-media: Erasing an account's photos; api-platform: Availability, backup and recovery, Module boundaries ready for service extraction; mobile-app: Account screens behavior, Account recovery screen |
| vinyl-collection / Personal, private collection | api-platform: Authenticated requests, Data hosting and privacy compliance; api-collection: Owner-scoped access; api-media: Private photo delivery; mobile-app: Collection list and detail screens (empty state) |
| vinyl-collection / Adding a record | api-collection: Create record operation; mobile-app: Record form |
| vinyl-collection / Possible duplicate warning | api-collection: Duplicate matching rule, Possible duplicate detection; mobile-app: Record form |
| vinyl-collection / Viewing the collection | api-collection: List collection operation; mobile-app: Collection list and detail screens |
| vinyl-collection / Searching, filtering and sorting the collection | api-collection: Collection search, Collection filters and sorting, List collection operation; mobile-app: Collection search, filter and sort controls |
| vinyl-collection / Viewing a record's details | api-collection: Record detail operation, Grading scale reference; mobile-app: Collection list and detail screens |
| vinyl-collection / Editing a record | api-collection: Update record operation; mobile-app: Record form (discard prompt) |
| vinyl-collection / Removing a record | api-collection: Delete record operation; mobile-app: Record form (removal confirmation) |
| vinyl-record-data / Required artist and title | api-collection: Required record fields, Create record operation |
| vinyl-record-data / Required format and speed | api-collection: Required record fields; mobile-app: Record form fields |
| vinyl-record-data / Required number of discs | api-collection: Required record fields, Create record operation; mobile-app: Record form fields (default 1) |
| vinyl-record-data / Required grading in the record details | api-collection: Required record fields |
| vinyl-record-data / Optional release data | api-collection: Optional record fields, Record detail operation |
| vinyl-record-data / Optional genre and size | api-collection: Optional record fields, Genre list reference; mobile-app: Record form fields |
| vinyl-record-data / Optional purchase and value data | api-collection: Purchase and value fields; mobile-app: Purchase data fields |
| vinyl-record-data / Record notes | api-collection: Optional record fields, Create record operation; mobile-app: Record form fields (counter) |
| vinyl-record-data / Valid release year | api-collection: Create record operation |
| vinyl-record-data / Cover photo | api-media: all requirements; mobile-app: Cover photo capture and upload |
| condition-grading / Separate grading of disc and cover | api-collection: Required record fields; mobile-app: Record form fields |
| condition-grading / Standard grading scale | api-collection: Grading scale reference; mobile-app: Record form |
| condition-grading / Grade M, NM, VG+, VG, G+, G, F, P (8 requirements) | api-collection: Grading scale reference (descriptions as content); mobile-app: Collection list and detail screens |
| condition-grading / Special options for the cover | api-collection: Required record fields (cover-only values) |
| condition-grading / Conservative grading recommendation | api-collection: Grading scale reference; mobile-app: Record form (grading help) |

Uncovered business requirements: none. The multi-disc rule ("grade the worst disc") is a user guideline shown in the grading help; the system stores one disc grade.


## Business questions resolved (2026-12-10)
| Question | Decision | Design impact |
|----------|----------|---------------|
| Sharing / public collections | Private for now | Owner scoping stays centralized in `collection`; a future `visibility` column and read-only share endpoints remain possible. |
| Purchase price / value | Yes: purchase price, date and place, estimated value | Optional record fields with one ISO 4217 currency per record, MXN by default. |
| Search, filters, sorting | Yes: text, genre, year, format, grades; sort by artist, title, year, date added | List query parameters; `unaccent` + `pg_trgm` and B-tree indexes. |
| Multiple photos per record | One cover photo | Unchanged; `media.photos.kind` keeps the door open. |
| Email confirmation | Mandatory | Unchanged (`EMAIL_NOT_CONFIRMED`). |
| Third-party sign-in | No | Not built; linked identities remain possible later (ADR-0005). |
| Grade history | No | Not built; `version` only supports optimistic concurrency. |
| Genre list | Fixed list of 15 genres | `GET /v1/reference/genres`. |
| Deletion grace period | 15 days | Scheduled deletion state, cancel operation and a deletion job. |
| Android client | Later phase | API is client-agnostic; a native Android app consumes the same OpenAPI contract. |
| Europe expansion | Later | Same images and Compose/Terraform in an EU AWS region with GDPR compliance. |

## Assumptions
Confirmed by the product owner on 2026-12-10.
1. Users are mainly in Mexico and Latin America; data is stored in the US (AWS `us-east-1`, ADR-0007). Mexico's LFPDPPP applies (privacy notice disclosing international storage and processors, consent, ARCO rights); it does not require data localization. GDPR applies only after the future EU expansion.
2. Pilot scale: fewer than 1,000 users (more than 1,000 monthly active users is a scale-up trigger), up to 1,000 records per account, peak 10 requests/s.
3. An unconfirmed user can sign in but cannot use the collection.
4. Token validity periods: email confirmation 24 h, password recovery 1 h, email change 24 h; sessions expire after 90 days without use.
5. While locked, attempts do not extend the lock; a successful password reset clears the lock.
6. The current password is requested to change the email and to delete the account.
7. Maximum text lengths: artist/title/label 200, catalog number 50, country 100, display name 80, password 128.
8. Two records with an empty catalog number and the same artist and title count as a possible duplicate; matching ignores case, accents, spaces and hyphens in the catalog number.
9. Country is free text. Genre is optional and chosen from a fixed list of 15 genres: Blues, Brass & Military, Children's, Classical, Electronic, Folk, World & Country, Funk / Soul, Hip Hop, Jazz, Latin, Non-Music, Pop, Reggae, Rock, Stage & Screen (`GET /v1/reference/genres`).
10. Sorting ignores case but not leading articles ("The Beatles" sorts under T).
11. The current year for validation is the year in the earliest time zone (UTC+14).
12. Writes require connectivity in the first release (no offline editing).
13. UI and emails are in Spanish (Mexico); the app is localization-ready.
14. Security events are kept for 1 year (pseudonymous after account deletion); application logs for 30 days.
15. Photos: one cover per record, max 10 MB upload, JPEG or PNG, at most 16 MP / 4096 px, stored as 256 px and 1024 px JPEG derivatives; originals are not kept.
16. iPhone only (no iPad layout) in the first release.

## Technical questions
Resolved with the accepted ADRs and the product owner on 2026-12-10 (all questions are resolved):
| # | Question | Resolution |
|---|----------|------------|
| 1 | Error and crash reporting | Sentry, US data region, with PII scrubbing; CloudWatch for logs, metrics and alarms (ADR-0010, Accepted). The privacy notice discloses Sentry as a processor. |
| 2 | Product domain name for the API, emails and universal links | Not fixed by any ADR: the domain is chosen and registered as part of a development story (infrastructure / DNS), before the work that depends on it: Route 53 hosted zone, SES domain verification (SPF, DKIM, DMARC) and universal links. |
| 3 | Email provider | Amazon SES `us-east-1` with SPF, DKIM and DMARC; fallback while production access is pending (ADR-0008, Accepted). Request production access in week 1. |
| 4 | When to upgrade the AWS account to the paid plan | Before inviting pilot users, and at the latest by the end of month 5 or at 80% of the credit budget (ADR-0007 account runbook, Accepted). |
| 5 | Latency from Mexico to `us-east-1` | Region fixed to `us-east-1` (ADR-0007, Accepted; prices identical in `us-east-2` and `us-west-2`). The measurement is a delivery task, not a decision: measure from Mexico City during infrastructure setup and record it. |
| 6 | Free external uptime monitor | Optional (ADR-0007, Accepted): CloudWatch alarms cover instance health; not required for the pilot. |
| 7 | Gradle or Maven for `vinilia-api` | Gradle with the Kotlin DSL, chosen by the product owner; recorded in ADR-0011 (Accepted). |
| 8 | Whether MFA is needed | Not in the first release: ADR-0005 (Accepted) covers password sign-in with lockout only. If MFA becomes a requirement, it needs a business change and a new ADR that supersedes ADR-0005. |

## Risks
- **In-house authentication**: security-sensitive code owned by the team. Mitigation: Spring Security primitives, ADR-0005 constraints, dedicated tests and an external security review before launch.
- **AWS free plan end**: the free plan ends after 6 months or when credits run out; the account is then closed, resources become inaccessible and are deleted after 90 days unless upgraded. Mitigation: mandatory upgrade runbook (ADR-0007), credit budgets with alerts at 50/80/100%.
- **Credits above the guaranteed USD 100**: the estimate (USD 115-130) needs part of the USD 100 onboarding credits. Mitigation: complete the onboarding activities in month 1; budget alerts.
- **Unexpected charges**: e.g. CPU credits in `unlimited` mode, idle Elastic IPs, forgotten onboarding resources. Mitigation: `standard` CPU credits, billing alarm above USD 5, monthly cost review.
- **SES production access on the free plan**: not documented; may be delayed. Mitigation: request in week 1; upgrade or use the Resend fallback.
- **Single instance, no high availability (pilot)**: a host failure, bad deploy or maintenance takes the whole service down (RTO 4 h, RPO 15 min). Mitigation: CloudWatch alarms, rehearsed rebuild and restore, deploy rollback; scale-up triggers in ADR-0007 and ADR-0004.
- **Self-managed PostgreSQL**: the team owns upgrades, disk and backups. Mitigation: backup heartbeat alerts, disk alerts at 80%, quarterly restore drills.
- **Tight memory (2 GB)**: JVM, PostgreSQL and image processing share the host. Mitigation: heap cap, small pools, image limits, swap; resize to 4 GB if needed.
- **Data stored outside Mexico**: requires accurate LFPDPPP privacy notice disclosures.
- **Business change still under review**: changes to the business specs may require revising this design.
- **Email deliverability**: SES production access must be requested early; SPF/DKIM/DMARC.
- **Account enumeration at sign-up**: required by the business spec; mitigated by rate limiting.
- **No Android app**: Android users are not served until a later phase.
