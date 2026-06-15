# First Try Execution Plan

## Objective

Ship a first usable version of the meetup table assignment tool as a single HTML page with included JavaScript, suitable for GitHub Pages and optimized for TV display with a connected PC.

## Current State

- The repository contains product notes, design notes, and an execution plan.
- The core product goal is documented in `docs/product-specs/main-goal.md`.
- The implementation direction is documented in `docs/design-docs/implementation-notes.md`.
- `README.md` and `AGENTS.md` reflect the current product and UX decisions.
- There is one visual reference in `docs/references/Table Rotation Dashboard [Min. 3- Max 4] BELL.html`.
- No application page has been built yet.
- No final data schema or UI implementation exists yet.
- User decisions collected on 2026-06-15 define the current baseline.

## Confirmed Scope

- Input: list of participant names
- Input: list of table titles
- Input: configurable planned number of rounds
- Derived value: number of tables comes from the number of table titles
- Action: generate assignments for each round
- Constraint: distribute people as evenly as possible across tables
- Goal: maximize useful encounters between participants across rounds
- Persistence: save participant list, table titles, planned round count, current round, and round data in browser storage
- Delivery: single HTML page with included JavaScript
- Hosting target: GitHub Pages
- Round assignments must be editable and savable
- Destructive actions must require confirmation
- UI copy should be bilingual, with French and English together in parentheses

## Display Context

The main display is intended for a TV screen.

The public view should show only the current round and should optimize for long-distance readability.

Confirmed public-view rules:

- show one round at a time
- show left and right navigation between rounds
- show large table cards with participant names
- do not show a preview of other rounds
- keep a settings gear icon visible for the operator

## Out Of Scope For First Try

- Backend or shared persistence across devices
- Authentication
- Multi-page app structure

## Visual Direction

Use inspiration from the reference file only for colors and font, not layout or structure.

Reference signals extracted from `docs/references/Table Rotation Dashboard [Min. 3- Max 4] BELL.html`:

- deep background purple: `#1A0937`
- main accent purple: `#925CFF`
- darker accent / hover purple: `#7A4FE6`
- light text: `#FFFFFF`
- layered dark translucent surfaces based on `rgba(26, 9, 55, ...)`

Implementation note:

- keep the palette, but create a different interface design from the reference
- chosen font stack for first implementation: `"Trebuchet MS", Arial, sans-serif`

## Proposed First Implementation

Build one `index.html` page that contains:

- a TV-friendly main display view
- a large title for the current round
- left and right controls to navigate rounds
- a grid of table cards for the selected round
- a persistent gear icon
- an operator configuration panel opened from the gear icon

The operator panel should contain:

- a textarea for participant names, one per line
- a textarea for table titles, one per line
- a numeric field for planned number of rounds
- a button to generate assignments
- a button to reshuffle from scratch
- a button to clear saved data
- a visual editing surface for generated rounds

## Assignment Logic

Proposed base algorithm:

1. Normalize participant names by trimming lines and removing empty entries.
2. Normalize table titles by trimming lines and removing empty entries.
3. Generate round 1 using a balanced shuffle.
4. For later rounds, use prior history to maximize new encounters.
5. Keep table sizes as balanced as possible in every round.

Example with 10 people and 3 tables:

- base size = 3
- remainder = 1
- final table sizes = 4, 3, 3

This satisfies the balancing requirement.

## Round Generation Rules Confirmed

The product goal for all rounds is to maximize useful encounters between participants.

Confirmed generation priorities:

1. For each round, maximize mixing between people as much as possible.
2. A participant should avoid revisiting the same table when the number of tables and rounds makes that feasible.
3. Round 3 and later should prioritize tables not yet visited by each participant.
4. More broadly, each person should visit all tables and meet as many different people as possible.

Implementation consequence:

- the generator should not treat later rounds as independent random shuffles
- it should use prior round history to build the next rounds
- the scoring should prioritize:
  - unvisited tables first
  - new tablemates second
  - balanced table sizes throughout

Proposed implementation approach:

1. Generate round 1 with a simple balanced shuffle.
2. For each next round, assign each participant to a table using a score that penalizes:
   - tables already visited by that participant
   - tablemates already frequently seen by that participant
   - imbalance in table sizes
3. If no perfect assignment exists, choose the best available balanced assignment.

## Storage Plan

Use `localStorage` with a small JSON payload.

Proposed saved fields:

- `participantNames`
- `tableTitles`
- `plannedRoundCount`
- `currentRoundIndex`
- `roundAssignments`
- `lastUpdatedAt`

Note:

- round assignments are meant to be editable and then persisted locally

## Proposed File Plan

- `index.html`: app markup, embedded CSS, embedded JavaScript

Optional if needed later:

- `docs/design-docs/ui-notes.md`

## Execution Steps

1. Build the first `index.html`.
2. Implement input normalization and validation.
3. Implement balanced round 1 generation.
4. Implement editable multi-round data structures.
5. Implement history-aware round generation.
6. Implement browser persistence with `localStorage`.
7. Implement the TV-oriented public display view.
8. Implement the operator configuration panel.
9. Apply the agreed visual direction using the reference palette and chosen font only.
10. Add confirmation prompts before destructive actions.
11. Manually test basic flows:
   - first load
   - generate assignments
   - edit assignments and save them
   - reload page and verify persistence
   - clear data
   - different table-title counts
   - different round counts
   - uneven participant counts
   - destructive confirmations
   - round navigation on the public view
12. Update docs if implementation decisions diverge from this plan.

## Risks And Gaps

- The exact optimization strategy for later rounds still needs an implementation choice.
- With some combinations of participant count, table count, and round count, it may be mathematically impossible to avoid repeated table visits or repeated tablemates entirely.
- TV readability will depend on how many participants must fit inside each table card.
- The target GitHub Pages path is not yet defined. If this repo is served from a project site rather than a user site, relative asset assumptions should stay simple.

## Answered Product Decisions

- Store names, table titles, planned round count, and generated rounds.
- Rounds can be edited and saved.
- Participant input is one name per line.
- Table input is one title per line.
- Destructive operations require confirmation.
- UI is bilingual, with French and English together in parentheses.
- Font choice is delegated to implementation.
- Later rounds should maximize mixing between people.
- The generator should avoid repeated table visits when feasible.
- The generator should prioritize unvisited tables for each participant.
- The broader goal is for each person to visit all tables and meet as many different people as possible.
- The TV should display only the current round.
- The settings control is a gear icon that stays visible.
- Generated rounds should be editable through visual table cards.

## Remaining Implementation Assumptions

If no further product constraints are added, implementation can assume:

- later rounds use history-aware generation
- unvisited tables are prioritized over purely random placement
- repeated tablemates are minimized when possible
- impossible-perfect cases fall back to the best balanced solution found
- the operator panel is separate from the public display emphasis
