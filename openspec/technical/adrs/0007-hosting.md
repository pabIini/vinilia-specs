# ADR-0007: Hosting platform

- **Status**: Proposed
- **Date**: 2026-12-04

## Context
`vinilia-api` (HTTP API and outbox worker, ADR-0002/0003), a PostgreSQL database (ADR-0004), private object storage (ADR-0006) and transactional email (ADR-0008) must be hosted. The app stores personal data (name, email) of users who are assumed to be mainly in the European Union, so EU data residency and GDPR obligations apply (assumption).

## Decision drivers
- Managed services for database, storage, email, secrets and logs to minimize operations.
- EU data residency.
- Containers for portability (no proprietary runtime lock-in for the application code).
- Reasonable cost at low traffic, with a path to scale.
- Infrastructure as code and separate environments (dev, staging, production).

## Options considered
### Option A – AWS: ECS on Fargate (containers) + RDS for PostgreSQL + S3 + SES + Secrets Manager + CloudWatch, in an EU region
- Pros: every needed building block is managed and in one account (including email with SES and presigned S3 URLs); mature IAM; point-in-time recovery for RDS; Terraform support is first class.
- Cons: more configuration than a PaaS (VPC, load balancer, IAM); baseline cost of load balancer and database even at zero traffic; AWS lock-in for storage/email (application code stays container-based).
### Option B – Google Cloud: Cloud Run + Cloud SQL + Cloud Storage (+ third-party email)
- Pros: simplest container runtime (scale to zero); managed PostgreSQL and storage with signed URLs.
- Cons: no first-party transactional email service, so an extra vendor; outbox worker needs Cloud Run jobs or an always-on instance.
### Option C – PaaS (Render, Fly.io, Railway) + managed PostgreSQL + S3-compatible storage (e.g. Cloudflare R2) + email vendor
- Pros: very little setup; low cost at small scale.
- Cons: several vendors to contract and secure; fewer controls for networking, backups and compliance; EU residency must be checked per vendor.

## Decision
Recommended: **Option A – AWS in an EU region**: `vinilia-api` container image deployed to ECS Fargate (API service with at least 2 tasks in production across availability zones, and 1 worker task), behind an Application Load Balancer with TLS; RDS for PostgreSQL with automated backups and point-in-time recovery (Multi-AZ in production once the availability target requires it); S3 private bucket; SES for email; Secrets Manager for secrets and JWT signing keys; CloudWatch for logs and metrics. All infrastructure is defined with Terraform in a `vinilia-infra` repository and deployed by CI to dev, staging and production accounts or environments.

## Consequences
- Positive: one provider for all managed pieces; strong security controls; EU residency.
- Negative: higher setup effort and a fixed monthly baseline; requires basic AWS skills.
- Follow-up: choose the exact region; define budgets and alarms; decide Multi-AZ for RDS against the availability target in the platform spec.
