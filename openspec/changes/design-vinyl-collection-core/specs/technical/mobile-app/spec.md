## ADDED Requirements

### Requirement: Application structure
The `vinilia-mobile` app SHALL be a single React Native + Expo TypeScript codebase for iOS and Android (ADR-0001), using file-based navigation with two stacks: an unauthenticated stack (sign-up, sign-in, password recovery request, reset password, email confirmation result) and an authenticated stack (collection list, record detail, record form, grading help, account, email confirmation reminder). All API calls go through a client generated from the `vinilia-api` OpenAPI document.

#### Scenario: Route by session state
- **WHEN** the app starts with no stored session
- **THEN** it shows the sign-in screen
- **AND** with a stored session whose email is unconfirmed it shows the email confirmation reminder instead of the collection

### Requirement: Secure session handling
The app SHALL store the refresh token only in the platform secure storage (Keychain / Keystore), keep the access token in memory, refresh it transparently on a 401 `UNAUTHENTICATED` (at most one refresh in flight), and on a failed refresh or on sign-out delete all tokens and cached collection data and return to sign-in. Tokens and passwords MUST NOT be logged or sent to crash reporting.

#### Scenario: Session kept across restarts
- **GIVEN** a signed-in user closes the app
- **WHEN** they reopen it days later within 90 days
- **THEN** they land on their collection without signing in again

#### Scenario: Sign-out clears data
- **WHEN** the user signs out
- **THEN** the session is revoked on the API, tokens and cached records and images are removed from the device, and the sign-in screen is shown

### Requirement: Account error messages
The app SHALL map account error codes to user messages: `INVALID_CREDENTIALS` to a generic "email or password incorrect", `ACCOUNT_TEMPORARILY_LOCKED` to a lock message with the remaining minutes and a recover-password action, `EMAIL_ALREADY_REGISTERED` to a message offering recovery, and `TOKEN_INVALID_OR_EXPIRED` to an invitation to request a new message.

#### Scenario: Wrong credentials message
- **WHEN** sign-in returns 401 `INVALID_CREDENTIALS`
- **THEN** the app shows the generic message without indicating which field is wrong

### Requirement: Account screens behavior
The app SHALL implement sign-up, sign-in, password recovery, account details (display name, email change, password change) and account deletion using the `accounts` operations. Account deletion requires a confirmation dialog warning that the whole collection will be lost, followed by entering the current password.

#### Scenario: Locked account
- **WHEN** sign-in returns 423 with `retryAfterSeconds` = 600
- **THEN** the app says access is locked for 10 minutes and offers password recovery

#### Scenario: Deletion cancelled
- **WHEN** the user dismisses the deletion confirmation dialog
- **THEN** no request is sent and the account is unchanged

### Requirement: Deep links
The app SHALL handle HTTPS universal links (iOS) and App Links (Android) on the Vinilia domain for `/confirm-email`, `/reset-password` and `/confirm-email-change`, extracting the token and calling the corresponding operation; if the app is not installed the link opens a minimal web page that performs the same action.

#### Scenario: Confirmation link opened on the phone
- **WHEN** the user taps the confirmation link in the email on a device with the app installed
- **THEN** the app opens, confirms the email, refreshes the session and shows the collection

#### Scenario: Reset link
- **WHEN** the user opens a password reset link
- **THEN** the app shows the new-password form and submits it with the token

### Requirement: Collection list and detail screens
The app SHALL show the collection as a virtualized list loaded page by page (infinite scroll) in API order, with the total number of records in the header; each row shows the thumbnail or the bundled generic image, artist, title, format and "Disc: X / Cover: Y". An empty collection shows an invitation to add the first record. The detail screen shows every field, both grades with their descriptions, and the added and last-changed dates in the device locale.

#### Scenario: Empty collection
- **WHEN** a newly confirmed user opens the collection
- **THEN** they see an empty state with a button to add their first record

#### Scenario: Images cached by photo id
- **WHEN** a record's photo URL changes because a signed URL was renewed but the `photoId` is the same
- **THEN** the cached image is reused without downloading it again

### Requirement: Record form fields
The record form SHALL offer the required artist, title, format (LP, EP, Single, Other), speed (33⅓, 45, 78 RPM), disc count (1-20, default 1), disc grade (eight levels) and cover grade (eight levels plus Generic sleeve and No cover), and the optional year, label, catalog number, country, genre, size (12, 10, 7 inches) and notes with a live 1,000-character counter.

#### Scenario: New record defaults
- **WHEN** the user opens the form to add a record
- **THEN** the disc count is 1 and the disc grade picker does not offer Generic sleeve or No cover

### Requirement: Record form
The app SHALL use one form for adding and editing records. Grade pickers open the grading help with every level's description and the conservative-grading recommendation. Client-side validation mirrors the API rules; server validation errors are shown next to their fields without losing entered values; leaving with unsaved changes asks whether to discard them.

#### Scenario: Missing artist
- **WHEN** the user taps save without an artist
- **THEN** the artist field is highlighted as required and all other entered values remain

#### Scenario: Duplicate warning
- **WHEN** saving returns 409 `POSSIBLE_DUPLICATE`
- **THEN** the app shows the matching records and offers "Save as another copy" (resend with `confirmDuplicate` = true) or "Cancel" (nothing saved)

#### Scenario: Discard prompt
- **WHEN** the user edits a field and navigates back without saving
- **THEN** a dialog asks whether to discard the changes; confirming leaves the record as it was

#### Scenario: Removal confirmation
- **WHEN** the user chooses to remove a record
- **THEN** a confirmation dialog is shown and the record is deleted only after confirming

### Requirement: Photo preprocessing on device
Before uploading a cover photo the app SHALL downscale it to at most 2048 px on the longest edge, re-encode it as JPEG (quality 0.8) and drop all its metadata, including location.

#### Scenario: Location removed
- **WHEN** the chosen photo contains GPS coordinates in its metadata
- **THEN** the uploaded file contains no location metadata

### Requirement: Cover photo capture and upload
The app SHALL let the user take a photo with the camera or choose one with the system photo picker (no full library permission needed), and replace or remove it. On save it requests an upload slot, uploads the file to the presigned URL and sends the record with the `uploadId`; if the upload fails the record is not saved and the user can retry or save without the photo. If camera permission is denied, the app explains why and links to settings.

#### Scenario: Photo from the gallery
- **WHEN** the user picks a 12-megapixel photo and saves the record
- **THEN** a JPEG of at most 2048 px is uploaded and the record appears in the list with its thumbnail

#### Scenario: Upload fails
- **WHEN** the upload to storage fails due to a network error
- **THEN** the form stays open with all data, and the user can retry or remove the photo and save

#### Scenario: Camera permission denied
- **WHEN** the user denies camera access
- **THEN** the app explains that the camera is needed to take the cover photo and offers to open settings or choose from the gallery

### Requirement: Connectivity and errors
The app SHALL require connectivity for all write operations in this release; when offline it SHALL show the last loaded collection pages from memory as read-only and an offline notice, and SHALL never report a write as saved unless the API confirmed it.

#### Scenario: Save while offline
- **WHEN** the user saves a record without connectivity
- **THEN** the app shows that there is no connection, keeps the form data and does not show the record as saved

### Requirement: Accessibility and localization readiness
The app SHALL provide accessibility labels for all interactive elements and images (including the grade descriptions), support system font scaling, and keep all user-facing text in translation resources (English as the initial language).

#### Scenario: Screen reader on a list row
- **WHEN** a screen reader focuses a collection row
- **THEN** it reads the artist, title, format and the disc and cover grade names

### Requirement: Mobile testing and release quality
The app SHALL have unit tests for validation and state logic, component tests for each screen, and end-to-end tests on iOS and Android simulators covering sign-up with confirmation, sign-in with lockout, add/edit/remove a record with a photo, and account deletion, all run in CI on every pull request. Crashes and unhandled errors SHALL be reported to a crash reporting service without personal data.

#### Scenario: E2E in CI
- **WHEN** a pull request is opened on `vinilia-mobile`
- **THEN** unit, component and end-to-end suites run and the pull request cannot merge if any fails
