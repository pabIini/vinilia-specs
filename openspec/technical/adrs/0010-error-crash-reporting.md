# ADR-0010: Error and crash reporting

- **Status**: Proposed
- **Date**: 2026-12-04 (infrastructure facts refreshed 2026-12-07 for ADR-0013; the tool decision is unchanged)

## Context
The platform spec requires crash and unhandled error reporting without personal data for the iOS app (`vinilia-ios`, Swift/SwiftUI, ADR-0001) and the backend (`vinilia-api`, Java/Spring Boot, ADR-0003). Logs, metrics and alarms are covered by CloudWatch on the pilot EC2 instance in `us-east-1` (ADR-0013). Users are mainly in Mexico/Latin America and data is already stored in the US; every processor must be disclosed in the privacy notice under the LFPDPPP (ADR-0013).

## Decision drivers
- One tool for iOS crashes and backend exceptions, with symbolicated stack traces and release tracking.
- Privacy controls: scrub emails, tokens and URLs; no IP address storage.
- Cost at pilot scale.
- Low lock-in and operational effort.

## Options considered
### Option A – Sentry (SaaS, or self-hosted)
- Pros: first-class SDKs for both Swift/iOS (crashes, dSYM symbolication, release health) and Java/Spring Boot (exceptions, performance traces); server-side and client-side data scrubbing; free/low-cost tiers for small volume; self-hosting possible later if data must stay in-country; US and EU data regions.
- Cons: a third-party processor (international transfer from Mexico unless self-hosted); costs grow with event volume.
### Option B – Firebase Crashlytics
- Pros: free; excellent iOS crash reporting.
- Cons: mobile only (no Java backend error tracking), so a second tool is still needed; pulls the Firebase SDK into the app; Google processor outside Mexico.
### Option C – Datadog
- Pros: full observability suite (APM, logs, RUM, mobile crash reporting) for both sides.
- Cons: significantly more expensive; overlaps with CloudWatch; heavier agents.
### Option D – New Relic
- Pros: full observability suite with mobile and Java agents; generous free tier for data ingest.
- Cons: overlaps with CloudWatch; per-user pricing for full platform users; heavier agents.
### Option E – AWS-native (CloudWatch Logs/alarms + X-Ray or OpenTelemetry)
- Pros: same provider and region as hosting (`us-east-1`, ADR-0013); no extra vendor; costs paid by the Free Tier credits.
- Cons: no native iOS crash reporting with symbolication (CloudWatch RUM targets web apps), so iOS crashes would rely only on Xcode Organizer / App Store Connect crash reports; backend exceptions are logs, not grouped issues; AWS recommends OpenTelemetry-based instrumentation for new tracing work.

## Decision
Recommended: **Option A – Sentry** for iOS crashes and backend exceptions (SaaS to start, US data region), keeping CloudWatch for logs, metrics and alarms. Configuration constraints: `sendDefaultPii` disabled, server-side scrubbing of emails, tokens, `Authorization` headers and presigned URLs, no IP address storage, sampling of performance traces. Xcode Organizer crash reports remain a secondary source. The use of Sentry is disclosed in the privacy notice as an international transfer.

## Consequences
- Positive: one tool and one workflow for both clients and backend; grouped, symbolicated issues.
- Negative: third-party processor outside Mexico; event-based pricing must be monitored.
- Follow-up: if a single processor becomes preferable, move to Option E (CloudWatch) or self-hosted Sentry on AWS.
