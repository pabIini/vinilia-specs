# Architecture and context

**Purpose**: which components make up Vinilia's pilot and how they interact.
**Related**: `openspec/changes/archive/2026-12-10-design-vinyl-collection-core/design.md`; ADR-0001, ADR-0002, ADR-0003, ADR-0006, ADR-0008, ADR-0010, ADR-0007, ADR-0004.

```mermaid
flowchart LR
    user([Collector])
    email([Collector's mailbox])

    subgraph device[iPhone - iOS 26+]
        app[vinilia-ios<br/>Swift + SwiftUI]
        keychain[(Keychain<br/>refresh token)]
    end

    subgraph aws[AWS us-east-1 - account on Free Tier credits]
        eip[Elastic IP<br/>security group 80/443 only]
        subgraph ec2[EC2 t4g.small - Docker Compose - gp3 20 GiB]
            caddy[Caddy<br/>HTTPS, Let's Encrypt]
            subgraph api[api container - Java 25 + Spring Boot 4.2]
                accounts[accounts module]
                collection[collection module]
                media[media module]
                events[event publication registry<br/>in-process outbox]
            end
            db[(PostgreSQL container<br/>schema per module)]
            walg[WAL-G backup job]
            cwagent[CloudWatch agent]
        end
        s3p[(S3 private bucket<br/>cover photos)]
        s3b[(S3 private bucket<br/>encrypted DB backups)]
        ses[SES<br/>email - ADR-0008 proposed]
        ssm[SSM Parameter Store<br/>secrets]
        cw[CloudWatch logs + alarms<br/>AWS Budgets]
        r53[Route 53<br/>hosted zone]
    end

    sentry[Error reporting<br/>Sentry - ADR-0010 proposed]

    user --> app
    app --- keychain
    app -- DNS --> r53
    app -- REST /v1 JSON --> eip --> caddy --> accounts & collection & media
    app -- presigned PUT / GET --> s3p
    collection -- module API: attach photo --> media
    accounts -- AccountDeleted --> events
    collection -- RecordDeleted --> events
    events -- clean-up --> collection & media
    accounts & collection & media --> db
    media --> s3p
    db -- WAL + base backups --> walg --> s3b
    events --> ses --> email
    email -- universal link --> app
    api --> ssm
    cwagent --> cw
    app -.-> sentry
    api -.-> sentry
```

## Notes
- One instance, no ALB, NAT Gateway or Fargate; no high availability for the pilot (pilot risk, ADR-0007). Scale-up path and costs in ADR-0007 and ADR-0004.
- PostgreSQL publishes no host port; only Caddy listens on 80/443; administration through SSM Session Manager (no SSH port).
- The app never receives storage credentials; it only uses short-lived presigned URLs issued by `media`. No CloudFront in the pilot.
- The account must be upgraded from the free plan before it ends (ADR-0007 runbook), or it is closed.
- Modules own separate schemas and talk through module APIs and domain events, so each can become its own Spring Boot service later.
- Android (future `vinilia-android`) and the EU deployment are future work and not drawn.
