# Add a record with a cover photo

**Purpose**: how a record is saved together with a cover photo, including duplicate warning and failures.
**Related**: business `vinyl-collection` (Adding a record, Possible duplicate warning), `vinyl-record-data` (Cover photo); specs `api-collection`, `api-media`, `mobile-app`; ADR-0006, ADR-0007.

```mermaid
sequenceDiagram
    actor U as Collector
    participant App as vinilia-ios
    participant API as vinilia-api (collection + media)
    participant S3 as S3 private bucket
    participant DB as PostgreSQL

    U->>App: fill form, take or pick photo, tap Save
    App->>App: validate fields, ImageIO resize to max 2048 px JPEG, no metadata
    App->>API: POST /v1/photo-uploads {contentType, contentLength}
    API->>DB: insert photo_upload (PENDING, 15 min)
    API-->>App: 201 uploadId + presigned PUT URL
    App->>S3: PUT image (presigned)
    alt upload fails
        App-->>U: keep form, offer retry or save without photo
    else uploaded
        App->>API: POST /v1/records {fields, coverPhotoUploadId} + Idempotency-Key
        API->>API: validate fields
        alt invalid fields
            API-->>App: 422 VALIDATION_FAILED
            App-->>U: highlight fields, keep values
        else possible duplicate (artist+title+catalog no.)
            API-->>App: 409 POSSIBLE_DUPLICATE (matches)
            App-->>U: "You already have this record"
            alt user confirms
                App->>API: POST /v1/records {..., confirmDuplicate: true}
            else user cancels
                App-->>U: nothing saved
            end
        end
        Note over API,S3: on a valid (or confirmed) create
        API->>S3: get upload, decode, auto-orient, strip metadata
        alt not an image / invalid upload
            API-->>App: 422 PHOTO_NOT_AN_IMAGE / PHOTO_UPLOAD_INVALID
        else ok
            API->>S3: write thumb (256 px) and display (1024 px)
            API->>DB: tx: insert record (collection), photo row + upload CONSUMED (media, via module API)
            API-->>App: 201 record with thumbUrl / displayUrl (signed, 1 h)
            App-->>U: record in the list, total + 1
        end
    end
```

## Notes
- Replacing a photo uses `PUT /v1/records/{id}` with `coverPhotoAction=SET`; the previous photo's objects are deleted asynchronously through the event publication registry. `REMOVE` clears it and the list shows the generic image.
- Abandoned uploads are deleted by a bucket lifecycle rule after 24 h; derivatives orphaned by a failed transaction are removed by the daily reconciliation job.
