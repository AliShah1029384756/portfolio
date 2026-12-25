# SchoolIEP — Source-backed Project Audit

## Identity
- Repository: https://github.com/AliShah1029384756/SchoolIEP
- Case study: https://alishah1029384756.github.io/AliShah1029384756/projects/schooliep.html
- Demo: https://alishah1029384756.github.io/AliShah1029384756/demos/schooliep/ — standalone sample-data frontend, not connected to backend.
- Domain: EdTech / Education support / Individualized Education Plan workflow management.
- Relationship: related to AutiSmart in the broader student-support/autism-education space; separate product and repo. Module reuse map records conceptual reuse, not verified code percentage.
- Attribution: repository maintainer identified; exact solo/team contribution needs owner confirmation before strong ownership claims.

## Source scope
Inspected repository tree, README, API documentation, project/setup guides, roadmap, historical phase report, changelog, module reuse map, backend/frontend manifests, app/server, auth middleware, all five models, all five route modules, frontend App/main and four primary screens, env templates.

## Architecture and stack
- Backend: Node.js, Express 4.19.2, Mongoose 8.5.1, MongoDB, jsonwebtoken 9.0.2, cors 2.8.5, dotenv 16.4.5, nodemon 3.1.4.
- Frontend: React 18.2.0, React DOM 18.2.0, React Router 6.24.1, Vite 5.3.4, CSS3.
- Express connects to MongoDB before listening on port 5001; default DB URI is local schooliep.
- Five domain route groups: ieps, students, goals, parents, progress.
- React app has four screens: dashboard, students, goals, progress.
- No shared API client or frontend backend requests found. VITE_API_URL is declared in .env.example but unused by inspected screens.

## Models
- Student: firstName, lastName, unique studentId, grade, schoolId, disabilities, specialNeeds, timestamps.
- Parent: firstName, lastName, email, phone, relationship, studentId ObjectId ref Student, schoolId, consentGiven, timestamps.
- IEP: studentName string, grade, schoolId, status enum draft/active/inactive/expired, startDate/endDate/nextMeeting, notes, timestamps.
- Goal: iepId ObjectId ref IEP, description, category, status, targetDate, progressPercentage 0–100, observations, timestamps.
- ProgressReport: iepId ObjectId ref IEP, period quarter/semester/year, summary, overallProgress 0–100, observations, timestamps.
- IEP stores studentName as text; it has no Student ObjectId reference. Older docs describe richer relationships than source.

## API routes
All domain routes require JWT Bearer token through authenticate.
- IEPs (8): GET /; GET /school/:schoolId; GET /student/:studentName; POST /; GET /:id; PUT /:id; PATCH /:id/status; DELETE /:id.
- Students (6): GET /; GET /school/:schoolId; POST /; GET /:id; PUT /:id; DELETE /:id.
- Goals (6): GET /; GET /:id; POST /; PUT /:id; PATCH /:id/progress; DELETE /:id.
- Parents (6): GET /; POST /; GET /student/:studentId; GET /:id; PUT /:id; DELETE /:id.
- Progress (6): GET /reports/:iepId; GET /:iepId; POST /; PUT /:id; PUT /goal/:goalId; GET /summary/:iepId.
- Public GET /health. Total 32 route handlers. No /api/auth router.

## Security findings
1. authenticate verifies Bearer token using JWT_SECRET; missing token returns 401, missing secret 500, invalid/expired token 401.
2. No login/signup route, token-issuing helper or user model exists; middleware only validates tokens issued elsewhere.
3. No role/permission middleware or school/record ownership checks found. Any valid token can reach all domain routes.
4. Create/update handlers generally pass req.body directly to Mongoose; add strict allowlists and validation.
5. Parent has a Student ObjectId reference, but no school/tenant access enforcement.
6. IEP studentName string is not relational; duplicate names/renames can break association.
7. Error handler returns err.message; production-safe error shaping/logging required.
8. Student/child disability and special-needs fields are sensitive. Use synthetic data only; privacy and access controls are prerequisites for real-world use.
9. No tests, lint scripts, CI workflow or verified backend hosting found.

## Frontend reality
- Dashboard: hard-coded metrics, fictional student names, fixed activity list.
- Student Management: search/select controls and Add Student button with no behavior.
- IEP Goals: form-like fields and Save Goal button with no submit/API behavior.
- Progress Reports: fixed percentage cards and observation textarea; no report persistence/export.
- App has no login, auth context, protected route, API client or network requests.
- Demo is a standalone fictional sample-data UI.

## Historical-document reconciliation
- SCHOOLIEP_PHASE1_REPORT.md claims “100% complete & production ready”, 31 endpoints, complete auth/RBAC, export, responsive design and other features. Not supported by current checkout.
- API_DOCUMENTATION.md omitted actual IEP status route, used studentId where implementation searches studentName, and included endpoint descriptions that did not match route code.
- SETUP_GUIDE.md includes /api/auth/login example, but no auth route is registered.
- PROJECT_GUIDE.md describes API integration and role-based architecture as guidance, not implemented functionality.
- ROADMAP.md is a brief future-phase list, not a verified completion tracker.

## Assessment
- Domain relevance: strong EdTech use case.
- Backend foundation: beginner-to-intermediate CRUD/data-modelling prototype.
- Frontend completeness: low; screens are static.
- Authentication/authorization: incomplete; verifier exists, issuer and access control missing.
- Data model: five useful entities, but Student–IEP relationship needs normalization.
- Testing/deployment: unverified; no automated suite or backend deployment evidence.
- Portfolio suitability: supporting EdTech/full-stack case study, not a production institutional IEP platform.
- Numeric ranking: deferred until attribution, runtime, integration, security and test evidence are established.

## Priorities
1. Implement user/account model and login/token issuance.
2. Add roles, school tenancy and per-record ownership checks.
3. Normalize Student–IEP–Parent references; plan safe migration.
4. Add strict request validation and update allowlists.
5. Build API client and connect all frontend workflows.
6. Add automated API/UI tests and MongoDB-backed integration checks.
7. Complete mobile/accessibility QA and deploy backend.
8. Rewrite historical status/report only after implementation evidence is available.

## Verification status
Source inspection completed. README, API reference and phase report corrected; central audit, tracker, catalogue and stack index updated. Application source unchanged. No runtime, database, API, security, browser, mobile or accessibility tests performed.


## Security scope decision — 25 December 2026

No application source changes were made during the remediation pass. The current backend has JWT verification middleware but no user model, login/token-issuing route, role system, school-tenancy model or record-ownership rules. All domain routes accept any token signed with the configured secret, and their handlers do not scope records to a school or user. The frontend remains a disconnected visual shell with no authentication flow or API integration.

**Decision:** do not invent roles, token claims or school-ownership rules as a quick patch. SchoolIEP remains an academic prototype and must use fictional/synthetic records only. Do not enter real student, disability, IEP, parent or progress data.

A real access-control implementation needs an explicit product decision covering:
1. Who creates users and issues JWTs.
2. Which roles exist (for example school administrator, teacher, specialist, parent) and what each role may do.
3. How users are scoped to a school.
4. Which records each role can read/create/update/delete, including parent-to-student relationships.
5. How existing records are migrated to normalized Student–IEP relationships.

This is a requirements/design gate, not a reason to turn a small academic prototype into a production system prematurely. No runtime/security tests were run.
