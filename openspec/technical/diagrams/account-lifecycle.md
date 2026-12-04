# Account lifecycle

**Purpose**: which states an account goes through and what is allowed in each.
**Related**: business `user-accounts`; spec `api-accounts`.

```mermaid
stateDiagram-v2
    [*] --> PendingConfirmation: sign-up
    PendingConfirmation --> PendingConfirmation: resend confirmation
    PendingConfirmation --> Active: confirm email (valid token)
    Active --> EmailChangePending: request email change
    EmailChangePending --> Active: confirm new email
    EmailChangePending --> EmailChangePending: new request replaces previous
    PendingConfirmation --> [*]: delete account
    Active --> [*]: delete account
    EmailChangePending --> [*]: delete account
```

## Notes
- In `PendingConfirmation` the user can sign in and manage the account but not the collection.
- In `EmailChangePending` the old email stays valid for sign-in until the new one is confirmed; a pending change token simply expires after 24 h.
- Temporary lockout is not an account state: it is tracked per email in `sign_in_throttle` (see `flow-sign-in-lockout.md`).
