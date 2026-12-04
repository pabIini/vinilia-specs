# ADR-0006: Cover photo storage and delivery

- **Status**: Proposed
- **Date**: 2026-12-04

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
Recommended: **Option C**. The app downscales the image (longest edge at most 2048 px, JPEG) before upload; the API issues a presigned `PUT` to a private `uploads/` prefix (10 MB limit, 15-minute validity); when the record is saved with the upload id, the API validates the content (magic bytes, decodable, dimension limits), strips metadata, re-encodes and writes `thumb` (256 px) and `display` (1024 px) JPEG derivatives under `users/{accountId}/photos/{photoId}/`, and deletes the original upload. Reads return presigned `GET` URLs valid for 1 hour. Abandoned uploads are deleted by a lifecycle rule after 24 hours. Photo metadata lives in a `media.photos` table linked to the record with a `kind` (`cover`), so several photos per record can be added later without changing the storage layout.

## Consequences
- Positive: private by default; low API bandwidth; fast list thumbnails; simple erasure by prefix.
- Negative: synchronous re-encoding adds latency to saving a record with a new photo (target in the media spec); signed URL caching must be handled in the app (`expo-image` with a cache key equal to photo id + variant).
- Follow-up: a CDN in front of the bucket (CloudFront signed URLs) if traffic grows; consider asynchronous processing if photo volume or size increases.
