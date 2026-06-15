# Main Goal

## Product Goal

Build a small tool that:

- takes a list of participant names
- takes a list of table titles
- takes a planned number of rounds
- generates participant assignments for each round
- keeps the groups as balanced as possible across tables

The number of tables is determined by the number of table titles provided.

## Experience Goal

The purpose of the tool is to generate encounters between people.

Across rounds, the generator should try to:

- maximize mixing between participants
- avoid sending a participant back to the same table when possible
- prioritize tables not yet visited by each participant
- help each person visit all tables and meet as many different people as possible

Perfect optimization may not always be possible depending on the number of people, tables, and rounds, but the tool should aim for the best available balanced solution.

## Editing And Persistence

The generated rounds are not final or locked.

Users must be able to:

- edit generated round assignments
- save the edited result locally in the browser
- regenerate the plan later if needed

Destructive actions such as replacing or clearing an existing plan must require confirmation.

## Display Context

The application is intended to be shown on a TV screen with a PC connected.

The main public view should show only the currently selected round.

That public view should emphasize:

- the current round title
- left and right navigation between rounds
- the list of tables for the selected round
- the participants assigned to each table

It should not show previews of other rounds in the main display.

## Configuration Model

The page should keep a visible settings gear icon.

That settings control opens an operator-facing configuration and editing area where the user can:

- edit participant names
- edit table titles
- choose the planned number of rounds
- generate or regenerate rounds
- edit generated rounds
- save changes locally

## Reusability Requirement

The tool must not be hardcoded for 3 tables or 3 rounds.

It should remain reusable for different meetup formats by deriving the number of tables from the provided table titles and by allowing a configurable round count.
