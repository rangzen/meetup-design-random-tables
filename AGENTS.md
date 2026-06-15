# AGENTS

## Project Goal

This project is a browser-based tool that:

- accepts a list of participant names
- accepts a list of table titles
- accepts a planned number of rounds
- generates assignments for each round
- keeps groups as even as possible
- maximizes useful mixing between participants across rounds

The number of tables comes from the number of table titles provided by the user.

## Product Rules

- generated rounds can be edited and saved
- the generator should avoid repeated table visits when feasible
- the generator should prioritize unvisited tables for each participant
- the generator should try to maximize new encounters between participants
- destructive actions must require confirmation
- participant input is one name per line
- table input is one title per line
- UI copy is bilingual, with French and English together in parentheses

## Display Constraints

- the app is designed for TV display with a connected PC
- the public view shows only the current round
- the public view uses left and right navigation between rounds
- no preview of the next round is shown in the main display
- the settings control is always visible as a gear icon
- the settings panel is an operator-facing editing surface, not part of the public presentation

## Technical Direction

- build it as a single HTML page with included JavaScript
- target GitHub Pages for hosting
- store participants, table titles, planned rounds, and generated round assignments in browser storage
- use a history-aware generation strategy for later rounds
