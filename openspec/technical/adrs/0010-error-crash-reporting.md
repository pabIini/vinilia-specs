# ADR-0010: Error and crash reporting

- **Status**: Proposed
- **Date**: 2026-12-08

## Context
Crashes and unhandled errors of the iOS app (`vinilia-ios`, ADR-0001) and the backend (`vinilia-api`, ADR-0003) must be reported without personal data. Logs, metrics and alarms are covered by CloudWatch on the pilot instance in `us-east-1` (ADR-0007). Every processor must be disclosed in the privacy notice under the LFPDPPP.

## Decision drivers
- One tool for iOS crashes and backend exceptions, with symbolicated stack traces and release tracking.
- Privacy controls (scrub emails, tokens, URLs; no IP storage).
- Pilot cost and low operational effort.

## Options considered
### Option A – Sentry (SaaS, or self-hosted later)
- Pros: first-class Swift/iOS and Java/Spring Boot SDKs; server- and client-side scrubbing; free/low-cost tier at small volume.
- Cons: an additional processor outside AWS; cost grows with event volume.
### Option B – Firebase Crashlytics
- Pros: free; strong iOS crash reporting.
- Cons: mobile only (a second tool for the backend); Firebase SDK in the app; Google as processor.
### Option C – Datadog
- Cons: much more expensive; overlaps with CloudWatch.
### Option D – New Relic
- Cons: overlaps with CloudWatch; per-user pricing for full users.
### Option E – AWS-native (CloudWatch Logs and alarms, X-Ray or OpenTelemetry)
- Pros: same provider and region; paid by the credits; no extra processor.
- Cons: no native iOS crash reporting with symbolication (iOS would rely on Xcode Organizer); backend exceptions are logs, not grouped issues.

## Decision
Recommended: **Option A – Sentry** for iOS crashes and backend exceptions (SaaS, US data region), keeping CloudWatch for logs, metrics and alarms. Constraints: `sendDefaultPii` off; server-side scrubbing of emails, tokens, `Authorization` headers and presigned URLs; no IP storage; sampled performance traces. Xcode Organizer crash reports as a secondary source.

## Consequences
- Positive: one workflow for app and backend; grouped, symbolicated issues.
- Negative: another processor to disclose; event-based pricing to monitor.
- Follow-up: if a single processor becomes preferable, move to Option E.
