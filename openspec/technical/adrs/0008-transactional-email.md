# ADR-0008: Transactional email delivery

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for `mx-central-1`; revised 2026-12-07 for single-server hosting, ADR-0011, and again for AWS Free Tier hosting, ADR-0013)

## Context
`user-accounts` requires emails for: email confirmation at sign-up (and resend), password recovery, email change confirmation (to the new address) and email change notice (to the old address). Delivery failures block users from using the app, so deliverability matters. Hosting is one EC2 instance in `us-east-1` paid by AWS Free Tier credits (ADR-0013).

## Decision drivers
- Deliverability (SPF, DKIM, DMARC, bounce and complaint handling).
- Cost covered by the Free Tier credits; no daily cap that could block sign-ups.
- One provider and one region where possible (fewer processors to disclose under the LFPDPPP).
- Emails are never sent inside the HTTP request path (event publication registry).

## Options considered
### Option A – Amazon SES in `us-east-1`
- Pros: same account and region as hosting; USD 0.0001 per recipient (USD 0.10 per 1,000 emails; AWS Price List API, SES offer published 2026-11-04, retrieved 2026-12-07), so about USD 0.30 per month at pilot volume, paid by the credits; no daily cap once production access is granted; DKIM/SPF/DMARC; bounce/complaint notifications through SNS; the instance role grants `ses:SendEmail` without long-lived keys. SES introduced optional pricing plans (Essentials, Pro, Enterprise) in July 2026; the pilot needs no paid add-on features.
- Cons: starts in the sandbox (verified recipients only, 200 emails per 24 h, 1 per second) and production access must be requested and approved per region; whether the request is affected by the free account plan is not documented (see consequences). The former SES-specific free tier (3,000 messages per month for 12 months) is reported to no longer apply to new customers.
### Option B – Resend
- Pros: simple API; free plan with 3,000 emails per month (Resend pricing page, 2026-12-07).
- Cons: free plan capped at 100 emails per day; next plan USD 20 per month; an additional processor outside AWS.
### Option C – Other providers (Postmark, Brevo, Mailgun, SendGrid)
- Cons: free tiers capped; paid plans around USD 15 per month; an additional processor.
### Option D – Own SMTP server on the instance
- Cons: poor deliverability (AWS also restricts outbound port 25 by default); operational burden. Not viable.

## Decision
Recommended: **Option A – Amazon SES in `us-east-1`**, called only by the event publication registry handlers through an `EmailSender` adapter using the AWS SDK for Java v2 with the instance role, templates rendered by `vinilia-api`, a verified domain with SPF, DKIM (Easy DKIM) and DMARC, and bounce/complaint notifications (SNS) recorded so that repeated sends to bouncing addresses are suppressed. Option B remains the fallback if production access is delayed.

## Consequences
- Positive: cost of cents paid by the credits; same provider and region as all other data; no long-lived credentials.
- Negative: production access must be requested in week 1 of the account; if AWS declines or defers it while the account is on the free plan, upgrade to the paid plan (ADR-0013 runbook) or use Option B temporarily.
- Follow-up: email language must follow the app's UI language (pending business decision).
