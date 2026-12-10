# ADR-0005: Authentication and session management

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
`user-accounts` requires email + password sign-up with mandatory email confirmation, a password of at least 8 characters that does not equal the email, a generic sign-in error, a 15-minute lockout after 5 consecutive failures with a recovery offer, a session kept until sign-out, single-use expiring recovery links, an identical recovery response whether or not the account exists, email change confirmed on the new address with a notice to the old one, and account deletion. Third-party sign-in may come later.

## Decision drivers
- Exact fit with the lockout, enumeration and token rules.
- Standard password hashing, token handling and session revocation.
- Long-lived mobile sessions without long-lived bearer tokens in plain storage.
- Cost and operational load.

## Options considered
### Option A – Managed identity provider (Cognito, Auth0, Firebase Auth, Supabase Auth)
- Pros: hashing, tokens, email flows and MFA provided.
- Cons: lockout and enumeration behavior not configurable to the exact rules; provider-defined email flows; user data held by the provider; per-user cost at scale.
### Option B – Self-hosted identity server (Keycloak)
- Pros: configurable brute-force detection; OIDC.
- Cons: a heavy extra system for a 2 GiB pilot host; browser-based flows add friction to a native email + password UX.
### Option C – In-house `accounts` module on Spring Security primitives
- Pros: exact rules; data in our database; no per-user cost; simple JSON endpoints.
- Cons: the team owns security-sensitive code; needs careful tests and review.

## Decision
Recommended: **Option C**, constrained as follows:
- Passwords: **Argon2id** (`Argon2PasswordEncoder`, OWASP parameters, re-hash on parameter change); 8-128 characters; not equal to the normalized email.
- **Access tokens**: signed JWT (EdDSA or ES256), 15 minutes, containing only account id, session id and email-confirmed flag.
- **Refresh tokens**: opaque 256-bit, stored as SHA-256 hashes, rotated on every use with reuse detection (reuse revokes the session), expire after 90 days without use; kept in the iOS Keychain (ADR-0001).
- **One-time tokens** (email confirmation 24 h, password recovery 1 h, email change 24 h): 256-bit, hashed, single use, invalidated when a newer one is issued.
- **Lockout** tracked per normalized email (also for emails without an account) plus per-IP rate limiting.
- JWT signing keys stored as SSM Parameter Store `SecureString` parameters (ADR-0007), rotated using a key id (`kid`).
- Third-party sign-in later as linked identities (Sign in with Apple required by App Store rules if other providers are offered).

## Consequences
- Positive: exact compliance with the business rules; full data ownership.
- Negative: security responsibility; an external security review before launch.
- Follow-up: revisit if MFA or enterprise SSO becomes a requirement.
