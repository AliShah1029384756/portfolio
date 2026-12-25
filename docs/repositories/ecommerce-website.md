# ecommerce-website

## Role

Full-stack e-commerce project demonstrating product/catalog and web application workflows.

## Portfolio Value

Useful supporting evidence of full-stack web development, frontend/backend integration, CRUD-style workflows, and practical application structure.

## Audit Status

Previously reviewed and improved as part of the repository cleanup workflow.

## Presentation Guidance

Feature it below the strongest healthcare, education, systems, and platform projects unless the final portfolio specifically targets e-commerce roles.

## Status

**DONE / SUPPORTING PROJECT**


## Taxonomy and archive relationship

- **Primary category:** University & Coursework.
- **Secondary tags:** Full-stack web, e-commerce coursework, frontend/backend integration, database workflows.
- **Standalone repository:** https://github.com/AliShah1029384756/ecommerce-website
- **Academic archive:** https://github.com/AliShah1029384756/university-course-projects/tree/main/ECommerce%20Website
- **Canonical role:** Standalone repository is the primary technical showcase; the academic collection is a reference/archive copy.
- **Formal ranking:** Not assigned under the central ranking framework. Prior qualitative curation notes are not verified scores.
- **Remaining checks:** Reconcile current repository source with archive snapshot, validate core shopping/checkout workflows, identify any simulated or disabled integrations and confirm coursework attribution.
## Source review update — 25 December 2026

Reviewed current `Server.js`, `package.json`, README and frontend authentication pages. Static review only; no npm install, server startup, MongoDB connection, email delivery or browser workflow was executed.

### Additional verified findings
- **Case-sensitive startup mismatch:** the tracked backend file is named `Server.js`, while `package.json` runs `node server.js`. This filename mismatch can prevent the documented `npm start` command from launching on case-sensitive filesystems (including typical Linux hosting).
- **Password-reset link mismatch:** the backend listens on port 3001, but generated password-reset emails point to `http://localhost:3000/reset-password.html`. This is inconsistent with the documented backend port and is a localhost-only URL, not a deployable public reset URL.
- **Reset-token storage:** password-reset tokens are held in a process-local JavaScript `Map`; tokens are lost on restart and are not shared across multiple server instances.
- **Storefront/backend scope mismatch:** the inspected backend defines user signup/signin, password reset and profile routes, but no product, cart, checkout, payment or order API was found in the inspected server. The presence of storefront HTML pages should not be presented as proof of a persisted end-to-end shopping workflow.
- **No automated test suite:** `package.json` defines a test script that deliberately exits with “no test specified”; no actual test runner or test files were found in the inspected tree.
- Positive controls include bcrypt password hashing, JWT authentication for the profile endpoint, Helmet and rate limiting on authentication endpoints, plus environment-based secret configuration for JWT/email/database settings. CORS is enabled globally without an origin allowlist in the inspected setup.

### Assessment
Describe this as a coursework storefront with an authentication/account-recovery backend prototype, not a verified full-stack transactional e-commerce platform. Resolve the startup filename and reset-link configuration before claiming reproducible deployment. No source files were changed and no tests were executed.
