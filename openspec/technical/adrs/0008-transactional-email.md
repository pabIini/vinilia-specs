# ADR-0008: Transactional email delivery

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for the `mx-central-1` region)

## Context
`user-accounts` requires emails for: email confirmation at sign-up (and resend), password recovery, email change confirmation (to the new address) and email change notice (to the old address). Delivery failures block users from using the app, so deliverability matters. Hosting is AWS `mx-central-1` (ADR-0007).

## Decision drivers
- Deliverability (SPF, DKIM, DMARC, bounce and complaint handling).
- Availability in the hosting region (keeps personal data, i.e. email addresses, in Mexico).
- Cost at low volume.
- Emails must never be sent inside the HTTP request path.

## Options considered
### Option A – Amazon SES in `mx-central-1`
- Pros: same provider and region as hosting (the SES API endpoint `email.mx-central-1.amazonaws.com`, DKIM, custom MAIL FROM feedback and tracking domains are listed for `mx-central-1` in the AWS General Reference, verified 2026-12-04); very low cost; bounce/complaint notifications.
- Cons: starts in sandbox mode (200 emails per 24 h, 1 per second by default; production access must be requested); no SMTP endpoint in this region (not needed: the AWS SDK for Java uses the API); basic templates.
### Option B – Amazon SES in `us-east-1` (fallback)
- Pros: the most feature-complete SES region.
- Cons: email addresses processed outside Mexico; cross-region dependency. Only needed if a required SES feature is missing in `mx-central-1`.
### Option C – Dedicated transactional email provider (Postmark, SendGrid, Mailgun)
- Pros: excellent deliverability tooling and dashboards.
- Cons: an additional vendor and international data transfer; higher cost per email.
### Option D – Own SMTP server
- Cons: poor deliverability and operational burden. Not viable.

## Decision
Recommended: **Option A – Amazon SES in `mx-central-1`**, called only by the outbox processing (never from the request path) through the AWS SDK for Java v2, with templates rendered by `vinilia-api`, a verified sending domain with SPF, DKIM and DMARC, and bounce/complaint notifications recorded so that repeated sends to bouncing addresses are suppressed. Option B is the documented fallback if a needed SES feature is unavailable in `mx-central-1`.

## Consequences
- Positive: low cost; same provider and region; asynchronous and retried delivery.
- Negative: SES production access must be requested early (sandbox limits block real users).
- Follow-up: the email sending interface is an adapter, so switching to Option B or C only replaces the adapter or its configuration; email language must follow the app's UI language (pending business decision).
