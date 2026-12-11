# Data model

**Purpose**: what data the backend stores and which module owns it.
**Related**: specs `api-accounts`, `api-collection`, `api-media`, `api-platform`; ADR-0002, ADR-0006, ADR-0004.

```mermaid
erDiagram
    ACCOUNTS ||--o{ SESSIONS : has
    ACCOUNTS ||--o{ ONE_TIME_TOKENS : has
    ACCOUNTS ||..o{ RECORDS : "owns (id reference, no FK)"
    ACCOUNTS ||..o{ PHOTO_UPLOADS : "requests (id reference, no FK)"
    RECORDS ||..o| PHOTOS : "cover (id reference, no FK)"

    ACCOUNTS {
        uuid id PK
        string display_name
        string email
        string normalized_email UK
        string password_hash
        timestamp email_confirmed_at
        string pending_email
        timestamp deletion_requested_at
        timestamp deletion_scheduled_for
    }
    SESSIONS {
        uuid id PK
        uuid account_id FK
        string refresh_token_hash
        timestamp last_used_at
        timestamp revoked_at
    }
    ONE_TIME_TOKENS {
        uuid id PK
        uuid account_id FK
        string kind
        string token_hash
        string target_email
        timestamp expires_at
        timestamp used_at
    }
    SIGN_IN_THROTTLE {
        string normalized_email_hash PK
        int consecutive_failures
        timestamp locked_until
    }
    RECORDS {
        uuid id PK
        uuid account_id
        string artist
        string title
        string format
        string speed
        int disc_count
        string disc_grade
        string cover_grade
        int release_year
        string label
        string catalog_number
        string country
        string genre
        string size
        string notes
        decimal purchase_price
        decimal estimated_value
        string currency
        date purchase_date
        string purchase_place
        int version
        timestamp created_at
        timestamp updated_at
    }
    PHOTO_UPLOADS {
        uuid id PK
        uuid account_id
        string object_key
        string status
        timestamp expires_at
    }
    PHOTOS {
        uuid id PK
        uuid account_id
        uuid record_id
        string kind
        string thumb_key
        string display_key
    }
    EVENT_PUBLICATION {
        uuid id PK
        string event_type
        string listener_id
        json serialized_event
        timestamp publication_date
        timestamp completion_date
    }
```

## Notes
- Schemas: `accounts` (ACCOUNTS, SESSIONS, ONE_TIME_TOKENS, SIGN_IN_THROTTLE), `collection` (RECORDS), `media` (PHOTO_UPLOADS, PHOTOS). Foreign keys exist only inside a schema; dotted relationships are id references across modules (ADR-0002).
- Cross-module clean-up uses events: `AccountDeleted` (collection and media delete the account's data) and `RecordDeleted` (media deletes the record's photos).
- EVENT_PUBLICATION is the Spring Modulith event publication registry (transactional outbox); its exact columns follow the framework version.
- `SIGN_IN_THROTTLE` is keyed by a hash of the normalized email (it also tracks emails without an account).
- Enumerations (format, speed, grades, size) are check constraints.
- All schemas live in one self-managed PostgreSQL instance on the pilot EC2 instance, backed up with WAL-G to Amazon S3 (ADR-0004).
