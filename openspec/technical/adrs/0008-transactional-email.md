# ADR-0008: Transactional email delivery

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
`user-accounts` requires emails for sign-up confirmation (and resend), password recovery, email change confirmation and the email change notice. Failed delivery blocks users, so deliverability matters. Hosting is AWS `us-east-1` on Free Tier credits (ADR-0007).

## Decision drivers
- Deliverability (SPF, DKIM, DMARC, bounce and complaint handling).
- Cost covered by the credits; no daily cap that could block sign-ups.
- One provider where possible (fewer processors to disclose).
- Never send inside the HTTP request path.

## Options considered
### Option A – Amazon SES in `us-east-1`
- Pros: same account and region; USD 0.0001 per recipient (USD 0.10 per 1,000; AWS Price List API, 2026-12-07), about USD 0.30/month; no daily cap after production access; Easy DKIM; bounce/complaint notifications via SNS; the instance role grants `ses:SendEmail` without long-lived keys.
- Cons: starts in the sandbox (verified recipients, 200 per 24 h); production access must be requested; whether the free account plan affects it is not documented.
### Option B – Resend
- Pros: simple API; free plan of 3,000 emails/month.
- Cons: free plan capped at 100 emails/day; next plan USD 20/month; another processor.
### Option C – Postmark, Brevo, Mailgun, SendGrid
- Cons: capped free tiers; paid plans around USD 15/month; another processor.
### Option D – Own SMTP server
- Cons: poor deliverability; outbound port 25 restricted by default on EC2. Not viable.

## Decision
Recommended: **Option A – Amazon SES in `us-east-1`**, called only by the outbox handlers through an `EmailSender` adapter (AWS SDK for Java v2, instance role), with templates rendered by `vinilia-api`, a verified domain with SPF, DKIM and DMARC, and bounces/complaints recorded to suppress repeated sends. Fallback: Option B while production access is pending.

## Consequences
- Positive: cents per month; same provider and region as all other data.
- Negative: production access must be requested in week 1; if delayed on the free plan, upgrade the account (ADR-0007 runbook) or use the fallback.
- Follow-up: email language follows the app's UI language (pending business decision).
