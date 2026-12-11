# business/vinyl-record-data Specification

## Purpose

Defines the information that describes a vinyl record in the collection: which data is required (artist, title, format, speed, number of discs and grades) and which is optional (release data, genre from a fixed list, size, cover photo, notes, purchase and value data), and the rules that keep it valid.

## Requirements

### Requirement: Required artist and title
The system SHALL require each record to have an **artist** (main performer, band or author; for compilations "Various Artists" may be used) and a **title** (name of the album or work).

#### Scenario: Missing title
- **WHEN** the user tries to save a record with artist "Nina Simone" but no title
- **THEN** the record is not saved and they are told that the title is required

### Requirement: Required format and speed
The system SHALL require each record to have a **format**, chosen from LP (long play), EP (extended play), Single or Other, and a playback **speed**, chosen from 33⅓ RPM, 45 RPM or 78 RPM.

#### Scenario: Minimum complete details
- **WHEN** the user enters artist "Daft Punk", title "Random Access Memories", format LP, speed 33⅓ RPM, 2 discs and the disc and cover grades
- **THEN** the details are considered complete and the record can be saved

#### Scenario: Unsupported format value
- **WHEN** the user tries to enter a format other than LP, EP, Single or Other
- **THEN** they cannot do so, since only those four options are offered

### Requirement: Required number of discs
The system SHALL require the **number of discs** in the release, a whole number between 1 and 20, defaulting to 1.

#### Scenario: Default value
- **WHEN** the user starts registering a new record
- **THEN** the number of discs is already set to 1 and they can change it

#### Scenario: Invalid number of discs
- **WHEN** the user enters 0 discs
- **THEN** the details are not saved and they are told there must be at least 1 disc

### Requirement: Required grading in the record details
The system SHALL require each record's details to include the condition grade of the disc and of the cover, according to the condition grading rules.

#### Scenario: Details without grading
- **WHEN** the user fills in artist, title, format, speed and number of discs but does not grade the condition
- **THEN** the record is not saved and they are asked to grade the disc and the cover

### Requirement: Optional release data
The system SHALL allow the user to optionally enter the **release year**, the **record label**, the **catalog number** (code the label assigns to the release, for example "PCS 7088") and the **country** of release.

#### Scenario: Record saved with required data only
- **WHEN** the user saves a record without filling in any optional data
- **THEN** the record is saved successfully and the optional data is left empty

#### Scenario: Release data filled in
- **WHEN** the user enters year 1969, label "Apple", catalog number "PCS 7088" and country "United Kingdom"
- **THEN** that data is shown in the record's details

### Requirement: Optional genre and size
The system SHALL allow the user to optionally choose the music **genre** from a fixed list (Blues, Brass & Military, Children's, Classical, Electronic, Folk, World & Country, Funk / Soul, Hip Hop, Jazz, Latin, Non-Music, Pop, Reggae, Rock, Stage & Screen) and the disc **size**, chosen from 12, 10 or 7 inches.

#### Scenario: Genre chosen from the list
- **WHEN** the user registers a jazz album and picks the genre Jazz from the list
- **THEN** the genre Jazz is shown in the record's details

#### Scenario: Genre not in the list
- **WHEN** the user tries to enter a genre that is not in the list
- **THEN** the genre cannot be saved and the user is asked to choose one from the list or leave it empty

#### Scenario: Size entered
- **WHEN** the user registers a single and enters size 7 inches
- **THEN** the size is shown in the record's details

### Requirement: Optional purchase and value data
The system SHALL allow the user to optionally record, for each record, the **purchase price**, the **purchase date**, the **place of purchase** (free text, for example a shop, a fair or a seller) and an **estimated value**. Amounts are entered in one currency per record, Mexican pesos (MXN) by default, and cannot be negative. The purchase date cannot be in the future. This data is private, like the rest of the collection.

#### Scenario: Purchase data filled in
- **WHEN** the user enters a purchase price of 450 MXN, purchase date 2024-03-15, place "Tianguis del Chopo" and an estimated value of 900 MXN
- **THEN** that data is shown in the record's details

#### Scenario: Negative price
- **WHEN** the user enters a purchase price of -50
- **THEN** the record is not saved and they are told that amounts cannot be negative

#### Scenario: Future purchase date
- **WHEN** the user enters a purchase date later than today
- **THEN** the record is not saved and they are told the purchase date cannot be in the future

### Requirement: Record notes
The system SHALL allow the user to add free-text **notes** of up to 1,000 characters about each record (for example limited edition, colored vinyl, signed, or remarks about defects).

#### Scenario: Notes too long
- **WHEN** the user writes notes longer than 1,000 characters
- **THEN** they are told the limit and the excess text is not accepted

### Requirement: Valid release year
The system SHALL only accept as release year a year between 1948 and the current year.

#### Scenario: Year in the future
- **GIVEN** the current year is 2026
- **WHEN** the user enters 2030 as the release year
- **THEN** the value is rejected and they are told the accepted range

#### Scenario: Year before the modern vinyl record
- **WHEN** the user enters 1930 as the release year
- **THEN** the value is rejected and they are told the accepted range

### Requirement: Cover photo
The system SHALL allow the user to add, replace or remove a cover photo for each record, either taking it on the spot or choosing an image they already have. The photo is optional.

#### Scenario: Replacing the photo
- **GIVEN** a record that already has a cover photo
- **WHEN** the user chooses a new photo and saves
- **THEN** the record shows the new photo and the previous one is no longer shown

#### Scenario: Removing the photo
- **WHEN** the user removes a record's photo and saves
- **THEN** the record is shown with the generic image
