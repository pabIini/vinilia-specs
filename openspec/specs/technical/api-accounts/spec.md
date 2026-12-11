# technical/api-accounts Specification

## Purpose

The `accounts` module of `vinilia-api`: account data, sign-up, email confirmation, sign-in with lockout, sessions, password recovery, account details management, and account deletion with a 15-day grace period, cancellation and final deletion.

## Requirements

### Requirement: Account data ownership
The `accounts` module of `vinilia-api` SHALL own the tables `accounts.accounts` (profile, normalized email, password hash, confirmation time, pending email), `accounts.sessions`, `accounts.one_time_tokens` (stored as hashes with kind, expiry and use time) and `accounts.sign_in_throttle` (failure counter and lock end per hashed normalized email), as drawn in `openspec/technical/diagrams/data-model.md`. The normalized email (trimmed, lower-cased) MUST be unique.

#### Scenario: Case-insensitive uniqueness
- **GIVEN** an account with email "Ana@Example.com"
- **WHEN** someone signs up with " ana@example.com "
- **THEN** it is treated as the same email and rejected as already registered

### Requirement: Account identity and password rules
The `accounts` module SHALL require a display name of 1 to 80 characters, a syntactically valid email of at most 254 characters, and a password of 8 to 128 characters that does not equal the normalized email (case-insensitive comparison).

#### Scenario: Password equal to email in another case
- **WHEN** the password is "Ana@Example.com" for the email "ana@example.com"
- **THEN** the response is 422 with `password`/`EQUALS_EMAIL`

### Requirement: Sign-up operation
The API SHALL expose `POST /v1/auth/sign-up` accepting `displayName`, `email` and `password`. On success it SHALL create the account in state `pending_confirmation` with an empty collection, issue a 24 h email confirmation token, enqueue the confirmation email through the outbox, and respond 201 with the account summary and a session so the app can show the confirmation reminder.

#### Scenario: Successful sign-up
- **WHEN** a valid display name, an unregistered email and a valid password are sent
- **THEN** the response is 201 with `emailConfirmed` = false and a session
- **AND** one confirmation email is queued for that address

#### Scenario: Email already registered
- **WHEN** the email belongs to an existing account
- **THEN** the response is 409 with code `EMAIL_ALREADY_REGISTERED` and no account is created

#### Scenario: Missing data
- **WHEN** the display name and password are missing
- **THEN** the response is 422 with `errors` for `displayName`/`REQUIRED` and `password`/`REQUIRED`

#### Scenario: Weak password
- **WHEN** the password has 5 characters, or equals the email
- **THEN** the response is 422 with `password`/`TOO_SHORT` or `password`/`EQUALS_EMAIL`

### Requirement: Password storage
The module SHALL store passwords only as Argon2id hashes with OWASP-recommended parameters and a per-password salt, SHALL transparently re-hash on successful sign-in when parameters change, and MUST never log, return or persist plaintext passwords (ADR-0005).

#### Scenario: Stored credential
- **WHEN** an account is created
- **THEN** `password_hash` holds an Argon2id encoded hash and the plaintext password is not stored anywhere

### Requirement: Email confirmation
The API SHALL expose `POST /v1/auth/email-confirmations` accepting `token`, which confirms the account's email if the token is valid, unexpired and unused, and the authenticated `POST /v1/auth/email-confirmations/resend`, which invalidates earlier confirmation tokens and queues a new email (at most 3 per hour per account). The email link SHALL be an HTTPS universal link / App Link with a minimal web fallback page.

#### Scenario: Valid confirmation
- **WHEN** a valid token is submitted
- **THEN** `email_confirmed_at` is set, the token is marked used and the response is 200
- **AND** the next refreshed access token carries `emailConfirmed` = true

#### Scenario: Invalid, expired or used token
- **WHEN** the token is unknown, expired or already used
- **THEN** the response is 410 with code `TOKEN_INVALID_OR_EXPIRED`, and the app offers to resend

#### Scenario: Resend limit
- **WHEN** a fourth resend is requested within one hour
- **THEN** the response is 429 with code `RATE_LIMITED`

### Requirement: Sign-in timing does not reveal accounts
For sign-in attempts with an unknown email, the `accounts` module SHALL perform a dummy Argon2id verification so that the response time does not reveal whether an account exists.

#### Scenario: Unknown email
- **WHEN** sign-in is attempted with an email that has no account
- **THEN** the response is 401 `INVALID_CREDENTIALS` and its server-side duration is in the same range as for a wrong password on an existing account

### Requirement: Sign-in with lockout
The API SHALL expose `POST /v1/auth/sessions` accepting `email` and `password` and returning a 15-minute access token and a refresh token. Failures SHALL be counted per normalized email, whether or not an account exists. After 5 consecutive failures the email is locked for 15 minutes; while locked, every attempt is rejected without checking the password and without extending the lock. A successful sign-in or a completed password reset resets the counter.

#### Scenario: Correct credentials
- **WHEN** a confirmed or unconfirmed account signs in with the right password and is not locked
- **THEN** the response is 200 with tokens and `emailConfirmed`, and the failure counter is reset to 0

#### Scenario: Wrong credentials
- **WHEN** the email is unknown or the password is wrong
- **THEN** the response is 401 with the single code `INVALID_CREDENTIALS` in both cases

#### Scenario: Fifth consecutive failure
- **GIVEN** 4 consecutive failed attempts for "ana@example.com"
- **WHEN** a fifth wrong password is sent
- **THEN** the response is 423 with code `ACCOUNT_TEMPORARILY_LOCKED`, `retryAfterSeconds` = 900 and a hint to recover the password

#### Scenario: Attempt during lock
- **GIVEN** the email is locked until 10:15
- **WHEN** the correct password is sent at 10:05
- **THEN** the response is 423 with `retryAfterSeconds` = 600 and the lock end is unchanged

#### Scenario: Lock expired
- **GIVEN** the lock ended at 10:15
- **WHEN** the correct password is sent at 10:16
- **THEN** sign-in succeeds and the counter is reset

### Requirement: Session refresh and sign-out
The API SHALL expose `POST /v1/auth/sessions/refresh` accepting a refresh token and returning a new access token and a new refresh token (rotation); reuse of an already rotated refresh token SHALL revoke the whole session. Sessions expire after 90 days without use. `DELETE /v1/auth/sessions/current` SHALL revoke the current session (204).

#### Scenario: Normal refresh
- **WHEN** a valid, current refresh token is presented
- **THEN** new tokens are returned and the presented refresh token becomes invalid

#### Scenario: Refresh token reuse
- **WHEN** a refresh token that was already rotated is presented again
- **THEN** the response is 401 `SESSION_REVOKED` and every token of that session stops working

#### Scenario: Sign-out
- **WHEN** the user signs out
- **THEN** the session is revoked, its refresh token is rejected afterwards and the app deletes the stored tokens

### Requirement: Password recovery
The API SHALL expose `POST /v1/auth/password-resets` (`email`), which always responds 202 with the same body and, only if the account exists, invalidates earlier reset tokens and queues an email with a single-use token valid for 1 hour; and `POST /v1/auth/password-resets/complete` (`token`, `newPassword`), which sets the password, marks the token used, revokes all sessions and resets the sign-in failure counter.

#### Scenario: Recovery rate limit
- **WHEN** a sixth recovery request for the same email or from the same IP is sent within one hour
- **THEN** the response is 429 `RATE_LIMITED` for any email, existing or not

#### Scenario: Unknown email
- **WHEN** recovery is requested for an email with no account
- **THEN** the response is 202 with the same body as for an existing email and no email is sent

#### Scenario: Reset completed
- **WHEN** a valid token and a valid new password are sent
- **THEN** the response is 204, the old password no longer works and existing sessions are revoked

#### Scenario: Expired or used token
- **WHEN** the token has expired or was already used
- **THEN** the response is 410 `TOKEN_INVALID_OR_EXPIRED` and the password is unchanged

### Requirement: Account details management
The API SHALL expose `GET /v1/me`, `PATCH /v1/me` (display name), `PUT /v1/me/password` (`currentPassword`, `newPassword`; other sessions are revoked on success) and `POST /v1/me/email-change` (`newEmail`, `currentPassword`), which stores the pending email and queues a 24 h confirmation to the new address and a notice to the current one. `POST /v1/auth/email-changes/confirm` (`token`) applies the change if the new email is still unused.

#### Scenario: Wrong current password
- **WHEN** a password change is sent with a wrong `currentPassword`
- **THEN** the response is 403 with code `CURRENT_PASSWORD_INCORRECT` and nothing changes

#### Scenario: Email change requested
- **WHEN** a new email not used by another account is requested
- **THEN** the response is 202, the account email is unchanged and two emails are queued (confirmation to the new address, notice to the old one)

#### Scenario: Email change confirmed
- **WHEN** the token sent to the new address is submitted
- **THEN** the account email becomes the new address, is marked confirmed and the pending email is cleared

#### Scenario: New email taken
- **WHEN** the requested new email belongs to another account, at request or at confirmation time
- **THEN** the response is 409 `EMAIL_ALREADY_REGISTERED` and the email is unchanged

### Requirement: Account deletion
The API SHALL expose `DELETE /v1/me` requiring `currentPassword`. In one transaction it SHALL set the `accounts.accounts` columns `deletion_requested_at` to now and `deletion_scheduled_for` to now plus 15 days, revoke every session and pending one-time token of the account, publish an `AccountDeletionScheduled` event (the email with the deletion date and how to recover the account), and respond 202 with `deletionScheduledFor`. The account's data stays intact during the grace period.

#### Scenario: Deletion requested
- **GIVEN** an account with 120 records and 80 photos
- **WHEN** `DELETE /v1/me` is called with the correct current password on 2026-12-10 at 10:00 UTC
- **THEN** the response is 202 with `deletionScheduledFor` = 2026-12-25T10:00:00Z, every refresh token of the account is rejected, and the scheduled-deletion email is sent
- **AND** the 120 records and 80 photos are unchanged

#### Scenario: Wrong password on deletion
- **WHEN** the current password is wrong
- **THEN** the response is 403 `CURRENT_PASSWORD_INCORRECT` and nothing changes

### Requirement: Account in the deletion grace period
While `deletion_scheduled_for` is in the future, the account SHALL still be able to sign in (and use password recovery); the sign-in response and `GET /v1/me` SHALL include `deletionScheduledFor`. Every collection and media operation, and every account change other than cancelling the deletion and signing out, SHALL respond 403 `ACCOUNT_DELETION_SCHEDULED`. The check reads the account status through the `accounts` module API on each request; the access token claims stay as defined in ADR-0005.

#### Scenario: Collection blocked during the grace period
- **GIVEN** an account whose deletion is scheduled
- **WHEN** it signs in and calls `GET /v1/records`
- **THEN** sign-in succeeds with `deletionScheduledFor` and the records call returns 403 `ACCOUNT_DELETION_SCHEDULED`

### Requirement: Cancel account deletion
The API SHALL expose `POST /v1/me/deletion/cancel` (authenticated) that, while the grace period has not ended, clears `deletion_requested_at` and `deletion_scheduled_for` in one transaction, records a security event and responds 200 with the account; the account returns to the state it had before the request (confirmed or pending confirmation), with all its records and photos.

#### Scenario: Account recovered
- **GIVEN** an account with 120 records whose deletion was requested 10 days ago
- **WHEN** it signs in and calls `POST /v1/me/deletion/cancel`
- **THEN** the response is 200 without `deletionScheduledFor` and `GET /v1/records` returns `totalCount` = 120

#### Scenario: Nothing to cancel
- **WHEN** an account without a scheduled deletion calls the operation
- **THEN** the response is 409 `NO_DELETION_SCHEDULED`

### Requirement: Final account deletion
A scheduled job SHALL run every 15 minutes and, for each account whose `deletion_scheduled_for` has passed, delete the account, its sessions and tokens and publish an `AccountDeleted` event in one transaction. Handling the event, `collection` deletes the account's records and `media` its photo rows and objects. Records MUST be deleted within 15 minutes and photo objects within 24 hours after the end of the grace period; the data is unreachable from the moment the account is deleted.

#### Scenario: Grace period over
- **GIVEN** an account with 120 records and 80 photos whose `deletion_scheduled_for` passed and was not cancelled
- **WHEN** the job runs
- **THEN** signing in with the old credentials returns `INVALID_CREDENTIALS`
- **AND** the 120 records are deleted within 15 minutes and all 80 photos' objects within 24 hours
