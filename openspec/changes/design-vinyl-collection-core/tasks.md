# Tasks

## 1. Review and approval
- [ ] 1.1 Review and approve or reject ADR-0001 to ADR-0008
- [ ] 1.2 Review the technical specs (`mobile-app`, `api-platform`, `api-accounts`, `api-collection`, `api-media`)
- [ ] 1.3 Confirm the assumptions listed in `design.md` (with business where marked)
- [ ] 1.4 Resolve the open technical questions in `design.md`

## 2. Validation
- [ ] 2.1 Validate the change with `npx openspec validate --all --strict`
- [ ] 2.2 Re-check traceability once the business change `add-vinyl-collection-core` is approved

## 3. Closing
- [ ] 3.1 Mark approved ADRs as `Accepted`
- [ ] 3.2 Archive `add-vinyl-collection-core` first, then this change, and complete the purpose section of each new technical spec
- [ ] 3.3 Generate development stories per service (`generate-stories`)
