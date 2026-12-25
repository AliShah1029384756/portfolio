# Bank Testing

## Role

Java/JUnit testing project demonstrating automated testing practices rather than a typical product application.

## Technical Highlights

- JUnit 5
- Data-driven testing
- CSV/Excel-based test data
- Parallel test execution
- Test suites
- JaCoCo coverage
- Approximately 92 tests and ~91% line coverage were documented during the audit

## Repository Quality

README and Maven configuration were already strong. `.gitignore` correctly excludes build output such as `target/`, and no meaningful unfinished-code marker was found in the actual project source during the audit.

## Decision

No unnecessary code changes were made. The repository was intentionally frozen because the existing implementation already provided good testing depth and further cosmetic changes were not justified.

## Portfolio Position

**Medium-high technical value.** Strong supporting project for software quality, testing discipline, automation, and Java tooling.

## Status

**FROZEN / AUDITED**

## Repository hygiene verification update — 25 December 2026

A fresh recursive Git tree and direct source/report inspection identified one correction to the earlier repository-quality note:
- `.gitignore` contains `target/`, but generated JaCoCo report artifacts under `target/site/jacoco/` are nevertheless present in the tracked repository tree. Ignore rules do not untrack files that were already committed.
- The checked-in JaCoCo HTML/CSV report records **91% overall line coverage and 84% overall branch coverage**; the `com.bank` package reports 96% line and 87% branch coverage. These are values in the committed report, not a fresh test run in this review.
- README reports 92 test cases and 0 failures; the README has now explicitly labelled those as README-reported values rather than a fresh result. The checked-in report confirms coverage figures but does not independently prove the current test suite passes on a clean environment.
- This is a repository-hygiene/documentation correction, not a reason to reopen the frozen implementation or alter application code.

**Recommended optional cleanup:** remove generated `target/` artifacts from Git tracking while retaining `.gitignore`, and regenerate reports locally/through CI when needed. The source repository README was updated to clarify the reported-versus-rerun test/coverage boundary. No application source was changed and no tests were executed for this update.
