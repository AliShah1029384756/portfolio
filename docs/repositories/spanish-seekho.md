# Spanish Seekho

> **Record status:** Source-inspected; functional QA and deployment smoke tests remain incomplete.  
> **Canonical repository:** https://github.com/AliShah1029384756/Spanish-Seekho  
> **Live application:** https://alishah1029384756.github.io/Spanish-Seekho/

## 1. Identity

- **Project type:** Personal, independently maintained language-learning web application.
- **Owner / attribution:** Creator and developer; repository ownership and README support this attribution.
- **Domain:** Language education / EdTech.
- **Primary audience:** Pakistani learners beginning Spanish.
- **Mission:** “Making Spanish Learning Accessible to Every Pakistani.”
- **Lifecycle:** Active / expanding curriculum (exact release status requires ongoing QA).
- **Quality rank:** Not assigned. Existing portfolio registry rank is a curation label, not an evidence-based score under the new framework.

## 2. Product summary

Spanish Seekho is a free, mobile-first Spanish-learning platform designed around Roman Urdu explanations, English meanings, and Urdu-script pronunciation approximations. It teaches standard Spanish from Spain (Castilian). The core learning pathway is static HTML/CSS/vanilla JavaScript and does not require paid APIs.

## 3. Verified source scope

The repository README and source tree document:
- A1: 25 core lessons plus four closing/assessment activities.
- A2: 23 core lessons plus four end-of-level activities.
- B1, B2, C1 and C2: 24 core lessons plus four closing activities each, as stated in the README's current source-tree status.
- Four practice modes: flashcards, matching, listening choice and sentence building.
- Six Spain-life modules: transport, healthcare, airport, housing, public offices and shopping.
- An online Word Explorer for definitions, examples, pronunciation, synonyms/antonyms where available, and translation.
- Homepage language options: Roman Urdu, Urdu and English.
- Browser speech using an available Spanish voice.
- Progress persistence through browser localStorage.
- A configured service-worker cache.

**Important curriculum qualification:** The README explicitly says the 168-module A1–C2 structure is the project's own target, not a CEFR-prescribed lesson count. Implemented routes and lesson counts do not establish CEFR accreditation, official proficiency, or complete syllabus coverage.

## 4. Learning experience and localization

- Roman Urdu is the primary instructional language.
- English meanings provide a second explanation layer.
- Urdu-script pronunciation is an approximation, not a formal phonetic transcription.
- Urdu selection changes direction and saved preference on lesson pages, but does not translate every lesson.
- Speech quality and availability depend on installed browser/device voices.
- Speaking and writing activities are self-reviewed rather than automatically graded, according to the README.

## 5. Technology and architecture

- HTML, CSS and vanilla JavaScript.
- Browser localStorage for learner progress/preferences.
- Service worker for caching/offline support.
- Browser speech synthesis where supported.
- Online Word Explorer uses external lookup/translation services; availability and coverage may vary.
- GitHub Pages static hosting.

Detailed module-level architecture, API providers, cache strategy, and data schemas: **Unknown — verify from source before making technical claims.**

## 6. Offline, privacy and reliability

- Core course is designed without paid APIs.
- Progress is stored locally in the browser; no account system is described in the README.
- Service-worker caching is present, but the README says real Android/browser offline smoke testing remains outstanding.
- External Word Explorer lookups require network/service availability.
- No analytics, user-account backend, or cloud progress sync should be claimed without further evidence.

## 7. Deployment and evidence

- Repository: https://github.com/AliShah1029384756/Spanish-Seekho
- Live app: https://alishah1029384756.github.io/Spanish-Seekho/
- Source evidence: repository README and level directories (a1 through c2), practice pages, Spain-life pages, tools and assets.
- Social preview asset exists at `assets/social-preview.svg`.
- Exact current deployment commit and successful end-to-end QA: **Unknown — verify**.

## 8. Limitations and open verification

1. Test installability and offline operation on Android and desktop browsers.
2. Verify RTL layout and Urdu rendering across representative lesson pages.
3. Test speech synthesis on browsers/devices with and without Spanish voices.
4. Check lesson navigation, progress persistence, assessments and localStorage recovery.
5. Confirm all Word Explorer providers, error states and privacy implications.
6. Audit accessibility, keyboard navigation, touch targets and page performance.
7. Validate curriculum coverage with a Spanish-language teaching expert; do not describe the platform as CEFR-certified.

## 9. Career and portfolio relevance

Potentially strong evidence for:
- Frontend engineering with a multi-page static application.
- Localization and multilingual UX for a specific learner audience.
- EdTech product thinking and curriculum information architecture.
- Browser APIs, local persistence and progressive/offline-oriented design.
- Long-term product iteration and content-system maintenance.

Use verified implementation details and explain that the curriculum is a developing independent learning pathway, not an accredited qualification.

## 10. Ranking

**Overall score:** Not yet assigned.  
**Confidence:** Medium for documented scope; low for runtime reliability until smoke-tested.  
**Purpose-specific fit:** Provisional — EdTech, Frontend, Localization. Not a formal score.  
**Reason:** README and source-tree evidence establish substantial scope, but QA, accessibility, offline behavior, and learning effectiveness have not yet been independently verified.

## 11. Change log

- 2026-12-23 — Initial source-backed record created from repository README and recursive source-tree inspection.


## Taxonomy and ecosystem relationships

- **Primary category:** Education, Learning Hubs & Resources.
- **Secondary tags:** Language learning, EdTech, Pakistani learner audience, Roman Urdu localization, Castilian Spanish, PWA/offline-oriented frontend.
- **Live product:** https://alishah1029384756.github.io/Spanish-Seekho/
- **Canonical role:** Independent Spanish-learning product; it is not a generic resource directory like EduCore and not part of the Web Development Learning Hub.
- **Formal ranking:** Not assigned under the central ranking framework. The original portfolio registry label is not a verified score.
- **Remaining checks:** Verify lesson counts against current routes, offline behavior, speech support, RTL, accessibility, content quality and learner outcomes.

## 12. Detailed technology and tooling inventory

| Category | Verified item | Role / evidence | Version |
|---|---|---|---|
| Languages | HTML, CSS, JavaScript | Static lesson pages, learning interactions and browser features; repository README/source tree | Not pinned / not verified |
| Browser storage | localStorage | Learner progress and language preference | Browser-provided |
| Browser platform API | Service Worker API | Offline-oriented caching; service-worker file exists | Browser-provided |
| Browser platform API | Web Speech / speech synthesis | Spanish voice playback where supported | Browser/device dependent |
| Hosting | GitHub Pages | Static application deployment | Not applicable |
| Developer platform | GitHub | Source control and repository hosting | Not applicable |
| Developer tools / IDE | Unknown — verify | No specific editor, design tool, API client or local testing tool is established | — |
| External integrations | Word Explorer lookup/translation services | External lookups are documented, but exact providers and endpoints require source inspection | Unknown — verify |
| Frameworks / package dependencies | No framework confirmed in the current record | Described as vanilla JavaScript; package manifest/dependency inventory still requires direct inspection | — |

**Tooling boundary:** GitHub and GitHub Pages are confirmed project platforms. Do not claim a specific IDE (such as VS Code) without evidence. Exact Word Explorer providers, package versions, browser support matrix and test tools remain Unknown — verify.
