# ADR-0011: Low-cost single-server hosting in the United States for the pilot

- **Status**: Superseded by ADR-0013
- **Date**: 2026-12-07
- **Supersedes**: ADR-0007 (AWS `mx-central-1` hosting)

## Context
ADR-0007 placed the backend on AWS `mx-central-1` (ECS Fargate, ALB, RDS, S3, SES, Secrets Manager, CloudWatch). Its fixed monthly baseline (load balancer, managed database, two or more tasks) is too high for a pilot. The user decided to **minimize pilot cost** with a single server in the United States, targeting **about USD 15-25 per month in total**, and accepted that the pilot has **no high availability**.

Unchanged context: users are mainly in Mexico and Latin America; Europe is a future expansion. `vinilia-api` is a single Spring Boot service with the event publication registry (outbox) processed in-process (ADR-0002, ADR-0003); PostgreSQL (ADR-0012), photos in object storage with presigned direct upload and no originals kept (ADR-0006).

## Decision drivers
- Total monthly cost within USD 15-25.
- Good latency to Mexico from a US location.
- Simple operations for a small team (one server, containers, automatic HTTPS).
- Portability: the same container images can later move to managed services or another provider.
- Compliance with Mexico's LFPDPPP for data stored abroad.

## Options considered
### Option A – AWS `mx-central-1` managed services (ADR-0007)
- Pros: managed database, high availability options, in-country data.
- Cons: load balancer, RDS and Fargate baselines alone exceed the budget.
### Option B – One Vultr Cloud Compute VPS in the US with Docker Compose + Cloudflare R2 (chosen)
- Pros: predictable flat price; Docker Compose runs API, PostgreSQL and Caddy (automatic HTTPS via Let's Encrypt) on one host; R2 is S3-compatible with free egress and a 10 GB free tier; Terraform providers exist for Vultr and Cloudflare.
- Cons: single point of failure; self-managed PostgreSQL, OS patching and backups; tight memory on 2 GB.
### Option C – Other low-cost VPS providers (DigitalOcean, Hetzner, Linode/Akamai, Lightsail)
- Pros: similar model and prices.
- Cons: not the user's choice; Hetzner's US locations (Virginia, Oregon) are farther from Mexico than Dallas; no decisive advantage over Vultr.
### Option D – PaaS free/low tiers (Render, Railway, Fly.io) with a managed database
- Pros: less server administration.
- Cons: a managed PostgreSQL plus an always-on JVM service typically exceeds the budget, or free tiers sleep or expire.

## Server size and price (verified)
Verified on 2026-12-07 with Vultr's public plans API (`https://api.vultr.com/v2/plans`); the vultr.com pricing page refused automated access:

| Plan id | Type | vCPU | RAM | Disk | Transfer | Price |
|---------|------|------|-----|------|----------|-------|
| `vc2-1c-2gb` | Cloud Compute, Regular Performance | 1 | 2 GB | 55 GB SSD | 2 TB | USD 10/month |
| **`vhp-1c-2gb-amd`** | **Cloud Compute, High Performance (AMD)** | **1** | **2 GB** | **50 GB NVMe** | **3 TB** | **USD 12/month** |
| `vhp-2c-4gb-amd` | Cloud Compute, High Performance (AMD) | 2 | 4 GB | 100 GB NVMe | 5 TB | USD 24/month |

All three plans are offered in Dallas (`dfw`), Miami (`mia`) and Los Angeles (`lax`). Chosen: **`vhp-1c-2gb-amd` at USD 12/month** (the "about 2 GB, about USD 12" plan), because NVMe storage and the newer CPU help PostgreSQL and Argon2id hashing. Scale-up path: `vhp-2c-4gb-amd` (USD 24/month) by resizing the instance, if memory or CPU becomes the bottleneck.

## Location
Chosen: **Dallas (`dfw`)**. Rationale: much Mexican Internet traffic transits Texas; third-party measurements put Dallas at roughly 45-50 ms from Mexico City, against longer paths to Miami and Los Angeles; Dallas is also geographically central for the rest of the Americas. These figures come from third-party reviews, not a controlled benchmark, so the first infrastructure story must measure latency from Mexico City (Vultr looking-glass endpoints for `dfw`, `mia` and `lax`) and keep Dallas unless another location is at least 15 ms better.

Note: Vultr also offers a **Mexico City (`mex`)** location at the same plan prices (not verified per plan). The user chose the US; Mexico City remains an option if in-country hosting becomes desirable.

## Decision
**Option B**, decided by the user on 2026-12-07:
- **Compute**: one Vultr `vhp-1c-2gb-amd` instance in Dallas, Ubuntu LTS, 2 GB swap file, unattended security upgrades, SSH with keys only, Vultr firewall allowing only 80/443 (and 22 from administrator IPs).
- **Runtime**: Docker Compose with three containers: `caddy` (reverse proxy, automatic HTTPS, HSTS), `api` (the Spring Boot service, JVM heap capped around 768 MB, event processing in-process), `postgres` (ADR-0012) with a persistent volume, plus the backup job described in ADR-0012. PostgreSQL is only reachable on the internal Docker network.
- **Object storage**: Cloudflare R2 bucket with a North America location hint for photos (ADR-0006) and a separate bucket for database backups (ADR-0012).
- **Email**: see ADR-0008 (Proposed).
- **Secrets**: an environment file and the JWT signing key file on the server, owned by root with mode 600, outside the repository, mounted read-only into the `api` container. They are generated per environment and copied encrypted (for example with `sops` + `age`) from the `vinilia-infra` repository.
- **Container images**: built by CI and pushed to GitHub Container Registry; deployment by CI over SSH (`docker compose pull && docker compose up -d`) with a health check and automatic rollback to the previous image tag.
- **Observability**: JSON logs through Docker's log driver with rotation (kept 30 days); Spring Boot Actuator health and metrics endpoints (not exposed publicly except a minimal health check); a free external uptime monitor polling the health endpoint every minute and alerting by email; error reporting per ADR-0010 (Proposed).
- **Infrastructure as code**: Terraform with the Vultr and Cloudflare providers (instance, firewall, DNS records, R2 buckets and lifecycle rules) plus cloud-init to install Docker; Compose files and deployment scripts live in `vinilia-infra`.
- **Environments**: production only on a server. Development and testing use the same Compose file locally; a temporary staging server can be created from the same Terraform when needed (not included in the budget).

### Replacements for AWS pieces named in accepted ADRs
| Accepted ADR reference | Replacement |
|------------------------|-------------|
| ADR-0003: Fargate task sizing, AWS SDK for S3 | The JVM memory limit applies to the `api` container; the AWS SDK for Java v2 S3 client is used against the R2 S3-compatible endpoint |
| ADR-0007: ALB + ACM | Caddy with Let's Encrypt certificates |
| ADR-0007: Secrets Manager / KMS | Server-side secret files (mode 600), encrypted copies in `vinilia-infra` |
| ADR-0007: CloudWatch logs, metrics and alarms | Docker log rotation, Actuator metrics, external uptime monitor |
| ADR-0004 / ADR-0007: RDS | Self-managed PostgreSQL (ADR-0012) |
| ADR-0007: S3 | Cloudflare R2 (ADR-0006) |
| ADR-0002: "routed at the load balancer" for a future split | Path routing in Caddy |

### No high availability (accepted risk)
The single VPS is a single point of failure: a host failure, a bad deployment or OS maintenance makes the whole service unavailable until the server or a replacement is restored (target recovery time 4 hours, data loss bounded by ADR-0012). Mitigations: uptime alerts every minute, rehearsed rebuild from Terraform plus database restore, deploys with health check and rollback. The pilot availability target is **99.0% per month**.

**Triggers to scale up** (any of them): the pilot opens to the general public; more than 1,000 monthly active users; the 99.0% monthly target is missed in any month; the product starts charging users or signs an availability commitment; sustained CPU above 70% or memory pressure (swap in use) during normal load. Scale-up path, in order: resize to `vhp-2c-4gb-amd`; move PostgreSQL to a managed service (ADR-0012); run two API instances behind a load balancer.

### Jurisdiction
Personal data is now stored in the United States (Vultr in Dallas; Cloudflare R2) and processed by the email provider. Mexico's LFPDPPP still applies because users are mainly in Mexico; it does not require data localization, but the privacy notice must disclose the international storage and the processors involved (Vultr, Cloudflare, the email provider and Sentry if ADR-0010 is accepted). EU expansion will require GDPR compliance and an EU deployment (R2 offers an EU jurisdiction for buckets; Vultr has EU locations).

## Monthly cost estimate (pilot)
| Item | Basis | USD / month |
|------|-------|-------------|
| Vultr `vhp-1c-2gb-amd`, Dallas | Vultr plans API, 2026-12-07 | 12.00 |
| Cloudflare R2 (photos + database backups) | 10 GB-month, 1M Class A and 10M Class B operations free; then USD 0.015/GB-month; egress free (Cloudflare docs, 2026-12-07) | 0.00 - 1.00 |
| Transactional email | ADR-0008 (Proposed): SES about USD 0.10 per 1,000 emails, or Resend free plan | 0.00 - 1.00 |
| Domain name | about USD 10-15 per year, Cloudflare DNS free | about 1.00 |
| Uptime monitor | free tier | 0.00 |
| Error reporting | ADR-0010 (Proposed); free tier expected at pilot volume | 0.00 |
| **Total** | | **about 13 - 15** |

Upgrading to `vhp-2c-4gb-amd` raises the total to about USD 25-27. Optional Vultr automatic snapshots/backups are not included (database backups go to R2 per ADR-0012). The Apple Developer Program fee (USD 99 per year) is an app distribution cost, not hosting.

## Consequences
- Positive: cost reduced to roughly USD 13-15 per month; simple stack; portable containers.
- Negative: no high availability; the team operates the OS, PostgreSQL and backups; memory on 2 GB is tight (heap and image-processing limits in the media spec).
- Follow-up: measure latency from Mexico before provisioning; rehearse server rebuild and database restore before inviting pilot users; privacy notice review for the LFPDPPP; choose the uptime monitor (free tier).
