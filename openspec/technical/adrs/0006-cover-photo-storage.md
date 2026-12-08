# ADR-0006: Cover photo storage and delivery

- **Status**: Proposed
- **Date**: 2026-12-04 (revised 2026-12-04 for the native iOS app, the Java backend and the user's decision on originals; revised 2026-12-07 for Cloudflare R2, ADR-0011)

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
### Option C – Private S3-compatible object storage (Cloudflare R2; Amazon S3 considered) with presigned direct upload, server-side validation and derivatives, presigned short-lived reads
- Pros: uploads go straight from the phone to storage; the API only validates, re-encodes and stores derivatives (thumbnail and display size); the bucket stays private and reads use short-lived signed URLs; lifecycle rules clean abandoned uploads; a per-user key prefix makes account erasure simple.
- Cons: a two-step upload protocol; signed URLs change over time, so the app must cache by photo id rather than by URL.

## Decision
Recommended: **Option C with Cloudflare R2** (ADR-0011): a private bucket `vinilia-photos` with a North America location hint, accessed through R2's S3-compatible API with the AWS SDK for Java v2 (presigned `PUT` and `GET` URLs are supported). R2 was preferred over Amazon S3 because egress is free (photos are read far more often than written) and the free tier (10 GB-month, 1 million Class A and 10 million Class B operations per month) covers the pilot; standard storage costs USD 0.015 per GB-month beyond it (Cloudflare R2 pricing, checked 2026-12-07). The iOS app downscales the image with ImageIO (longest edge at most 2048 px), re-encodes it as JPEG without metadata and uploads it; the API issues a presigned `PUT` to a private `uploads/` prefix (JPEG or PNG only, 10 MB limit, 15-minute validity). When the record is saved with the upload id, the API (Java, ImageIO with the TwelveMonkeys plugins) validates the content (magic bytes, decodable, at most 4096 px on the longest edge and 16 megapixels, at most 2 images processed concurrently to fit the 2 GB server), applies EXIF orientation, drops all metadata by re-encoding, writes `thumb` (256 px) and `display` (1024 px) JPEG derivatives under `users/{accountId}/photos/{photoId}/`, and deletes the original upload. Reads return presigned `GET` URLs valid for 1 hour. Abandoned uploads are deleted by an R2 object lifecycle rule after 1 day. Photo metadata lives in a `media.photos` table that references the record by id (no cross-module foreign key, ADR-0002) with a `kind` (`cover`), so several photos per record can be added later without changing the storage layout.

**User decision (2026-12-04): original uploads are not kept.** Only the processed versions the app displays (`thumb` and `display`) are stored; the uploaded file is deleted as soon as the derivatives are written (and abandoned uploads by the lifecycle rule). The rest of this ADR remains Proposed.

## Consequences
- Positive: private by default; low API bandwidth; fast list thumbnails; simple erasure by prefix.
- Negative: synchronous re-encoding adds latency to saving a record with a new photo (target in the media spec); signed URL caching must be handled in the app (image cache keyed by photo id + variant, not by URL); HEIC is not accepted by the server, so the app must always convert to JPEG.
- Follow-up: serving photos through a Cloudflare custom domain with signed tokens if traffic grows; consider asynchronous processing if photo volume or size increases; an EU-jurisdiction bucket for the future EU deployment.
