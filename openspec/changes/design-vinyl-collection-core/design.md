# Design: Vinilia core

## Context
Business source of truth: `openspec/changes/add-vinyl-collection-core/specs/business/` (`user-accounts`, `vinyl-collection`, `vinyl-record-data`, `condition-grading`) and `openspec/business/overview.md`. The business change is still under review (PR #1); this design follows its current text.

## Architecture overview
- **`vinilia-mobile`**: React Native + Expo app for iOS and Android (ADR-0001).
- **`vinilia-api`**: TypeScript/NestJS modular monolith exposing REST `/v1` (ADR-0002, ADR-0003), with modules:
  - `accounts`: identity, sessions, one-time tokens, lockout (ADR-0005).
  - `collection`: records, duplicate detection, list/detail, grading scale reference.
  - `media`: upload slots, image validation and derivatives, private delivery (ADR-0006).
  - shared platform: outbox worker (emails, object deletion), errors, auth guard, observability.
- **PostgreSQL** (ADR-0004), one schema per module; **S3** private bucket (ADR-0006); **SES** for email (ADR-0008); hosted on **AWS ECS Fargate** in an EU region with Terraform in `vinilia-infra` (ADR-0007).

Diagrams: `openspec/technical/diagrams/architecture-context.md`, `data-model.md`, `account-lifecycle.md`, `flow-sign-up-email-confirmation.md`, `flow-sign-in-lockout.md`, `flow-add-record-cover-photo.md`.

## API summary (`/v1`)
| Operation | Auth | Spec |
|-----------|------|------|
| `POST /auth/sign-up` | none | api-accounts |
| `POST /auth/email-confirmations`, `POST /auth/email-confirmations/resend` | none / token | api-accounts |
| `POST /auth/sessions`, `POST /auth/sessions/refresh`, `DELETE /auth/sessions/current` | none / refresh / token | api-accounts |
| `POST /auth/password-resets`, `POST /auth/password-resets/complete` | none | api-accounts |
| `GET /me`, `PATCH /me`, `PUT /me/password`, `POST /me/email-change`, `DELETE /me` | token | api-accounts |
| `POST /auth/email-changes/confirm` | none | api-accounts |
| `GET /records`, `POST /records`, `GET/PUT/DELETE /records/{id}` | token + confirmed email | api-collection |
| `GET /reference/grading-scale` | none | api-collection |
| `POST /photo-uploads` | token + confirmed email | api-media |

## Key design choices (beyond the ADRs)
- **Unconfirmed accounts can sign in** but every collection/media operation returns `EMAIL_NOT_CONFIRMED`; this lets the app show the reminder and the resend option required by the business spec.
- **Lockout keyed by normalized email**, not by account, so locked/unlocked behavior is identical for existing and non-existing emails (no account enumeration through lockout), complemented by per-IP rate limiting.
- **Sign-up reveals that an email is registered** because the business spec requires it; this is an accepted enumeration risk mitigated by rate limiting.
- **Duplicate detection is server side** (409 `POSSIBLE_DUPLICATE` + `confirmDuplicate` flag), so it holds for any future client.
- **Optimistic concurrency** (`If-Match` / `version`) on record updates, so two devices of the same user cannot silently overwrite each other.
- **Photo processing is synchronous on save** (bounded by a 10 MB / 40 MP limit, target p95 at most 2 s) to keep the first release simple; it can move to an asynchronous worker without API changes to the list/detail shape.
- **Hard deletion** of records and accounts (business: not recoverable); objects removed through the outbox within 24 h; backups expire after 35 days.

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
| user-accounts / Account deletion | api-accounts: Account deletion; api-media: Erasing an account's photos; api-platform: Availability, backup and recovery; mobile-app: Account screens behavior |
| vinyl-collection / Personal, private collection | api-platform: Authenticated requests; api-collection: Owner-scoped access; api-media: Private photo delivery; mobile-app: Collection list and detail screens (empty state) |
| vinyl-collection / Adding a record | api-collection: Create record operation; mobile-app: Record form |
| vinyl-collection / Possible duplicate warning | api-collection: Duplicate matching rule, Possible duplicate detection; mobile-app: Record form |
| vinyl-collection / Viewing the collection | api-collection: List collection operation; mobile-app: Collection list and detail screens |
| vinyl-collection / Viewing a record's details | api-collection: Record detail operation, Grading scale reference; mobile-app: Collection list and detail screens |
| vinyl-collection / Editing a record | api-collection: Update record operation; mobile-app: Record form (discard prompt) |
| vinyl-collection / Removing a record | api-collection: Delete record operation; mobile-app: Record form (removal confirmation) |
| vinyl-record-data / Required artist and title | api-collection: Required record fields, Create record operation |
| vinyl-record-data / Required format and speed | api-collection: Required record fields; mobile-app: Record form fields |
| vinyl-record-data / Required number of discs | api-collection: Required record fields, Create record operation; mobile-app: Record form fields (default 1) |
| vinyl-record-data / Required grading in the record details | api-collection: Required record fields |
| vinyl-record-data / Optional release data | api-collection: Optional record fields, Record detail operation |
| vinyl-record-data / Optional genre and size | api-collection: Optional record fields; mobile-app: Record form fields |
| vinyl-record-data / Record notes | api-collection: Optional record fields, Create record operation; mobile-app: Record form fields (counter) |
| vinyl-record-data / Valid release year | api-collection: Create record operation |
| vinyl-record-data / Cover photo | api-media: all requirements; mobile-app: Cover photo capture and upload |
| condition-grading / Separate grading of disc and cover | api-collection: Required record fields; mobile-app: Record form fields |
| condition-grading / Standard grading scale | api-collection: Grading scale reference; mobile-app: Record form |
| condition-grading / Grade M, NM, VG+, VG, G+, G, F, P (8 requirements) | api-collection: Grading scale reference (descriptions as content); mobile-app: Collection list and detail screens |
| condition-grading / Special options for the cover | api-collection: Required record fields (cover-only values) |
| condition-grading / Conservative grading recommendation | api-collection: Grading scale reference; mobile-app: Record form (grading help) |

Uncovered business requirements: none. The multi-disc rule ("grade the worst disc") is a user guideline shown in the grading help; the system stores one disc grade.

## Extensibility for open business questions
| Open question | How the design absorbs it |
|---------------|---------------------------|
| Sharing / public collections | Owner scoping is centralized in the `collection` module; a future `visibility` column and read-only share endpoints can be added without changing existing ones. |
| Purchase price / value | Additive nullable columns (amount + ISO 4217 currency) and fields in `/v1`. |
| Search, filters, sorting | PostgreSQL indexes, full-text and trigram search; list endpoint accepts additional query parameters additively. |
| Multiple photos per record | `media.photos.kind` and per-photo key layout; a future `/records/{id}/photos` resource. |
| Third-party sign-in | Linked identities table in `accounts`; ID-token verification endpoint; password becomes optional per account. |
| Grade history | A `collection.grade_changes` table written on update; `version` already tracks changes. |
| Genre list | `genre` is free text now; a reference table plus migration mapping can be added. |
| Deletion grace period | Account deletion goes through one command; a `deletion_scheduled_at` state and a scheduled outbox job can replace immediate deletion. |

## Assumptions
1. Users and data are mainly in the EU; EU data residency and GDPR apply.
2. Expected scale for the first year: up to 50,000 accounts, up to 10,000 records per account, peak 50 requests/s.
3. An unconfirmed user can sign in but cannot use the collection (consistent with the "reminded to confirm and offered to resend" scenario).
4. Token validity periods (technical choices, business only says "limited time"): email confirmation 24 h, password recovery 1 h, email change 24 h; sessions expire after 90 days without use.
5. While locked, attempts do not extend the lock; a successful password reset clears the lock.
6. **Needs business confirmation**: the current password is requested to change the email and to delete the account (security hardening not stated in the business spec).
7. **Needs business confirmation**: maximum text lengths (artist/title/label 200, catalog number 50, country 100, genre 50, display name 80, password 128).
8. **Needs business confirmation**: two records with an empty catalog number and the same artist and title count as a possible duplicate; matching ignores case, accents, spaces and hyphens in the catalog number.
9. Country is free text (no list), pending the genre/country list decisions; former countries (e.g. USSR) are common in collections.
10. Sorting ignores case but does not ignore leading articles ("The Beatles" sorts under T).
11. The current year for validation is the year in the earliest time zone (UTC+14).
12. Writes require connectivity in the first release (no offline editing).
13. The app's UI language is English initially, prepared for translation.
14. Security events are kept for 1 year (pseudonymous after account deletion); application logs for 30 days.
15. Photos: one cover per record, max 10 MB upload, stored as 256 px and 1024 px JPEG derivatives; originals are not kept.

## Open technical questions
1. Data access library and migration tool for `vinilia-api` (needs a small ADR when the first backend story is refined).
2. Crash/error reporting service for the app and API (needs an ADR).
3. Product domain name for API, emails and universal links; and the exact AWS EU region.
4. Minimum supported iOS and Android versions.
5. Whether to keep the original full-resolution photo (cost vs. future use such as zoom on defects).
6. RDS Multi-AZ from day one or only when the 99.5% target is at risk.
7. Whether MFA will be needed (would favor revisiting ADR-0005).

## Risks
- **In-house authentication**: security-sensitive code owned by the team. Mitigation: vetted primitives, the constraints in ADR-0005, dedicated tests and an external security review before launch.
- **Business change still under review**: any change to the business specs may require revising this design.
- **Email deliverability**: blocked confirmation blocks usage. Mitigation: SES production access, SPF/DKIM/DMARC, resend option.
- **Account enumeration at sign-up**: required by the business spec; mitigated by rate limiting.
