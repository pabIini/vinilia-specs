# ADR-0008: Transactional email delivery

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for `mx-central-1`; revised 2026-12-07 for single-server US hosting, ADR-0011)

## Context
`user-accounts` requires emails for: email confirmation at sign-up (and resend), password recovery, email change confirmation (to the new address) and email change notice (to the old address). Delivery failures block users from using the app, so deliverability matters. Hosting is now a single Vultr server in Dallas (ADR-0011) with a pilot budget of about USD 15-25 per month; AWS is no longer the hosting provider.

## Decision drivers
- Deliverability (SPF, DKIM, DMARC, bounce and complaint handling).
- Cost within the pilot budget, and no daily cap that could block sign-ups.
- Simple integration from Spring Boot (HTTPS API) and an adapter so the provider can be swapped.
- Data processed in the US is acceptable (LFPDPPP disclosure, ADR-0011).
- Emails are never sent inside the HTTP request path (event publication registry).

## Options considered
### Option A – Amazon SES in `us-east-1`
- Pros: very low cost (about USD 0.10 per 1,000 emails, so well under USD 1 per month at pilot volume); no daily cap once production access is granted (scales automatically after that); DKIM/SPF/DMARC; bounce/complaint notifications; AWS SDK for Java v2.
- Cons: requires an AWS account only for email; starts in sandbox mode (200 emails per 24 h, 1 per second) and production access must be requested and approved; bounce handling needs SNS configuration.
### Option B – Resend
- Pros: very simple HTTPS API and dashboard; free plan with 3,000 emails per month and 3 domains (Resend pricing page, checked 2026-12-07); good DKIM/SPF setup guidance.
- Cons: the free plan is limited to **100 emails per day**, which a sign-up burst (confirmation plus recovery emails) can exceed and block confirmations; the next plan costs USD 20 per month (50,000 emails), which would nearly double the pilot budget.
### Option C – Other providers (Postmark, Brevo, Mailgun, SendGrid)
- Pros: strong deliverability tooling; some free tiers.
- Cons: free tiers are similar or smaller and also capped per day or month; paid plans start around USD 15 per month.
### Option D – Own SMTP server on the VPS
- Cons: poor deliverability (new IP reputation, many providers block VPS ranges); operational burden. Not viable.

## Decision
Recommended: **Option A – Amazon SES in `us-east-1`**, used only for sending email, called by the event publication registry handlers (never from the request path) through an `EmailSender` adapter, with templates rendered by `vinilia-api`, a verified sending domain with SPF, DKIM and DMARC, and bounce/complaint notifications recorded so that repeated sends to bouncing addresses are suppressed. Rationale: near-zero cost with no daily cap after production access. Option B is a reasonable alternative if the user prefers not to open an AWS account, accepting the 100 emails per day limit during a small, invitation-only pilot.

## Consequences
- Positive: near-zero cost; no per-day cap once in production; swappable adapter.
- Negative: an AWS account and an SES production access request are needed before real users sign up; IAM credentials for SES are one more secret on the server (least privilege: `ses:SendEmail` only).
- Follow-up: request SES production access early; email language must follow the app's UI language (pending business decision).
