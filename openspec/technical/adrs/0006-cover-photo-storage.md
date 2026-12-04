# ADR-0006: Cover photo storage and delivery

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for the native iOS app, the Java backend, the `mx-central-1` region and the user's decision on originals)

## Context
`vinyl-record-data` allows one optional cover photo per record, taken with the camera or picked from the gallery, which can be added, replaced or removed; `vinyl-collection` shows the photo in the list (or a generic image) and in the detail. Collections are private, so photos must be private too. Multiple photos per record is an open business question.

## Decision drivers
- Privacy: only the owner can retrieve their photos.
- Mobile performance: small thumbnails in the list, larger image in the detail, client-side caching.
- Keep large uploads off the API servers.
- Safety: validate image content and strip metadata (e.g. GPS location in EXIF).
- Easy deletion of all of a user's photos on account deletion.
- Extensible to several photos per record.

## Options considered
### Option A – Store image bytes in PostgreSQL
- Pros: one store; transactional with the record.
- Cons: bloats the database and backups; every image read goes through the API; poor caching.
### Option B – Upload through the API, store in object storage
- Pros: the API sees and validates every byte before storing.
- Cons: API instances carry the upload traffic and memory; slower on mobile networks.
### Option C – Private object storage (Amazon S3) with presigned direct upload, server-side validation and derivatives, presigned short-lived reads
- Pros: uploads go straight from the phone to storage; the API only validates, re-encodes and stores derivatives (thumbnail and display size); the bucket stays private and reads use short-lived signed URLs; lifecycle rules clean abandoned uploads; a per-user key prefix makes account erasure simple.
- Cons: a two-step upload protocol; signed URLs change over time, so the app must cache by photo id rather than by URL.

## Decision
Recommended: **Option C**, with an S3 bucket in `mx-central-1` (ADR-0007; Amazon S3 is available in that region). The iOS app downscales the image with ImageIO (longest edge at most 2048 px), re-encodes it as JPEG without metadata and uploads it; the API issues a presigned `PUT` to a private `uploads/` prefix (JPEG or PNG only, 10 MB limit, 15-minute validity). When the record is saved with the upload id, the API (Java, ImageIO with the TwelveMonkeys plugins) validates the content (magic bytes, decodable, dimension limits), applies EXIF orientation, drops all metadata by re-encoding, writes `thumb` (256 px) and `display` (1024 px) JPEG derivatives under `users/{accountId}/photos/{photoId}/`, and deletes the original upload. Reads return presigned `GET` URLs valid for 1 hour. Abandoned uploads are deleted by a lifecycle rule after 24 hours. Photo metadata lives in a `media.photos` table that references the record by id (no cross-module foreign key, ADR-0002) with a `kind` (`cover`), so several photos per record can be added later without changing the storage layout.

**User decision (2026-12-04): original uploads are not kept.** Only the processed versions the app displays (`thumb` and `display`) are stored; the uploaded file is deleted as soon as the derivatives are written (and abandoned uploads by the lifecycle rule). The rest of this ADR remains Proposed.

## Consequences
- Positive: private by default; low API bandwidth; fast list thumbnails; simple erasure by prefix.
- Negative: synchronous re-encoding adds latency to saving a record with a new photo (target in the media spec); signed URL caching must be handled in the app (image cache keyed by photo id + variant, not by URL); HEIC is not accepted by the server, so the app must always convert to JPEG.
- Follow-up: a CDN in front of the bucket (CloudFront signed URLs) if traffic grows; consider asynchronous processing if photo volume or size increases.
