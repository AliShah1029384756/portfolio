# EduConnect — Source-backed Project Audit

## Identity
- Repository: https://github.com/AliShah1029384756/EduConnect
- Case study: https://alishah1029384756.github.io/AliShah1029384756/projects/educonnect.html
- Browser preview: https://alishah1029384756.github.io/AliShah1029384756/demos/educonnect/ — standalone sample-data demo, not connected to backend/auth/email.
- Category: Education Technology / Student Support Platform.
- Canonical role: Earlier student-support product, distinct from EduCore, FAST-NUCES Resources, SchoolIEP, Spanish Seekho and AutiSmart.
- Attribution: README identifies maintainer; exact solo/team contribution needs confirmation before formal claims.

## Purpose and features
Prototype combining forum discussion, counseling requests, learning resources/bookmarks, profile management, progress tracking and admin tools. Source includes signup/signin, bcryptjs/JWT, role checks, forum CRUD subset, counseling booking/status management, resource filtering/bookmarks, profile update/image upload, tracker entries/summary, admin user/session endpoints, static frontend and GET /health.

## Source inspected
app.js, package.json/package-lock.json, .env.example, .gitignore, config/multer.js, all eight controllers, auth/error middleware, all eight route modules, utils/store.js, utils/errorResponse.js, public HTML pages and JavaScript feature modules.

## Critical architecture correction
app.js conditionally calls mongoose.connect(MONGODB_URI), but controllers import db from utils/store.js, which exports in-memory arrays/maps. No Mongoose models or feature-level database queries were found. Feature data is therefore **not persisted in MongoDB**; users, posts, sessions, bookmarks and tracker entries reset on process restart. Multiple instances do not share state. The original default-branch audit found a seeded admin and forum post with hard-coded credentials. The `security/batch-01-educonnect` working branch removes the fixed credentials and seeds the administrator only from explicit environment configuration.

## Technology inventory
| Layer | Evidence |
|---|---|
| Runtime/language | Node.js / JavaScript CommonJS; version not pinned |
| Server | Express ^4.21.2 |
| ODM/connection | Mongoose ^7.8.7; connection attempt only, no model-backed feature persistence |
| Password hashing | bcryptjs ^2.4.3 |
| JWT | jsonwebtoken ^9.0.0 |
| Async wrapper | express-async-handler ^1.2.0 |
| Environment | dotenv ^16.5.0 |
| Security | helmet ^8.1.0; express-rate-limit ^7.5.0; express-mongo-sanitize ^2.2.0; xss-clean ^0.1.4; hpp ^0.2.3 |
| Other middleware | cors ^2.8.5; cookie-parser ^1.4.7 |
| Upload | multer ^1.4.5-lts.2 |
| Email | nodemailer ^6.9.1 declared; no transporter/send call |
| Frontend | HTML, CSS, vanilla JS, Bootstrap 5.3.0 CDN |
| Dev tool | nodemon ^3.1.10 |
| Storage | In-memory arrays/maps; uploads to public/uploads |
| Tests | No suite; npm test is a placeholder failure |
| Hosting | GitHub Pages sample preview only; backend deployment unverified |
| IDE/editor | Unknown — verify |

## API areas
Auth: signup/signin/forgot-password/reset-password/check-token. Forum: list/create/delete. Counseling: list/book/update/delete. Profile: read/update/upload. Resources: search/bookmarks. Tracker: read/add/summary. Admin: dashboard/users/role changes/delete/sessions. Mail: confirmation/reset placeholders. Health: /health.

## Security and implementation findings
- JWT tokens expire after 8 hours. The original main-branch source used a literal `dev-secret` fallback; the working security branch removes it and blocks startup without a 32+ character `JWT_SECRET`.
- Original signup allowed public counselor self-selection; the working security branch now assigns student role only and removes the role selector.
- Original hard-coded seeded admin credentials were removed in the working branch; optional admin bootstrap now requires environment configuration.
- Frontend stores JWT in localStorage.
- cors() has no explicit origin allowlist.
- Admin UI offers role value user; backend only accepts student/counselor/admin.
- Counselors can update all counseling requests; privacy boundary needs review.
- Multer limit is 5 MB but no MIME/content allowlist; uploads are publicly served.
- Some frontend renderers use innerHTML; output encoding needs systematic review.
- Error handler may include stack traces outside production mode.

## Email/reset reality
Nodemailer is declared but no transporter/send operation exists. Mail controllers return placeholders. Forgot-password creates a process-local reset token but neither returns nor emails it; UI claims a link was sent. Tokens disappear on restart and expire after 30 minutes. End-to-end reset/email confirmation is not implemented.

## Provisional evaluation
- Domain relevance: strong EdTech/student-support concept.
- Feature breadth: moderate; multiple workflows represented in source.
- Architecture: modular routes/controllers/middleware is a positive foundation.
- Technical depth: beginner-to-intermediate full-stack prototype.
- Persistence maturity: low; feature data remains in memory.
- Security maturity: not production-ready.
- Testing maturity: low; no automated suite.
- Portfolio suitability: supporting EdTech/backend case study, not a production-ready flagship claim.
- Numeric ranking: unassigned pending runtime tests, attribution and evidence.

## Improvement priority
1. Replace utils/store.js with Mongoose schemas and persistent queries.
2. Review/merge the current security branch after tests; configure JWT_SECRET and optional admin bootstrap safely.
3. Add counselor approval and audited role management.
4. Complete secure password reset and real email delivery.
5. Harden uploads, CORS, validation, authorization and output encoding.
6. Add automated tests and CI.
7. Run API, restart-persistence, security, accessibility and mobile checks.

## Verification
Source inspection completed for app bootstrap, manifest, controllers, routes, middleware, store, upload config and key frontend scripts/pages. README and source remediation committed on the separate `security/batch-01-educonnect` branch; 7 commits ahead of main at the time of review. File read-back confirms the JWT fallback, hard-coded admin and public counselor self-selection are removed in that branch. Runtime/API/security/mobile tests have not been run, the branch is not merged, and backend deployment is not established.


## Security remediation — 25 December 2026

Working branch: `security/batch-01-educonnect`; draft PR: https://github.com/AliShah1029384756/EduConnect/pull/1.

- Removed the seeded `admin@educonnect.com / Admin@123` credentials. An initial administrator is created only when both `EDUCONNECT_ADMIN_EMAIL` and `EDUCONNECT_ADMIN_PASSWORD` are explicitly configured; the password must be at least 12 characters.
- Removed the JWT `dev-secret` fallback from signing and verification. Server startup now requires a configured `JWT_SECRET` of at least 32 characters.
- Public signup ignores client-supplied roles and always creates a student account. Counselor access is assigned through the admin workflow; the registration UI no longer offers a counselor role.
- Added an environment template and corrected setup/security documentation.

**Scope boundary:** EduConnect remains a learning/prototype codebase with in-memory feature data. This batch did not add MongoDB persistence, email delivery or production architecture. Those are separate decisions, not prerequisites for the targeted security fixes.

**Verification:** GitHub branch comparison shows 7 commits ahead of main and 0 behind. Changed files were fetched/read back and the targeted insecure patterns were absent. No automated tests, runtime/API tests, deployment checks or CI runs were available. Merge/deployment remains pending regression verification.


## Security unit tests — 25 December 2026

- Added `npm test` using Node's built-in test runner.
- `utils/authPolicy.js` centralizes the student-only public signup role; the auth controller now uses this helper.
- `utils/adminBootstrap.js` validates optional first-admin environment configuration; the in-memory store uses the validated config before hashing the password.
- `tests/securityPolicy.test.js` covers five cases: public signup cannot request admin/counselor role, optional bootstrap, normalized valid config, incomplete config rejection and minimum password length.
- All five helper tests passed in an isolated Node.js run; branch files were read back. Full HTTP/JWT/password/login/admin route integration tests remain outstanding. PR #1 remains draft and unmerged.


## Auth API integration tests — 25 December 2026

- Added `tests/authApi.integration.test.js` and GitHub Actions CI on the security branch.
- GitHub Actions: **10/10 tests passed** — five HTTP tests against the actual Express auth router and five existing policy unit tests.
- Verified signup role injection is ignored, missing fields and duplicate email are rejected, incorrect password is rejected, and issued JWTs verify through `/check-token`.
- Test setup uses the in-memory feature store. It does not verify MongoDB persistence, email/reset delivery, upload validation, broader authorization, production CORS or deployment.
- Draft PR #1 remains open and unmerged.
