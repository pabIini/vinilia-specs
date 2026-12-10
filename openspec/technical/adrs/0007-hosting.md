# ADR-0007: Pilot hosting

- **Status**: Accepted
- **Date**: 2026-12-08

## Context
`vinilia-api` (one Spring Boot service with in-process event processing, ADR-0002/0003), PostgreSQL (ADR-0004), photo storage (ADR-0006) and email (ADR-0008) need hosting for a 6-month pilot. Users are mainly in Mexico and Latin America; Europe is a later expansion. Requested by the product owner: **low-cost hosting in the US on AWS, paid by the AWS Free Tier credits of a new account**, targeting at most USD 200 of credits over 6 months (ideally within the guaranteed USD 100), with no high availability during the pilot.

## AWS Free Tier rules (checked 2026-12-07)
Sources: AWS Billing User Guide "Choosing a plan" (https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html); AWS Free Tier FAQs (https://aws.amazon.com/free/free-tier-faqs/); EC2 User Guide "Track your Free Tier usage for Amazon EC2" (https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html).
- New accounts get USD 100 in credits at sign-up and up to USD 100 more for onboarding activities ("Explore AWS" on Console Home).
- The free plan ends after **6 months or when credits are used up**, whichever comes first. Credits expire 6 months after account creation on the free plan, 12 months after creation once upgraded.
- At the end, the **account is closed automatically** and access to resources and data is lost; AWS keeps content **90 days**, then deletes everything. Upgrading to the paid plan within 90 days restores access.
- The free plan excludes Savings Plans, Reserved Instances and some Marketplace offers, and upgrades automatically if the account joins AWS Organizations.
- For accounts created on or after 2025-07-15, t3.micro, t3.small, t4g.micro, t4g.small, c7i-flex.large and m7i-flex.large are Free Tier eligible, and gp3 is an eligible EBS type.
- Not documented: whether SES production access is restricted on the free plan.

## Decision drivers
- Total pilot cost covered by the credits.
- Good latency to Mexico; simple operations; portable containers.
- Mexico's LFPDPPP (no data localization requirement; disclosure of international storage and processors).

## Options considered
### Option A – AWS Mexico (Central) `mx-central-1` with ECS Fargate, ALB, RDS
- Pros: in-country data, managed services.
- Cons: about USD 87/month (ALB, two Fargate tasks, RDS, public IPv4); exhausts USD 200 in about 2.5 months.
### Option B – Vultr VPS in Dallas (USD 12/month, 2 GB) with Cloudflare R2
- Pros: about USD 13-15/month in total.
- Cons: no credits apply (all paid in cash); two providers; Vultr Mexico City and Hetzner (US) are similar alternatives with the same trade-off.
### Option C – AWS EC2 t4g.small + RDS db.t4g.micro
- Cons: about USD 34/month, about USD 204 over 6 months.
### Option D – AWS EC2 t4g.micro (1 GiB) with Docker Compose
- Pros: about USD 82 over 6 months.
- Cons: 1 GiB cannot hold the JVM, PostgreSQL, Caddy and image processing without heavy swapping. Not viable.
### Option E – AWS EC2 t4g.small (2 GiB) with Docker Compose
- Pros: cheapest viable AWS option; Graviton; no ALB, NAT Gateway or Fargate charges.
- Cons: single point of failure; self-managed OS and database; about USD 115-130 over 6 months.

## Decision
Recommended: **Option E in `us-east-1` (N. Virginia)**. EC2 prices are identical in `us-east-1`, `us-east-2` and `us-west-2` (t4g.small USD 0.0168/h); `us-east-1` is the reference-price region for the other services and has the widest availability. Latency from Mexico City is estimated at 50-70 ms (to be measured).
- **Compute**: one `t4g.small` (2 vCPU burstable, 2 GiB), Amazon Linux 2023 ARM64, CPU credits `standard` (no surplus-credit charges), IMDSv2, 2 GiB swap.
- **Network**: default VPC public subnet, one Elastic IP, security group with 80/443 only; administration through SSM Session Manager (no SSH port); no ALB or NAT Gateway.
- **Runtime**: Docker Compose with `caddy` (HTTPS via Let's Encrypt, HSTS), `api` (heap capped about 768 MB), `postgres` and the WAL-G job (ADR-0004); PostgreSQL publishes no host port.
- **Storage**: one encrypted gp3 volume of 20 GiB.
- **Secrets**: SSM Parameter Store standard `SecureString` parameters, read through the instance role.
- **Observability**: CloudWatch agent for Docker logs (30-day retention) and memory/disk metrics; alarms (status check, CPU credit balance, disk above 80%, memory above 90%, backup lag) notified by email through SNS; Actuator health endpoint; optional free external uptime monitor.
- **DNS**: Route 53 hosted zone.
- **Cost guardrails**: AWS Budget of USD 30/month (credits excluded) alerting at 50/80/100%; a 6-month credit budget of USD 100 alerting at 50/80/100% plus an alert at USD 160; CloudWatch billing alarm when charges not covered by credits exceed USD 5; Free Tier usage alerts on.
- **Infrastructure as code**: Terraform (AWS provider) plus cloud-init; Compose files and deploy/restore scripts in `vinilia-infra`; CI builds ARM64 images, pushes to GitHub Container Registry and deploys through SSM Run Command with health check and rollback.
- **Environments**: production on AWS; local Docker Compose for development; temporary staging from the same Terraform when needed.

### Account runbook
1. Create the account on the free plan; MFA on root; daily work with an IAM admin or IAM Identity Center user; do not join AWS Organizations.
2. Complete the onboarding activities (delete any resources they create).
3. Request SES production access in week 1 (ADR-0008).
4. **Upgrade to the paid plan before inviting pilot users, and at the latest by the end of month 5 or when 80% of the credit budget is used**; remaining credits keep applying.
5. Month 6: review scale-up triggers and the post-credit cost (about USD 20/month).

### Monthly cost (`us-east-1`, 730 h; AWS Price List API, retrieved 2026-12-07)
| Item | Unit price | Usage | USD / month |
|------|-----------|-------|-------------|
| EC2 t4g.small | 0.0168 / h | 730 h | 12.26 |
| EBS gp3 | 0.08 / GB-month | 20 GB | 1.60 |
| Public IPv4 | 0.005 / h | 730 h | 3.65 |
| S3 storage + requests | 0.023 / GB-month; 0.005 / 1,000 PUT; 0.0004 / 1,000 GET | about 5 GB | about 0.30 |
| SES | 0.0001 / recipient | about 3,000 emails | 0.30 |
| Data transfer out | first 100 GB / month free | below 10 GB | 0.00 |
| CloudWatch Logs | 0.50 / GB ingested; 0.03 / GB-month | about 1 GB | 0.53 |
| CloudWatch alarms and metrics | 0.10 / alarm; 0.30 / metric-month | about 8 + 6, partly in the free allowance | 0.00 - 2.60 |
| SSM Parameter Store (standard) | no charge | about 10 | 0.00 |
| Route 53 hosted zone | 0.50 / zone | 1 | 0.50 |
| **Total** | | | **about 19.1 - 21.7** |

**6 months: about USD 115-130**, above the guaranteed USD 100 and within USD 200, so the onboarding credits are needed. Domain registration and the Apple Developer fee are not included.

### No high availability and scale-up path
Pilot risk to accept: the single instance is a single point of failure (RTO 4 h, RPO per ADR-0004); pilot target 99.0% monthly availability. Triggers (any): the pilot opens to the public; more than 1,000 monthly active users; the 99.0% target missed; charging starts; sustained CPU credit depletion or memory pressure.
| Step | Change | About USD / month |
|------|--------|-------------------|
| 1 | Resize to t4g.medium (4 GiB) | 32 |
| 2 | PostgreSQL to RDS db.t4g.micro Single-AZ | 34 |
| 3 | ALB + two Fargate ARM tasks + RDS | 87 |

### Jurisdiction
Data is stored in the US. The LFPDPPP applies (users mainly in Mexico); the privacy notice must disclose storage and processing by AWS (and Sentry if chosen in ADR-0010). EU expansion requires GDPR compliance and an EU deployment.

## Consequences
- Positive: pilot paid by credits; one provider for compute, storage, email and monitoring; a path to managed AWS services.
- Negative: the automatic account closure requires the runbook; no high availability; tight memory on 2 GiB.
- Follow-up: measure latency from Mexico; rehearse rebuild and restore; privacy notice review.
