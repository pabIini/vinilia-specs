# ADR-0006: Cover photo storage and delivery

- **Status**: Proposed
- **Date**: 2026-12-08

## Context
Each record may have one cover photo, taken or picked on the phone, which can be added, replaced or removed and is shown in the list and detail. Collections are private, so photos must be too. Requested by the product owner: **original uploads are not kept**; only the processed versions the app displays are stored. Hosting is AWS `us-east-1` (ADR-0007). Several photos per record may come later.

## Decision drivers
- Privacy: only the owner can retrieve photos.
- Mobile performance: small list thumbnails, larger detail image, client caching.
- Keep uploads off the API host; validate content and strip metadata (GPS).
- Easy erasure per account; extensible to several photos.
- Cost within the Free Tier credits.

## Options considered
### Option A – Image bytes in PostgreSQL
- Cons: bloats the database and backups; every read through the API.
### Option B – Upload through the API into object storage
- Cons: the 2 GiB API host carries upload traffic and memory.
### Option C – Private Amazon S3 bucket with presigned direct upload, server-side processing and presigned reads
- Pros: uploads go straight to S3; the API only validates and writes derivatives; private bucket; lifecycle cleanup; per-account prefixes.
- Cons: two-step upload; signed URLs change, so the app caches by photo id.
### Option D – Same as C on Cloudflare R2
- Pros: free egress, 10 GB free.
- Cons: a second provider and processor while everything else is on AWS; S3 costs are cents at pilot volume.
### Option E – CloudFront in front of S3
- Cons: no saving below 100 GB/month of data transfer out (not charged by AWS); signed-URL complexity. Revisit above 80 GB/month.

## Decision
Recommended: **Option C**:
- Private bucket `vinilia-photos` in `us-east-1` (Block Public Access, SSE-S3, access only from the instance role).
- The app downscales to at most 2048 px, re-encodes as JPEG without metadata and uploads with a presigned `PUT` to `uploads/{accountId}/{uploadId}` (JPEG or PNG, at most 10 MB, valid 15 minutes).
- On save, the API (ImageIO + TwelveMonkeys) validates the image (decodable, at most 16 MP / 4096 px, at most 2 processed concurrently), applies orientation, drops metadata and writes a 256 px `thumb` and a 1024 px `display` JPEG under `users/{accountId}/photos/{photoId}/`, then **deletes the original upload**.
- Reads: presigned `GET` URLs valid 1 hour; the app caches by photo id.
- Abandoned uploads expire through an S3 lifecycle rule after 1 day.
- Metadata in `media.photos` with a `kind` (`COVER`), referencing the record by id.
- Prices (AWS Price List API, 2026-12-07): S3 Standard USD 0.023/GB-month, USD 0.005 per 1,000 PUT, USD 0.0004 per 1,000 GET; data transfer out free for the first 100 GB/month.

## Consequences
- Positive: private by default; low API load; cents per month; simple erasure.
- Negative: synchronous processing adds up to about 2 s when saving a new photo; no originals for future re-processing.
- Follow-up: CloudFront if egress exceeds 80 GB/month; asynchronous processing if volume grows.
