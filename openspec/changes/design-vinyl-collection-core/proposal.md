# Proposal: Technical design of Vinilia core (accounts, collection, record details, grading)

## Why
The business change `add-vinyl-collection-core` defines Vinilia's first release: user accounts, a private personal collection, record details and condition grading of disc and cover. This change defines how it is built: the services, their interfaces, data ownership, non-functional requirements and the technology choices (ADRs), so that development stories can be generated once it is approved.

## What Changes
- New technical capability `mobile-app`: the native iPhone app (`vinilia-ios`, Swift + SwiftUI); Android is deferred.
- New technical capability `api-platform`: cross-cutting rules of the backend (`vinilia-api`): REST contract, errors, authentication of requests, security, observability, performance, availability, outbox and testing.
- New technical capability `api-accounts`: sign-up, email confirmation, sign-in with lockout, sessions, password recovery, account details and deletion.
- New technical capability `api-collection`: records, owner-scoped access, duplicate detection, list/detail/update/delete and the grading scale reference.
- New technical capability `api-media`: cover photo upload, processing, private delivery and erasure.
- ADRs 0001-0014 in `openspec/technical/adrs/`: 0001, 0002, 0003, 0009, 0013 and 0014 accepted; 0004, 0007, 0011 and 0012 superseded (by 0012, 0011, 0013 and 0014); 0005, 0006, 0008 and 0010 proposed.
- Diagrams in `openspec/technical/diagrams/`.
- Services registered in `openspec/technical/services.md`.

## Dependencies
- Depends on the business change `add-vinyl-collection-core`, still under review. This change must be archived **after** it, and revised if the business review changes any requirement.

## Traceability
Every business requirement of `add-vinyl-collection-core` is covered; the full matrix is in `design.md`. Uncovered business requirements: **none**.

## Impact
- New repositories (to be created with `scaffold-repo` when the first story needs them): `vinilia-ios`, `vinilia-api`, `vinilia-infra` (and later `vinilia-android`).
- No existing systems are affected.

## Out of scope
- Development stories (generated only after approval of this change and its ADRs).
- Business open questions of `add-vinyl-collection-core` (sharing, price/value, search and filters, multiple photos, third-party sign-in, grade history, genre list, deletion grace period); `design.md` explains how the design absorbs them.
