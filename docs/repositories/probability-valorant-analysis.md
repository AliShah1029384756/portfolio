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


## Direct source audit — 25 December 2026

Inspected `main.R` and `test.R` in addition to the README. Static review only.

- `main.R` starts with `data <- valo`, but the repository folder contains only README, `main.R` and `test.R`; no dataset file or `Picture2.png` is included. It also references `valoo`, `all_region`, `asiaPacific`, `europe`, `northAmerica`, `latinAmerica`, `brazil` and `korea` without defining/loading them in the app script. A clean standalone launch is therefore not established and is likely to fail during output rendering unless these objects are supplied externally.
- README run command says `Rscript main.R`; however `shinyApp()` is created at the end and no explicit `shiny::runApp()`/deployment instructions are provided. This command is not a verified launch workflow.
- The input score formula in `datasetInput` is hard-coded; it is not a call to the regression model built in `test.R`. The app's `output$guess` refers to unscoped names (`head_per`, `win_per`, `kd`, `acs`, `dpr`) that are not defined in `main.R` and writes to a different, unreferenced output ID.
- `guess` is initialized globally to 0 and the normal-curve plot draws its red marker from that global value, not the user's reactive prediction. `datasetInput` uses `print(guess)` as its final expression, causing server-side console output as well as a returned value.
- Prediction inputs are not bounded or validated for missing/non-finite values. The score coefficients and interpretation (closer to mean or above mean implies particular rank categories/smurfing/boosting) are not supported by a documented training/evaluation pipeline in the inspected app.
- `test.R` calls `write.csv(valo)` before defining or loading `valo`, and later references numerous objects (`all_region`, regional buckets, `winbrak2`, `valoo`) that are not created consistently in the visible script. It includes exploratory/unfinished code and a hard-coded final global bin count; reproducible execution is not established.
- `test.R` fits `lm()` to `chances` using columns in a data frame, but the deployed Shiny app does not load or use that fitted model. No train/test split, cross-validation, error metric, calibration, or external validation is documented in the inspected files.
- Region plots and numeric summaries depend on the missing dataset and expected column names. No schema, data-cleaning procedure, missing-value handling, or source/licence details are supplied in the repository folder.

**Boundary:** This is a group coursework prototype for R/Shiny-based exploratory visualization and an experimental score/rank interface. The source does not establish a reproducible dataset pipeline or validated predictive model. No R execution, dependency installation, statistical test, app launch, model evaluation or attribution verification was performed. Team member names are present in source, but individual contribution remains unknown.
