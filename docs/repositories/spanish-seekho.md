# Spanish Seekho — Source-Level Project Audit

> **Audit date:** 23 December 2026  
> **Repository:** https://github.com/AliShah1029384756/Spanish-Seekho  
> **Live application:** https://alishah1029384756.github.io/Spanish-Seekho/  
> **Status:** Source inventory and documentation audit complete; live/device, pedagogical, accessibility and offline QA remain separate gates.

## 1. Project identity

- **Project:** Spanish Seekho
- **Mission:** Making Spanish Learning Accessible to Every Pakistani.
- **Type:** Personal, independently maintained educational web platform.
- **Domain:** EdTech, language learning, curriculum design and static web applications.
- **Audience:** Pakistani learners, especially Roman Urdu-first beginners and learners preparing for practical life in Spain.
- **Teaching target:** Contemporary standard Spanish from Spain (Castilian), with regional variation explained where useful.
- **Default explanation language:** Simple Roman Urdu; Urdu-script and English support varies by interface/page.
- **Ownership:** Personal project; repository and project direction support owner attribution.
- **Commercial model:** Free core learning; no mandatory learner account or paid API for the core pathway.

## 2. Repository inventory and route counts

A recursive Git tree inspection on 23 December 2026 found 222 tracked files. The following are actual HTML route counts, not estimates from the old roadmap.

| Level | Core lesson HTML files | Closing activity pages | Index |
|---|---:|---:|---|
| A1 | 25 | 4 | Present |
| A2 | 23 | 4 | Present |
| B1 | 24 | 4 | Present |
| B2 | 24 | 4 | Present |
| C1 | 24 | 4 | Present |
| C2 | 24 | 4 | Present |
| **Total** | **144** | **24** | **6** |

Additional tracked learning surfaces:
- Six Spain Life scenario pages: transport, healthcare, airport, housing, public offices and shopping.
- One A1 practice page with four documented practice modes: flashcards, matching, listening choice and sentence building.
- One online Word Explorer page.
- Shared homepage, application JavaScript, CSS, PWA manifest and service worker.
- Twenty-two files under `docs/` at the time of inventory.

**Counting caveat:** The approved project plan is 28 modules per level (24 core outcomes plus four closing activities), but existing A1 and A2 legacy core-page counts are 25 and 23. Preserve their URLs and learner records. The counts are not a claim that the current pages map one-to-one to the approved curriculum outcomes. The 168-module target is the project's own curriculum design, not a CEFR-prescribed lesson count.

## 3. Verified functionality from source

### Learning and curriculum
- Six course pathways A1–C2, each with an index, core lesson pages and four closing activity routes.
- Current source tree has 25 A1, 23 A2 and 24 each for B1, B2, C1 and C2.
- The README and indexes label pathways as in progress/development/QA pending where appropriate; they do not establish official CEFR proficiency.
- Four closing activities are separate from core lesson pages: review, practical project, integrated skills assessment/practice and readiness plan.
- The curriculum master plan and tracker contain project-authored mappings, not external accreditation.

### Practice and practical Spanish
- Four A1 practice modes: flashcards, matching, listening choice and sentence building.
- Six Spain Life modules cover transport, healthcare, airport, housing, public offices and shopping.
- Word Explorer offers online dictionary/reference lookup, with definitions, examples and other information depending on its external source/provider. Provider identity and service reliability require further verification.

### Language and interaction
- Homepage language selector has Roman Urdu, Urdu and English interface copy.
- Lesson pages are primarily Roman Urdu/English-supported; README says choosing Urdu does not translate every lesson. RTL behavior requires device/browser testing.
- Browser speech uses an available Spanish voice where supported. Voice availability and quality depend on the device/browser.
- Roman Urdu/Urdu pronunciation guides are approximations, not IPA or exact phonetic transcription.

### Progress and persistence
- Homepage source reads/writes `ss-language` and `ss-completed`.
- Homepage level progress registry uses `ss-a1-done`, `ss-a2-done`, `ss-b1-done`, `ss-b2-done`, `ss-c1-done` and `ss-c2-done`.
- Closing activities use separate level-specific keys, including `ss-a1-end-done` and `ss-a2-end-done`; exact B1–C2 closing keys require a full key-by-key preservation audit before any changes.
- Other observed homepage keys include `ss-last-lesson` and `ss-practice-flash`.
- Progress is browser-local; there is no account/cloud synchronization in the documented core application.

## 4. Architecture and technology inventory

| Layer | Verified technology | Evidence / role |
|---|---|---|
| Frontend markup | HTML | Static homepage, course indexes, lesson pages and tools |
| Styling | CSS | Shared `styles.css`, course CSS and page styles |
| Application logic | Vanilla JavaScript | Homepage localization, progress, lessons, quizzes, practice and tools |
| Persistence | Browser localStorage | Language preference, lesson completion and practice state |
| PWA metadata | Web App Manifest | Standalone display, relative start URL/scope and SVG icon |
| Offline caching | Service Worker API | `sw.js`, cache-first lookup for cached GETs, network fallback and runtime caching |
| Hosting | GitHub Pages | Static site hosting |
| Version control | Git/GitHub | Source repository and deployment workflow |
| Speech | Browser SpeechSynthesis API | Spanish pronunciation/audio controls where supported |
| Word lookup | External online service(s) | Word Explorer lookup/translation; provider and limits need confirmation |
| Framework | None identified | Static HTML/CSS/vanilla JavaScript architecture |
| Backend/database | None identified for core learning | No application server/database or learner account system found in reviewed baseline |
| Package/build system | No root package manifest identified | Static source workflow; no bundler/framework build evidenced |

### PWA details
- `manifest.webmanifest` declares `display: standalone`, `start_url: ./`, `scope: ./` and SVG icon metadata.
- Inspected `sw.js` declares cache name `spanish-seekho-v152` and a static precache list covering shared assets, course indexes, many lesson routes and tools.
- Cache configuration is not proof of reliable offline use. Install/update lifecycle, cache completeness, offline navigation and stale-cache recovery need real browser/device tests.
- README describes service-worker caching as configured and leaves offline behavior unverified.

## 5. Project strengths

1. Clear audience and mission: Pakistani learners, Roman Urdu-first explanations and practical Spanish.
2. Broad authored content footprint across six levels, with separate closing activity routes.
3. Simple, low-cost static architecture without mandatory account/backend dependency.
4. Local progress persistence avoids requiring learner registration.
5. Practical Spain Life scenarios extend beyond grammar drills.
6. Explicit distinction between implemented content, planned curriculum, approximate pronunciation and unverified PWA behavior.
7. Curriculum master plan, lesson playbook, handoff, roadmap and tracker create a reusable content-production process.
8. Free core access aligns with the project's mission.

## 6. Risks, gaps and evidence limits

### Release and technical QA
- No live Android/browser test was performed during this portfolio audit.
- Real offline/PWA installation and cache-update behavior are not verified.
- Responsive behavior, touch targets, keyboard navigation, screen-reader semantics, reduced motion and Urdu RTL need structured QA.
- Speech synthesis varies by installed device voices; output quality and Urdu/Spanish interaction need real-device tests.
- localStorage persistence, malformed/corrupt values, quota behavior and cross-version migration need tests.
- Service-worker precache is manually maintained; missing/renamed paths can affect installation if cache.addAll rejects.
- No automated build/test pipeline or formal automated content-validation suite was established by this audit.
- No root package manifest was found in the inspected paths; no bundler/framework should be claimed.

### Curriculum and pedagogy
- 144 core lesson pages plus 24 closing pages are present, but file count alone does not prove learning quality or complete coverage.
- A1/A2 legacy route counts differ from the approved 24-core-outcome plan; mapping is many-to-many and must preserve URLs.
- A1/A2 are described as starter/expanding pathways, not complete CEFR syllabi.
- B1–C2 source availability is not proof of expert language review, learner outcomes or release readiness.
- A quiz/checkpoint is not an official CEFR proficiency assessment.
- No Council of Europe or Instituto Cervantes accreditation, endorsement or certification is claimed.
- Spanish grammar, usage, translations, distractors, answer keys, pronunciation aids and cultural context require qualified review and sampling.
- Speaking/writing activities may be self-reviewed rather than automatically assessed; do not imply automated grading.

### External service and privacy
- Word Explorer depends on external online lookup/translation service(s); provider, terms, availability and rate limits require confirmation.
- Core learning is intended to work without paid APIs; do not imply Word Explorer is fully offline.
- Learner progress is local to the device/browser. Clearing site data or changing devices may lose progress unless separately exported/backed up.
- No formal privacy/security certification was performed.

### Documentation consistency
- README previously contained duplicate Portfolio Links headings and repeated links; simplified to one canonical list in this documentation batch.
- Older roadmap/handoff notes contain stale next-task and service-worker version snapshots. Current code and latest dated evidence take precedence; historical notes are not current state.
- Homepage and course copy should be checked against current lesson counts and actual index links before public release.

## 7. Portfolio positioning and claims policy

**Recommended category:** EdTech / Language Learning Platform.

**Provisional level:** Ambitious intermediate-to-advanced scope in content volume and product orchestration; implementation quality and release readiness remain unverified. Do not equate scope with verified professional quality.

**Strong portfolio evidence:**
- Product mission and underserved audience focus.
- Roman Urdu-first instructional localization.
- Multi-level course architecture and content-production workflow.
- Browser-based progress tracking and PWA/service-worker integration.
- Practical language scenarios and interactive practice.
- Static web architecture and independent delivery.

**Safe public claims:**
- Built a free, mobile-first Spanish-learning platform for Pakistani learners.
- Provides Roman Urdu-first explanations with Urdu/English interface support where available.
- Includes A1–C2 course pathways with current route counts stated accurately.
- Includes interactive practice, practical Spain Life scenarios and browser-local progress tracking.
- Uses static HTML, CSS and vanilla JavaScript with GitHub Pages hosting.

**Avoid claiming without further evidence:**
- Complete CEFR A1–C2 syllabus or official CEFR certification.
- 168 fully quality-assured modules merely because 168 planned/current routes are counted.
- Full Urdu translation of every lesson.
- Guaranteed offline operation on all devices.
- Automated speech scoring or fully assessed speaking/writing.
- Accredited language instruction or validated proficiency outcomes.

## 8. Provisional assessment

| Dimension | Assessment | Evidence confidence |
|---|---|---|
| Product purpose | Clear and differentiated | High |
| Content footprint | 144 core pages + 24 closing activity pages | High (file-tree count) |
| Architecture | Lightweight static HTML/CSS/JS + localStorage + service worker | High (source) |
| Localization | Roman Urdu-first; Urdu/English coverage partial | High (README/source) |
| Interactive features | Multiple learning/practice surfaces present | Medium (source, runtime pending) |
| PWA/offline reliability | Configured, not proven | Low |
| Pedagogical accuracy | Needs qualified review and outcome-level QA | Low/unknown |
| Accessibility and mobile quality | Not verified in this audit | Unknown |
| Production readiness | Not yet release-verified | Medium confidence in gap assessment |
| Numeric ranking | Deferred until comparable project evidence and QA | — |

## 9. Recommended next audit milestones

1. Complete the six-level baseline inventory: lesson IDs, index links, previous/next navigation, closing routes, quiz counts, progress keys and denominators.
2. Reconcile homepage copy, README, course indexes, tracker and master curriculum plan.
3. Test progress persistence and malformed localStorage states without clearing existing learner data.
4. Run Android-first responsive and touch QA across homepage, one lesson per level, practice and Word Explorer.
5. Test Roman Urdu/Urdu/English switching, RTL direction, keyboard focus, screen-reader labels and reduced motion.
6. Test SpeechSynthesis on supported Android browsers and document voice availability limitations.
7. Verify service-worker install, update, offline navigation, missing precache paths and recovery after a failed update.
8. Review Word Explorer provider, privacy, rate limits, fallback behavior and error messages.
9. Commission qualified Spanish-language and curriculum review before making strong proficiency-alignment claims.
10. Capture genuine screenshots/video from the live app and record exact browser/device/version evidence.

## 10. Evidence and audit boundary

Inspected on 23 December 2026:
- Root README and AGENTS.md.
- Product specification, project handoff, roadmap, lesson production playbook, lesson batch plan and curriculum master plan/tracker where available.
- Recursive Git tree (222 tracked files) and all six course indexes.
- Homepage `index.html` and `app.js`.
- `manifest.webmanifest` and `sw.js`.
- A1 practice and Spain Life route inventory, Word Explorer route.

This was a repository/source/documentation audit, not a live browser, Android, accessibility, pedagogical, privacy or offline certification. No Spanish Seekho application source was changed during this portfolio documentation pass.


## Service-worker precache inventory spot-check — 2026-12-25

Reconciled the current sw.js precache list against the recursive Git tree.

- The service worker currently declares 195 precache paths; all 195 corresponding paths exist in the current repository tree. No missing precache target was found in this static comparison.
- The install handler uses cache.addAll(FILES). This is an all-or-nothing installation step: if any listed resource fails to fetch during installation, the new service worker may fail to install rather than caching only the available subset.
- This source check establishes path existence in Git, not successful HTTP responses from GitHub Pages, successful service-worker installation, cache quota sufficiency, offline navigation or update recovery on Android.

**Verification boundary:** Static path reconciliation only; no live fetch, browser install, offline test or update simulation was run. No application source changed.
