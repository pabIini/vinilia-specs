# technical/api-collection Specification

## Purpose

The `collection` module of `vinilia-api`: record data and validation, owner-scoped access, duplicate detection, create, list (with search, filters and sorting), detail, update and delete operations, and the grading scale and genre list references.

## Requirements

### Requirement: Record table ownership
The `collection` module SHALL own the table `collection.records`, keyed by UUID, with `account_id` (the owner's id, without a foreign key to the `accounts` schema, ADR-0002), plus `created_at`, `updated_at` and an integer `version` for optimistic concurrency. All enumerations and ranges MUST be enforced both by request validation and by database check constraints.

#### Scenario: Constraint bypass
- **WHEN** a row with `disc_count` = 25 is written directly to the database
- **THEN** the database rejects it

### Requirement: Optional record fields
A record SHALL accept the optional fields `releaseYear`, `label` (up to 200 characters), `catalogNumber` (up to 50), `country` (up to 100, free text), `genre` (one of the genre codes of the genre list reference; unknown codes are rejected with a validation error), `size` (`IN_12` | `IN_10` | `IN_7`) and `notes` (up to 1,000), plus the purchase and value fields. Lengths are counted in Unicode code points after NFC normalization; text is trimmed and blank optional text is stored as null.

#### Scenario: Blank optional text
- **WHEN** `label` is sent as three spaces
- **THEN** it is stored and returned as null

### Requirement: Purchase and value fields
A record SHALL accept the optional `purchasePrice` and `estimatedValue` (decimal amounts from 0 to 9,999,999.99 with at most 2 decimals), `currency` (ISO 4217 code, default `MXN`, applying to both amounts), `purchaseDate` (ISO date not later than the current date in UTC+14) and `purchasePlace` (up to 200 characters).

#### Scenario: Purchase data
- **WHEN** a record is created with `purchasePrice` = 450, `estimatedValue` = 900, `purchaseDate` = 2024-03-15, `purchasePlace` = "Tianguis del Chopo" and no currency
- **THEN** it is stored with `currency` = `MXN` and returned in the record detail

#### Scenario: Invalid purchase data
- **WHEN** `purchasePrice` is -50 or `purchaseDate` is in the future
- **THEN** the response is 400 with a validation error on that field and nothing is saved

### Requirement: Required record fields
A record SHALL have the required fields `artist` (1-200 characters), `title` (1-200), `format` (`LP` | `EP` | `SINGLE` | `OTHER`), `speed` (`RPM_33` | `RPM_45` | `RPM_78`), `discCount` (integer 1-20, default 1), `discGrade` (`M` | `NM` | `VG_PLUS` | `VG` | `G_PLUS` | `G` | `F` | `P`) and `coverGrade` (the disc values plus `GENERIC_SLEEVE` | `NO_COVER`).

#### Scenario: Required data only
- **WHEN** a record is created with artist, title, format, speed, disc count, disc grade and cover grade only
- **THEN** it is stored with all optional columns null

#### Scenario: Cover-only value used for the disc
- **WHEN** a request sets `discGrade` to `NO_COVER`
- **THEN** the response is 422 with `discGrade`/`INVALID_VALUE`

### Requirement: Owner-scoped access
Every query and command of the `collection` module SHALL be filtered by the account id from the access token. A record id that does not exist or belongs to another account MUST produce the same 404 response with code `RECORD_NOT_FOUND`, so the existence of other users' records is never revealed.

#### Scenario: Another user's record
- **GIVEN** record R belongs to Ana
- **WHEN** Luis requests `GET /v1/records/{R}`, `PUT` or `DELETE` on it
- **THEN** the response is 404 `RECORD_NOT_FOUND` and R is unchanged

### Requirement: Create record operation
The API SHALL expose `POST /v1/records` accepting the record fields, an optional `coverPhotoUploadId` and an optional `confirmDuplicate` flag (default false), and SHALL honor an optional `Idempotency-Key` header (kept 24 h) so retries never create two records. It responds 201 with the full record, or 422 listing every invalid field. The release year MUST be between 1948 and the current year in the earliest time zone (UTC+14).

#### Scenario: Record created
- **WHEN** artist "Pink Floyd", title "The Dark Side of the Moon", format `LP`, speed `RPM_33`, disc count 1, disc grade `VG_PLUS` and cover grade `VG` are sent
- **THEN** the response is 201 with the record, its `createdAt`, `updatedAt` and `version` 1

#### Scenario: Missing required field
- **WHEN** the artist is missing
- **THEN** the response is 422 with `artist`/`REQUIRED` and nothing is stored

#### Scenario: Out-of-range values
- **WHEN** `releaseYear` is 2030 (current year 2026) or 1930, or `discCount` is 0, or `notes` has 1,001 characters
- **THEN** the response is 422 with `OUT_OF_RANGE` or `TOO_LONG` for each offending field

#### Scenario: Retried request
- **WHEN** the same create request is sent twice with the same `Idempotency-Key`
- **THEN** only one record exists and both responses carry the same record

### Requirement: Duplicate matching rule
Two records of the same account SHALL be considered possible duplicates when their artist, title and catalog number are equal after normalization: trimmed, internal whitespace collapsed, case- and accent-insensitive, and for the catalog number also ignoring spaces and hyphens; two empty catalog numbers are equal. The check is backed by an index on the normalized key.

#### Scenario: Accent and case differences
- **GIVEN** the account has "Björk" / "Debut" without catalog number
- **WHEN** a record "bjork" / "DEBUT" without catalog number is created
- **THEN** it is a possible duplicate of the existing "Björk" / "Debut" without catalog number

### Requirement: Possible duplicate detection
On create, when `confirmDuplicate` is false, the API SHALL look for possible duplicates in the same account and, if any exist, respond 409 with code `POSSIBLE_DUPLICATE` and the matching records (id, artist, title, catalog number, disc and cover grades) without storing anything. Resending with `confirmDuplicate` = true SHALL store the record as an independent copy.

#### Scenario: Duplicate warned
- **GIVEN** the account has "The Beatles" / "Abbey Road" / "PCS 7088"
- **WHEN** it creates "the beatles" / "Abbey Road" / "PCS-7088" without `confirmDuplicate`
- **THEN** the response is 409 `POSSIBLE_DUPLICATE` listing the existing record and nothing is stored

#### Scenario: Duplicate confirmed
- **WHEN** the same request is resent with `confirmDuplicate` = true
- **THEN** the response is 201 and the collection holds two independent copies with their own grades

#### Scenario: Different catalog number
- **WHEN** the catalog number is "SO-383" instead of "PCS 7088"
- **THEN** no duplicate warning is returned

### Requirement: List collection operation
The API SHALL expose `GET /v1/records?cursor=&limit=` returning `items` (id, artist, title, format, disc grade, cover grade and, if present, a cover thumbnail URL), `totalCount` (all records of the account), `matchingCount` and `nextCursor`. By default items are sorted by artist, then title, using a language-neutral ICU collation that ignores case, then by creation time and id as tie-breakers. Pagination is cursor based (keyset); `limit` defaults to 50 and is at most 100.

#### Scenario: Sorted list with total
- **GIVEN** records by "Queen", "ABBA" and "miles davis"
- **WHEN** the list is requested
- **THEN** the items come in the order "ABBA", "miles davis", "Queen" and `totalCount` and `matchingCount` are 3

#### Scenario: Pagination
- **GIVEN** 120 records
- **WHEN** pages of 50 are requested following `nextCursor`
- **THEN** three pages are returned with 50, 50 and 20 items, no record repeated or skipped, and `nextCursor` is null on the last page

#### Scenario: Record without photo
- **WHEN** a record has no cover photo
- **THEN** its item has `coverPhoto` = null and the app shows the generic image

### Requirement: Collection search
The list operation SHALL accept an optional `q` (2 to 100 characters) matching records whose artist or title contains it, ignoring case and accents, backed by `unaccent` and a `pg_trgm` GIN index; `matchingCount` counts the records matching the search and filters. Invalid values return 400 with a validation error.

#### Scenario: Search
- **GIVEN** "Abbey Road" by "The Beatles" and "Kind of Blue" by "Miles Davis"
- **WHEN** `q=beatles` is requested
- **THEN** only "Abbey Road" is returned with `matchingCount` = 1 and `totalCount` = 2

### Requirement: Collection filters and sorting
The list operation SHALL accept the optional filters `genre`, `format`, `discGrade` and `coverGrade` (comma-separated code lists) and `yearFrom` / `yearTo` (inclusive), combined with AND and with `q`, and the sort `sort` (`artist` default, `title`, `releaseYear`, `createdAt`) with `order` (`asc` default, `desc`). Records without a year never match a year filter and sort last; keyset pagination applies to every sort.

#### Scenario: Combined filters
- **WHEN** `genre=JAZZ&yearFrom=1955&yearTo=1965&discGrade=M,NM,VG_PLUS` is requested
- **THEN** only jazz records released from 1955 to 1965 with those disc grades are returned

#### Scenario: Sort by date added
- **WHEN** `sort=createdAt&order=desc` is requested
- **THEN** the most recently created record comes first

### Requirement: Record detail operation
The API SHALL expose `GET /v1/records/{id}` returning every stored field, `createdAt`, `updatedAt`, `version` (also as an `ETag` header) and, if present, the cover photo `thumbUrl`, `displayUrl` and their expiry time.

#### Scenario: Detail with optional data
- **WHEN** a record with year 1969, label "Apple", catalog number "PCS 7088" and country "United Kingdom" is requested
- **THEN** all those values are returned together with the grades and both dates

### Requirement: Update record operation
The API SHALL expose `PUT /v1/records/{id}` with header `If-Match: <version>`, replacing all editable fields with the same validation as create (no duplicate check), plus `coverPhotoAction` (`KEEP` default, `SET` with `coverPhotoUploadId`, or `REMOVE`). On success `version` is incremented and `updated_at` set to the current time. A stale version SHALL be rejected with 412 `VERSION_CONFLICT`; an invalid request leaves the stored record unchanged.

#### Scenario: Grade change
- **GIVEN** a record with disc grade `NM` and version 3
- **WHEN** it is updated with disc grade `VG_PLUS` and `If-Match: 3`
- **THEN** the response is 200 with version 4 and a later `updatedAt`

#### Scenario: Title cleared
- **WHEN** an update sends an empty title
- **THEN** the response is 422 `title`/`REQUIRED` and the stored title is unchanged

#### Scenario: Concurrent edit
- **WHEN** an update is sent with `If-Match: 3` but the record is at version 4
- **THEN** the response is 412 `VERSION_CONFLICT` and the record is unchanged

### Requirement: Delete record operation
The API SHALL expose `DELETE /v1/records/{id}`, which permanently deletes the record, publishes a `RecordDeleted` event in the same transaction (the `media` module then deletes its photos) and responds 204. Deletion is not recoverable.

#### Scenario: Account deleted
- **WHEN** an `AccountDeleted` event is handled
- **THEN** every record of that account is deleted and the handler is idempotent if the event is delivered twice

#### Scenario: Record removed
- **GIVEN** an account with 50 records
- **WHEN** one is deleted
- **THEN** the response is 204, `totalCount` becomes 49 and requesting it returns 404

### Requirement: Grading scale reference
The API SHALL expose the public, cacheable `GET /v1/reference/grading-scale` returning the ordered levels (code, abbreviation, name, disc and cover descriptions, rank), the cover-only options (`GENERIC_SLEEVE`, `NO_COVER`) with descriptions, and the conservative grading recommendation, as defined in the `condition-grading` business spec, with `Cache-Control` and `ETag` headers. The app also ships a bundled copy for use without network.

#### Scenario: Ordered scale
- **WHEN** the grading scale is requested
- **THEN** eight levels are returned ordered M, NM, VG+, VG, G+, G, F, P with ranks 1 to 8
- **AND** the cover-only options are flagged as not applicable to the disc

### Requirement: Genre list reference
The API SHALL expose the public, cacheable `GET /v1/reference/genres` returning the fixed, ordered list of 15 genres (code and English name; the app localizes the names) with `Cache-Control` and `ETag` headers. The list is reference data in the `collection` schema; new genres are added by migration. The app ships a bundled copy for use without network.

#### Scenario: Genre list
- **WHEN** the genre list is requested
- **THEN** these genres are returned in this order: `BLUES` (Blues), `BRASS_MILITARY` (Brass & Military), `CHILDRENS` (Children's), `CLASSICAL` (Classical), `ELECTRONIC` (Electronic), `FOLK_WORLD_COUNTRY` (Folk, World & Country), `FUNK_SOUL` (Funk / Soul), `HIP_HOP` (Hip Hop), `JAZZ` (Jazz), `LATIN` (Latin), `NON_MUSIC` (Non-Music), `POP` (Pop), `REGGAE` (Reggae), `ROCK` (Rock), `STAGE_SCREEN` (Stage & Screen)

#### Scenario: Unknown genre
- **WHEN** a record is created with `genre` set to `POLKA`
- **THEN** the response is 400 with a validation error on `genre` and nothing is saved
