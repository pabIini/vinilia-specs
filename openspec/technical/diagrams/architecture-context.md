# Architecture and context

**Purpose**: which components make up Vinilia's first release and how they interact.
**Related**: `openspec/changes/design-vinyl-collection-core/design.md`; ADR-0001 to ADR-0008.

```mermaid
flowchart LR
    user([Collector])
    email([Collector's mailbox])

    subgraph device[Phone - iOS / Android]
        app[vinilia-mobile<br/>React Native + Expo]
        secure[(Keychain / Keystore<br/>refresh token)]
    end

    subgraph aws[AWS - EU region]
        alb[Load balancer<br/>HTTPS]
        subgraph api[vinilia-api on ECS Fargate]
            accounts[accounts module]
            collection[collection module]
            media[media module]
            worker[outbox worker]
        end
        db[(PostgreSQL<br/>RDS)]
        s3[(S3 private bucket<br/>cover photos)]
        ses[SES<br/>email]
        secrets[Secrets Manager]
        logs[CloudWatch<br/>logs and metrics]
    end

    user --> app
    app --- secure
    app -- REST /v1 JSON --> alb --> accounts & collection & media
    app -- presigned PUT / GET --> s3
    accounts & collection & media --> db
    media --> s3
    worker --> db
    worker --> ses --> email
    worker -- delete objects --> s3
    email -- universal link --> app
    api --> secrets
    api --> logs
```

## Notes
- The app never receives database or storage credentials; it only uses short-lived presigned URLs issued by `media`.
- Modules communicate through in-process interfaces; each owns its schema (`accounts`, `collection`, `media`).
- The worker runs the same image as the API with a different entry point.
