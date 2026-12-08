# ADR-0005: Authentication and session management

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for the native iOS app and the Java + Spring Boot backend; 2026-12-07 for single-instance hosting, ADR-0013)

## Context
`user-accounts` requires email + password sign-up with mandatory email confirmation, a password of at least 8 characters that does not equal the email, a generic sign-in error, a 15-minute lockout after 5 consecutive failed attempts with a recovery offer, a session kept open on the device until sign-out, single-use expiring recovery links, an always-identical recovery response, email change confirmed on the new address with a notice to the old one, password change requiring the current password, and account deletion. Third-party sign-in is an open business question and is likely to come later.

## Decision drivers
- Exact fit with the lockout, enumeration and token rules above.
- Security: industry-standard password hashing, token handling and session revocation.
- Long-lived sessions on mobile without keeping long-lived bearer tokens in plain storage.
- Ability to add third-party sign-in (Apple, Google) later.
- Cost and operational load.

## Options considered
### Option A – Managed identity provider (Amazon Cognito, Auth0, Firebase Authentication, Supabase Auth)
- Pros: hashing, token issuance, email flows and MFA provided; third-party sign-in available by configuration.
- Cons: lockout and enumeration behaviors are product-defined and not, or only partly, configurable to "5 consecutive failures, 15 minutes"; email templates and links follow the provider's flows; user data lives with the provider (migration requires password hash export, not always possible); per-user cost at scale.
### Option B – Self-hosted identity server (Keycloak)
- Pros: configurable brute-force detection; standards-based (OIDC); third-party sign-in by configuration.
- Cons: a heavy additional system to run, upgrade and secure; OIDC browser flows add friction for a native-only email + password UX.
### Option C – In-house authentication module in `vinilia-api` built on vetted primitives
- Pros: implements the business rules exactly; user data stays in our database (on our own EC2 instance, ADR-0013); no per-user cost; simple native UX (JSON endpoints); Spring Security (ADR-0003) provides the primitives (`Argon2PasswordEncoder`, JWT resource server).
- Cons: the team owns security-sensitive code; must be reviewed and tested carefully; third-party sign-in must be added later with an OIDC library (ID-token verification for Sign in with Apple / Google).

## Decision
Recommended: **Option C – an in-house `accounts` module**, constrained as follows:
- Passwords hashed with **Argon2id** via Spring Security's `Argon2PasswordEncoder` (OWASP-recommended parameters, re-hash on sign-in when parameters change); length 8–128 characters; must not equal the normalized email.
- **Access tokens**: signed JWT (asymmetric key, e.g. EdDSA or ES256), 15-minute lifetime, containing only the account id, session id and email-confirmed flag.
- **Refresh tokens**: opaque, 256-bit random, stored only as a SHA-256 hash, rotated on every use with reuse detection (reuse revokes the whole session), expire after 90 days without use; stored on the iPhone in the Keychain (ADR-0001).
- **One-time tokens** (email confirmation, password recovery, email change): 256-bit random, stored hashed, single use, with expiry (24 h, 1 h and 24 h respectively), invalidated when a newer token of the same kind is issued.
- **Lockout** tracked per normalized email (including emails with no account, so responses never reveal whether an account exists), plus per-IP rate limiting.
- Third-party sign-in, when approved, is added as linked identities on the same account table (Sign in with Apple is required by App Store rules if other third-party sign-in options are offered).

## Consequences
- Positive: exact compliance with the business rules; full data ownership; no identity vendor cost.
- Negative: security responsibility; requires a security review of the module before first release and automated tests for every rule (lockout, token reuse, enumeration).
- Follow-up: key management for JWT signing keys (stored as an SSM Parameter Store `SecureString` per ADR-0013, rotation with key id `kid`); revisit if MFA or enterprise SSO becomes a requirement (Option A or B may then be preferable).
