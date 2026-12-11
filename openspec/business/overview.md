# Vinilia – Functional Overview

> Keep this document up to date. It is updated with every change to the business specifications.

## Purpose
Vinilia is a mobile application for vinyl record collectors and enthusiasts. Each person creates an account and records their personal vinyl collection in it: which records they own (artist, title, format, label, year...) and what condition each one is in. Condition is graded separately for the disc and for the cover, using the grading scale used by the collector market, so the user always knows what they own and in what condition.

## Actors
- **Visitor**: a person without an account; can sign up or recover access to an existing account.
- **Collector (registered user)**: manages their account and their personal, private vinyl collection.

## Capabilities

### User accounts
Sign-up with display name, email and password (minimum 8 characters); mandatory email confirmation; sign-in and sign-out; temporary lockout after 5 failed attempts; password recovery by email; changing name, email and password; account deletion, which also deletes the whole collection after a 15-day grace period in which the user can recover it.
Specification: `openspec/changes/add-vinyl-collection-core/specs/business/user-accounts/spec.md` (under review).

### Personal collection
Each user has a single, private collection. They can add records, view the list (sorted by artist and title by default, with the total number of records), search it by artist or title, filter it by genre, year, format and grades, sort it by artist, title, year or date added, view each record's details, edit it and remove it after confirming. Several copies of the same record are allowed, but the user is warned when one looks like a duplicate.
Specification: `openspec/changes/add-vinyl-collection-core/specs/business/vinyl-collection/spec.md` (under review).

### Record details
Required data: artist, title, format (LP, EP, Single or Other), speed (33⅓, 45 or 78 RPM), number of discs (1 to 20) and the disc and cover grades.
Optional data: release year (between 1948 and the current year), label, catalog number, country, genre (chosen from a fixed list of 15 genres), size (12, 10 or 7 inches), a single cover photo, notes (up to 1,000 characters), and purchase price, date and place and an estimated value (in Mexican pesos by default).
Specification: `openspec/changes/add-vinyl-collection-core/specs/business/vinyl-record-data/spec.md` (under review).

### Condition grading
The disc and the cover are graded separately using the standard collector-market scale (derived from the Goldmine scale), from best to worst:

| Grade | Name | In short |
|-------|------|----------|
| M | Mint | New, unplayed; usually still sealed |
| NM / M- | Near Mint | Almost perfect, barely played |
| VG+ | Very Good Plus | Light signs of use, sounds very good |
| VG | Very Good | Visible wear and some audible noise |
| G+ | Good Plus | Heavily used, constant noise, no skips |
| G | Good | Heavy wear, listening clearly affected |
| F | Fair | Badly worn, may skip |
| P | Poor | Practically unusable |

The cover can also be graded "Generic sleeve" or "No cover". For multi-disc releases, the worst disc is graded. When in doubt, choosing the lower grade is recommended.
Specification: `openspec/changes/add-vinyl-collection-core/specs/business/condition-grading/spec.md` (under review).

## Key business rules
- Only the owner can view and modify their collection.
- Every record must have artist, title, format, speed, number of discs, and the disc and cover grades.
- The disc and the cover are always graded separately.
- Removing a record requires confirmation and cannot be undone.
- Deleting the account requires confirmation and takes effect after 15 days; until then the user can recover the account and the collection.
- The email address must be confirmed before the collection can be used.

## Out of scope
- Sharing or publishing collections, and any social features (the collection is private).
- Buying, selling or trading records.
- Automatic market prices or valuation from external sources.
- Signing in with third-party accounts.
- History of grade changes.
- More than one photo per record.
- Wishlists.
- Filling in record details automatically from external catalogs or barcodes.
- Importing or exporting the collection.

## Change history
| Date | Change | Summary |
|------|--------|---------|
| 2026-12-03 | add-vinyl-collection-core | First definition: user accounts, personal collection, record details and condition grading of disc and cover |
| 2026-12-10 | add-vinyl-collection-core | Genre is chosen from a fixed list of 15 genres instead of free text |
| 2026-12-10 | add-vinyl-collection-core | Open questions resolved: purchase and value data, search/filter/sort, 15-day grace period for account deletion; collection stays private, one photo, no third-party sign-in, no grade history |
