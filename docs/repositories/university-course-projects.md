# University Course Projects

## Role

Academic archive containing a broad collection of university/course projects across computer science domains.

## Purpose

This repository preserves the breadth of the university project portfolio in one place. It is an archive/collection rather than the primary showcase for every individual project.

## Domains Represented

- Systems programming
- Networking
- Databases
- Compilers
- Algorithms
- Web development
- Other academic/coursework areas

## Important Relationship

Several projects in this collection also have dedicated standalone repositories. When that happens:

- Standalone repository = primary showcase
- Collection repository = academic archive/reference

Do not duplicate improvement work simply because the same project exists in both places.

## Audit Decision

README was already sufficiently strong and generated compiler artifacts produced false-positive `TODO` search results. No broad code changes were justified.

## Portfolio relevance (qualitative context only — not a formal score)

Useful as an academic breadth archive; not intended to replace individual featured project records. This is not a formal ranking. The strongest standalone projects should be linked from the final profile instead of asking recruiters to inspect the entire archive.

## Status

**FROZEN / ACADEMIC ARCHIVE**


## Taxonomy and ecosystem relationships

- **Primary category:** University & Coursework.
- **Secondary tags:** Academic archive, multi-semester coursework, systems, networking, databases, compilers, algorithms, optimization.
- **Canonical repository:** https://github.com/AliShah1029384756/university-course-projects
- **Related presentation layer:** [University Course Projects Hub](https://alishah1029384756.github.io/university-course-projects-hub/).
- **Canonical role:** Folder-level academic evidence/archive. Standalone project repositories remain the primary deep-dive source when a project has its own repository; the archive is not a second copy to improve independently.
- **README-reported scope:** 16 course projects across core CS domains. This count should be reconciled against the actual directory and hub before being treated as final.
- **Demo/case-study rule:** Browser previews and portfolio case studies are linked evidence assets; they are not automatically additional project records. State clearly when a preview simulates rather than runs the original implementation.
- **Formal ranking:** Not assigned under the central ranking framework; previous qualitative archive positioning is not a verified score.
- **Remaining checks:** Reconcile folder inventory, project ownership/teamwork, course/semester metadata, individual standalone repositories and demo limitations.

## Source reconciliation — University academic archive (25 December 2026)

### Repository structure verified

Re-fetched `university-course-projects/README.md` and the recursive default-branch tree. The archive index declares 16 coursework/archive entries; the current tree contains 16 corresponding top-level project folders. The README's “16 course projects” badge and folder inventory align.

| Archive folder | Canonical record | Relationship / attribution boundary |
|---|---|---|
| Banking System | [banking-system-os-simulation.md](banking-system-os-simulation.md) | Academic OS/OOP project; standalone primary showcase is not confirmed in this mapping. Individual contribution still unknown. |
| Inventory Management System | [inventory-management-system.md](inventory-management-system.md) | C++ OOP coursework; separate record includes synthetic sample-data remediation and plain-text password limitation. |
| Student Management System | [student-management-system-coursework.md](student-management-system-coursework.md) | C++ coursework; browser demo is an adaptation, not the original executable. |
| Discrete Project | [discrete-mathematics-project.md](discrete-mathematics-project.md) | Four C++ exercises; group label is in README, individual role unknown. |
| ECommerce Database | [ecommerce-database-desktop.md](ecommerce-database-desktop.md) | C# WinForms/Oracle desktop coursework. |
| Retail Management System | [retail-management-system.md](retail-management-system.md) | C# WinForms/Oracle coursework; source remediation recorded separately. |
| ECommerce Website | [ecommerce-website.md](ecommerce-website.md) | Archive copy related to standalone `ecommerce-website` repository; standalone repository is primary technical showcase. |
| P2P Communication System | [p2p-communication-system.md](p2p-communication-system.md) | Archive copy related to standalone `p2p-communication-system` repository; standalone is primary showcase. |
| Computer Networks | [computer-networks-multiplayer-chess.md](computer-networks-multiplayer-chess.md) | Networked multiplayer chess coursework; separate from the other Chess Game folder. |
| Chess Game | [chess-game.md](chess-game.md) | Separate multiplayer chess coursework record; do not merge with Computer Networks project without source/identity evidence. |
| Compiler Project | [compiler-project.md](compiler-project.md) | Compiler-design coursework; standalone `compiler-project` repository is primary technical showcase. |
| Operations Research | [operations-research-algorithms.md](operations-research-algorithms.md) | Algorithm collection; distinct from Bus Schedule Optimizer. |
| Bus Schedule Optimizer | [bus-schedule-optimizer.md](bus-schedule-optimizer.md) | Archive copy related to standalone `bus-schedule-optimizer` repository. |
| Probability Semester Project | [probability-valorant-analysis.md](probability-valorant-analysis.md) | Group R/Shiny analysis; exact individual contribution unknown. |
| Artificial Intelligence Project | [artificial-intelligence-coursework.md](artificial-intelligence-coursework.md) | DOCX/report-only coursework artifact; report contents and authorship not yet verified. |
| Snake Game | [snake-game-external-source.md](snake-game-external-source.md) | Third-party x86 Assembly source credited in its own header; not personal authorship or portfolio achievement. |

### Reconciliation findings

- The README's 16-entry project index matches the 16 project folders in the current tree.
- All 16 folders now have a corresponding canonical archive record file. This is record coverage, not proof of 16 independently authored products or completed quality audits.
- At least four folders have clearly related standalone repositories (ECommerce Website, P2P Communication System, Compiler Project, Bus Schedule Optimizer); their archive copies are not additional projects.
- Computer Networks and Chess Game remain separate records; verify their distinct course scope/source history before any merge.
- Snake Game is explicitly third-party credited source and excluded from personal project achievement claims.
- Banking, Inventory, Student Management, Discrete, ECommerce Database, Retail Management, Operations Research, Probability and AI coursework still require individual contribution/assessment evidence where their records say “Unknown — verify”.
- The current README says “Last verified: April 3, 2026”; the 25 December reconciliation verifies the README/tree relationship, not the accuracy of every historical course fact.

### Next actions

1. Inspect the Artificial Intelligence DOCX report before describing its subject, methods or outcome.
2. Resolve the user's individual/team role for group-labelled coursework from available source/report evidence; do not guess.
3. Keep runtime/build/database validation separate from archive mapping and record coverage.
4. Review whether the separate Chess Game and Computer Networks multiplayer chess folders are distinct deliverables or historical copies before portfolio ranking.

## Chess-folder identity clarification — 25 December 2026

A follow-up comparison of the canonical Chess Game record and the current archive README/tree resolves the earlier open question:

- `university-course-projects/Chess Game/` is the archive copy of the standalone `chess-game` repository. The existing canonical record reports matching Git blob SHAs for README, server.js, package.json, package-lock.json and public directory. Count these as one project in two storage locations, not two projects.
- `university-course-projects/Computer Networks/CN_proj/` is a separate implementation with its own `app.js`, package manifest, EJS views, validation helper and tests. Its documented scope expands to named rooms, player/spectator seats, room chat and server-authoritative board updates.
- Both are chess/networking coursework, but the source structure and feature scope support keeping separate technical records. This does not establish the user's individual contribution or prove both were separate graded submissions; attribution/coursework context still requires evidence.
- Portfolio counting rule: one canonical Chess Game project plus one separate CN multiplayer chess implementation; archive duplicates are not additional projects.

### Coursework evidence cross-check — 25 December 2026

README-level scope was rechecked for Banking System, Inventory Management, Student Management, ECommerce Database, Retail Management, Operations Research and AI coursework. The canonical records now distinguish documented feature inventories from verified personal contribution, team attribution, compilation and runtime behavior.

- Banking: documented C++ OS simulation combining account operations, Round Robin scheduling, memory/FAT and I/O/IPC demonstrations.
- Inventory: documented role-based C++ file-backed coursework app; README requests group roll numbers, but actual membership/contribution remains unverified. Plaintext password storage remains a coursework-only security limitation.
- Student Management: documented C++ record viewing/insertion/update plus report; attribution and runtime remain unverified.
- ECommerce Database: documented C# WinForms/Oracle workflows; reconstructed Product_Form code-behind is a labelled repair, not recovered original author code, and live-schema validation remains outstanding.
- Retail Management: documented C# WinForms/Oracle workflows. The folder's EduConnect HTML/CSS/JS scaffold is explicitly unrelated legacy material and is excluded from this project's scope.
- Operations Research: README lists Python and C++ versions covering 11 educational algorithm topic groups; numerical correctness and individual/team contribution remain unverified.
- AI coursework: report binary was retrieved but not reliably text-extracted; its actual subject, methods, results and attribution remain unknown. No AI product/model claim is justified.

This is a source-documentation pass, not a build, database, or runtime test. See each linked canonical record for limitations and next verification steps.

## Additional archive and workflow review — 2026-12-25

Reviewed the current README and `.github/workflows/p2p-validation.yml`.

- The README lists 16 coursework entries and clearly marks Snake Game as third-party reference source, not owner-authored work. Preserve this attribution and do not count it as a personal software project.
- The P2P workflow runs dependency installation, `npm audit fix`, an audit summary, tests and a React build when relevant paths change. On success it commits and pushes an updated lockfile back to the repository.
- That automation declares `permissions: contents: write`; this is broader than read-only CI and is required by the workflow's self-committing lockfile step. Keep the workflow limited to trusted branches/events and review dependency changes before relying on its output. The workflow's `npm audit fix` is not a substitute for manual review of breaking upgrades or unresolved advisories.
- The README says “Last verified: April 3, 2026”; treat that as a stale self-reported timestamp, not a fresh audit date.

**Verification boundary:** Static README/workflow review only; workflow runs, tests, dependency audit, build and generated lockfile commits were not executed or independently validated in this review. No coursework source files changed.
