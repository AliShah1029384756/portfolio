# Probability & Statistics — Valorant Leaderboard Analysis

> **Record status:** README and main R source inspected; data availability and reproducible runtime remain unverified.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Probability%20Semester%20Project

## Identity and attribution

- **Deliverable:** Group semester project using R/Shiny for statistical analysis and interactive visualization of Valorant leaderboard data.
- **Team status:** README/source identify this as a group project. Contributor names are recorded in the source; individual responsibilities and the user's specific contribution: **Unknown — verify**.

## Product summary

An interactive statistical-analysis application intended to explore Valorant leaderboard performance across regions and compare player metrics, with a rank-category prediction interface.

## Verified source scope

The README and `main.R` identify:
- R and Shiny application structure.
- shinythemes and ggplot2 dependencies.
- Regional comparisons for win percentage and headshot percentage.
- Visual comparisons of leaderboard statistics.
- Input fields for headshot percentage, win percentage, damage per round, average combat score and kill/death ratio.
- A prediction/result visualization workflow.
- README describes a Valorant leaderboard dataset with more than 85,000 entries; dataset size and provenance are not independently verified here.

## Technology

- R.
- Shiny.
- shinythemes.
- ggplot2.

## Data and model limitations

- The inspected script begins with `data <- valo`; the source folder listing does not show a bundled dataset file. How the `valo` object is loaded/provisioned must be verified before claiming the app runs independently.
- The prediction logic and statistical validity have not been reviewed or validated.
- Do not claim reliable player-rank prediction, causal conclusions or generalizable competitive insights.
- Dataset licensing, provenance, collection date and cleaning steps: **Unknown — verify**.

## Remaining verification

1. Locate and document the source/provenance of the Valorant dataset.
2. Confirm how `valo` is loaded and whether the app starts from a clean environment.
3. Install R dependencies and run the Shiny application.
4. Validate plots, statistical calculations and prediction logic.
5. Confirm team attribution and the user's contribution.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for stated analysis interface; low for data reproducibility and prediction validity.

## Change log

- 2026-12-23 — Initial record created from README, source folder listing and main R script inspection.
