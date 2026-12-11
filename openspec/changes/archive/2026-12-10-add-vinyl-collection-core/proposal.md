# Proposal: Vinilia core (accounts, collection, record details and grading)

## Why
Vinyl record collectors need a simple place, on their phone, to record which records they own and what condition they are in. Today they usually do this in notebooks or loose sheets, with no common criteria for describing each record's condition, which makes it hard to know what they own, compare it or value it. Vinilia solves this by giving each person their own personal collection and letting them grade each record with the grading scale recognized by the collector market.

## What Changes
- **User accounts** (new capability `user-accounts`): create an account, sign in and sign out, recover access if the password is forgotten, view and change account details, and delete the account with a 15-day grace period to recover it.
- **Personal collection** (new capability `vinyl-collection`): add, view, search, filter, sort, edit and remove records in one's own collection. Each collection belongs to a single user and is private.
- **Record details** (new capability `vinyl-record-data`): defines the information that describes a vinyl record (artist, title, format, speed, number of discs, year, label, catalog number, genre, country, cover photo, notes, purchase price, date and place, estimated value...), stating which data is required and which is optional.
- **Condition grading** (new capability `condition-grading`): each record is graded separately on two aspects, the disc and the cover/sleeve, using the collector market's standard scale (Mint, Near Mint, Very Good Plus, Very Good, Good Plus, Good, Fair, Poor).

## Impact
- Affected capabilities: `user-accounts`, `vinyl-collection`, `vinyl-record-data`, `condition-grading` (all new).
- Stakeholders: vinyl collectors and enthusiasts (end users), product owner.
- The first version of the application's functional overview is created (`openspec/business/overview.md`).

## Out of scope (in this change)
- Sharing collections or making them public, following other users, or social features.
- Buying, selling, trading or a record marketplace.
- Automatic market prices or valuation from external sources (the user enters the purchase price and an estimated value by hand).
- Wishlists (records the user wants to get).
- Filling in record details automatically from external catalogs or barcodes.
- Importing or exporting the collection.

## Assumptions
- The grading scale used is the eight-level scale most widely used in the collector market, derived from the Goldmine scale (Goldmine originally defines six levels: M, NM, VG+, VG, G/G+ and P/F; the major collector marketplaces break it down into eight levels, which is the version adopted here).
- The disc and the cover are always graded separately, as is common practice.
- Grading the disc and the cover is required when registering a record; for the cover, the options "Generic sleeve" and "No cover" are also accepted.
- The collection is strictly private: only its owner can see it.
- Duplicate records are allowed in the collection (a collector may own several copies of the same record), but the user is warned.
- Creating an account only requires a display name, email and password; the email must be confirmed before the account can be used.

## Resolved questions
Answered by the product owner on 2026-12-10:
1. Sharing or public collections: no; the collection stays private for now.
2. Purchase price, purchase date and place, and an estimated value: yes, as optional data of each record (`vinyl-record-data`).
3. Search, filter and sort: search by artist or title; filter by genre, release year, format and disc and cover grades; sort by artist, title, release year or date added (`vinyl-collection`).
4. Photos: a single photo (the cover) per record.
5. Email confirmation: mandatory before using the collection.
6. Sign-up or sign-in with third-party accounts: no; email and password only.
7. History of grade changes: no; only the current grades are kept.
8. Genre: chosen from a fixed list of 15 genres.
9. Account deletion: 15-day grace period during which the user can recover the account and the collection.
