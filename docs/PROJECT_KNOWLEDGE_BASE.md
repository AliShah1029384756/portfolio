# Central Project Knowledge Base

> Single source of truth for evaluating, selecting, presenting, and reusing the owner's software projects, websites, games, experiments, learning resources, and collaborative work.

## Mission

Keep complete, evidence-backed project knowledge in one place so future decisions do not require rediscovering project details.

Use this knowledge base to select projects for CVs, tailored resumes, the personal portfolio, GitHub profile, job or internship applications, case studies, demos, presentations, teaching, mentorship, and future product opportunities.

## Source-of-truth rules

1. A project record is the authoritative summary. The source repository, deployed product, README, code, screenshots, tests, and verified documentation are its evidence.
2. Never invent features, technologies, ownership, users, impact, metrics, deployment status, or completion.
3. Distinguish personal work, team work, coursework, student-built/mentored work, experiments, and curated collections.
4. A browser demo is not automatically the original backend or full production application. State when a demo is simulated, local-only, illustrative, or API-dependent.
5. Keep one canonical record per distinct project. Use relationships to link duplicate presentations, hubs, collections, forks, and academic archive copies.
6. Update the project record, master index, and tracker in the same work cycle after a meaningful project change.
7. Mark unknown facts as **Unknown — verify**; do not silently omit important unknowns.
8. Rankings are evidence-based and must include a review date and confidence. A rank is not a claim that a project is production-ready.
9. Keep credentials, private user data, personal academic records, and secrets out of public documentation.
10. Do not modify a project repository merely to improve its documentation record unless a separate code change is justified.

## Documentation structure

- PROJECT_TAXONOMY.md — primary sections and rules for projects vs repositories vs demos/case studies.
- Document **all meaningful work and deliverables**, not only standalone GitHub repositories: university work, learning hubs, client/friend/community websites, live products, games, experiments, demos, case studies and student-guided work.
- Organize records by primary purpose/context (University, Education/Learning Hubs, Personal Builds, Client/Friend/Community Deliverables, Games, Portfolio/Identity, Experiments). Add secondary tags for technology, AI/CV, student mentorship, live status and audience.
- Keep distinct website variants in separate records when their purpose/scope differs, even if they share one repository.
- Demos and case studies are linked presentation assets by default, not duplicate projects.

## Archive navigation

- README.md — archive purpose and operating rules.
- REPOSITORY_TRACKER.md — repository-level status and next action.
- PROJECT_CATALOGUE.md — all known project records and documentation coverage.
- PROJECT_DOCUMENTATION_TEMPLATE.md — required structure for each project.
- PROJECT_RANKING_FRAMEWORK.md — common scoring method and purpose-specific selection.
- NEW_PROJECT_INTAKE.md — how every future project enters this system.
- repositories/ — detailed project records.

## Complete-work coverage rule

The original 46-entry portfolio registry is only one discovery source. Reconcile work from repository folders, deployed websites, portfolio case-study pages, demos, project conversations and client/friend/community deliveries. A project is not excluded because it shares a repository, has no repository of its own, or was built for someone else.

## Required project record coverage

Each record should cover, where applicable:

1. Identity: canonical name, aliases, type, category, lifecycle status, dates.
2. Ownership and attribution: creator, contributor role, team/student involvement, exact responsibility.
3. Purpose: problem, audience, context, intended value.
4. Product scope: what it does, primary workflows, features, non-goals.
5. User experience: screens/pages, navigation, responsive behavior, accessibility.
6. Technical design: complete inventory of languages, frameworks, libraries/packages, developer tools, IDEs, build tools, package managers, testing tools, runtimes, platforms, backend, databases/storage, APIs/integrations, authentication, hosting, CI/CD, architecture and data flow. Record purpose, location of use, versions (only when evidenced), and evidence/confidence for every technology.
7. Implementation: modules, important files, algorithms, integrations, key technical decisions.
8. Functional verification: what was tested, how, result, date, and what remains untested.
9. Delivery: source repository, live URL, demo URL, screenshots, releases, CI/CD and deployment status.
10. Security, privacy, reliability, performance, accessibility, and operational limitations.
11. Evidence: README/source paths, commits, screenshots, tests, deployments, and independently verified claims.
12. Outcomes: measured results only; otherwise state qualitative or unmeasured impact.
13. Current status, known issues, risks, dependencies, and next worthwhile actions.
14. Portfolio assessment: strengths, differentiators, honest weaknesses, audience fit.
15. Ranking: rubric scores, total, tier, confidence, review date, and purpose-specific fit.
16. Relationships: related projects, collection/hub, predecessor/successor, team or student project links.

Use **Not applicable** only when a field genuinely does not apply. Use **Unknown — verify** when it may apply but evidence is missing. Distinguish tools used to build/test/deploy the project from technologies shipped in the product. Distinguish direct dependencies from transitive dependencies, installed packages from actually used packages, and confirmed stack items from inferred possibilities. Never add a tool simply because it is popular or expected for that project type. Maintain `TECHNOLOGY_STACK_INDEX.md` as a searchable cross-project index of verified technologies and tools.

## Historical catalogue discovery baseline

The original portfolio's projects-data.js listed 46 entries. The table below preserves the **initial discovery-state notes from 23 December 2026** for historical context only; they are no longer current status. As of 25 December 2026, all 46 original catalogue rows have a resolvable detailed or relationship/disposition record file. This is record-file coverage, **not** proof that all 46 are separate, complete, independently authored, runtime-tested or equally portfolio-worthy projects. Use [PROJECT_CATALOGUE.md](PROJECT_CATALOGUE.md) and [REPOSITORY_TRACKER.md](REPOSITORY_TRACKER.md) for current status.

| # | Project | Initial documentation status |
|---:|---|---|
| 1 | AutiSmart | Existing record(s) — reconcile identity and ownership |
| 2 | Spanish Seekho | Needs detailed record |
| 3 | EduCore Open Learning Hub | Existing record — verify current state |
| 4 | Bi’that Boys Higher Secondary School | Needs detailed record |
| 5 | EduConnect | Existing record — verify current state |
| 6 | VisionSpeak | Needs detailed record |
| 7 | SmartAttend AI | Needs detailed record; student-built/mentored attribution |
| 8 | ClinicOS | Existing duplicate records — consolidate |
| 9 | SchoolIEP | Existing duplicate records — consolidate |
| 10 | CareBridge | Needs detailed record; student-built/mentored attribution |
| 11 | BODY ATLAS | Needs detailed record; student-built/mentored attribution |
| 12 | AI Facial Expression Recognition | Needs detailed record; student-built/mentored attribution |
| 13 | Personal AI Agent | Needs detailed record |
| 14 | WordWise | Needs detailed record; student-built/mentored attribution |
| 15 | AI Smart IQ Analyzer | Needs detailed record; student-built/mentored attribution |
| 16 | VisionSpeak — Student Project | Needs detailed record; student-built attribution |
| 17 | P2P Communication System | Existing record — verify current state |
| 18 | Computer Networks — Multiplayer Chess | Needs reconciliation with chess records |
| 19 | Compiler Project | Existing record — verify current state |
| 20 | Discrete Mathematics Project | Needs detailed record or academic-collection relationship |
| 21 | Chess Game (Multiplayer) | Existing/related record — reconcile identity |
| 22 | Bus Schedule Optimizer | Existing record — verify current state |
| 23 | University Banking System | Needs detailed record |
| 24 | E-commerce Website | Existing record — verify current state |
| 25 | E-commerce Database | Needs detailed record or academic-collection relationship |
| 26 | Inventory Management | Needs detailed record or academic-collection relationship |
| 27 | Operations Research | Needs detailed record or academic-collection relationship |
| 28 | Probability & Statistics | Needs detailed record or academic-collection relationship |
| 29 | Retail Management | Needs detailed record or academic-collection relationship |
| 30 | Student Management System | Needs detailed record or academic-collection relationship |
| 31 | Snake Game | Needs detailed record |
| 32 | Student Result Calculator | Needs detailed record; student-built/mentored attribution |
| 33 | Auth App | Existing record — verify current state |
| 34 | Web Dev Learning Hub | Existing record — verify current state |
| 35 | FAST-NUCES Resource Hub | Existing record — verify current state |
| 36 | High-Impact Student Projects Hub | Existing record — verify current state |
| 37 | Frontend Application Collection | Needs detailed record or collection relationship |
| 38 | University Course Projects | Existing record — verify collection scope |
| 39 | Calculator | Existing record — verify current state |
| 40 | Expense Tracker | Existing record — verify current state |
| 41 | To-Do App | Existing record — verify current state |
| 42 | Notes App | Existing record — verify current state |
| 43 | Quiz App | Existing record — verify current state |
| 44 | Weather App | Existing record — verify current state |
| 45 | REST API | Existing record — verify current state |
| 46 | HTML Practice Project | Existing record — verify current state |

## Important identity and attribution checks

- Final team FYP AutiSmart and the separate personal/experimental AutiSmart must remain distinct.
- A student's project that was guided or mentored must not be described as solely authored by the mentor.
- University Course Projects is a collection; do not count its contents twice when standalone repositories exist.
- Hubs and their underlying content repositories are related assets, not automatically duplicate projects.
- The portfolio's 46 registry entries must be reconciled with the actual GitHub account and live URLs before final ranking.
- TACO DE PARIS Website 02, Arcade Lab games, and other new standalone websites/projects should be added as new records when their repository identity and scope are confirmed. They are not silently assumed to be in the 46-entry snapshot.

## Selection principle

Do not use one universal shortlist for every use. First filter by purpose and audience, then compare technical depth, demonstrable functionality and quality, originality, real-world usefulness, evidence, delivery, and maintainability. See PROJECT_RANKING_FRAMEWORK.md.

## Maintenance

Whenever a new project or meaningful project update appears:
1. Create/update its detailed record.
2. Update PROJECT_CATALOGUE.md.
3. Update REPOSITORY_TRACKER.md if repository status or scope changed.
4. Recalculate ranking only when new evidence materially changes the assessment.
5. Record what changed and when.


## Current repository inventory reference — 24 December 2026

The connected GitHub account inventory has been rechecked and contains **40 repositories (39 public, 1 private)**. The dated, repository-by-repository list is maintained in [REPOSITORY_TRACKER.md](REPOSITORY_TRACKER.md#verified-github-repository-inventory--24-december-2026). The older 31-repository tracker table is a historical status snapshot, not the current complete inventory. The 46-entry catalogue is a separate project-discovery worklist; repository count and distinct deliverable count must never be conflated.

Arcade Lab documentation/source-audit coverage is closed at **28/28 game folders**, with parent audit and QA Master Register complete. Earlier intermediate batch counts are historical only. User-confirmed basic playability is separate from extended accessibility, edge-case and device QA.


## Current reconciliation snapshot — 25 December 2026

- **Owner repository inventory:** 40 repositories (39 public, 1 private) in the verified 24 December snapshot; see the dated table in `REPOSITORY_TRACKER.md`.
- **Original catalogue:** 46/46 original rows now resolve to a detailed record or an explicit relationship/disposition record. Some entries represent collections, duplicate storage locations, external/student-owned work or third-party material rather than a distinct personal product.
- **Skills and technologies:** `SKILLS_EVIDENCE_INDEX.md` and `TECHNOLOGY_STACK_INDEX.md` now include the source-backed Arcade Lab, AI agent, 3D profile, full-stack, computer-vision, coursework and external-attribution boundaries.
- **Master profile:** `MASTER_PROFESSIONAL_PROFILE.md` is the canonical public-safe identity/experience/skills source; public CV, README and LinkedIn content must be reconciled against it before publishing.
- **Outstanding priority:** P0 security/privacy history review and P1 live-device/runtime checks remain open. A documentation record does not certify a repository as secure or production-ready.
