# Sign-in with temporary lockout

**Purpose**: how sign-in handles wrong credentials and the 5-attempt / 15-minute lockout.
**Related**: business `user-accounts` (Sign-in, Password recovery); spec `api-accounts`; ADR-0005.

```mermaid
sequenceDiagram
    actor U as Collector
    participant App as vinilia-mobile
    participant API as vinilia-api (accounts)
    participant DB as PostgreSQL

    U->>App: email + password
    App->>API: POST /v1/auth/sessions
    API->>API: per-IP rate limit check
    API->>DB: read sign_in_throttle(hash(normalized email))
    alt locked_until > now
        API-->>App: 423 ACCOUNT_TEMPORARILY_LOCKED (retryAfterSeconds)
        App-->>U: locked for N minutes, offer password recovery
    else not locked
        API->>DB: find account by normalized email
        API->>API: Argon2id verify (dummy hash if no account)
        alt password correct
            API->>DB: reset consecutive_failures, create session
            API-->>App: 200 access + refresh tokens, emailConfirmed
            App->>App: store refresh token in Keychain/Keystore
            alt emailConfirmed
                App-->>U: collection
            else
                App-->>U: confirm-email reminder with resend
            end
        else wrong email or password
            API->>DB: consecutive_failures + 1
            alt failures reach 5
                API->>DB: locked_until = now + 15 min
                API-->>App: 423 ACCOUNT_TEMPORARILY_LOCKED (900 s)
                App-->>U: locked for 15 minutes, offer password recovery
            else fewer than 5
                API-->>App: 401 INVALID_CREDENTIALS
                App-->>U: generic "email or password incorrect"
            end
        end
    end
```

## Notes
- Attempts during the lock do not verify the password and do not extend the lock.
- The counter is reset by a successful sign-in after the lock or by completing a password reset.
- Throttle rows exist for unknown emails too, so lockout behavior does not reveal whether an account exists.
