# Services registry

| Service | Responsibility | Repository | Status |
|---------|----------------|------------|--------|
| vinilia-ios | Native iPhone app (Swift + SwiftUI, Xcode, iOS 26+): account screens, collection list/detail, record form, cover photo capture and upload. Specs: `mobile-app`. ADR-0001 | `vinilia-ios` (to be created) | Planned (ADR-0001 accepted) |
| vinilia-api | Single Spring Boot service, modular monolith (Java 25 + Spring Boot 4.2, REST `/v1`): modules `accounts`, `collection`, `media` (each built to be extracted into its own Spring Boot service later) and the event publication registry/outbox; owns the PostgreSQL database and the photo bucket; runs as the `api` container on the pilot EC2 instance (ADR-0013). Specs: `api-platform`, `api-accounts`, `api-collection`, `api-media`. ADR-0002 to ADR-0006, ADR-0008 to ADR-0010 | `vinilia-api` (to be created) | Planned (ADR-0002, ADR-0003, ADR-0009, ADR-0014 accepted) |
| vinilia-infra | Terraform (AWS provider) for the EC2 t4g.small instance, Elastic IP, security group, IAM role, S3 buckets, SES identity, Route 53 zone, Parameter Store, CloudWatch alarms and AWS Budgets in `us-east-1`; cloud-init and Docker Compose (Caddy, api, PostgreSQL, WAL-G backups); deployment, restore and account-plan runbooks. ADR-0013, ADR-0014 | `vinilia-infra` (to be created) | Planned (ADR-0013, ADR-0014 accepted) |
| vinilia-android | Native Android app consuming the same `/v1` API | `vinilia-android` (future) | Deferred to a later phase |
