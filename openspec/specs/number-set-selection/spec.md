# number-set-selection Specification

## Purpose

How a teacher chooses the numbers that go on a worksheet wherever the form offers a set of
checkboxes (tafels, delen, splitsen), from opening the page to restoring that choice from a link.

## Requirements

### Requirement: Every checkbox set can be selected or cleared at once
Every set of number checkboxes SHALL come with an `Alles` button that selects the type's full
practice set and a `Niets` button that clears the selection. Neither button SHALL generate a
worksheet or change the URL. The practice sets are tables 1 to 10, divisors 1 to 10, and splitsen
numbers 1 to 20.

#### Scenario: Selecting all
- **WHEN** the teacher presses `Alles` on the tafels, delen or splitsen page
- **THEN** exactly that page's practice set is ticked
- **AND** the URL does not change

#### Scenario: Selecting all after ticking table 0
- **WHEN** table 0 is ticked and the teacher presses `Alles`
- **THEN** table 0 is no longer ticked

#### Scenario: Clearing
- **WHEN** some numbers are ticked and the teacher presses `Niets`
- **THEN** no number is ticked
- **AND** the URL does not change

### Requirement: No number is selected on a fresh form
The system SHALL show the tafels, delen and splitsen forms with nothing ticked when the page URL
carries neither a worksheet seed nor that type's number selection.

#### Scenario: Opening a page from the menu
- **WHEN** a teacher opens `/sommen/tafels`, `/sommen/delen` or `/sommen/splitsen`
- **THEN** no checkbox is ticked
- **AND** no worksheet is shown

#### Scenario: Practising a single number
- **WHEN** a teacher opens one of these pages, ticks only 7 and presses `Maak oefenblad`
- **THEN** every exercise on the worksheet uses 7

#### Scenario: Unrelated parameters on the page URL
- **WHEN** the page URL has parameters but no seed and no number selection, such as a tracking
  parameter
- **THEN** no checkbox is ticked

### Requirement: An empty selection is a hint, not an error
While no number is selected, the system SHALL disable `Maak oefenblad` and SHALL show the
selection message next to the checkboxes in neutral, non-error styling. The message is
`Kies minstens één tafel.` for tafels and `Kies minstens één getal.` for delen and splitsen.

#### Scenario: Nothing selected
- **WHEN** no number is ticked
- **THEN** `Maak oefenblad` is disabled
- **AND** the message is shown in neutral styling

#### Scenario: First number ticked
- **WHEN** the teacher ticks a number
- **THEN** the message disappears
- **AND** `Maak oefenblad` is enabled if the rest of the form is valid

### Requirement: Links restore the number selection
The system SHALL restore the selection from a link that carries one, and SHALL read a worksheet
link without a selection as the type's previous default: tables 1 to 10, divisors 1 to 10, or
splitsen numbers 5 to 10.

#### Scenario: Shared worksheet link
- **WHEN** a teacher opens a worksheet link that selects only 7
- **THEN** only 7 is ticked and the worksheet uses 7

#### Scenario: Worksheet link without a selection
- **WHEN** a link has a seed `s` and no number selection
- **THEN** the type's previous default is ticked and the worksheet uses it
