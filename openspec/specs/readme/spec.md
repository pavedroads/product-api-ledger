# readme Specification

## Purpose

What somebody sees first who opens this repository, and what keeps it true when the app changes.

## Requirements

### Requirement: The README opens with a drawing of the app

Above its first heading the README SHALL show a drawing of the app: each component, what it keeps, who calls it, and whom it calls. Whoever changes this in `app.yaml` SHALL change the drawing and its picture in the same pull request.

#### Scenario: The whole app is in the drawing

- **WHEN** somebody adds a component, a resource or a neighbour to `app.yaml`, and leaves the drawing as it was
- **THEN** the test fails, and names what is missing

#### Scenario: The book gets one more table

- **WHEN** a step in `tables/` makes a table that the drawing does not name
- **THEN** the test fails, and names the table
