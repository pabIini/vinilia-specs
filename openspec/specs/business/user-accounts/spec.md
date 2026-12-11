# business/user-accounts Specification

## Purpose

Lets a person create a Vinilia account with a display name, email and password, confirm their email, sign in and out securely, recover access when they forget the password, manage their account details and delete the account with a 15-day grace period to recover it.

## Requirements

### Requirement: Account sign-up
The system SHALL allow anyone to create a personal account by providing a display name, an email address and a password. Each email address can only be associated with one account.

#### Scenario: Successful sign-up
- **GIVEN** a person who has no Vinilia account
- **WHEN** they provide their display name, an unregistered email address and a valid password
- **THEN** their account is created with an empty collection
- **AND** a message is sent to the given email address to confirm that it belongs to them

#### Scenario: Email already registered
- **GIVEN** an account already exists with the email "ana@example.com"
- **WHEN** another person tries to sign up with that same email
- **THEN** the account is not created
- **AND** they are told that the email is already in use and that they can recover access if it is theirs

#### Scenario: Incomplete data
- **WHEN** a person tries to sign up without providing the display name, the email or the password
- **THEN** the account is not created and they are told which data is missing

### Requirement: Secure password
The system SHALL require an account password to have at least 8 characters and not to match the user's email address.

#### Scenario: Password too short
- **WHEN** a person chooses a 5-character password
- **THEN** it is rejected and the required minimum length is explained

### Requirement: Email confirmation
The system SHALL require the user to confirm their email address before they can use their collection.

#### Scenario: Email confirmed
- **GIVEN** a user who has just signed up
- **WHEN** they confirm their email through the message received
- **THEN** their account becomes active and they can access their collection

#### Scenario: Email not confirmed
- **GIVEN** a user who has not confirmed their email
- **WHEN** they try to access their collection
- **THEN** they are reminded to confirm their email and offered to resend the message

### Requirement: Sign-in
The system SHALL allow a registered user to access their account with their email address and password, and SHALL keep the session open on their device until they sign out.

#### Scenario: Successful sign-in
- **GIVEN** a user with an active account
- **WHEN** they enter their correct email and password
- **THEN** they access their personal collection

#### Scenario: Wrong credentials
- **WHEN** a user enters a wrong email or password
- **THEN** they do not access the account
- **AND** a generic message is shown that does not reveal which of the two is wrong

#### Scenario: Too many failed attempts
- **GIVEN** there have been 5 consecutive failed attempts for the same account
- **WHEN** someone tries to access it again
- **THEN** access to that account is temporarily locked for 15 minutes
- **AND** the option to recover the password is offered

### Requirement: Sign-out
The system SHALL allow the user to sign out at any time.

#### Scenario: Signing out
- **GIVEN** a user with an open session
- **WHEN** they sign out
- **THEN** they no longer see their collection on that device until they sign in again

### Requirement: Password recovery
The system SHALL allow a user who has forgotten their password to set a new one through a message sent to their email address. The message is only valid for a limited time and for a single use.

#### Scenario: Recovery requested
- **WHEN** a user requests password recovery by entering their email
- **THEN** the same confirmation message is always shown, whether or not an account exists with that email
- **AND** if the account exists, they receive instructions by email to set a new password

#### Scenario: New password set
- **GIVEN** a user who has received the recovery message
- **WHEN** they set a new valid password before the message expires
- **THEN** they can sign in with the new password and the previous one stops being valid

#### Scenario: Expired or already used message
- **WHEN** a user tries to use an expired or already used recovery message
- **THEN** the password is not changed and they are invited to request a new one

### Requirement: Account details management
The system SHALL allow the user to view and change their display name, email address and password. Changing the password requires entering the current password; changing the email requires confirming the new email.

#### Scenario: Changing the display name
- **WHEN** the user changes their display name
- **THEN** the new name is shown in their account

#### Scenario: Password change with wrong current password
- **WHEN** the user tries to change their password entering a wrong current password
- **THEN** the change is rejected

#### Scenario: Changing the email address
- **WHEN** the user enters a new email address not used by another account
- **THEN** the change only takes effect after they confirm the new email
- **AND** the previous email is notified that the change was requested

### Requirement: Account deletion
The system SHALL allow the user to delete their account. Deletion requires explicit confirmation and also deletes their whole collection. The deletion takes effect after a **grace period of 15 days**, during which the user can recover the account and the collection exactly as they were.

#### Scenario: Deletion requested
- **GIVEN** a user with 120 records in their collection
- **WHEN** they request to delete their account and confirm after being warned that they will lose their collection after 15 days
- **THEN** they are signed out on every device
- **AND** they receive an email telling them the date on which the account will be deleted and how to recover it

#### Scenario: Account recovered during the grace period
- **GIVEN** a user requested to delete their account 10 days ago
- **WHEN** they sign in with their email and password and choose to recover the account
- **THEN** the deletion is cancelled and they find their account and their 120 records unchanged

#### Scenario: Collection not usable during the grace period
- **GIVEN** a user requested to delete their account 3 days ago
- **WHEN** they sign in
- **THEN** they are told the account is scheduled for deletion and offered to recover it
- **AND** they cannot use their collection unless they recover the account

#### Scenario: Grace period over
- **GIVEN** a user requested to delete their account 15 days ago and did not recover it
- **WHEN** the grace period ends
- **THEN** their account and their 120 records are deleted and cannot be recovered
- **AND** they can no longer sign in with those credentials

#### Scenario: Deletion cancelled before confirming
- **WHEN** the user requests to delete their account but does not confirm
- **THEN** the account and the collection remain unchanged
