# technical/api-media Specification

## Purpose

The `media` module of `vinilia-api`: cover photo upload slots, validation and processing into private derivatives, private delivery through presigned URLs, and erasure of photos when records or accounts are deleted.

## Requirements

### Requirement: Object storage layout
Photo objects SHALL live in a private Amazon S3 bucket in `us-east-1` with Block Public Access and SSE-S3 encryption (ADR-0006, ADR-0007): pending uploads under `uploads/{accountId}/{uploadId}` and derivatives under `users/{accountId}/photos/{photoId}/thumb.jpg` and `display.jpg`. The per-photo key layout MUST allow several photos per record to be added later without migrating existing objects.

#### Scenario: Per-account prefix
- **WHEN** the objects under `users/{accountId}/` are listed
- **THEN** all derivatives of that account's photos, and only those, are returned

### Requirement: Photo data ownership
The `media` module SHALL own `media.photo_uploads` (account, object key, content type, status `PENDING` | `CONSUMED`, expiry) and `media.photos` (account, record id without a cross-schema foreign key, kind `COVER`, derivative keys, dimensions), with at most one `COVER` photo per record enforced by a partial unique index.

#### Scenario: Second cover photo prevented
- **WHEN** a second `COVER` photo would be stored for the same record
- **THEN** the database rejects it and the previous cover must be replaced instead

### Requirement: Upload slot operation
The API SHALL expose `POST /v1/photo-uploads` accepting `contentType` (`image/jpeg` or `image/png`; the iOS app converts HEIC to JPEG) and `contentLength` (at most 10 MB), and returning 201 with `uploadId`, a presigned `PUT` URL with the required headers, and `expiresAt` (15 minutes). The presigned URL MUST bind the content type and length. Each account may hold at most 20 pending uploads.

#### Scenario: Slot issued
- **WHEN** a confirmed user requests a slot for a 2 MB JPEG
- **THEN** the response is 201 with an `uploadId` and an upload URL valid for 15 minutes

#### Scenario: File too large
- **WHEN** `contentLength` is 12 MB
- **THEN** the response is 422 with `contentLength`/`TOO_LARGE`

### Requirement: Image validation and processing
When attaching an upload, the `media` module SHALL verify that the object exists and is at most 10 MB, decode it (rejecting non-images and images over 16 megapixels or 4096 px on the longest edge, processing at most 2 images concurrently), apply EXIF orientation, strip all metadata and write a 256 px `thumb` and a 1024 px `display` JPEG (longest edge, no upscaling).

#### Scenario: Oversized image
- **WHEN** the uploaded image has 6000 x 4000 px (24 megapixels)
- **THEN** the response is 422 with `coverPhotoUploadId`/`PHOTO_TOO_LARGE` and the record is not saved

### Requirement: Original uploads are not kept
The `media` module SHALL store only the processed `thumb` and `display` versions of a photo and SHALL delete the uploaded original as soon as they are written (user decision, ADR-0006); no full-resolution original is retained anywhere.

#### Scenario: Original removed after processing
- **WHEN** a record is saved with a valid upload and the derivatives are written
- **THEN** the object under `uploads/{accountId}/{uploadId}` no longer exists and only `thumb.jpg` and `display.jpg` remain for that photo

### Requirement: Orphaned photo objects cleanup
If the record transaction fails after derivatives were written, the `media` module SHALL delete them; a daily reconciliation job SHALL delete photo objects without a photo row older than 24 hours; and an S3 lifecycle expiration rule SHALL delete pending uploads after 1 day.

#### Scenario: Abandoned upload
- **GIVEN** an upload slot was used but no record was ever saved with it
- **WHEN** 24 hours pass
- **THEN** the uploaded object is deleted and the upload id can no longer be attached

### Requirement: Attaching a photo to a record
When a record is created with `coverPhotoUploadId` or updated with `coverPhotoAction` = `SET`, the `media` module SHALL, called synchronously through its module API within the record save, verify that the upload belongs to the account, is `PENDING` and unexpired, process the image, create the `media.photos` row and mark the upload `CONSUMED`. When a cover photo is replaced or removed, its row is deleted in the same transaction and its objects through the outbox.

#### Scenario: Record saved with a photo
- **WHEN** a record is created with a valid, uploaded `coverPhotoUploadId`
- **THEN** the response contains the cover `thumbUrl` and `displayUrl` and the stored images contain no EXIF metadata

#### Scenario: Photo replaced
- **GIVEN** a record with cover photo P1
- **WHEN** it is updated with `coverPhotoAction` = `SET` and a new upload
- **THEN** the response shows the new photo, P1 is no longer returned and P1's objects are deleted through the outbox

#### Scenario: Photo removed
- **WHEN** a record is updated with `coverPhotoAction` = `REMOVE`
- **THEN** the record has `coverPhoto` = null and the old objects are deleted through the outbox

#### Scenario: Invalid upload reference
- **WHEN** the upload id is unknown, expired, already consumed or belongs to another account
- **THEN** the response is 422 with `coverPhotoUploadId`/`PHOTO_UPLOAD_INVALID` and the record is not saved

#### Scenario: Not an image
- **WHEN** the uploaded object cannot be decoded as an image
- **THEN** the response is 422 with `coverPhotoUploadId`/`PHOTO_NOT_AN_IMAGE` and the record is not saved

### Requirement: Private photo delivery
The API SHALL return photo URLs only inside owner-scoped list and detail responses, as presigned `GET` URLs valid for 1 hour, together with a stable `photoId` that clients use as the image cache key. The bucket MUST block all public access.

#### Scenario: Direct bucket access
- **WHEN** someone requests a photo object without a valid signature
- **THEN** storage denies access

#### Scenario: Expired URL
- **WHEN** the app uses a photo URL more than 1 hour after it was issued
- **THEN** storage denies access and the app refreshes the record or list to obtain a new URL

### Requirement: Erasing an account's photos
When handling an `AccountDeleted` event the `media` module SHALL delete the account's photo rows and every object under `users/{accountId}/` and `uploads/{accountId}/`, completing within 24 hours; when handling a `RecordDeleted` event it SHALL delete that record's photos.

#### Scenario: Record deleted
- **WHEN** a `RecordDeleted` event for a record with a cover photo is handled
- **THEN** the photo row is deleted and its objects are removed

#### Scenario: Account erased
- **GIVEN** a deleted account that had 80 photos
- **WHEN** 24 hours have passed
- **THEN** no object remains under its prefixes
