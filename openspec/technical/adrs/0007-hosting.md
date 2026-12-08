# ADR-0007: Hosting platform and region

- **Status**: Superseded by ADR-0011
- **Date**: 2026-12-04 (proposed and accepted the same day)

## Context
`vinilia-api` (Spring Boot application with the outbox processing, ADR-0002/0003), a PostgreSQL database (ADR-0004), private object storage (ADR-0006) and transactional email (ADR-0008) must be hosted. The user decided that the first release targets **the Americas, with users mainly in Mexico and Latin America**, and that **Europe is a future expansion**. The app stores personal data (display name, email, collection, photos), so Mexico's personal data protection law applies: the *Ley Federal de Protección de Datos Personales en Posesión de los Particulares* (LFPDPPP), which requires a privacy notice (*aviso de privacidad*), consent, security measures, ARCO rights (access, rectification, cancellation, opposition) and disclosure of data transfers. GDPR is not the primary jurisdiction for now; expansion to Europe will bring GDPR obligations and an EU deployment.

## Decision drivers
- Low latency for users in Mexico and Latin America.
- Personal data hosted in Mexico where possible (simplifies LFPDPPP transfer disclosures).
- Managed services for database, storage, email, secrets and logs.
- Containers for portability.
- Pilot cost, with a path to scale and to a second (EU) deployment.
- Infrastructure as code and separate environments.

## Options considered
### Option A – AWS Mexico (Central), `mx-central-1`: ECS on Fargate + RDS for PostgreSQL + S3 + SES + Secrets Manager + CloudWatch
- Pros: in-country hosting for the main market; all required managed building blocks available in the region (verified below); one provider, one region; Terraform support.
- Cons: a newer region with lower default Fargate launch-rate quotas (burst 25, sustained 5 tasks per second; irrelevant at pilot scale); some services or features may arrive later than in older regions; baseline cost of load balancer and database.
### Option B – AWS US East (N. Virginia), `us-east-1`
- Pros: the most complete and cheapest AWS region.
- Cons: higher latency from Mexico/Latin America; personal data stored outside Mexico (international transfer to disclose under the LFPDPPP).
### Option C – AWS South America (São Paulo), `sa-east-1`
- Pros: close to South American users.
- Cons: farther from Mexico; higher prices.
### Option D – Google Cloud (Querétaro region) or a PaaS
- Pros: Cloud Run simplicity.
- Cons: no first-party transactional email; several vendors; departs from the AWS building blocks assumed by ADR-0006 and ADR-0008.

## Regional availability check (`mx-central-1`)
Verified on 2026-12-04 against the AWS General Reference endpoint tables (https://docs.aws.amazon.com/general/latest/gr/), which list `mx-central-1` for each service:

| Service | Used for | Available in `mx-central-1` | Source page |
|---------|----------|-----------------------------|-------------|
| Amazon ECS and AWS Fargate | API and outbox processing containers | Yes (Fargate quotas listed for `mx-central-1`) | `ecs-service.html` |
| Amazon RDS (PostgreSQL engine) | Database | Yes | `rds-service.html` |
| Amazon S3 | Photos | Yes | `s3.html` |
| Amazon SES (API endpoint) | Transactional email | Yes (API; SMTP endpoint not offered there, not needed) | `ses.html` |
| AWS Secrets Manager | Secrets, JWT signing keys | Yes | `asm.html` |
| Elastic Load Balancing (ALB) | HTTPS entry point | Yes | `elb.html` |
| Amazon ECR | Container images | Yes | `ecr.html` |
| AWS KMS | Encryption keys | Yes | `kms.html` |
| AWS Certificate Manager | TLS certificates | Yes | `acm.html` |
| Amazon CloudWatch | Logs, metrics, alarms | Yes | `cw_region.html` |
| AWS X-Ray | Tracing (optional) | Yes | `xray.html` |

No fallback region is needed. CloudFront (not used in this release) is a global service if a CDN is added later. The exact PostgreSQL major version offered in the region is confirmed at provisioning time.

## Decision
**Option A – AWS `mx-central-1`**, decided by the user on 2026-12-04:
- `vinilia-api` container image (ECR) on ECS Fargate behind an Application Load Balancer with an ACM certificate; at least 2 API tasks in production spread across two Availability Zones; the outbox processing runs in the same application (Spring Modulith event publication registry) or a dedicated task of the same image.
- RDS for PostgreSQL **Single-AZ for the pilot** (ADR-0004, with risk and Multi-AZ trigger), automated backups and point-in-time recovery, encrypted with KMS.
- S3 private bucket, SES (API), Secrets Manager, CloudWatch, all in `mx-central-1`.
- Terraform in the `vinilia-infra` repository; dev, staging and production environments deployed by CI.
- **Future EU expansion**: a separate deployment of the same stack in an EU region (to be chosen then), with GDPR compliance work (lawful basis, data processing agreements, EU data residency for EU users, records of processing). The design keeps all region-specific values in configuration so the same images and Terraform modules can be deployed per region; how a user is assigned to a region is a future decision.

## Consequences
- Positive: in-country hosting for the main market; one provider; no service gaps for this release.
- Negative: fixed monthly baseline; newer-region quotas may need increase requests as usage grows; any third-party processor outside Mexico (for example error reporting, ADR-0010) is an international transfer to disclose in the privacy notice.
- Follow-up: budgets and alarms; privacy notice reviewed by legal for the LFPDPPP; request quota increases before public launch if needed.
