# Meetup Design Random Tables

GitHub Pages: https://rangzen.github.io/meetup-design-random-tables/

Small web tool for meetup organizers to generate and display participant assignments across multiple table rounds.

## Goal

The app takes:

- a list of participant names
- a list of table titles
- a planned number of rounds

The number of tables is derived from the number of table titles.

The app then generates table assignments for each round while trying to:

- keep groups as balanced as possible
- maximize mixing between participants
- avoid sending a participant back to the same table when possible
- prioritize tables not yet visited by each participant

Generated rounds can be edited manually and saved locally in the browser.

## Product Direction

- built as a single HTML page with included JavaScript
- intended for publication on GitHub Pages
- stores participant list, table titles, planned rounds, and generated rounds in browser storage
- bilingual UI copy with French and English together in parentheses
- destructive actions require confirmation

## Display Direction

The app is meant to be shown on a TV screen connected to a PC.

The main view should focus on the current round only:

- large round title
- left and right navigation between rounds
- large table cards with participant lists
- no preview of other rounds in the public display view

A persistent settings icon opens an operator configuration panel used to:

- edit participants
- edit table titles
- set the number of rounds
- generate or regenerate the plan
- edit generated round assignments

## GitHub Pages

The repository includes a GitHub Actions workflow at `.github/workflows/deploy-pages.yml` to publish the site to GitHub Pages.

To enable it on GitHub:

1. push the repository to GitHub
2. keep the default branch as `main` or adjust the workflow trigger if needed
3. in `Settings > Pages`, set `Source` to `GitHub Actions`

Each push to `main` will redeploy the single-page app.
