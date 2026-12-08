# Architecture and context

**Purpose**: which components make up Vinilia's pilot and how they interact.
**Related**: `openspec/changes/design-vinyl-collection-core/design.md`; ADR-0001, ADR-0002, ADR-0003, ADR-0006, ADR-0008, ADR-0010, ADR-0011, ADR-0012.

```mermaid
flowchart LR
    user([Collector])
    email([Collector's mailbox])

    subgraph device[iPhone - iOS 26+]
        app[vinilia-ios<br/>Swift + SwiftUI]
        keychain[(Keychain<br/>refresh token)]
    end

    subgraph vps[Vultr VPS - Dallas - vhp-1c-2gb-amd - Docker Compose]
        caddy[Caddy<br/>HTTPS, Let's Encrypt]
        subgraph api[api container - Java 25 + Spring Boot 4.2]
            accounts[accounts module]
            collection[collection module]
            media[media module]
            events[event publication registry<br/>in-process outbox]
        end
        db[(PostgreSQL container<br/>volume, schema per module)]
        walg[WAL-G backup sidecar]
        secretsf[secret files<br/>mode 600]
    end

    subgraph cf[Cloudflare]
        r2p[(R2 bucket<br/>cover photos)]
        r2b[(R2 bucket<br/>encrypted DB backups)]
        dns[DNS]
    end

    ses[Email provider<br/>SES us-east-1 - ADR-0008 proposed]
    uptime[External uptime monitor<br/>free tier]
    sentry[Error reporting<br/>Sentry - ADR-0010 proposed]

    user --> app
    app --- keychain
    app -- REST /v1 JSON --> caddy --> accounts & collection & media
    app -- presigned PUT / GET --> r2p
    collection -- module API: attach photo --> media
    accounts -- AccountDeleted --> events
    collection -- RecordDeleted --> events
    events -- clean-up --> collection & media
    accounts & collection & media --> db
    media --> r2p
    db -- WAL + base backups --> walg --> r2b
    events --> ses --> email
    email -- universal link --> app
    api --> secretsf
    uptime -- health check --> caddy
    app -.-> sentry
    api -.-> sentry
```

## Notes
- Single server, no high availability for the pilot (accepted risk, ADR-0011); scale-up triggers in ADR-0011 and ADR-0012.
- PostgreSQL publishes no host port; only Caddy listens on 80/443.
- The app never receives storage credentials; it only uses short-lived presigned URLs issued by `media`.
- Modules own separate schemas and talk through module APIs and domain events, so each can become its own Spring Boot service later.
- Android (future `vinilia-android`) and the EU deployment are future work and not drawn.
