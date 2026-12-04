# Architecture and context

**Purpose**: which components make up Vinilia's first release and how they interact.
**Related**: `openspec/changes/design-vinyl-collection-core/design.md`; ADR-0001 to ADR-0010.

```mermaid
flowchart LR
    user([Collector])
    email([Collector's mailbox])

    subgraph device[iPhone - iOS 26+]
        app[vinilia-ios<br/>Swift + SwiftUI]
        keychain[(Keychain<br/>refresh token)]
    end

    subgraph aws[AWS mx-central-1 - Mexico Central]
        alb[Application Load Balancer<br/>HTTPS / ACM]
        subgraph api[vinilia-api on ECS Fargate - Java 25 + Spring Boot 4.2]
            accounts[accounts module]
            collection[collection module]
            media[media module]
            events[event publication registry<br/>outbox processing]
        end
        db[(RDS PostgreSQL<br/>Single-AZ pilot<br/>schema per module)]
        s3[(S3 private bucket<br/>cover photos)]
        ses[SES API<br/>email]
        secrets[Secrets Manager]
        logs[CloudWatch<br/>logs, metrics, alarms]
    end

    sentry[Error reporting<br/>Sentry - ADR-0010 proposed]

    user --> app
    app --- keychain
    app -- REST /v1 JSON --> alb --> accounts & collection & media
    app -- presigned PUT / GET --> s3
    collection -- module API: attach photo --> media
    accounts -- AccountDeleted --> events
    collection -- RecordDeleted --> events
    events -- clean-up --> collection & media
    accounts & collection & media --> db
    media --> s3
    events --> ses --> email
    email -- universal link --> app
    api --> secrets
    api --> logs
    app -.-> sentry
    api -.-> sentry
```

## Notes
- The app never receives database or storage credentials; it only uses short-lived presigned URLs issued by `media`.
- Modules own separate schemas with no cross-schema foreign keys and talk through module APIs and domain events, so each can be extracted into its own Spring Boot service (see `design.md`, "Module split readiness").
- Android (future `vinilia-android`) and an EU deployment are future work and not drawn.
- The dotted error reporting link depends on ADR-0010 (Proposed).
