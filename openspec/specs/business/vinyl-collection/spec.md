# business/vinyl-collection Specification

## Purpose

Gives each user a single, private collection of vinyl records that they can add to, view, search, filter, sort, edit and remove records from, with a warning when a new record looks like a duplicate.

## Requirements

### Requirement: Personal, private collection
The system SHALL give each user a single personal collection. Only the owner can view, add, change or remove the records in their collection.

#### Scenario: Empty initial collection
- **WHEN** a user accesses the app for the first time after creating their account
- **THEN** they see their empty collection and an invitation to add their first record

#### Scenario: Another user cannot see the collection
- **GIVEN** Ana has 30 records in her collection
- **WHEN** Luis accesses Vinilia with his own account
- **THEN** Luis only sees his own collection and has no way to view or change Ana's

### Requirement: Adding a record to the collection
The system SHALL allow the user to add a record to their collection by completing the record details and its grading. The record is only saved if all required data is complete and valid.

#### Scenario: Record added
- **WHEN** the user completes the details with artist "Pink Floyd", title "The Dark Side of the Moon", format LP, speed 33⅓ RPM, 1 disc, disc grade VG+ and cover grade VG
- **THEN** the record appears in their collection
- **AND** the collection's total number of records increases by one

#### Scenario: Missing required data
- **WHEN** the user tries to save a record without entering the artist
- **THEN** the record is not saved
- **AND** the missing required field is pointed out, keeping what they had already entered

### Requirement: Possible duplicate warning
The system SHALL warn the user when they try to add a record whose artist, title and catalog number match another record already in their collection, and SHALL allow them to save it anyway as an additional copy.

#### Scenario: Additional copy confirmed
- **GIVEN** the user already has "Abbey Road" by "The Beatles" with catalog number "PCS 7088"
- **WHEN** they add another record with the same artist, title and catalog number
- **THEN** they are warned that they already have an identical record
- **AND** if they confirm, it is saved as an independent copy with its own grading

#### Scenario: Duplicate discarded
- **WHEN** the user receives the possible duplicate warning and decides not to continue
- **THEN** the record is not added and the collection does not change

### Requirement: Viewing the collection
The system SHALL show the user the list of records in their collection and the total number of records. For each record the list shows at least the cover photo (if any), the artist, the title, the format and the disc and cover grades. By default the list is sorted alphabetically by artist and, within each artist, by title.

#### Scenario: Sorted list
- **GIVEN** the user has records by "Queen", "ABBA" and "Miles Davis"
- **WHEN** they view their collection
- **THEN** they see them in the order "ABBA", "Miles Davis", "Queen"
- **AND** they see a total of 3 records

#### Scenario: Record without a photo
- **WHEN** a record in the list has no cover photo
- **THEN** a generic image is shown in its place

### Requirement: Searching, filtering and sorting the collection
The system SHALL allow the user to search their collection by text in the artist or title, to filter it by genre, release year (a single year or a range), format, disc grade and cover grade, and to sort it by artist (default), title, release year or date added, in ascending or descending order. Search and filters can be combined. The list shows how many records match out of the collection's total, and clearing the search and filters shows the whole collection again.

#### Scenario: Search by text
- **GIVEN** the user has "Abbey Road" by "The Beatles" and "Kind of Blue" by "Miles Davis"
- **WHEN** they search for "beatles"
- **THEN** they see only "Abbey Road" and "1 of 2 records"

#### Scenario: Combined filters
- **GIVEN** the user has jazz and rock records from several decades
- **WHEN** they filter by genre Jazz, years 1955 to 1965 and disc grade VG+ or better
- **THEN** they see only the jazz records released in those years whose disc is graded M, NM or VG+

#### Scenario: Sort by date added
- **WHEN** the user sorts the collection by date added, newest first
- **THEN** the most recently added record appears first

#### Scenario: No matches
- **WHEN** a search or filter matches no record
- **THEN** the user is told that no records match and is offered to clear the search and filters

### Requirement: Viewing a record's details
The system SHALL allow the user to open any record in their collection to see all its data, its grading with the meaning of each grade, the date it was added and the date it was last changed.

#### Scenario: Viewing details
- **WHEN** the user opens a record in their collection
- **THEN** they see all the recorded data, including any optional data they filled in
- **AND** they see the disc and cover grades together with their descriptions

### Requirement: Editing a record
The system SHALL allow the user to change any data of a record in their collection, including its grading, applying the same required-data rules as when adding it.

#### Scenario: Grade change
- **GIVEN** a record whose disc is graded NM
- **WHEN** the user changes the disc grade to VG+ and saves
- **THEN** the record shows the disc as VG+ and its last-changed date is updated

#### Scenario: Edit that leaves a required field empty
- **WHEN** the user clears the title of a record and tries to save
- **THEN** the change is not saved and the record keeps its previous title

#### Scenario: Edit cancelled
- **WHEN** the user changes a record's data but leaves without saving
- **THEN** they are asked whether they want to discard the changes
- **AND** if they confirm, the record stays as it was

### Requirement: Removing a record
The system SHALL allow the user to remove a record from their collection after explicit confirmation. A removed record is no longer part of the collection and cannot be recovered.

#### Scenario: Removal confirmed
- **GIVEN** the user has 50 records
- **WHEN** they choose to remove one and confirm the removal
- **THEN** the record disappears from their collection and the total becomes 49

#### Scenario: Removal cancelled
- **WHEN** the user chooses to remove a record but does not confirm
- **THEN** the record remains in the collection unchanged
