# Services registry

| Service | Responsibility | Repository | Status |
|---------|----------------|------------|--------|
| vinilia-mobile | iOS and Android app (React Native + Expo): account screens, collection list/detail, record form, cover photo capture and upload. Specs: `mobile-app`. ADR-0001 | `vinilia-mobile` (to be created) | Planned (design proposed) |
| vinilia-api | Backend modular monolith (TypeScript/NestJS, REST `/v1`): modules `accounts`, `collection`, `media` and the outbox worker; owns the PostgreSQL database and the photo bucket. Specs: `api-platform`, `api-accounts`, `api-collection`, `api-media`. ADR-0002 to ADR-0006, ADR-0008 | `vinilia-api` (to be created) | Planned (design proposed) |
| vinilia-infra | Infrastructure as code (Terraform) for AWS: network, ECS, RDS, S3, SES, secrets, monitoring, per environment. ADR-0007 | `vinilia-infra` (to be created) | Planned (design proposed) |
