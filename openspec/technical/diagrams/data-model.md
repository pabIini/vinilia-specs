# Data model

**Purpose**: what data the backend stores and who owns it.
**Related**: specs `api-accounts`, `api-collection`, `api-media`; ADR-0004, ADR-0006.

```mermaid
erDiagram
    ACCOUNTS ||--o{ SESSIONS : has
    ACCOUNTS ||--o{ ONE_TIME_TOKENS : has
    ACCOUNTS ||--o{ RECORDS : owns
    ACCOUNTS ||--o{ PHOTO_UPLOADS : requests
    RECORDS ||--o| PHOTOS : "cover (kind COVER)"

    ACCOUNTS {
        uuid id PK
        string display_name
        string email
        string normalized_email UK
        string password_hash
        timestamp email_confirmed_at
        string pending_email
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
        uuid account_id FK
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
        int version
        timestamp created_at
        timestamp updated_at
    }
    PHOTO_UPLOADS {
        uuid id PK
        uuid account_id FK
        string object_key
        string status
        timestamp expires_at
    }
    PHOTOS {
        uuid id PK
        uuid account_id FK
        uuid record_id FK
        string kind
        string thumb_key
        string display_key
    }
    OUTBOX {
        uuid id PK
        string type
        json payload
        int attempts
        timestamp next_attempt_at
        string status
    }
```

## Notes
- All foreign keys to `ACCOUNTS` and `RECORDS` use `ON DELETE CASCADE`; object deletion in S3 goes through `OUTBOX`.
- `SIGN_IN_THROTTLE` is keyed by a hash of the normalized email and deliberately has no foreign key (it also tracks emails without an account).
- Enumerations (format, speed, grades, size) are check constraints.
