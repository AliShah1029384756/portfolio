# Auth App — Authentication and Automated Testing

## Canonical identity
- **Repository:** [AliShah1029384756/auth-app](https://github.com/AliShah1029384756/auth-app)
- **Canonical project:** Node.js authentication learning application.
- **Primary category:** Backend Web Application.
- **Secondary tags:** Authentication, Express, EJS, password hashing, automated testing, QA, Jenkins pipeline concepts.
- **Relationship:** Standalone coursework/technical project; its GitHub Pages browser preview is a separate sample-data presentation, not the running backend.
- **Attribution:** Repository owner is known; exact individual/team contribution is not established by the inspected source alone.

## Purpose and scope
Demonstrates signup/login request handling, input validation, bcrypt password hashing, server-rendered forms, and unit/integration testing. It is an educational implementation, not a production identity provider.

## Verified implementation
- Express 5 application with EJS view rendering.
- GET / redirects to /login; GET /login and GET /signup render forms.
- POST /signup and POST /login process authentication requests.
- Email is trimmed/lowercased; username is trimmed.
- Email basic-regex validation, minimum 6-character password, minimum 3-character username.
- Duplicate email returns 409; invalid input returns 400; successful registration returns 201.
- Passwords are hashed with bcryptjs (cost factor 10); login compares hashes and returns 200 or generic 401.
- User records are stored in a process-local array; there is no persistent database.
- Login does not create a session, cookie or token.
- EJS login/signup pages are minimal HTML forms.

## Technology inventory
| Layer | Verified technology |
|---|---|
| Runtime/language | Node.js / JavaScript CommonJS |
| Server | Express ^5.2.1 |
| Templates | EJS ^5.0.2 |
| Password hashing | bcryptjs ^3.0.3 |
| Declared but not used in inspected app | express-session ^1.19.0 |
| Tests | Mocha ^11.7.5, Chai 4.3.10, Supertest ^7.2.2 |
| Declared test dependency not referenced in inspected tests | chai-http ^4.4.0 |
| Reports | Mochawesome ^7.1.4 |
| Storage | In-memory JavaScript array |
| CI | README Jenkins example only; no committed Jenkinsfile/workflow found |
| IDE/editor | Unknown — verify |

Versions are package manifest declarations, not proof that each dependency is exercised at runtime.

## Architecture
    app.js
      └── src/routes/authRoutes.js
            ├── GET /login, GET /signup → EJS views
            └── POST /login, POST /signup → authController
                  ├── validators.js
                  └── bcryptjs

The test suite separates validator unit tests from Supertest integration tests. tests/pages/LoginPage.js and SignupPage.js are request helper wrappers, not browser-driven Page Object Model automation.

## Test evidence
- 19 unit test cases are present in tests/unit/validators.test.js.
- 20 integration test cases are present in tests/integration/auth.test.js.
- Total source-defined cases: 39.
- npm scripts exist for all tests, unit tests, integration tests and Mochawesome report generation.
- README historically claims all 39 passed, but tests were not executed during this documentation pass. Current pass status is therefore **not independently verified**.
- No committed Jenkinsfile or GitHub Actions workflow found in the inspected repository root/tree.

## Important limitations and risks
1. Process-memory storage loses accounts on restart and is unsuitable for multi-instance deployment.
2. Successful login only returns a JSON success response; there is no session/token or persistent authenticated state.
3. No CSRF protection, rate limiting, lockout, bot protection, Helmet or secure cookie configuration.
4. Synchronous bcrypt operations can block the event loop.
5. Basic email regex and minimal password policy; username has no maximum length.
6. No email verification, password reset, MFA or account recovery.
7. Server port is hard-coded to 3000.
8. Forms have minimal feedback/accessibility/styling.
9. Jenkins instructions are a documented setup example, not evidence of an operational committed pipeline.
10. Live backend deployment and runtime/browser/security testing remain unverified.

## Provisional assessment
- **Technical complexity:** Beginner-to-intermediate backend learning project.
- **Implementation scope:** Focused signup/login flow with separated routes, controller and validators.
- **Testing structure:** Meaningful test organization and broad validation/auth-flow cases; execution status still needs confirmation.
- **Security maturity:** Educational only; not production-ready.
- **Professionalism/readiness:** Supporting technical evidence, not a flagship showcase in its current form.
- **Portfolio suitability:** Useful for demonstrating fundamentals in Express, password hashing and testing, especially for junior backend/QA roles. Do not describe it as production-grade authentication or operational CI/CD without additional evidence.

No numeric ranking is assigned until runtime/test evidence and the shared audit rubric are applied.

## Recommended roadmap
1. Add persistent database storage and unique email constraint.
2. Implement session/token lifecycle and secure cookie handling.
3. Add CSRF protection, rate limiting, security headers and centralized error handling.
4. Replace synchronous bcrypt calls with asynchronous APIs.
5. Add input length limits and stronger validation.
6. Improve form error feedback, accessibility and responsive UI.
7. Commit a reproducible CI pipeline and verify successful build history.
8. Run and record unit/integration tests plus security and browser checks.

## Documentation evidence
- Source inspected: app.js, package.json, src/controllers/authController.js, src/routes/authRoutes.js, src/utils/validators.js, test files, page helper classes and EJS views.
- README updated and read-back verification pending until commit.
- Application source intentionally unchanged.
