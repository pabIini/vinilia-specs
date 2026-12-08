# ADR-0013: Pilot hosting on one EC2 Graviton instance within the AWS Free Tier credits

- **Status**: Accepted
- **Date**: 2026-12-07
- **Supersedes**: ADR-0011 (single Vultr server in Dallas)

## Context
ADR-0011 moved the pilot to one Vultr server to minimize cost. The user then decided to go back to AWS and **run the 6-month pilot on the AWS Free Tier credits of a new account**: USD 100 in credits at sign-up plus up to USD 100 more for completing onboarding activities, with the free account plan lasting 6 months or until the credits are used. Goal: **at most USD 200 of credits over 6 months, ideally within the guaranteed USD 100**, in the cheapest US region, with the cheapest AWS services.

Unchanged context: `vinilia-api` is one Spring Boot service with the event publication registry processed in-process (ADR-0002, ADR-0003); PostgreSQL with Spring Data JPA + Flyway (ADR-0009); photos with presigned direct upload, processed versions only (ADR-0006); users mainly in Mexico and Latin America; Europe later.

## AWS Free Tier rules (verified 2026-12-07)
Sources: AWS Billing User Guide, "Choosing a plan" (https://docs.aws.amazon.com/awsaccountbilling/latest/aboutv2/free-tier-plans.html); AWS Free Tier FAQs (https://aws.amazon.com/free/free-tier-faqs/); Amazon EC2 User Guide, "Track your Free Tier usage for Amazon EC2" (https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-free-tier-usage.html).
- New accounts receive USD 100 in credits at sign-up and can earn up to USD 100 more by completing activities (the "Explore AWS" widget on Console Home), regardless of plan.
- The **free account plan ends after 6 months or when the credits are fully used, whichever comes first**. Free Tier credits expire 6 months after account creation on the free plan (12 months after account creation once upgraded to a paid plan).
- **When the free plan ends, the account is closed (suspended) automatically** and access to resources and data is lost; **AWS keeps the content for 90 days** and then permanently deletes the account and its resources. Upgrading to the paid plan within those 90 days restores access; remaining credits then apply to future bills.
- The free plan excludes services and features that could deplete the credits at once (for example Savings Plans, Reserved Instances and certain AWS Marketplace offers) and is not eligible for other promotional credits. It upgrades automatically to paid if the account joins AWS Organizations (among other cases).
- For accounts created on or after 2025-07-15, Free Tier eligible EC2 instance types are t3.micro, t3.small, t4g.micro, t4g.small, c7i-flex.large and m7i-flex.large, and gp3 is an eligible EBS volume type; usage is paid from the credits.
- Not confirmed in official documentation: whether every service we use (notably SES production access) is fully available on the free plan. See risks.

## Region
EC2 on-demand Linux prices are identical in US East (N. Virginia), US East (Ohio) and US West (Oregon): t4g.micro USD 0.0084/h, t4g.small USD 0.0168/h, t4g.medium USD 0.0336/h (AWS public pricing data behind the EC2 On-Demand pricing page, retrieved 2026-12-07). Chosen: **US East (N. Virginia), `us-east-1`**: the reference-price region for every other service used (S3, SES, CloudWatch, Parameter Store), with the widest service and feature availability. Latency from Mexico City to the US East regions is commonly in the 50-70 ms range and higher to Oregon (third-party estimates, not verified); the first infrastructure story measures it. Known trade-off: `us-east-1` has had more large-scale incidents than other regions; acceptable for a pilot without high availability.

## Options considered
### Option A – One EC2 t4g.small (2 GB) running Docker Compose (chosen)
- Pros: lowest AWS cost that fits a JVM and PostgreSQL together; Graviton (ARM64) is the cheapest per hour; no ALB, NAT Gateway or Fargate charges.
- Cons: single point of failure; self-managed OS and PostgreSQL; total about USD 120 for 6 months, above the guaranteed USD 100.
### Option B – One EC2 t4g.micro (1 GB) running Docker Compose
- Pros: about USD 6/month cheaper; 6-month total about USD 82, within the guaranteed USD 100.
- Cons: 1 GB cannot reasonably hold the JVM (Spring Boot needs roughly 300-500 MB of heap plus metaspace and native memory), PostgreSQL, Caddy and image processing; it would depend on heavy swapping, with timeouts and out-of-memory failures. Not viable.
### Option C – EC2 t4g.small for the API + RDS db.t4g.micro for PostgreSQL
- Pros: managed backups and patching for the database.
- Cons: about USD 34/month, about USD 204 for 6 months: the full USD 200 and more.
### Option D – ECS Fargate (2 tasks) + ALB + RDS db.t4g.micro
- Pros: high availability for the API, managed database.
- Cons: about USD 87/month, about USD 520 for 6 months; exceeds the credits within about 2.5 months.

## Decision
**Option A**, decided by the user on 2026-12-07:
- **Compute**: one `t4g.small` instance (2 vCPU burstable, 2 GiB) in `us-east-1`, Amazon Linux 2023 ARM64, **CPU credit specification `standard`** (not `unlimited`, which would bill surplus CPU credits), IMDSv2 only, a 2 GiB swap file.
- **Network**: default VPC public subnet; no ALB, no NAT Gateway; one Elastic IP (public IPv4 billed at USD 0.005/h); security group allowing only 80/443 inbound; **no SSH port**: administration through AWS Systems Manager Session Manager.
- **Runtime**: Docker Compose with `caddy` (HTTPS via Let's Encrypt, HSTS), `api` (Spring Boot, JVM heap capped about 768 MB, event processing in-process), `postgres` and the WAL-G backup job (ADR-0014). PostgreSQL publishes no host port.
- **Storage**: one gp3 EBS volume of 20 GiB (3,000 IOPS / 125 MB/s baseline included), encrypted with the AWS-managed key.
- **Photos**: private S3 bucket (ADR-0006). **No CloudFront** for the pilot: expected egress is a few GB per month, far below the 100 GB per month of regional data transfer out that AWS does not charge ("beyond the global free tier" in the data transfer price list), so CloudFront would add signed-URL complexity without saving money. Trigger to add it: data transfer out above 80 GB per month.
- **Email**: Amazon SES in `us-east-1` (ADR-0008, Proposed).
- **Secrets**: SSM Parameter Store **standard** parameters (`SecureString` with the AWS-managed KMS key; standard parameters have no storage charge, only advanced parameters cost USD 0.05 per month each), read at container start through the instance role.
- **Logs and metrics**: EC2 basic monitoring; the CloudWatch agent ships the Docker JSON logs (30-day retention) and memory/disk metrics; Spring Boot Actuator health endpoint; CloudWatch alarms on instance status check, CPU credit balance, disk above 80% and memory above 90%, notified by email through SNS; a free external uptime monitor polls the public health endpoint every minute (Route 53 health checks and CloudWatch Synthetics are not used, to avoid their charges).
- **DNS**: a Route 53 public hosted zone (USD 0.50/month) for the product domain.
- **Cost guardrails**: an AWS Budget of USD 30 per month (actual cost, credits excluded) with alerts at 50%, 80% and 100%; a second budget of USD 100 over the 6-month period tracking credit consumption with alerts at 50%, 80% and 100%, and a stretch alert at USD 160 (80% of USD 200); a CloudWatch billing alarm on `EstimatedCharges` above USD 5 to catch any charge not covered by credits; Free Tier usage alerts enabled in Billing preferences.
- **Infrastructure as code**: Terraform (AWS provider) for the instance, Elastic IP, security group, IAM role, S3 buckets with lifecycle rules, SES identity, Route 53 zone, Parameter Store entries (values set out of band), alarms and budgets; cloud-init installs Docker and the CloudWatch agent; Compose files and deploy/restore scripts in `vinilia-infra`. CI builds ARM64 images, pushes them to GitHub Container Registry and deploys through SSM Run Command (`docker compose pull && up -d`) with health check and rollback.
- **Environments**: production only in AWS; local Docker Compose for development; a temporary staging instance from the same Terraform when needed.

### Account plan runbook (mandatory)
1. Create the AWS account on the free plan; enable MFA on the root user and use IAM Identity Center or an IAM admin user for daily work. Do **not** join AWS Organizations (that upgrades the plan automatically).
2. Complete the onboarding activities in "Explore AWS" to earn the additional credits, deleting any resource an activity creates right away.
3. Request SES production access in week 1.
4. **Upgrade the account to the paid plan before inviting pilot users, and in any case no later than the end of month 5 or when the credit budget reaches 80%**, whichever comes first. After upgrading, remaining credits keep applying (until 12 months after account creation) and charges beyond credits are billed, so the budgets above remain the guardrail.
5. Month 6: review the scale-up triggers and the post-credit monthly cost (about USD 20).

### Replacements for pieces named in accepted ADRs
| Accepted ADR reference | Replacement in this ADR |
|------------------------|-------------------------|
| ADR-0011: Vultr server in Dallas | EC2 t4g.small in `us-east-1` |
| ADR-0011: Cloudflare R2 | Amazon S3 |
| ADR-0011: server-side secret files | SSM Parameter Store standard parameters |
| ADR-0011: Docker log rotation only | CloudWatch agent with 30-day retention |
| ADR-0011: Terraform with Vultr + Cloudflare providers | Terraform with the AWS provider |
| ADR-0003: AWS SDK for Java v2 for S3 and SES | Unchanged (native S3 and SES endpoints) |
| ADR-0002: path routing for a future split | Caddy path routing; ALB once scaled up |

### No high availability (accepted risk) and scale-up triggers
Same accepted risk and 99.0% monthly pilot target as ADR-0011: a single instance is a single point of failure (recovery time objective 4 hours, recovery point objective per ADR-0014). Triggers (any): the pilot opens to the general public; more than 1,000 monthly active users; the 99.0% target is missed in a month; the product starts charging users; sustained CPU credit depletion or memory pressure. Scale-up steps and monthly cost in `us-east-1`:
| Step | Change | Approx. USD / month |
|------|--------|---------------------|
| 0 | This ADR (t4g.small, everything on one instance) | about 20 |
| 1 | Resize to t4g.medium (4 GiB) | about 32 |
| 2 | Move PostgreSQL to RDS db.t4g.micro Single-AZ (USD 0.016/h) + about 20 GB storage | about 34 with step 0 instance |
| 3 | ALB (USD 0.0225/h + about 1 LCU at USD 0.008/h) + 2 Fargate ARM tasks (0.5 vCPU / 2 GB at USD 0.03238 per vCPU-h and USD 0.00356 per GB-h) + RDS + public IPv4 addresses | about 87 |
Adopting step 2 from the start would consume about USD 204 in 6 months (all the credits); step 3 would exhaust USD 200 in about 2.5 months.

### Jurisdiction
Personal data is stored in the United States (`us-east-1`). Mexico's LFPDPPP still applies (users mainly in Mexico) and does not require data localization, but the privacy notice must disclose international storage and processing by AWS (and Sentry if ADR-0010 is accepted). EU expansion will require GDPR compliance and an EU deployment.

## Monthly cost estimate (`us-east-1`, 730 hours)
Prices from the AWS Price List API (offer files published 2026-11-04 to 2026-12-04, retrieved 2026-12-07) and the EC2/EBS pricing data behind the AWS pricing pages.

| Item | Unit price | Assumed usage | USD / month |
|------|-----------|---------------|-------------|
| EC2 t4g.small (Linux) | 0.0168 / h | 730 h | 12.26 |
| EBS gp3 | 0.08 / GB-month | 20 GB | 1.60 |
| Public IPv4 (Elastic IP, in use) | 0.005 / h | 730 h | 3.65 |
| S3 Standard storage | 0.023 / GB-month | about 5 GB (photos + backups) | 0.12 |
| S3 requests | PUT/LIST 0.005 / 1,000; GET 0.0004 / 1,000 | about 20,000 PUT + 200,000 GET | 0.18 |
| SES outbound | 0.0001 / recipient (USD 0.10 / 1,000) | about 3,000 emails | 0.30 |
| Data transfer out to the Internet | first 100 GB / month free, then 0.09 / GB | below 10 GB | 0.00 |
| CloudWatch Logs | ingestion 0.50 / GB, storage 0.03 / GB-month | about 1 GB | 0.53 |
| CloudWatch alarms and custom metrics | 0.10 / standard alarm; 0.30 / metric-month | about 8 alarms + 6 metrics, partly in the CloudWatch free allowance | 0.00 - 2.60 |
| SSM Parameter Store standard parameters | no storage charge | about 10 parameters | 0.00 |
| Route 53 hosted zone | 0.50 / zone | 1 zone (queries negligible) | 0.50 |
| AWS Budgets | free for the budgets used (to confirm in console) | 2 budgets | 0.00 |
| **Total** | | | **about 19.1 - 21.7** |

**6-month total: about USD 115-130 of credits.** This is **above the guaranteed USD 100 by about USD 15-30** and well within USD 200, so the onboarding activities (at least USD 40 of extra credits) must be completed. A t4g.micro would fit in USD 100 but is not viable (Option B). The domain registration (about USD 10-15 per year, outside credits if registered elsewhere) and the Apple Developer Program fee are not included.

## Consequences
- Positive: pilot hosting paid by credits; one AWS account for compute, storage, email and monitoring; native S3 and SES; path to managed services inside AWS.
- Negative: the free plan's automatic account closure is a hard risk that requires the upgrade runbook; no high availability; self-managed PostgreSQL; memory on 2 GiB is tight.
- Follow-up: measure latency from Mexico; complete the onboarding activities; rehearse rebuild and restore; privacy notice review for the LFPDPPP.
