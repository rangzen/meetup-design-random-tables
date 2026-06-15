# Implementation Notes

## Delivery Format

The application should be a single HTML page with included JavaScript.

This page is intended to be published on GitHub Pages.

## Information Model

The page should manage:

- a list of participant names
- a list of table titles
- a planned number of rounds
- generated round assignments

The number of tables is derived from the number of table titles.

## Functional Direction

The page should allow the user to:

- enter or paste participant names, one name per line
- enter or paste table titles, one title per line
- choose the planned number of rounds
- generate assignments for every round
- navigate between rounds
- edit generated assignments
- save the current plan locally

The generation logic should be history-aware for later rounds.

It should try to:

- keep tables balanced
- maximize new encounters between people
- avoid repeat table visits when possible
- prioritize unvisited tables for each participant

## Interaction Model

The application has two clear layers.

### Public Display View

This is the main view intended for the TV screen.

It should show only:

- the current round
- left and right navigation between rounds
- the list of tables for the selected round
- the participants assigned to each table

This view should optimize for long-distance readability:

- large round title
- large table titles
- large participant text
- strong contrast
- simple layout
- no preview of other rounds

### Operator Configuration View

A persistent gear icon should remain visible.

Activating it should open an operator-facing configuration panel used to:

- edit participants
- edit table titles
- edit round count
- generate or regenerate the plan
- review generated rounds
- edit generated rounds visually
- save changes

This configuration area should not be designed as the primary public display surface.

## Visual Direction

Take inspiration from `docs/references/Table Rotation Dashboard [Min. 3- Max 4] BELL.html` only for colors and font direction, not for layout.

Reference palette and typography direction:

- deep background purple: `#1A0937`
- main accent purple: `#925CFF`
- darker accent purple: `#7A4FE6`
- light text: `#FFFFFF`
- translucent dark surfaces based on `rgba(26, 9, 55, ...)`
- chosen font stack: `"Trebuchet MS", Arial, sans-serif`

The resulting layout should feel intentional and presentation-friendly rather than dashboard-like.

## Browser Storage

The application should save the following data in browser local storage:

- participant names
- table titles
- planned round count
- current round index
- generated round assignments
- last update timestamp

This storage is local to the browser only.

## Safety And Editing

Generated rounds are editable.

Destructive actions must require confirmation, including cases such as:

- clearing all saved data
- regenerating a plan that would overwrite edited rounds
- replacing the current saved state

## Scope

The initial scope remains intentionally small in platform terms:

- one HTML page
- included JavaScript
- no backend
- no server-side persistence
- no authentication
