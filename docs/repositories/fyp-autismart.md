# AutiSmart — Final-Year Team Project

> **Record status:** Repository and README inspected; runtime, security and deployment QA remain outstanding.  
> **Canonical source:** https://github.com/AliShah1029384756/Fyp-Autismart  
> **Portfolio case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/autismart.html  
> **Browser preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/autismart/

## 1. Identity and attribution

- **Project:** AutiSmart — AI-Assisted Autism Care & Assessment Platform.
- **Type:** Collaborative FAST-NUCES Final Year Project.
- **Institution/campus:** FAST-NUCES, Chiniot-Faisalabad Campus.
- **Project period:** 2025–2026, as stated in the repository README.
- **Creator's documented role:** Full-Stack Development & AI Integration.
- **Other listed team contributors:** Shayan Ahmad (Core Engine & Backend Development); Ahmad Kamran (Frontend UI & Systems Logic).
- **Ownership rule:** Team-developed project. Do not claim sole authorship of the platform, all code, backend or model work.
- **Lifecycle:** Final FYP repository; original hosted frontend is no longer maintained as a public demo.
- **Quality ranking:** Not assigned pending source-level and runtime QA.

## 2. Product summary

AutiSmart is an academic assistive software platform intended to support autism-care workflows for caregivers, experts and administrators. The repository describes structured assessments, child profiles, progress tracking, caregiver guidance, AI-assisted content/recommendations, reporting and therapy-oriented activities.

**Clinical boundary:** This is not a clinically validated diagnostic or treatment system. Assessments and AI-generated content must not be presented as medical diagnosis or professional treatment advice.

## 3. Verified feature scope from repository README

- Role-based authentication for caregivers, experts and administrators.
- Email OTP verification and JWT-protected requests.
- Child profiles and caregiver/child management.
- Structured assessment workflows and assessment history across six behavioural categories.
- Progress tracking, dashboards, statistics and reports.
- AI-assisted quiz generation and Emotion Explorer content through Groq (README names Llama 3.3 70B).
- Rule-based therapy-game recommendations derived from assessment category scores.
- Therapy-oriented activities and emotion exercises.
- Administrative user and assessment management.

These are documented repository capabilities; independent end-to-end execution has not been completed in this audit.

## 4. Technology and architecture

### Frontend
- React 19
- Vite 7
- React Router
- Axios
- Bootstrap 5 and Bootstrap Icons
- Chart.js / react-chartjs-2

### Backend
- Node.js
- Express 5
- MongoDB and Mongoose
- JWT authentication
- Nodemailer / email OTP
- Groq SDK
- Additional package dependencies include Firebase, Twilio and PDFKit; their exact active runtime usage should be checked before describing them as core integrations.

### Structure observed
- `frontend/src/components`, `context`, `pages`, `api`, `data`
- `backend/controllers`, `dataAccess`, `middleware`, `models`, `routes`, `scripts`, `services`
- `backend/server.js` and frontend Vite entry points.

The README describes a React/Vite frontend communicating with an Express API, MongoDB, Groq AI services and email delivery.

## 5. AI and recommendation boundaries

- README documents Groq/Llama-based AI-generated quiz and Emotion Explorer content.
- Therapy-game recommendations are described as rule-based and derived from assessment category scores.
- Do not conflate generative AI content with a clinically validated model.
- Do not claim diagnostic accuracy, treatment effectiveness, clinical outcomes or model validation without independent evidence.

## 6. API and workflows

README documents:
- Authentication routes for registration, OTP verification, login, resend OTP, profile and password change.
- Admin workflows for user/role management, verification, assessment management and statistics.
- Caregiver/child workflows for child management, activities, statistics, reports, AI content and game recommendations.
- Assessment workflows for levels, child-specific quizzes, result submission and history.

The exact route/controller implementation and authorization coverage require a security-focused code review.

## 7. Deployment and demo distinction

- The original hosted frontend is no longer maintained as a public demo, according to README.
- The current portfolio preview is a standalone browser-based workflow with fictional sample data.
- Backend-dependent features in that preview are not connected to the original backend.
- The preview is not evidence that authentication, database, email or Groq integrations are live.
- Full reproduction requires locally configured services and environment variables.

## 8. Security, privacy and responsible use

The repository README instructs developers not to commit secrets and to use strong JWT secrets, restrict CORS, enable HTTPS, avoid sensitive logs, protect authentication endpoints and restrict MongoDB access.

Remaining verification:
1. Inspect current authentication and role middleware for authorization gaps.
2. Review child data access and ownership enforcement.
3. Review file uploads, reporting/export and messaging paths if enabled.
4. Check environment configuration and secret exposure.
5. Confirm data retention, consent, privacy notices and handling of any sensitive child information.
6. Test API error handling, input validation, rate limiting and dependency vulnerabilities.

No claim of production-grade security or privacy compliance is made.

## 9. Evidence and references

- Repository: https://github.com/AliShah1029384756/Fyp-Autismart
- README and source tree inspected on 2026-12-23.
- Package manifests inspected: `backend/package.json`, `frontend/package.json`.
- Portfolio case study: https://alishah1029384756.github.io/AliShah1029384756/projects/autismart.html
- Browser preview: https://alishah1029384756.github.io/AliShah1029384756/demos/autismart/
- Latest release/deployment commit and successful runtime test evidence: **Unknown — verify**.

## 10. Career relevance

Potential evidence for:
- Team-based full-stack development.
- React frontend and Node/Express API integration.
- MongoDB-backed application workflows.
- Authentication and role-based access concepts.
- AI API integration and rules-based recommendation workflows.
- Healthcare-adjacent product thinking with explicit safety boundaries.
- Collaboration and contribution within a university FYP team.

For applications, describe the individual contribution precisely and be ready to explain the code/modules personally implemented.

## 11. Ranking

**Overall score:** Not yet assigned.  
**Confidence:** Medium for README-described architecture and feature scope; low-to-medium for runtime reliability/security pending execution and review.  
**Purpose-specific fit:** Provisional — Full Stack, Healthcare Technology, AI Integration, Team Project, FYP Case Study.  
**Reason:** Source tree and package manifests support the stack and system shape, but live backend availability, end-to-end behavior, code quality and individual contribution boundaries need deeper validation.

## 12. Relationship to other AutiSmart work

This record represents the final collaborative FAST-NUCES FYP only. It is separate from the personal experimental repository `AutiSmart-Self-Test-`. Do not merge the two repositories' features, model claims, architectures, ownership or project history.

## 13. Change log

- 2026-12-23 — Expanded existing record using current FYP README, source tree and frontend/backend package manifests; clarified team attribution and demo limitations.


---

# AutiSmart — Final-Year Team Project: Source-backed Audit

## Identity and attribution
- Repository: https://github.com/AliShah1029384756/Fyp-Autismart
- Type: collaborative FAST-NUCES Chiniot-Faisalabad BSCS Final Year Project, 2025–2026.
- Team members and roles as declared in README:
  - Syed Muhammad Ali Naqvi — Full-Stack Development & AI Integration.
  - Shayan Ahmad — Core Engine & Backend Development.
  - Ahmad Kamran — Frontend UI & Systems Logic.
- Team-developed work. No claim of sole authorship of all code, backend or model work.
- Personal experimental related repository: https://github.com/AliShah1029384756/AutiSmart-Self-Test-
- Repository tree comparison: FYP 157 blob files; personal experiment 191. 98 same-path files have identical blob SHAs. Remaining paths/blobs differ, so repositories are related but not interchangeable.
- Public browser preview is a standalone fictional sample-data UI, not connected to the original backend. Original hosted frontend is no longer maintained as public demo.

## Source inspection
Inspected complete recursive tree, README, root/backend/frontend manifests and lockfiles, server/env configuration, auth/admin/child/assessment routes, controllers, services, data-access modules, Mongoose models, frontend router, auth/child contexts, API clients, key assessment/child/game pages, Vercel rewrite configuration and error handling examples.

## Product scope visible in source
- Caregiver/expert/admin registration, login, email OTP verification, JWT authentication and profile/password operations.
- Role-based admin user and assessment management.
- Child profile CRUD, caregiver ownership, expert/admin access, child activity/statistics and PDF report generation.
- Structured assessment levels (easy, intermediate, advanced, sensory), questions across six categories, result history and category scores.
- AI-assisted child quiz generation and emotion scenarios/feedback through Groq SDK using model llama-3.3-70b-versatile.
- Rule-based game recommendations from latest assessment category scores.
- Therapy/learning activities and games: Memory Match, Sound Matching, Color Matching, Emotion Explorer and Communication Builder have corresponding routes/components; Games.jsx also lists additional game concepts such as Shape Finder, Number Adventure, Story Sequencer and Pattern Creator. Do not count every catalogue card as a completed playable module without inspecting its route/component.
- Dashboards, progress/tracker, resources, reports, sessions, notifications, profile, settings and communication screens.
- No Socket.IO/chat subsystem appears in this final FYP repository tree; that was present in personal experimental repo.

## Architecture and stack
### Frontend
- React ^19.2.0, React DOM ^19.2.0, Vite ^7.2.4, @vitejs/plugin-react ^5.1.1.
- React Router DOM ^7.9.6, Axios ^1.13.2.
- Bootstrap ^5.3.8, Bootstrap Icons ^1.13.1.
- Chart.js ^4.5.1, react-chartjs-2 ^5.3.1.
- Firebase ^12.6.0, react-form-builder2 ^0.20.3.
- ESLint ^9.39.1; scripts: dev, build, lint, preview.
### Backend
- Node.js (not pinned), Express ^5.1.0, MongoDB driver ^7.0.0, Mongoose ^9.0.0.
- bcryptjs ^3.0.3, jsonwebtoken ^9.0.2, cors ^2.8.5, dotenv ^17.2.3.
- Firebase ^12.6.0, Firebase Admin ^13.6.0, Groq SDK ^0.37.0.
- Nodemailer ^7.0.11, Twilio ^5.10.6, PDFKit ^0.17.2.
- nodemon ^3.1.11. Backend scripts: start, dev, create-admin.
### Root
- package.json declares MongoDB driver ^7.0.0 and PDFKit ^0.17.2.
- No separate ML microservice/notebook/model-weight directory in this FYP repository. The ViT-B/16 experiment belongs to the personal experimental repository, not this FYP repo.

## Backend route architecture
- /api/auth — register, verify OTP, login, resend OTP, profile, change password.
- /api/admin — admin-only statistics, user CRUD/role/verification and assessment management.
- /api/caregiver — authenticated child management, child stats/activities/report, emotion scenarios/feedback, recommendations.
- /api/assessments — authenticated assessments, results, child quizzes and admin-only assessment operations.
- /health — process health.
- Authentication middleware verifies JWT, fetches user, checks email verification and attaches req.user. Role middleware checks allowed roles.
- Child routes use verifyToken; child controller contains role checks and service-level caregiver filtering. Verify all object-level authorization paths through security tests before making a blanket security claim.

## Data model
- User: name, unique email, password hash, role caregiver/expert/admin, verification state, OTP and expiry.
- Child: caregiverId User reference, name, age 1–18, gender, DOB, diagnosis, specialNeeds, notes, profileImage.
- Assessment: level and question bank; six categories; exactly three options and three score values per question.
- AssessmentResult: childId, submittedBy, assessmentLevel, totalScore/questions, scorePercentage, autismLevel label, categoryScores and answers.
- Activity: child-related activity history.
- ChildQuiz: generated child/level-specific quiz data.
- These models store sensitive child data; real-world use requires strong privacy, consent, retention and access-control governance.

## AI and assessment limitations
- Groq SDK integration uses llama-3.3-70b-versatile for personalized quizzes and emotion-related content. API availability/configuration not runtime tested.
- Assessment result service computes percentage as totalScore / (totalQuestions * 3) * 100.
- Labels are Beginner Level (<=40%), Intermediate Level (<=60%), Advanced Level (>60%); recommendation service flags category severity above 0.40.
- These are application-defined heuristics, not validated clinical screening or diagnostic thresholds. Avoid claiming diagnostic capability, clinical accuracy or treatment outcomes.
- README's verified features are source claims, not independent clinical validation.

## Security, reliability and operations observations
1. JWT auth middleware checks token and verified user; role middleware exists. Test every route and object ownership boundary.
2. CORS and Socket.IO origins in server.js are hard-coded to localhost development URLs (ports 5173/5174); production origin configuration needs attention.
3. MongoDB connection failure is logged but server continues listening; API may run partially without database.
4. Backend JSON parser has no explicit size limit in inspected server setup; define request limits and validation.
5. Child records include DOB, diagnosis, special needs, notes and profile images: high-sensitivity personal data. Avoid real child data in public demos and logs.
6. Frontend API stores JWT in localStorage; evaluate XSS exposure and safer session strategy.
7. OTP and email/SMS integrations depend on secrets/provider configuration; delivery and abuse controls were not runtime verified.
8. AI-generated content and scoring need human review, non-diagnostic labeling and safety guardrails.
9. No automated test script/framework was declared in inspected package manifests. Frontend has lint/build scripts but they were not executed in this audit.
10. No original backend deployment was verified; Vercel rewrite exists for frontend SPA routing.

## Portfolio evaluation
- Academic relevance: strong, substantial team FYP.
- Technical breadth: full-stack React/Express/MongoDB, role-based workflows, assessment scoring, Groq integration, reporting and child progress.
- Architecture: separated routes/controllers/services/data-access in backend; API/service/context layers in frontend.
- Functional maturity: substantial source implementation; no end-to-end runtime QA in this pass.
- AI maturity: API-based AI content generation, not an independently trained clinical model in this repo.
- Security/privacy: sensitive child data; further security/privacy review required.
- Portfolio suitability: flagship academic team case study, with explicit individual contribution statement.
- Ranking: numeric rank deferred until build, lint, API, role/ownership, mobile, deployment and contribution evidence are verified.

## Priority next steps
1. Run frontend npm install/build/lint in a controlled environment and record outputs.
2. Verify MongoDB-backed backend startup, registration/OTP/login and token refresh/session behavior.
3. Test every caregiver/expert/admin endpoint and object-level access boundary using synthetic data.
4. Test child CRUD, assessments/results, AI quiz generation, recommendations and PDF report workflows.
5. Review production CORS, secrets, localStorage token risk, OTP abuse controls, upload handling and privacy lifecycle.
6. Confirm original deployment history and provide a stable, safe demo environment if desired.
7. Finalize contribution evidence with commit/PR history and team confirmation.

## Verification boundary
Source-level audit completed; repository README and central record reviewed. No source code changed. No runtime, database, API, build, lint, AI-provider, email/SMS, security penetration, browser/mobile or accessibility tests were executed.

## Security follow-up — 25 December 2026

Reviewed the current FYP server, child routes/controller/service, auth/role middleware and assessment routes. Additional source-backed findings:

- **Expert access is broader than the stated assignment model:** `GET /api/caregiver/all-children` allows any authenticated expert/admin and calls `getAllChildren()`, which returns all child records. For individual child reads, stats, activities and reports, the controller passes `caregiverId = null` for every expert/admin; `getChildById()` then fetches by ID without checking an approved expert-caregiver assignment. This exposes cross-caregiver child data to any expert account unless another uninspected control intervenes.
- Child routes rely on controller/service checks rather than a route-level ownership middleware. Each route and associated result/report path needs object-level authorization tests, especially expert access and assessment result submission/history.
- The FYP server's current MongoDB failure logging reports only whether the URI is set and explicitly avoids printing the URI value. This is safer than the personal experimental repository's current source; do not conflate their findings.
- The FYP child profile model contains DOB, diagnosis, special needs, notes and image reference. This remains sensitive child data; use synthetic data until authorization, consent, retention/deletion and deployment controls are verified.

At the time of this initial review, no source code had been changed. A follow-up mitigation is now recorded below. Static review only; no exploit attempt, database test or runtime authorization test was performed.


## Security remediation — Batch 2 (25 December 2026)

Working branch: `security/batch-02-expert-access`  
Draft PR: https://github.com/AliShah1029384756/Fyp-Autismart/pull/2

- Added a temporary fail-closed middleware at the `/api/caregiver` router level, immediately after JWT verification. Requests from users whose role is `expert` now receive HTTP 403 for that child route group because no expert-to-child assignment model exists in the current Child schema.
- Existing caregiver and administrator behavior is not intentionally changed by this guard.
- The Expert Dashboard's child-record features are intentionally unavailable until explicit assignments and object-level checks are implemented and tested.
- Separately reviewed `backend/routes/assessmentRoutes.js`: personalized quiz retrieval, result submission and result history already check that the requester is the child's caregiver, with admin as the only bypass. General assessment definitions remain authenticated read access.
- This is a temporary mitigation, not a completed assignment workflow.

**Verification boundary:** branch source was fetched/read back and the guard's placement was confirmed. No automated tests, runtime API tests, build/lint or GitHub Actions workflow run has been recorded. The Vercel status check reports success, but it is not an API/runtime authorization test. Draft PR remains unmerged. Before merge, test caregiver owner access, expert denial, admin behavior and assessment result ownership using synthetic records; review the intentional Expert Dashboard impact with the FYP team.


## Automated test addition — 25 December 2026

- Added `npm test` to the backend package using Node's built-in `node --test` runner; no third-party test dependency was introduced.
- Extracted the temporary child-route access policy to `backend/middleware/childAccessPolicy.js` and added `backend/tests/childAccessPolicy.test.js`.
- Test cases cover caregiver pass-through, admin pass-through, expert HTTP 403, and missing/unknown role denial.
- Four tests passed in an isolated Node.js run using the committed middleware/test logic. The changed files were read back from the GitHub branch.
- Scope limitation: these are unit tests of the role gate, not full Express/JWT/database/ownership/assessment integration tests. No deployment or full regression pass is claimed.


## Child access policy HTTP tests — 25 December 2026

- Added `backend/tests/childAccessPolicy.integration.test.js` and root-level GitHub Actions CI.
- GitHub Actions: **8/8 tests passed** — four policy unit tests and four Express HTTP middleware-harness tests.
- The HTTP harness supplies a simulated authenticated role, then executes the real child access policy: expert denied with 403; caregiver/admin pass through; missing/unknown role denied.
- This does not exercise production JWT verification, MongoDB, child ownership controllers, assessment endpoints or frontend dashboard behavior.
- Temporary expert denial remains pending team review and a future explicit expert–child assignment model. Draft PR #2 remains open and unmerged.


## Assessment ownership policy coverage — 25 December 2026

- Added `backend/middleware/assessmentAccessPolicy.js` and wired personalized quiz retrieval, assessment result submission and result-history routes to the same caregiver/admin ownership rule.
- Added five tests covering owner caregiver, unrelated caregiver, admin, expert without assignment and missing ownership/identity.
- GitHub Actions passed **13/13 tests** across assessment ownership policy, child route policy and HTTP middleware harness.
- The tests do not execute production JWT verification or MongoDB-backed controllers. The temporary expert block remains until assignment-based authorization is designed and reviewed.
