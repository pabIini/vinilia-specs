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
    PendingConfirmation --> DeletionScheduled: request deletion
    Active --> DeletionScheduled: request deletion
    EmailChangePending --> DeletionScheduled: request deletion
    DeletionScheduled --> Active: cancel deletion (was confirmed)
    DeletionScheduled --> PendingConfirmation: cancel deletion (was unconfirmed)
    DeletionScheduled --> [*]: 15 days passed (final deletion)
```

## Notes
- In `PendingConfirmation` the user can sign in and manage the account but not the collection.
- In `EmailChangePending` the old email stays valid for sign-in until the new one is confirmed; a pending change token simply expires after 24 h.
- In `DeletionScheduled` (15 days) the user can sign in only to recover the account or sign out; sessions were revoked when the deletion was requested, and a pending email change is dropped.
- Temporary lockout is not an account state: it is tracked per email in `sign_in_throttle` (see `flow-sign-in-lockout.md`).
