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
