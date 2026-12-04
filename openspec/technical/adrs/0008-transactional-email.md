# ADR-0008: Transactional email delivery

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
`user-accounts` requires emails for: email confirmation at sign-up (and resend), password recovery, email change confirmation (to the new address) and email change notice (to the old address). Delivery failures block users from using the app, so deliverability matters.

## Decision drivers
- Deliverability (SPF, DKIM, DMARC, bounce and complaint handling).
- Integration with the hosting platform (ADR-0007) and EU data residency.
- Cost at low volume.
- Emails must never be sent inside the HTTP request path (latency, retries).

## Options considered
### Option A – Amazon SES
- Pros: same provider as hosting; very low cost; DKIM/SPF/DMARC support; bounce/complaint notifications; available in EU regions.
- Cons: starts in sandbox mode (production access request needed); templates and analytics are basic.
### Option B – Dedicated transactional email provider (Postmark, SendGrid, Mailgun)
- Pros: excellent deliverability tooling, templates and dashboards.
- Cons: an additional vendor and data processor; higher cost per email.
### Option C – Own SMTP server
- Pros: full control.
- Cons: poor deliverability without reputation management; operational burden. Not viable.

## Decision
Recommended: **Option A – Amazon SES**, called only by the outbox worker (never from the request path), with templates rendered by `vinilia-api`, a verified sending domain with SPF, DKIM and DMARC, and bounce/complaint notifications recorded so that repeated sends to bouncing addresses are suppressed.

## Consequences
- Positive: low cost; one provider; asynchronous and retried delivery.
- Negative: request SES production access early; build simple templates in-house.
- Follow-up: the email sending interface is an adapter, so switching to Option B only replaces the adapter.
