# Sign-up and email confirmation

**Purpose**: how an account is created and its email confirmed.
**Related**: business `user-accounts` (Account sign-up, Secure password, Email confirmation); spec `api-accounts`; ADR-0005, ADR-0008.

```mermaid
sequenceDiagram
    actor U as Collector
    participant App as vinilia-ios
    participant API as vinilia-api (accounts)
    participant DB as PostgreSQL
    participant W as Event publication (outbox)
    participant SES as Email provider (ADR-0008)

    U->>App: name, email, password
    App->>App: client validation (required, min 8 chars, not equal to email)
    App->>API: POST /v1/auth/sign-up
    alt invalid data
        API-->>App: 422 VALIDATION_FAILED (fields)
        App-->>U: show field errors
    else email already registered
        API-->>App: 409 EMAIL_ALREADY_REGISTERED
        App-->>U: email in use, offer recovery
    else valid
        API->>DB: tx: insert account (pending), confirmation token hash, email event
        API-->>App: 201 account (emailConfirmed=false) + session
        App-->>U: "Check your email" reminder with resend
        W->>DB: read pending event publication
        W->>SES: send confirmation email (link with token)
        SES-->>U: email
    end

    U->>App: tap link (universal link)
    App->>API: POST /v1/auth/email-confirmations {token}
    alt token valid
        API->>DB: set email_confirmed_at, mark token used
        API-->>App: 200
        App->>API: POST /v1/auth/sessions/refresh
        API-->>App: tokens (emailConfirmed=true)
        App-->>U: empty collection + invitation to add first record
    else expired / used / unknown
        API-->>App: 410 TOKEN_INVALID_OR_EXPIRED
        App-->>U: offer resend
        U->>App: resend
        App->>API: POST /v1/auth/email-confirmations/resend
        API-->>App: 202 (max 3 per hour, else 429)
    end
```

## Notes
- If the app is not installed on the device where the link is opened (for example on a computer), a minimal web page submits the token.
- Email sending never blocks or fails the sign-up response (event publication registry with retries; email provider per ADR-0008).
