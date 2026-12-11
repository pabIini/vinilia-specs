# business/condition-grading Specification

## Purpose

Defines how the condition of each record is graded: the disc and the cover separately, on the eight-level collector-market scale derived from the Goldmine scale, with the cover-only options and the recommendation to grade conservatively.

## Requirements

### Requirement: Separate grading of disc and cover
The system SHALL require every record to have two independent grades: one for the condition of the **disc** (the vinyl itself) and one for the condition of the **cover** (the outer sleeve or jacket). If the release has several discs, the disc grade reflects the condition of the worst disc.

#### Scenario: Different grades
- **WHEN** the user grades the disc as NM and the cover as VG
- **THEN** the record stores both grades separately and shows them together, for example "Disc: NM / Cover: VG"

#### Scenario: Missing grade
- **WHEN** the user tries to save a record with the disc graded but not the cover
- **THEN** the record is not saved and the user is asked to grade the cover

#### Scenario: Multi-disc release
- **GIVEN** a double album whose first disc is in NM condition and whose second disc is in VG condition
- **WHEN** the user grades it
- **THEN** the applicable disc grade is VG

### Requirement: Standard grading scale
The system SHALL use, for both the disc and the cover, the collector market's standard grading scale, derived from the Goldmine scale, with eight levels ordered from best to worst: M (Mint), NM or M- (Near Mint), VG+ (Very Good Plus), VG (Very Good), G+ (Good Plus), G (Good), F (Fair) and P (Poor). Each level is shown with its abbreviation, its name and its description.

#### Scenario: Choosing a grade from the scale
- **WHEN** the user grades the condition of the disc
- **THEN** they can only choose one of the eight levels of the scale
- **AND** they can read each level's description before choosing

#### Scenario: Order of the levels
- **WHEN** the levels of the scale are shown
- **THEN** they appear ordered from best (M) to worst (P)

### Requirement: Grade M (Mint)
The system SHALL describe grade M as follows. Disc: perfect, unplayed and without any marks; usually still sealed. Cover: perfect, with no wear, creases or marks at all. This grade is used very rarely.

#### Scenario: Viewing grade M
- **WHEN** the user views the description of grade M
- **THEN** they see that it means a perfect, unused disc and cover

### Requirement: Grade NM or M- (Near Mint)
The system SHALL describe grade NM as follows. Disc: practically perfect, may have been played very little and has no visible marks except, at most, a minimal one that does not affect the sound. Cover: almost perfect, with no noticeable wear, no writing and no stickers.

#### Scenario: Viewing grade NM
- **WHEN** the user views the description of grade NM
- **THEN** they see that it means an almost perfect record, barely played

### Requirement: Grade VG+ (Very Good Plus)
The system SHALL describe grade VG+ as follows. Disc: light signs of use, such as fine marks that do not noticeably affect listening; a well cared-for record. Cover: light wear, such as a small crease or slight scuffing on the edges.

#### Scenario: Viewing grade VG+
- **WHEN** the user views the description of grade VG+
- **THEN** they see that it means a record with light signs of use that do not affect listening

### Requirement: Grade VG (Very Good)
The system SHALL describe grade VG as follows. Disc: visible surface marks and scratches heard as background noise or clicks in quiet passages, without preventing enjoyment of the music. Cover: visible wear, such as worn edges, ring wear from the disc, some writing or stickers, or small seam splits.

#### Scenario: Viewing grade VG
- **WHEN** the user views the description of grade VG
- **THEN** they see that it means a record with visible wear and some audible noise

### Requirement: Grade G+ (Good Plus)
The system SHALL describe grade G+ as follows. Disc: heavy use with constant background noise, but it plays from start to finish without skipping. Cover: marked wear, partly split seams, writing or stickers, discoloration.

#### Scenario: Viewing grade G+
- **WHEN** the user views the description of grade G+
- **THEN** they see that it means a heavily used record that still plays without skipping

### Requirement: Grade G (Good)
The system SHALL describe grade G as follows. Disc: a lot of noise and wear; it plays without skipping, but the listening experience is clearly affected. Cover: very worn, with tears, stains or loose parts, although it keeps its shape.

#### Scenario: Viewing grade G
- **WHEN** the user views the description of grade G
- **THEN** they see that it means a record with heavy wear and clearly affected listening

### Requirement: Grade F (Fair)
The system SHALL describe grade F as follows. Disc: badly worn, may skip or repeat; only worth keeping as a placeholder until a better copy is found. Cover: badly damaged, with missing parts or major tears.

#### Scenario: Viewing grade F
- **WHEN** the user views the description of grade F
- **THEN** they see that it means a badly worn record that may skip

### Requirement: Grade P (Poor)
The system SHALL describe grade P as follows. Disc: cracked, warped or constantly skipping; practically unusable for listening. Cover: destroyed; barely useful to identify the record.

#### Scenario: Viewing grade P
- **WHEN** the user views the description of grade P
- **THEN** they see that it means a practically unusable record

### Requirement: Special options for the cover
The system SHALL allow the cover, instead of a level of the scale, to be graded as **Generic sleeve** (the disc is in a plain sleeve with no design of its own, not the original) or **No cover** (the disc has no outer sleeve). These options are not available for the disc.

#### Scenario: Record without a cover
- **WHEN** the user registers a single that only has the disc and grades the cover as "No cover"
- **THEN** the record is saved and shows "Cover: No cover"

#### Scenario: Option not available for the disc
- **WHEN** the user grades the condition of the disc
- **THEN** the options "Generic sleeve" and "No cover" are not offered

### Requirement: Conservative grading recommendation
The system SHALL remind the user, when grading, that the usual market practice when in doubt is to choose the lower grade, and that grade M (Mint) is reserved for unplayed records.

#### Scenario: Grading help
- **WHEN** the user opens the grading help
- **THEN** they see each level's description and the recommendation to choose the lower grade when in doubt
