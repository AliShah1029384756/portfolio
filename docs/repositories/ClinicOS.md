# ClinicOS — Source-backed Project Audit

## Canonical identity
- Repository: https://github.com/AliShah1029384756/ClinicOS
- Case study: https://alishah1029384756.github.io/AliShah1029384756/projects/clinicos.html
- Browser preview: https://alishah1029384756.github.io/AliShah1029384756/demos/clinicos/ — standalone sample-data preview, not connected to backend.
- Category: Healthcare Software / Therapy Operations.
- Purpose: organize therapist profiles, therapy sessions, attendance, treatment plans and goal/progress workflows.
- Relationship: adjacent to AutiSmart and SchoolIEP in healthcare/education domain, but a distinct project.
- Attribution: repository maintainer is identified; precise solo/team contribution needs owner confirmation before formal claims.

## Source scope inspected
Repository root, README, API documentation, completion report, roadmap, backend/frontend package manifests, environment templates, backend app/server, three route modules, auth middleware, all three Mongoose models, frontend app/router/context and principal page components. Frontend component directory contains 17 JSX components; this is a source-tree count, not the 18 claimed by an older completion report.

## Critical reconciliation: old status claims are stale
CLINICOS_COMPLETION_REPORT.md says “100% COMPLETE & PRODUCTION READY”, “25+ API endpoints”, and 18 React components. Current source does not support those statements. ROADMAP.md also marks broad phase completion while its technical-debt checklist remains open. Treat both as historical/aspirational documents, not verified implementation evidence.

## Actual architecture
React 18/Vite frontend and Express 4 backend are separate applications. Backend connects to MongoDB through Mongoose and registers session, treatment-plan and therapist routes. Frontend uses React Router and a local AuthContext demo identity. No shared API client or demonstrated frontend-to-backend requests were found in inspected source. GitHub Pages preview is sample data, not a connected backend.

## Implemented backend foundation
- Express bootstrap, configurable CORS origin, JSON body limit 2 MB, /health, 404 and error middleware.
- MongoDB connection during server startup; server exits on connection failure.
- Mongoose models: Session, TherapistProfile, TreatmentPlan.
- JWT verify/sign helper and requireRole middleware.
- Sessions: list, therapist/date filtering, create/read/update, attendance/status patches, admin delete.
- Treatment plans: list/create/read/update, progress/status patches, append goal, admin delete.
- Therapists: list/create/read/update, availability patch, stats aggregation and admin delete.

## Frontend reality
- React 18, React DOM, React Router 6, Vite 5.
- App routes for login, unauthorized, dashboard, sessions, schedule, session details, treatment plan, caregiver and admin.
- AuthContext initializes a hard-coded local demo therapist; login form simply calls local context setter and navigates. No API login call/token persistence.
- ProtectedRoute checks local context only; it is not backend authentication.
- Session list and details show hard-coded sample content.
- Session scheduling and treatment plan forms have buttons without submit/API behavior.
- Admin dashboard uses fixed sample counts.
- Caregiver portal is static explanatory text.
- Calendar/goal/patient/notes/toast/error components exist; at least some display static/demo data.
- No shared API client found.

## Technology inventory
| Layer | Confirmed evidence |
|---|---|
| Runtime | Node.js; exact version not pinned |
| Backend | Express ^4.19.2 |
| Database/ODM | MongoDB + Mongoose ^8.5.1 |
| Auth | jsonwebtoken ^9.0.2; middleware helper |
| Password utility | bcryptjs ^2.4.3 declared, but no login/signup implementation found |
| Middleware | cors ^2.8.5; dotenv ^16.4.5 |
| Backend dev | nodemon ^3.1.4 |
| Frontend | React ^18.2.0; react-dom ^18.2.0 |
| Routing | react-router-dom ^6.24.1 |
| Build/dev | Vite ^5.3.4; @vitejs/plugin-react ^4.3.1 |
| Styling | CSS3 / custom properties |
| Storage | MongoDB models for three entities; frontend demo auth state is in-memory |
| Hosting | GitHub Pages sample-data preview only; backend deployment unverified |
| Tests | No test scripts/framework declared in either package manifest |
| IDE/editor | Unknown — verify |

## Data models
- Session: patientName, therapistId (string), sessionDate, durationMinutes, sessionType, status, attendance, notes, timestamps; index therapistId/sessionDate.
- TherapistProfile: fullName, unique email, specialization, licenseNumber, yearsOfExperience, availability, role (therapist/admin/caregiver/patient), isActive, timestamps.
- TreatmentPlan: patientName, therapistId (string), diagnosis, goals (title/description/targetDate/status/progressPercentage), interventions, status, timestamps; index therapistId/createdAt.
- No patient model was found; patient/caregiver relationship and patient medical-history persistence are not established.

## API map
- Sessions: GET /api/sessions, /therapist/:therapistId, /date/:date, /:id; POST /; PUT /:id; PATCH /:id/attendance, /:id/status; DELETE /:id.
- Treatment plans: GET /api/treatment-plans, /therapist/:therapistId, /:id; POST /; PUT /:id; PATCH /:id/progress, /:id/status; POST /:id/goals; DELETE /:id.
- Therapists: GET /api/therapists, /:id, /:id/stats; POST /; PUT /:id; PATCH /:id/availability; DELETE /:id.
- Public GET /health.
- There is no registered auth route in app.js.

## Security and integration findings
1. No backend login/signup route or user model; signToken helper is not exposed through a route.
2. Frontend login is a hard-coded local demo identity, not backend authentication; ProtectedRoute is client-side only.
3. Therapist profile GET/PUT/availability/stats routes accept any authenticated user without consistent ownership/admin checks.
4. Session identity uses profile lookup by email and compares profile _id; treatment plan ownership compares stored therapistId with token user.id. This mismatch must be resolved.
5. Update handlers pass request bodies to Mongoose updates without strict field allowlists; ownership fields/status/progress need validation.
6. No patient model or caregiver-to-patient authorization mapping; real patient/child data must not be used.
7. bcryptjs is declared but no password workflow found.
8. CORS origin is configurable; production origin/credential policy needs review.
9. Error handler returns err.message; production-safe error shaping needed.
10. No automated tests, test framework, lint scripts, CI workflow or verified backend deployment found.

## Provisional assessment
- Domain relevance: strong healthcare/therapy operations concept.
- Technical foundation: intermediate full-stack structure with distinct frontend/backend, MongoDB models, REST route modules and JWT/RBAC middleware.
- Current completeness: low-to-moderate; backend foundation is more complete than the current frontend workflow.
- Security maturity: not production-ready; identity and route authorization gaps.
- Testing maturity: unverified; no automated suite.
- Portfolio suitability: useful supporting healthcare full-stack case study; not a production clinic platform or clinically validated system.
- Numeric score/rank: deferred pending runtime/integration/security/attribution evidence.

## Priority roadmap
1. Add user/account model and real login/signup/token issuance; remove local demo-only authentication.
2. Add a shared frontend API client and wire screens/forms to real backend routes.
3. Normalize user/therapist identifiers and enforce ownership/role rules on every route.
4. Define patient and caregiver relationships with privacy-by-design and synthetic test data only.
5. Add request validation, field allowlists, safe logging and production CORS configuration.
6. Add backend integration and frontend tests; run build, accessibility and mobile QA.
7. Replace stale completion/roadmap claims with milestone-based evidence.

## Verification status
Source inspection completed as listed above. README and API reference rewritten to match current source. Application source unchanged. No runtime, database, API, security, browser, mobile or accessibility tests executed. No numeric ranking assigned.


## Security remediation update — 24 December 2026

- Removed a MongoDB cloud connection URI and demo account email/password from the public completion report; replaced them with a local-only example and a clear statement that no demo login is configured.
- Confirmed current `backend/server.js` reads `MONGODB_URI` from process environment and the checked-in `.env.example` uses a local MongoDB URL.
- If the removed URI was ever valid, its database credential must be rotated/revoked. Git history was not rewritten; prior commits may retain the old value.
- This does not close the wider ClinicOS security audit: no auth/signup route was found in the current backend route tree, and runtime, authorization, build and privacy testing remain pending.
