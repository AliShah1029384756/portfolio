# AutiSmart — Personal Experimental Repository Audit

## 1. Identity and relationship
- Repository: https://github.com/AliShah1029384756/AutiSmart-Self-Test-
- Type: personal/experimental full-stack codebase.
- Domain: assistive technology, EdTech, healthcare-adjacent software, AI/ML experimentation.
- Status: experimental; deployment/runtime unknown.
- Separate from final collaborative FAST-NUCES FYP: https://github.com/AliShah1029384756/Fyp-Autismart
- Current tree comparison: personal repo has 191 blob files; FYP repo has 157. 98 files have identical blob SHAs; the repositories also have many different or diverged files. They are related code lineages, not interchangeable copies.
- Authorship: repository is personal, but commit-level attribution and exact contributions to inherited/shared code still need verification.

## 2. Source inspection performed
Inspected recursive repository tree, README, root/backend/frontend manifests and lockfiles, backend server, routes, controllers, models, data-access and service modules, auth/role/child-ownership middleware, email/SMS config, frontend router/context/API/pages, Flask inference service, ML requirements and Kaggle notebook structure/metadata.

## 3. Product scope found in source
- Caregiver/expert/admin accounts, registration, login, OTP verification and role-aware navigation.
- Child profiles and caregiver ownership; expert assignments.
- Assessments with six categories: Eye Contact, Social Interaction, Communication, Repetitive Behavior, Sensory Sensitivity, Focus & Attention.
- Assessment results, category scores, progress history and PDF child reports.
- Groq-powered personalized quiz generation and AI emotion scenarios/feedback.
- Rule-based recommendations mapping category severity to seven games.
- Interactive games in frontend: Memory Match, Sound Matching, Color Matching, Emotion Explorer, Pattern Builder, Eye Contact Game, Communication Builder.
- Caregiver–expert REST chat and Socket.IO real-time messaging.
- Admin user and assessment management, notifications and expert assignment workflows.
- Separate ViT-B/16 image-classification microservice.

These are source-level capabilities; no complete end-to-end execution was performed.

## 4. Architecture and stack

### Frontend
- React ^19.2.0, React DOM ^19.2.0, Vite ^7.2.4, @vitejs/plugin-react ^5.1.1.
- React Router DOM ^7.9.6, Axios ^1.13.2.
- Bootstrap ^5.3.8, Bootstrap Icons ^1.13.1.
- Chart.js ^4.5.1, react-chartjs-2 ^5.3.1.
- Socket.IO Client ^4.8.3, react-webcam ^7.2.0, react-form-builder2 ^0.20.3.

### Backend
- Node.js (not pinned), Express ^5.1.0.
- MongoDB driver ^7.0.0, Mongoose ^9.0.0.
- bcryptjs ^3.0.3, jsonwebtoken ^9.0.2.
- Socket.IO ^4.8.3, Groq SDK ^0.37.0.
- Firebase ^12.6.0, Firebase Admin ^12.1.0.
- Nodemailer ^8.0.7, Twilio ^5.10.6, Multer ^2.1.1, PDFKit ^0.17.2, Axios ^1.13.6.
- dotenv ^17.2.3, nodemon ^3.1.11.

### ML service
- Python (not pinned); Flask >=3.0.0, PyTorch >=2.0.0, torchvision >=0.15.0, Pillow >=10.0.0.
- Notebook also imports pandas, NumPy, scikit-learn, Matplotlib, tqdm.
- Model file expected: ML/best_vit_b16.pth; not present in current Git tree.

Dependency declarations do not prove every Firebase/Twilio/PDF/email feature is fully configured or production-operational.

## 5. Backend architecture and models
- Express server creates HTTP server + Socket.IO; MongoDB connection attempted asynchronously.
- Route mounts: /api/auth, /api/admin, /api/caregiver (child and goal routes), /api/assessments, /api/chat; public /health.
- Models: User, Child, Assessment, AssessmentResult, ChildQuiz, ChildGoal, Activity, Message.
- Services include authentication, child management, assessment scoring/results, Groq quiz generation, recommendations, chat and AI chat.
- ChildOwnership middleware checks caregiver ownership and expert assignment; role middleware used on admin/chat and selected assessment operations. Verify every route's protection in a dedicated security test before claiming complete RBAC.

## 6. Assessment and scoring
- Assessment categories and response score arrays are application-defined.
- AssessmentResult stores totalScore, totalQuestions, scorePercentage, autismLevel, categoryScores and individual answers.
- Frontend labels results as Beginner / Intermediate / Advanced based on application thresholds.
- Recommendation service uses a 0.40 severity threshold to flag categories and maps these to games.
- These are software heuristics, not clinically validated screening or diagnostic criteria. Do not use medical labels or claim diagnostic validity.

## 7. ML research and inference
- Kaggle notebook title: Autism Spectrum Disorder Detection — ViT and CNN Models Training.
- Notebook metadata identifies a Kaggle dataset source and GPU-enabled notebook.
- Architectures explored: ViT-B/16, AlexNet, MobileNet V2, MobileNet V3 Large, RegNet X-400MF, DenseNet-121 and DenseNet-169.
- Flask service reconstructs torchvision ViT-B/16 with a two-class head; transforms images to 224×224 and ImageNet normalization; returns autistic or non_autistic plus softmax confidence.
- Flask expects best_vit_b16.pth in ML directory; file is absent from repository tree.
- Notebook results/metrics require a separate reproducibility review; no metric claim is approved by this audit.
- A single-image classifier is not a clinical autism diagnostic system. Dataset provenance, consent, representativeness, leakage, calibration, bias and external validation are unresolved.

## 8. Security, privacy and reliability observations
1. Backend server continues starting after MongoDB connection failure, potentially creating partial service behavior.
2. CORS and Socket.IO allowed origins are hard-coded to localhost:5173 and 127.0.0.1:5173; production allowlist required.
3. Flask inference endpoint has no visible authentication, upload-size limit or rate limit in inspected source.
4. Flask loads weights at startup and exits if best_vit_b16.pth is missing.
5. Child profiles contain names, DOB, diagnosis, special needs, notes, image references and detection history; this is sensitive child information.
6. Review role/ownership enforcement on every API and Socket.IO event, uploaded file authorization, Firebase storage rules, retention/deletion, report exports and logs.
7. Assessment score labels and AI-generated advice need explicit non-diagnostic disclaimers and professional review.
8. No automated test suite or complete test evidence was established in this pass.

## 9. Portfolio evaluation
- Scope/ambition: high for an academic/personal experimental system.
- Technical breadth: substantial across frontend, API, database, real-time communication and ML.
- Functional completeness: source modules exist; runtime/integration not independently verified.
- AI/ML validity: research prototype only; weights absent, reproducibility and metrics not verified.
- Security/privacy: sensitive domain, requires further review before real-world use.
- Portfolio role: potentially a strong full-stack/AI case study, but not a clinically validated product. Keep separate from team FYP and avoid sole-authorship claims for shared code.
- Numeric rank: deferred pending contribution map, end-to-end QA, reproducible ML evidence and security review.

## 10. Improvement priorities
1. Map personal-vs-FYP source lineage and individual contribution.
2. Verify dataset provenance, license/consent, split integrity and held-out metrics.
3. Recover model artifact with provenance/checksum and run reproducible inference tests.
4. Secure Flask service with authentication, upload limits, validation and rate limiting.
5. Perform child-data privacy, retention, deletion and access-control review.
6. Add backend/frontend/ML integration and automated tests using synthetic data.
7. Verify deployment configuration, production CORS, secrets, storage rules and monitoring.

## 11. Verification boundary
Source-level audit completed. README and central record updated. No application source code changed. No runtime, model inference, database, email, SMS, Groq, Firebase, mobile, accessibility or penetration tests performed.


## Security follow-up — 25 December 2026

- Removed partial Groq API key disclosure from startup logs in `backend/services/gemini.service.js`; the key remains environment-configured. Read-back verified after commit.
- This does not complete the broader sensitive child-data privacy/security review. API authorization, upload validation, storage rules, consent, retention, deletion, logging and synthetic-data end-to-end testing remain outstanding.

## Security follow-up — 25 December 2026

Additional route/service review confirmed these concrete risks in the personal repository's current source:

- The MongoDB connection failure handler logs the full `process.env.MONGO_URI` value. If a real URI is configured, this can expose database credentials in deployment logs. Do not share logs; remove URI-value logging and rotate any credential that may have been exposed.
- Socket.IO authenticates the connecting user with JWT, but the `send_message` event accepts a client-supplied `receiverId` and saves/delivers without checking that the receiver is an approved caregiver–expert contact. The REST message/history routes similarly accept arbitrary contact IDs without an explicit approved-assignment check in the inspected route/service path.
- Chat uploads are written under `backend/uploads/chat` and exposed by an Express static mount at `/uploads/chat`; possession of a URL may therefore permit access without the authenticated chat API. Review whether uploaded child-related documents/images should be private, access-controlled and expiring.
- Chat upload validation trusts the multipart MIME type and extension; file content/signature validation and malware scanning were not found in the inspected middleware.
- The Flask `/predict` endpoint has no authentication, upload-size limit or rate limit in the inspected source; `/health` and prediction routes are exposed by the Flask app. The model artifact `best_vit_b16.pth` is absent from the repository tree, so inference cannot be reproduced from the checked-in files alone.
- The child route collection applies JWT authentication globally and ownership middleware to individual child routes, but `GET /all-children` is only authenticated at route level; verify its controller role filtering before treating expert/admin access as safe.
- Email configuration logs the email account and a suffix of the SMTP password. Although masked, avoid credential-derived debug output in production logs.

No source code was changed in this follow-up. These are static source findings, not penetration-test results. Immediate priorities: stop logging the MongoDB URI; enforce approved-contact authorization for REST and Socket.IO chat; protect uploaded files; and add Flask upload/auth/rate limits. Use synthetic data only until a complete child-data privacy, consent, retention, deletion and access-control review is completed.


## Security remediation — Fast-track Batch 1 (25 December 2026)

Working branch: `security/batch-01-autismart` (19 commits ahead of `main` at the time of review); draft PR: https://github.com/AliShah1029384756/AutiSmart-Self-Test-/pull/3.

### Changes implemented on the working branch
- Backend startup requires a unique `JWT_SECRET` of at least 32 characters.
- MongoDB connection failure logs no longer print the raw URI, raw error object or stack trace.
- Email configuration no longer logs the email account or SMTP password suffix; TLS certificate verification is no longer disabled.
- The hard-coded `admin@autismart.com / Admin@123` bootstrap was replaced with `AUTISMART_ADMIN_EMAIL` and `AUTISMART_ADMIN_PASSWORD` configuration. The script refuses a weak/missing password and avoids silently treating a non-admin email account as an administrator.
- Added a shared `canCommunicate` check requiring an approved caregiver–expert relationship. It is enforced for REST message history, sending, read receipts, and Socket.IO message/typing events.
- Removed the public static chat-upload mount. A private attachment endpoint now checks that the authenticated user is a sender or receiver in the message record before serving the file. The frontend retrieves attachments using its authenticated API client; old `/uploads/chat/...` records are resolved through the protected endpoint.
- Added `backend/.env.example` and updated backend setup and security documentation.

### Remaining risks / not included in this fix batch
- Flask `/predict` still requires authentication, upload-size/content validation and rate limiting before public exposure.
- Production CORS allowlist, database connection-failure startup behavior, and full role/object authorization across all child-related routes still need review.
- Chat upload middleware still trusts client-supplied MIME metadata; file-signature validation and malware scanning remain separate work.
- Consent, data retention/deletion, Firebase storage rules, exported reports and complete child-data privacy review remain open.
- No runtime, build, automated regression, browser, mobile or penetration tests have been run. The Vercel status check now reports success; this is not an end-to-end health/runtime test, so no production-readiness claim is made.
- Git history was not rewritten. If the previous default admin credentials were ever used in a live database, rotate/remove that existing account separately. The code change does not modify existing database records.

The final team repository `Fyp-Autismart` was not modified. Keep this personal experimental project separate from the collaborative FYP.

**Verification boundary:** working-branch files were fetched and read back; the branch compares as 19 commits ahead and 0 behind main. This is source-level remediation evidence only, not proof of successful runtime behavior or production readiness.


## Chat authorization unit tests — 25 December 2026

- Added `backend/services/chatAccessPolicy.js` as the pure policy for caregiver-approved expert chat relationships.
- Updated `backend/services/chat.service.js` to fetch the two trusted user records and pass them to this policy.
- Added `backend/tests/chatAccessPolicy.test.js` and backend `npm test` via Node's built-in test runner (no new test dependency).
- Five tests passed in an isolated Node.js run: approved caregiver/expert access in both directions; pending/rejected denied; non-approved expert ID denied; same-user, missing-user and unrelated roles denied. Files and service integration were read back from the branch.
- Remaining: MongoDB query integration, REST/Socket.IO end-to-end authorization, attachment participant-only access, upload validation and broader child-data lifecycle checks. PR #3 remains draft and unmerged.


## Protected attachment access tests — 25 December 2026

- Added `backend/services/attachmentAccessPolicy.js` for safe filename validation and participant-scoped attachment lookup filters.
- Updated `backend/routes/chatRoutes.js` to reject unsafe filenames and query only messages where the requesting user is sender or receiver, preserving compatibility with current and legacy attachment URLs.
- Added three Node built-in tests: safe filename/path traversal, URL+participant filter structure, and requester identity scoping. All three passed in an isolated Node.js run; GitHub read-back confirmed route wiring.
- Combined with the five chat relationship policy tests, eight focused unit tests now cover chat authorization helpers. They do not prove MongoDB query execution, HTTP response behavior, file existence/serving, Socket.IO delivery or upload content safety.


## Backend security CI verification — 25 December 2026

- Added root-level GitHub Actions CI to install backend dependencies and run `npm test` on pushes and pull requests.
- GitHub Actions: **8/8 focused unit tests passed** — five caregiver–expert relationship policy tests and three attachment filename/query policy tests.
- These tests do not execute MongoDB queries, Express chat routes, Socket.IO, attachment file serving, upload middleware or Flask inference.
- Synthetic-data database/API integration, upload validation and the wider child-data lifecycle review remain open. Draft PR #3 remains open and unmerged.


## Chat upload policy coverage — 25 December 2026

- Added `backend/services/chatUploadPolicy.js` for a shared allowlist of declared MIME types and the existing 20 MB maximum; `uploadChat.middleware.js` now uses it.
- Added four tests for allowlisted types, disallowed types, file-size boundaries and missing/empty/oversized metadata.
- GitHub Actions passed **12/12 tests** across all chat relationship, attachment policy and upload metadata tests.
- MIME type is client-declared; this is not file signature/content validation. Actual multipart upload, database-backed download, malware scanning, REST/Socket.IO and Flask inference remain untested.
