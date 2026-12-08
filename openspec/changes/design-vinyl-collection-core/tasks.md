# Tasks

## 1. Review and approval
- [x] 1.1 Accept ADR-0001 (iOS native, minimum iOS 26), ADR-0002 (single Spring Boot service), ADR-0003 (Java + Spring Boot), ADR-0004 (PostgreSQL, later superseded by ADR-0012), ADR-0007 (AWS `mx-central-1`, later superseded by ADR-0011), ADR-0009 (Spring Data JPA + Flyway), ADR-0011 (Vultr single-server hosting) and ADR-0012 (self-managed PostgreSQL with R2 backups)
- [ ] 1.1b Decide on ADR-0005, ADR-0006, ADR-0008 and ADR-0010
- [ ] 1.2 Review the technical specs (`mobile-app`, `api-platform`, `api-accounts`, `api-collection`, `api-media`)
- [ ] 1.3 Confirm the assumptions listed in `design.md` (with business where marked)
- [ ] 1.4 Resolve the open technical questions in `design.md`

## 2. Validation
- [ ] 2.1 Validate the change with `npx openspec validate --all --strict`
- [ ] 2.2 Re-check traceability once the business change `add-vinyl-collection-core` is approved

## 3. Closing
- [ ] 3.1 Mark the remaining approved ADRs as `Accepted`
- [ ] 3.2 Archive `add-vinyl-collection-core` first, then this change, and complete the purpose section of each new technical spec
- [ ] 3.3 Generate development stories per service (`generate-stories`)
