# GitHub Professionalization & Remediation Register

> **Version:** 1.0 — 23 December 2026  
> **Purpose:** Single source of truth for every known cleanup, correction, duplicate, removal candidate, security concern, documentation gap, quality check and repository-standardization task before the owner's GitHub account is considered professionally ready.  
> **Execution rule:** This is an audit/remediation plan, not authorization to delete repositories, rewrite history, remove assets, rotate production credentials, or change project code without reviewing the item and its impact first.

## 1. Mission and completion standard

The goal is to professionalize the GitHub account without destroying useful history, breaking live websites, erasing student/team attribution, or making unsupported claims.

A repository is **Professionalized** only when its identity, ownership, purpose, README, description/topics, source tree, setup, tests/CI, security, license, deployment, evidence and archive relationships have been checked. A commit alone does not prove that a live deployment or runtime works.

### Remediation statuses

- **Confirmed — action required:** A specific inconsistency, risk or defect is evidenced in repository files or previous project QA.
- **Candidate — verify before action:** Likely cleanup target, but deleting/renaming/merging requires checking usage, history, ownership or stakeholder approval.
- **QA required:** No defect is asserted; behavior or quality has not yet been independently tested.
- **Keep / protect:** Do not remove or merge. Preserve as a distinct deliverable or important evidence.
- **External / student-owned:** Document attribution and links only; do not alter another person's repository without explicit authorization.

### Priorities

- **P0 — Security / privacy / data loss:** Address before public promotion or further use.
- **P1 — Public correctness / broken user journey:** Fix before calling a live product professionally ready.
- **P2 — Repository hygiene / maintainability:** Improve after P0/P1.
- **P3 — Polish / optional enhancements:** Nice-to-have, not a release blocker.

### Purpose-fit remediation rule

Apply engineering standards according to each project's actual purpose; do not force a single production-app checklist onto all repositories.

- **Guides, learning resources and simple demonstrations:** prioritize factual correctness, clear explanations, working examples/links, basic usability and safe repository hygiene. Do not add authentication, databases, APIs or deployment infrastructure unless the project genuinely needs them.
- **Coursework and concept proofs:** preserve the original assignment/concept scope; fix incorrect logic, broken examples, unsafe credential handling and misleading claims. Keep academic limitations explicit.
- **Experimental prototypes:** make the intended experiment reproducible and its limitations honest; do not imply clinical, scientific or production validation without evidence.
- **Applications handling accounts, private records or uploads:** require appropriate authentication, object-level authorization, input validation, secret handling and data lifecycle controls.
- **Public-facing websites:** prioritize accurate content, working user journeys, responsive behavior, accessibility and reliable hosting.

A project is complete when it fulfils its intended purpose correctly and honestly—not when every project has the same infrastructure or feature count.

---

## 2. Confirmed findings and remediation tickets

### P0 — Security, privacy and attribution

| ID | Repository / area | Finding | Required action | Status |
|---|---|---|---|---|
| SEC-01 | `university-course-projects/ECommerce Database` | Earlier source contained hard-coded local Oracle connection values and a Seller login that did not validate the entered password. Owner confirms all identified values were dummy/coursework-only, not real or live credentials. | **Current-tree remediation:** replaced connection strings with `ORACLE_CONNECTION_STRING`, changed checked-in config to placeholders, moved Admin credentials to local environment variables, and added Seller password comparison. A read-only sample of the 30 most recent commits exposed the historical local Oracle literals in deletion diffs; owner confirms they were not live credentials, so rotation/revocation is not required. This is a sampled history review, not a complete all-commit/all-branch scan. Environment setup verification and disposable Oracle runtime QA remain separate. Seller passwords remain plain text; coursework only. | Current tree remediated — owner-confirmed dummy values; recent history sampled; full history/runtime QA pending |
| SEC-02 | `university-course-projects/Retail Management System` | Earlier source contained hard-coded local Oracle connection values and fixed Admin/Seller login weaknesses. Owner confirms all identified values were dummy/coursework-only, not real or live credentials. | **Current-tree remediation:** replaced hard-coded connection strings with `ORACLE_CONNECTION_STRING`, changed checked-in config to placeholders, moved Admin credentials to local environment variables, and added Seller password comparison. A read-only sample of the 30 most recent commits exposed the historical local Oracle literals in deletion diffs; owner confirms they were not live credentials, so rotation/revocation is not required. This is a sampled history review, not a complete all-commit/all-branch scan. Verify environment setup and test against a disposable Oracle database. Seller passwords remain plain text; coursework only. | Current tree remediated — owner-confirmed dummy values; recent history sampled; full history/runtime QA pending |
| SEC-03 | `university-course-projects/Inventory Management System` | Initial commit contained a fixed `admin/admin` demo login and sample customer/shopkeeper records; customer/shopkeeper passwords are serialized and compared as plain text. Owner confirms identified password-like values and records are dummy coursework data, not real credentials or live accounts. | Removed the fixed `admin/admin` check and README disclosure; administrator access now requires locally configured `IMS_ADMIN_USERNAME` and `IMS_ADMIN_PASSWORD`. Current tracked sample records were replaced with synthetic fixtures and README boundaries updated. Read-only review of all four commits returned by an Inventory-focused commit search confirmed the initial demo login/sample fixtures and subsequent documentation/fixture remediation. This is a targeted search result set, not a complete all-commit/all-branch scan. No rotation/revocation is required on owner confirmation. Plain-text password storage remains a coursework limitation; compilation/runtime QA remains open. | Current-tree remediated; 4 returned commits reviewed; owner-confirmed dummy values; full history/runtime QA pending; plaintext password design limitation remains |
| SEC-04 | `CareBridge` (student-owned) | README warns that the demo admin page is unprotected and must not be publicly deployed as-is. | Keep local/demo-only until authentication, authorization, CSRF, HTTPS, privacy, audit and backup controls are reviewed. Preserve student ownership. | Confirmed — P0 / External |
| SEC-05 | `AutiSmart-Self-Test-` and `Fyp-Autismart` | Child-related profiles, images, assessments and communication imply sensitive-data risks; security/privacy/runtime evidence is incomplete. | Personal AutiSmart draft PR #3 includes JWT startup validation, secret-safe logs, environment-based admin bootstrap, approved caregiver–expert chat authorization across REST/Socket.IO, authenticated participant-only attachment downloads and upload MIME/size metadata policy. On 26 Dec, a stricter attachment filename allowlist was added and CI passed 12/12 on the updated PR head. Review identified one additional authorization gap: REST and Socket.IO message creation still accept caller-supplied fileUrl, while download authorization relies on a message participant lookup; a user may reference another user's known attachment URL in a new message. PR review comment requests server-side uploader binding/ownership metadata and a cross-user regression test before merge. Team FYP draft PR #2 adds a fail-closed expert gate on caregiver child routes and centralizes existing caregiver/admin ownership checks for personalized assessments; CI passed 13/13. EduConnect draft PR #1 passed 10/10. All three PRs remain draft/unmerged. Remaining: Flask /predict auth/limits, actual file-content validation, production CORS, DB failure behavior, complete child-data authorization/lifecycle, history review and real MongoDB/JWT/API/Socket.IO/download integration. | Partial source remediation + focused CI on draft, unmerged PRs; production and full P0 review remain open |
| SEC-06 | `syed-muhammad-ali-naqvi` public 3D portfolio | Earlier README and three public components exposed private FYP grade details. | Removed grade references from the README, AutiSmart data object, AutiSmart panel binding, space profile and full 3D portfolio card. Read-back of all five files confirms no grade strings remain in the current default branch. Git history was not rewritten; older commits may retain the prior content. | Resolved in current default branch — history not scrubbed |
| SEC-07 | `Arcade-Lab/games/bubble-blast` | Bubble Blast adapts a third-party MIT-licensed game. | Verified `ATTRIBUTION.md` names the original author/source, explains the adaptation boundary and links `LICENSE-MIT.txt`; the full MIT notice is present. Preserve both files in future changes and do not imply wholly original gameplay code. | Resolved — attribution and license verified |
| SEC-08 | All repositories | Secret exposure, real user data, private academic records and credentials have not been exhaustively scanned across every branch/history. | On 26 Dec 2026, listed 40 owner repositories (all reported code-search indexed) and searched indexed default-branch code for common database URI, private-key/token, API-key, JWT, seeded-password and credential patterns. Returned matches were reviewed: local loopback MongoDB examples, `.env.example` placeholders, an empty weather API-key slot, test/demo passwords, and owner-confirmed dummy seeded admin credentials; no live credential was identified in the returned snippets. Important default-branch security findings remain: EduConnect still has the `dev-secret` JWT fallback and seeded demo admin in `main`; both AutiSmart repositories still show the demo admin bootstrap in `main` until their draft remediation is merged, and team FYP PR #2 does not address that bootstrap. This search covers indexed default-branch code only—not every file, branch, tag, Git object, deployment secret, GitHub Secret Scanning alert or connected service. Account-wide review remains open; do not declare the account secret-clean. | 40-repository indexed default-branch pattern scan completed; findings classified; all-branch/history and deployment review open — P0 remains open |
| SEC-09 | `ClinicOS/CLINICOS_COMPLETION_REPORT.md` | A public completion report and initial documentation contained a sample MongoDB URI and demo account details. Owner confirms these were dummy/demo-only, not real/live credentials or accounts. | Removed the URI and demo account identifiers/password from the current report; replaced database configuration with a local-only example. Current `backend/server.js` reads `MONGODB_URI` from environment. Read-only review of all 20 commits returned for this repository found the historical demo login in sample docs/frontend and an ellipsis/local-only database example; no real/live credential was identified, consistent with owner confirmation. No rotation/revocation is required. No history rewrite was performed; the old demo documentation remains in historical commits. | Current tree sanitized — 20/20 returned commits reviewed; owner-confirmed dummy values; no history rewrite |
| SEC-12 | `SchoolIEP` | Initial upload included a hard-coded JWT fallback (`fallback_secret`) and permissive wildcard CORS fallback. Current source removes the JWT fallback and defaults CORS to localhost; `.env.example` contains placeholders and loopback MongoDB only. | Historical initial-commit review confirms the old fallback; owner-wide scan found no live credential. Current prototype remains synthetic-data-only: no login/token issuer or user model, no role/permission or school-tenancy/resource-ownership checks, and request bodies are passed into model operations. Current README explicitly prohibits real child records and disclaims compliance/production readiness. Define identity, tenancy, object authorization, validation and privacy controls before any real-data use. | Historical demo fallback removed from current tree; architecture/security design remains open; keep local/demo-only |\n| SEC-11 | `EduConnect` | Source audit found a hard-coded seeded admin password, a `dev-secret` JWT fallback and public self-selection of the counselor role. | Draft PR #1 on `security/batch-01-educonnect` removes the fixed admin account, requires a 32+ character `JWT_SECRET`, provisions an optional first admin through environment variables and makes public registration student-only. GitHub Actions passed 10/10 tests covering the Express auth router and security policy. Remaining: durable persistence, password-reset/email delivery, upload content validation, production CORS, broader authorization and deployment review. | Source remediation + focused CI verified on draft, unmerged PR |

### P1 — Public correctness, broken journeys and content integrity

| ID | Repository / area | Finding | Required action | Status |
|---|---|---|---|---|
| PUB-01 | `taco-de-paris-website/website-02` | Earlier QA found cart labels remaining in Spanish while English mode was selected. | Source review now confirms Spanish, English and French dictionaries for cart/checkout states, dictionary-driven dynamic labels, and a MutationObserver that re-renders on document-language changes. Test live language switching, persisted cart state and WhatsApp order text before final close-out. | Source remediation verified — runtime QA pending |
| PUB-02 | `bithat-boys-school-website` | Earlier README, missing-info checklist and website used an outdated school email. | Updated README, `MISSING_INFO.md`, homepage structured data, contact link and footer to the owner-confirmed `info.bithatschool@gmail.com`. Live GitHub Pages fetch of the deployed contact link and footer confirms the corrected address. | Resolved — source and live deployment verified |
| PUB-03 | `Arcade-Lab` | Owner reports that the WhatsApp link-share preview image stopped appearing after it had previously been configured. | Live fetch of the deployed Arcade Lab page confirms Open Graph and Twitter metadata point to `arcade-lab-social-preview.jpg`; a separate live fetch of that exact image URL succeeds and identifies a 1200×675 JPEG. WhatsApp client cache/refresh behavior is still outside this source verification. | Live metadata and image verified — WhatsApp cache behavior pending |
| PUB-04 | `Arcade-Lab/README.md` | Earlier root README omitted the existing Fruit Frenzy game. | Reconciled the root README and confirmed all 28 game links are present in the final 28-game index. | Resolved — 28/28 links verified |
| PUB-05 | `Arcade-Lab/GAME-ROADMAP.md` | Earlier roadmap duplicated implemented concepts and retained rejected Pool/Chess ideas. | Rewrote the roadmap to separate the 28 implemented games from future concepts and remove stale duplicates/rejected ideas. | Resolved — roadmap read-back verified |
| PUB-06 | `Arcade-Lab` | Earlier roadmap and QA notes did not distinguish static source audit, basic operation and extended device QA. | Owner confirms all games run; the QA Master Register now records basic operation separately from extended mobile, accessibility, performance and edge-case QA. Do not repeat the completed 28/28 source audits or imply formal device QA. | Partially resolved — basic operation owner-confirmed; extended QA separate |
| PUB-07 | `taco-de-paris-website/website-02` | A mobile navigation issue was reported in earlier QA. | Current source includes a menu-toggle handler that synchronizes `aria-expanded`, closes after navigation, locks body scrolling while open, and responsive CSS for the narrow-screen menu/toggle. Marked source-level fix present; still test the deployed site on narrow Android screens for open/close, focus, overlay, scroll lock and touch behavior. | Source fix verified — device QA pending |
| PUB-08 | `university-course-projects` | GitHub repository description says “17+” while the README badge and current tree contain 16 project folders. | Recounted 17 top-level directories including `.github`, i.e. 16 project folders; README badge/index already correctly say 16. The remaining mismatch is GitHub repository metadata description and requires an authenticated repository-settings edit; no metadata change was made in this pass. | README/count verified — repository description edit pending |
| PUB-09 | `Spanish-Seekho` | Earlier documentation described 183 pages without distinguishing lesson routes, closing activities, indexes and helper pages; the approved target is 28 modules per level. | Verified current tree: 144 numbered core lessons (A1 25, A2 23, B1–C2 24 each), 24 closing activities, six indexes, one A1 practice page and six Spain Life pages = 181 HTML pages / 183 files in level folders. README, AGENTS, curriculum tracker, handoff and master plan now distinguish route counts from curriculum completion. Per-level core+closing distribution is 29 A1 / 27 A2 / 28 each B1–C2; preserve routes/progress and reconcile A1/A2 mappings before claiming the 28-per-level target is complete. | Route count reconciled — curriculum mapping/quality QA pending |
| PUB-10 | `syed-muhammad-ali-naqvi` and `ali-3d-profile` | Two distinct 3D personal-portfolio implementations exist: the older interactive portfolio and the newer ALI — Beyond the Screen project. | Created separate central records and mapped each to its own repository. Keep the newer `ali-3d-profile` as the active project candidate; verify deployments/history before labelling the older repository as legacy or changing its hosting. Do not merge/delete either. | Relationship resolved — legacy/deployment decision pending |
| PUB-11 | `university-course-projects/Snake Game` | `snake.asm` is third-party x86 Assembly source; author credit exists but license/permission was not established. | Updated root project index and folder README to label the code as third-party reference material, retain the original author credit and exclude it from personal authorship/skills claims. No deletion performed. License/permission and coursework relevance still need owner confirmation. | Attribution clarified — permission/license pending |
| PUB-12 | `Computer Networks/CN_proj` and `chess-game` | Two similarly named multiplayer chess implementations exist. They are distinct codebases; the standalone `chess-game` repo duplicates the archive's `Chess Game/` folder, while `CN_proj` is a separate implementation. | Keep two canonical project identities: one for `chess-game` + its archive copy, and one for CN_proj. Do not count the duplicate archive copy as a third project. | Confirmed relationship — Keep / protect |

### P2 — Duplicate records, repository hygiene and documentation

| ID | Repository / area | Finding | Required action | Status |
|---|---|---|---|---|
| DOC-01 | This archive: `docs/repositories/ClinicOS.md` and `clinicOS.md` | Two records exist with case-only filename differences and conflicting detail/status. This can cause Windows/macOS checkout collisions and ambiguous links. | Merge the richer source-backed record into one lowercase kebab-case canonical file (proposed `clinicos.md`); update all links/catalogue/tracker; verify; then remove the redundant record. | Confirmed duplicate — P2 |
| DOC-02 | This archive: `docs/repositories/schoolIEP.md` and `schooliep.md` | Two records exist with case-only filename differences and conflicting completeness/status. | Merge into one lowercase kebab-case canonical file (proposed `school-iep.md`); update all links/catalogue/tracker; verify; then remove the redundant record. | Confirmed duplicate — P2 |
| DOC-03 | `docs/REPOSITORY_TRACKER.md` | Header/table still describes an older 31-repository snapshot, while current connected GitHub inventory search surfaced 40 repositories. | Replace the stale “current 31” claim with a dated inventory snapshot and maintain current owner-owned vs external/student-owned distinctions. | Confirmed stale inventory — P2 |
| DOC-04 | `docs/PROJECT_CATALOGUE.md` | Original 46-entry portfolio registry is still a reconciliation source, not a complete final inventory; some older entries may be duplicate, collection or subproject entries. | Continue project-by-project reconciliation; maintain one canonical record per distinct deliverable, not per folder or repository. | In progress — P2 |
| REPO-01 | `bank-testing` | Root listing includes a 56,874,568-byte MP4, plus `.idea` and `target` directories even though `.gitignore` lists IDE/build exclusions. | Inspect whether the video is essential test evidence and whether IDE/build output is tracked. Move video to a release/external evidence location or Git LFS if justified; remove generated build/IDE files from tracking after preserving source evidence. | Confirmed hygiene candidate — P2 |
| REPO-02 | `auth-app` | `.gitignore` currently ignores only `node_modules/` and `mochawesome-report/`; no standard environment, logs, coverage, OS/IDE exclusions are present. | Inspect source for secrets and add appropriate ignore patterns (including safe `.env.example` exception) only after checking actual config files. | Confirmed gap — P2 |
| REPO-03 | `TEST-PR1` | Repository currently contains only a 39-byte README according to the root listing. | Confirm whether this is a temporary test repository. If no meaningful code/history/dependency exists, archive or delete after owner approval; otherwise rename and document its actual purpose. | Candidate — P2 |
| REPO-04 | `student-learning-agent` | Repository has no visible LICENSE in root listing, while the related `personal-ai-agent` includes MIT. | Decide and add an explicit license only after confirming ownership and third-party dependency/code terms. | QA required — P2 |
| REPO-05 | `Arcade-Lab` | No root LICENSE appeared in the inspected root listing; at least one game contains adapted MIT-licensed material. | Decide whether to license original project code, preserve third-party notices separately, and document mixed-license boundaries. Never apply one blanket license over third-party assets without checking their terms. | QA required — P2 |
| REPO-06 | Main portfolio repository `AliShah1029384756` | Two workflows named `fix-navigation.yml` and `recover-live-css.yml` exist; their current purpose and whether they remain safe/needed have not been revalidated. | Inspect triggers, permissions, write scopes, hard-coded paths and current relevance. Disable/remove obsolete workflows only after verifying they are not part of current recovery/deployment. | QA required — P2 |
| REPO-07 | Repository metadata across account | Older descriptions, topics, homepages, licenses and status labels may not match current project state. | Standardize repository descriptions/topics/homepage URLs, default branch, visibility, license and archive status after per-repo verification. | Audit required — P2 |
| REPO-08 | All active repositories | No complete account-wide proof yet of consistent README sections, setup instructions, screenshots, tests, CI, issue/PR templates, release notes or security policy. | Apply the repository-type checklist in Section 4; do not force identical templates onto static sites, coursework archives, AI prototypes and libraries. | Audit required — P2 |

---

## 3. Duplicate, merge, archive and removal decisions

| Item | Correct treatment | Do not do |
|---|---|---|
| ClinicOS archive records | Merge into one canonical record; remove case-only duplicate after references are updated. | Do not merge ClinicOS source code with AutiSmart. |
| SchoolIEP archive records | Merge into one canonical record; remove case-only duplicate after references are updated. | Do not merge SchoolIEP source code with EduConnect or AutiSmart. |
| `chess-game` repository + `university-course-projects/Chess Game/` | One project, two storage locations; retain archive evidence and identify canonical source. | Do not count or document them as two separate implementations. |
| `university-course-projects/Computer Networks/CN_proj/` | Separate networked chess implementation and separate coursework record. | Do not merge it with `chess-game`. |
| TACO DE PARIS Website 01 + Website 02 | Two distinct website deliverables in one repository; keep separate folders, plans, records and deployment checks. | Do not overwrite Website 01 while polishing Website 02. |
| `syed-muhammad-ali-naqvi` + `ali-3d-profile` | Potential legacy/current overlap; compare before choosing canonical repo. | Do not delete either until the active source/deployment is proven. |
| `TEST-PR1` | Archive/delete only after owner confirms it has no purpose/history to preserve. | Do not delete merely because it looks small. |
| Third-party Snake source | Preserve attribution and license; remove only if inclusion is unnecessary or permission is inadequate. | Never present as original user work. |
| Student-owned repositories | Keep student ownership and mentorship relationship explicit. | Do not modify or claim ownership of another student's repository without permission. |

---

## 4. Professional repository baseline

Apply the checks appropriate to each repository type.

### Identity and presentation
- [ ] Clear repository name, description and purpose.
- [ ] Correct owner/contributor/student/team/client attribution.
- [ ] Topics reflect actual technologies and domain; no keyword stuffing.
- [ ] Homepage points to the correct live site/demo, if one exists.
- [ ] README begins with a concise product summary and status.
- [ ] Screenshots/GIFs are current, optimized and genuinely from the project.
- [ ] Feature list matches current code; no planned feature presented as shipped.
- [ ] Setup, prerequisites, configuration, run, build and test instructions work.
- [ ] Known limitations and demo-vs-original boundaries are explicit.
- [ ] License and third-party attributions are correct.

### Code and repository hygiene
- [ ] No secrets, tokens, credentials, private data, database dumps or logs.
- [ ] Correct `.gitignore` for language/framework, OS, IDE, build outputs and local env.
- [ ] No unnecessary generated bundles, build directories, IDE metadata or huge media blobs.
- [ ] Stable folder naming and consistent lowercase/kebab-case paths where practical.
- [ ] Remove dead/duplicate assets only after confirming references.
- [ ] Lockfiles and dependency manifests are consistent.
- [ ] No unused dependencies, dead workflows or placeholder scripts left unexplained.
- [ ] No broken internal/external links in README or documentation.

### Engineering quality
- [ ] Build/typecheck/lint/test commands are real and documented.
- [ ] CI validates the actual project; no misleading green badge.
- [ ] Input validation, error states and edge cases checked.
- [ ] Security/authentication/authorization reviewed where relevant.
- [ ] Accessibility, keyboard use, reduced motion and responsive behavior tested.
- [ ] Performance and large assets reviewed.
- [ ] Browser compatibility and deployment path verified.
- [ ] Release status and known issues are honest.

### GitHub operations
- [ ] Default branch and branch naming are sensible.
- [ ] GitHub Actions permissions are least-privilege.
- [ ] Workflows run only on intended events and paths.
- [ ] Dependabot/security alerts reviewed where supported.
- [ ] Issue and pull-request templates added when collaboration is relevant.
- [ ] CONTRIBUTING.md / CODE_OF_CONDUCT.md added only when the project accepts contributions.
- [ ] SECURITY.md added for projects that need a vulnerability-reporting path.
- [ ] Releases/tags used for meaningful shipped versions, not artificial activity.
- [ ] Repository archived only when truly inactive and preserved intentionally.

---

## 5. Dated repository inventory snapshot

Connected GitHub repository search surfaced the following **40 repositories** under the owner's account on 23 December 2026. This is a dated snapshot, not a claim that every repository has been fully audited or is currently active.

| # | Repository | Initial professionalization focus |
|---:|---|---|
| 1 | `html-practice-project` | Beginner-project README, scope, code hygiene and whether to keep public |
| 2 | `EduConnect` | Placeholder test script; backend/auth/security/runtime verification |
| 3 | `AutiSmart-Self-Test-` | Sensitive-data security, model provenance, experiment status, separate from team FYP |
| 4 | `portfolio` | This central knowledge/remediation archive; keep catalogue/tracker synchronized |
| 5 | `todo-app` | README, screenshots, accessibility, storage behavior, license |
| 6 | `calculator` | README, edge cases, keyboard/mobile, license |
| 7 | `notes-app` | Persistence, export/privacy, accessibility, README |
| 8 | `expense-tracker` | Local data privacy, validation, calculations, README |
| 9 | `quiz-app` | Scoring/answer flow, accessibility, README |
| 10 | `weather-app` | API key handling, error states, API availability, README |
| 11 | `rest-api` | Validation, error handling, tests, API documentation, secrets |
| 12 | `AliShah1029384756` | Main public portfolio: links, metadata, social preview, workflows, mobile QA |
| 13 | `web-dev-learning-track` | Curriculum accuracy, broken links, content ownership, license |
| 14 | `high-impact-student-projects` | Guide freshness, sources, duplicate content, contribution governance |
| 15 | `university-course-projects` | 16-folder index, attribution, secrets, third-party code and project links |
| 16 | `ClinicOS` | Security/runtime review; archive duplicate documentation record |
| 17 | `SchoolIEP` | Security/runtime review; archive duplicate documentation record |
| 18 | `fast-nuces-resources` | Link freshness, non-official status, mobile/accessibility |
| 19 | `university-course-projects-hub` | Counts/links, mobile, accessibility, demo boundaries |
| 20 | `web-dev-learning-hub` | Curriculum consistency, broken links, mobile/accessibility |
| 21 | `high-impact-student-projects-hub` | Link integrity, count synchronization, mobile/accessibility |
| 22 | `ecommerce-website` | Coursework attribution, checkout/database behavior, tests |
| 23 | `chess-game` | Duplicate archive mapping, multiplayer/security/runtime |
| 24 | `compiler-project` | Reproducible build, generated artifacts, samples/tests |
| 25 | `p2p-communication-system` | Network/security claims, peer identity, transfer integrity |
| 26 | `bus-schedule-optimizer` | Algorithm tests, assumptions, input/output examples |
| 27 | `educore-open-learning-hub` | Resource-link freshness, count discrepancy, accessibility |
| 28 | `bank-testing` | 56.8 MB video and tracked build/IDE artifacts review |
| 29 | `auth-app` | Expand .gitignore, verify test suite and security setup |
| 30 | `syed-muhammad-ali-naqvi` | Remove public grades; resolve overlap with current 3D profile repo |
| 31 | `Fyp-Autismart` | Team attribution, sensitive-data/security review, reproducible setup |
| 32 | `personal-ai-agent` | API key handling, tool permissions, tests, setup and safety boundaries |
| 33 | `student-learning-agent` | License decision, API key handling, tests and overlap with personal AI agent |
| 34 | `TEST-PR1` | Confirm purpose; archive/delete candidate |
| 35 | `VisionSpeak` | Windows setup, model provenance, camera/voice runtime, privacy |
| 36 | `Spanish-Seekho` | Curriculum count reconciliation, PWA/offline, RTL/TTS/accessibility |
| 37 | `bithat-boys-school-website` | Correct approved contact email, school content approval, notices/SEO/mobile |
| 38 | `Arcade-Lab` | Social preview, Fruit Frenzy index, roadmap cleanup, per-game QA, licenses |
| 39 | `taco-de-paris-website` | Website 01 protection, Website 02 localization/mobile menu, content validation |
| 40 | `ali-3d-profile` | Current 3D profile canonical source, mobile/WebGL/performance, social preview |

**External deliverables not included in the 40 owner repositories:** the friend portfolio at `aaa234-design/aaa234-design` and student-owned repositories such as SmartAttend AI, CareBridge, BODY ATLAS, Facial Expression, WordWise and AI Smart IQ Analyzer. Keep their project records and attribution; treat source cleanup as external work requiring permission.

---

## 6. Execution plan — repository-by-repository

1. **Safety first:** scan for exposed secrets and private data; address SEC-01 to SEC-08.
2. **Public correctness:** resolve school contact, TACO Website 02 localization/mobile QA, Arcade social preview and roadmap/index mismatches, public grades, and stale project counts.
3. **Archive cleanup:** merge case-only ClinicOS/SchoolIEP records; reconcile the 31-vs-40 tracker; resolve candidate 3D profile overlap; decide TEST-PR1 and third-party Snake inclusion.
4. **Large/binary and hygiene:** bank-testing artifacts, auth-app ignore rules, licenses, dead files, broken links and generated outputs.
5. **Repository standards:** improve one repository at a time with type-specific README, description/topics, setup, tests, CI, security, licensing and release evidence.
6. **Verification:** run relevant builds/tests, inspect GitHub Actions, verify live deployments, test mobile journeys and record actual results.
7. **Profile finish:** only after the repositories are stable, update GitHub profile README, pinned repositories, portfolio links and public project rankings.

### Per-repository completion record

For each repository, record:
- Baseline commit and default branch.
- Files inspected and issues found.
- Approved changes and files changed.
- Removed/archived items with reason and preservation path.
- Build/test/CI results (only those actually run).
- Live deployment verification, where applicable.
- Remaining known limitations.
- Final status: **Professionalized / Documented / Archived / External / Blocked**.

## 7. Non-negotiable safeguards

- Never delete a repository, branch, workflow, source file, media asset or history merely because it appears unused.
- Never rewrite Git history until a secret-removal plan and backup are confirmed.
- Never merge distinct project identities just because they share a topic or repository.
- Never overwrite TACO Website 01 while changing Website 02.
- Never mix the personal AutiSmart experiment with the final team FYP.
- Never claim a browser simulation is the original backend application.
- Never attribute student work to the mentor.
- Never publish private grades, credentials, child data or unapproved institutional information.
- Never call a repository “production-ready” without actual build/runtime/security evidence.

## 8. Current audit coverage — updated 26 December 2026

The **40/40 repository README/documentation quality pass is complete** (see the dated final batch in `REPOSITORY_TRACKER.md`). This is not a full source/runtime audit of all 40 repositories and must not be described as one.

Additional read-only security evidence now recorded:

- Connected-account inventory: 40 owner repositories matched to the tracker.
- Indexed default-branch secret-pattern search: all 40 repositories reported searchable; returned matches were classified, with no live credential identified in the returned snippets. This is not a complete file/blob scan.
- Branch inventory: 74 refs enumerated (40 default + 34 non-default); all 34 non-default branch trees were returned without truncation. Targeted source/configuration inspections and all-34 compare operations were recorded, but not every blob on every branch was scanned.
- Targeted history reviews include selected high-risk diffs for the university coursework repository, ClinicOS, Inventory Management, SchoolIEP, EduConnect, both AutiSmart repositories and the stale 3D portfolio branch. These reviews have explicit scope limits and do not amount to a complete all-commit/all-ref scan.
- The available read connector does not expose repository/Actions/deployment secret values or a complete Secret Scanning alert inventory.

**Still open:** SEC-08 comprehensive all-ref/history and authorized secret-store/alert review; SEC-05 AutiSmart endpoint and integration/security gates; SEC-06 stale public branch/history privacy disposition; SEC-12 SchoolIEP identity, authorization, tenancy and validation design; plus project-specific runtime, deployment, accessibility and device QA. Draft PRs remain unmerged. No destructive cleanup, branch deletion, history rewrite, credential rotation or collaborative PR merge is authorized by this register alone.


## Phase 1 reconciliation notes — 24 December 2026

- The former `PUB-10` overlap is now clarified at the repository/documentation level: `syed-muhammad-ali-naqvi` is the older interactive 3D portfolio; `ali-3d-profile` is the separate ALI — Beyond the Screen project with its own source-backed record. Confirm current deployments/history before final legacy/archive metadata changes.
- Rechecked the current `syed-muhammad-ali-naqvi` default-branch README: it contains no FYP grade values or grade references. `SEC-06` is resolved in the current tree; historical commits may still retain prior material and were not rewritten.
- `TEST-PR1` contains only a placeholder README in its current default-branch tree. Keep the disposition decision pending history review and owner approval; no deletion or archival has been performed.
- The Personal AI Agent and Student Learning Agent now have source-backed central records. Runtime, dependency, tool behavior and code-execution security validation remain separate follow-up work.


## P0/P1 documentation reconciliation — 25 December 2026

- Rechecked the older `syed-muhammad-ali-naqvi` portfolio README in the current default branch: no private grade values or grade references remain. Historical commits were not rewritten.
- Rechecked the current coursework sources for SEC-01 to SEC-03: Oracle connection strings are placeholders in checked-in config and are read from local environment variables; Admin credentials are environment-configured; Seller login compares username and password; Inventory Management reads local admin environment variables and has no fixed default login.
- Corrected stale public documentation discovered during this pass: Retail Management README and central E-Commerce/Retail/Inventory project records now describe the current code rather than the earlier insecure implementation. Retail Seller passwords remain plain text and all three coursework apps still require build/runtime validation. Owner confirms the ECommerce/Retail historical Oracle values were dummy-only; no rotation/revocation is required.
- Removed private academic result values from the public `REPOSITORY_TRACKER.md`; the tracker now records only that private academic results are intentionally excluded.


### Historical-content boundary — 25 December 2026

- The current default-branch `REPOSITORY_TRACKER.md` was read back after removal of private academic result values and contains no such values.
- GitHub search still returned an older immutable commit snapshot of the former tracker content. This is consistent with the earlier note that history was not rewritten; removing historical content would require a coordinated history rewrite/force-push and is **not authorized or performed** in this pass.
- Treat the current branch as corrected, but do not claim the information is erased from public Git history. Decide separately whether a history scrub is necessary, with backup and collaborator/deployment impact review first.


### Targeted AutiSmart current-source scan — 25 December 2026

- Rechecked the current default-branch trees for `Fyp-Autismart` and private `AutiSmart-Self-Test-` and inspected their LLM integration, server configuration, email/SMS configuration, authentication service and auth middleware files.
- In those selected files, no high-confidence hard-coded Gemini/OpenAI token pattern, credential-bearing MongoDB URI or literal JWT-secret fallback was detected. LLM, database, email and JWT configuration is referenced through environment variables in the inspected code.
- This is a **targeted current-file scan only**. It does not establish that every file, branch, historical commit, deployment variable or connected service is clean. The broader SEC-05/SEC-08 authorization, consent, retention, upload, logging, data-storage and Git-history review remains open.


| PUB-13 | `portfolio/01_Profile_and_Hubs/AliShah1029384756/README.md` | Archived profile README still presented old student status, unsupported proficiency badges and unverified student/project metrics as current. | Replaced the README with an archive notice and links to the current canonical profile/CV and master professional profile. Other archived site files were not modified. | README corrected — remaining archived pages require separate review |


| SEC-10 | `university-course-projects/Inventory Management System` | Earlier current-tree sample records contained realistic-looking personal fields; owner confirms they were fictional coursework data. | Replaced `customer.txt` and `shopkeeper.txt` with clearly synthetic fixtures, using reserved `example.com` addresses and non-personal placeholders. Updated both repository README files and verified the current fixture contents. Inspected `Shopkeeper::fromStorageRow` and `Customer::fromStorageRow`: both expect 11 pipe-delimited fields, which the replacement rows preserve. The initial commit contains older fictional sample rows; four Inventory-focused returned commits were reviewed and the sample-data cleanup is documented in later commits. This is not a complete all-branch/history scan and no history rewrite has been performed. | Current tree remediated; owner-confirmed fictional data; targeted history sample reviewed; full history scan pending / P0 |


### SEC-05 targeted source check — 25 December 2026

- Personal AutiSmart `backend/services/gemini.service.js` read-back confirms the Groq API key is sourced from `process.env.GROQ_API_KEY`; removed the prior log statement that printed a partially masked key. New log states only that environment-configured credentials are being used. Commit: `1e2dda64ceb439e7293ba8d8f17c9be5df5a0203`.
- Personal and team FYP Gemini service source both read the Groq key from environment variables. Team FYP source was not modified because it is collaborative work.
- This is a narrow logging mitigation only. It does not complete SEC-05: secrets/history, role and object authorization, child-data lifecycle, storage rules, upload validation, logs, consent, retention and synthetic-data end-to-end testing remain open.

### SEC-10 — Inventory coursework sample-record privacy

- The owner confirmed that the two tracked sample files were dummy data.
- Replaced `customer.txt` and `shopkeeper.txt` in the current tree with clearly synthetic fixtures using reserved `example.com` email addresses, non-personal contact/address placeholders and demo-only password strings. Updated both repository README files with the synthetic-data boundary.
- Inspected the C++ storage serializers/deserializers: the new rows preserve the expected 11-field pipe-delimited format. This is source-schema compatibility review, not a compile or runtime test.
- **Current-tree privacy concern: remediated.** Older commits may retain the former dummy rows; history cleanup remains pending and requires explicit approval before any history rewrite.
- Separate limitation: customer/shopkeeper passwords are still stored and compared in plain text. Do not use real account credentials; see SEC-03.


### Owner-repository credential-pattern search — 25 December 2026

- Queried public code search across the owner's indexed repositories for common high-risk patterns: MongoDB SRV URI, GitHub personal access token prefix, Stripe live secret prefix, Google API-key prefix, private-key header and a common default admin-password pair. No matches were returned for the tested MongoDB/GitHub/Stripe/private-key/default-password patterns.
- The Google-key-prefix search returned three Spanish lesson files, but read-back showed ordinary lesson text only; the match was a substring false positive, not a key.
- The `api_key` search results were environment-variable references, empty OpenWeatherMap placeholder, and explicit example placeholders; no literal active key was observed in those returned snippets.
- This is a targeted search of indexed current public code, **not** a full repository/history scan, GitHub Secret Scanning report, branch/deployment-secret audit or credential rotation confirmation. Do not mark the overall secret review complete.


### P0 follow-up — Inventory Management synthetic fixtures (25 December 2026)

- Owner confirmed the two tracked Inventory Management sample files were dummy data.
- Replaced `customer.txt` and `shopkeeper.txt` with clearly synthetic records. The fixtures use fictional role labels, reserved `example.com` email addresses, placeholder contact/address values, non-personal demographic placeholders and demo-only password strings that are not valid credentials.
- Updated both repository README files to identify the records as synthetic coursework fixtures and prohibit real personal data/production credentials.
- **Current-tree status:** sanitized. **History status:** not scrubbed; older commits may retain the former dummy rows. Do not rewrite history without explicit approval. This does not resolve the separate coursework limitation that account passwords are stored in plain text by the application.

- Follow-up source check — inspected the C++ storage serializers/deserializers for customer and shopkeeper records. The replacement fixtures retain the expected 11-field pipe-delimited schema. No compile or runtime test was performed.


### University coursework repository follow-up secret-pattern search — 25 December 2026

- Additional indexed current-branch searches across `university-course-projects` for `mongodb://`, `apiKey`, `secret`, `admin/admin` and `YOUR_ORACLE_PASSWORD` found only the local MongoDB URI and obvious credential placeholders in `.env.example` / Oracle config templates, plus documentation describing secret setup.
- No `apiKey` or `admin/admin` matches were returned. The `mongodb://` match is the local loopback example in `.env.example`; Oracle config matches use explicit `YOUR_ORACLE_*` placeholders.
- This remains limited to GitHub indexed code search on the default branch and the tested patterns. It is not a full file-by-file, branch or history scan, and it does not establish that old credentials were rotated.


### Fast-track security remediation update — 25 December 2026

- **EduConnect:** branch `security/batch-01-educonnect` is 7 commits ahead of main. The fixed admin credentials, JWT fallback and public counselor self-registration have been addressed in source; environment setup and README were updated. Branch read-back confirms the intended changes. No automated tests, API/runtime checks or CI runs have been recorded.
- **Personal AutiSmart:** branch `security/batch-01-autismart` is 19 commits ahead of main. The raw MongoDB URI and SMTP credential-fragment logging were removed; the hard-coded admin bootstrap was replaced with environment configuration; approved caregiver–expert relationship checks were added to REST and Socket.IO chat; chat attachments were moved from public static serving to authenticated participant-only downloads; JWT startup validation and setup documentation were added. Branch read-back confirms the intended source changes.
- **No team FYP code was changed.** Personal AutiSmart and the collaborative FYP remain separate.
- Both branches are unmerged. No runtime/build/browser/mobile/penetration tests have been run, and no production deployment success is claimed. The AutiSmart Vercel check was pending at the last status check.
- Git history was not rewritten. If a previous default admin account was ever created in a live database, rotate/remove that database account separately.
- **Next:** run focused regression/build checks, review branch diffs, then merge only after tests. Continue with the next confirmed P0 repository only after checking current source and preserving already-completed fixes.



### Security remediation — Batch 2 (25 December 2026)

- **Team FYP AutiSmart:** draft PR https://github.com/AliShah1029384756/Fyp-Autismart/pull/2 on branch `security/batch-02-expert-access`. A temporary fail-closed route guard denies expert-role access to the `/api/caregiver` child route group until expert–child assignments exist. Caregiver and admin flows remain in place. Assessment child quiz/result endpoints were separately inspected and already enforce caregiver ownership with admin-only bypass. Source read-back only; no runtime regression tests or deployment verification. PR remains unmerged.
- **SchoolIEP:** no source changes. The prototype has a JWT verifier but no account/token issuer, role model, school tenancy or record ownership. Adding arbitrary roles would invent product requirements. Keep it synthetic-data-only; define identity, school tenancy and record-level permissions before implementing real authorization.
- The temporary FYP restriction is intentionally disruptive to Expert Dashboard child features; team review and regression tests are required before merge.


### Regression verification — 25 December 2026

- Re-fetched draft PR #1 (EduConnect), #3 (personal AutiSmart) and #2 (team FYP AutiSmart). All remain open, draft and unmerged.
- Queried GitHub Actions runs for each exact PR head commit; no `pull_request` workflow runs were returned.
- EduConnect's `npm test` is a placeholder that exits with an error; no build/lint scripts are declared.
- Both AutiSmart backend manifests expose no test/build/lint scripts. Their frontend manifests declare Vite build and ESLint scripts, but those commands have not been executed.
- Vercel bot comments show Ready previews for the two AutiSmart branches. These do not prove backend/API/security behavior. No EduConnect preview evidence was present in the fetched PR record.
- **Verification status: NOT TESTED at runtime.** Source read-back and provider preview status must not be described as regression-test success. Keep the PRs in draft until local tests with synthetic data cover authentication, role/ownership boundaries, caregiver/admin flows, expert 403 policy, chat relationships and protected attachment access.


### FYP AutiSmart — first automated regression test slice (25 December 2026)

- Extracted the temporary caregiver/child router access policy into `backend/middleware/childAccessPolicy.js`, added `npm test` using Node's built-in test runner, and added four tests for caregiver allow, admin allow, expert HTTP 403, and unknown/missing-role fail-closed behavior.
- All four unit tests passed in an isolated Node.js run of the committed test logic; GitHub source read-back verified the committed files and route integration.
- Evidence scope is limited to the pure middleware policy. It is not an Express integration test, JWT test, child ownership/database test, or deployment test. Continue broader synthetic-data API regression before merge.
- PR #2 remains draft and unmerged.


### EduConnect — first automated security-policy test slice (25 December 2026)

- Added `npm test` with Node's built-in test runner; no third-party test dependency.
- Extracted and tested the public signup role policy (student-only) and optional first-admin environment configuration validation.
- Five unit tests passed in an isolated Node.js run: student-only public role; bootstrap omitted; valid normalized bootstrap config; partial config rejection; short password rejection. GitHub read-back confirms the branch files and wiring.
- This does not test the Express signup/signin routes, JWT issuance/verification, bcrypt password verification, admin-only endpoints or process startup. Keep PR #1 draft pending integrated tests.


### Personal AutiSmart — chat relationship unit test slice (25 December 2026)

- Added `backend/services/chatAccessPolicy.js` and five Node built-in tests; `chat.service.js` now delegates its approved caregiver–expert relationship decision to this pure helper after database user lookup.
- Five tests passed in an isolated Node.js run: approved relationship in both directions, pending/rejected denied, wrong expert ID denied, and same/missing/unrelated-role pairs denied. Branch source read-back confirmed the wiring.
- These are policy unit tests, not MongoDB/Express/Socket.IO integration tests. Protected attachment access and the remaining chat event/upload cases still need integration coverage. PR #3 remains draft.


### Personal AutiSmart — protected attachment policy test slice (25 December 2026)

- Extracted filename safety checks and the participant-scoped MongoDB filter into `backend/services/attachmentAccessPolicy.js`; the chat file route now uses the helper.
- Added three tests for path traversal rejection, current/legacy URL matching plus participant requirement, and requesting-user scoping. All three passed in an isolated Node.js run; branch read-back confirms the route integration.
- Alongside the five chat relationship policy tests, eight focused policy unit tests now exist. These are not database/HTTP/file-system integration tests; upload content validation and full protected download behavior remain unverified.


## Security regression tests and CI — 25 December 2026

### EduConnect
- Added five HTTP integration tests against the real Express auth router, plus the existing five security-policy unit tests.
- GitHub Actions: **10/10 passed**. Verified student-only signup despite caller-supplied admin role, required-field and duplicate-email responses, invalid-password rejection, JWT issuance/verification and token-check endpoint.
- This does not address the in-memory-only feature store, email/reset placeholders, upload content validation, broad CORS or full role authorization.

### Final team FYP — AutiSmart
- Added four Express HTTP middleware-harness tests plus four policy unit tests.
- GitHub Actions: **8/8 passed**. The HTTP harness injects a simulated authenticated role before the real fail-closed child access policy; expert gets 403 while caregiver/admin pass through.
- It does not test the production JWT verifier, MongoDB, child ownership handlers, assessment routes or full Expert Dashboard. Temporary expert denial remains a mitigation pending assignment-based authorization and team review.

### Personal experimental AutiSmart
- Added backend GitHub Actions CI. Existing suite now runs eight focused policy unit tests.
- GitHub Actions: **8/8 passed** across approved caregiver–expert chat policy and protected-attachment filename/query policy.
- Not yet tested against MongoDB, actual Express chat HTTP routes, Socket.IO, on-disk attachment serving, upload middleware or Flask inference API.

All three security pull requests remain **draft, open and unmerged**. GitHub Actions results are the verified execution evidence; local dependency installation was unavailable in the working container. CI success is not a production-readiness or full-security certification.


## Additional security policy coverage — 25 December 2026

- Personal AutiSmart: added a centralized chat upload metadata policy, wired it into Multer, and added four tests. GitHub Actions passed **12/12**. The tests check declared MIME and size only; they do not inspect file content/signatures or exercise multipart uploads and authenticated file downloads. Do not describe this as malware/file-content validation.
- Final team FYP AutiSmart: extracted the existing caregiver/admin ownership check for personalized quiz and results into a shared policy and wired all three assessment routes to it. Five tests cover caregiver owner, other caregiver, admin, expert and missing ownership. GitHub Actions passed **13/13** total, including the earlier temporary child-route role gate and HTTP harness tests. No real MongoDB/JWT route test is claimed.
- EduConnect: **10/10** GitHub Actions tests remain passing.
- Total: **35/35 tests** across three branches. CI validates these committed test suites only; it does not certify production security or deployment readiness.


## Read-only Git-history review — SEC-01, SEC-02 and SEC-09 (26 December 2026)

- **ECommerce Database and Retail Management System:** inspected the 30 most recent commits returned for `university-course-projects`, including the security-remediation commits that removed local Oracle connection literals and moved configuration to environment variables. Historical local Oracle values are still present in older Git objects/commit diffs. The owner explicitly confirms these were dummy/coursework values, not real account passwords, API keys, database credentials or live-service connections. No credential rotation/revocation is required on that confirmation. This is a 30-commit sample, not a complete scan of every commit, branch, tag or unreachable Git object.
- **ClinicOS:** inspected all 20 commits returned by repository commit search. Initial documentation contained fictitious demo login details, a sample JWT placeholder and a MongoDB URI shown as an ellipsis/example; frontend code also initialized a local demo identity. Later commits removed misleading demo-access claims and sanitized the current report. No real/live credential was identified; this agrees with the owner's confirmation. Old sample values remain in historical commits; no history rewrite was performed or is proposed for these dummy values.
- **Remaining boundary:** this review closes the targeted historical review for SEC-09 and records a sample-only review for SEC-01/02. It does not close SEC-08's account-wide all-branch/history scan, SEC-03 Inventory Management history review, or any runtime/database QA. Do not describe the GitHub account as secret-clean.


## Inventory Management System read-only history review — 26 December 2026

- Reviewed all four commits returned by an Inventory-focused commit search in `university-course-projects`, including the initial 25 March 2026 import and later documentation/fixture remediation commits. The initial import included a fixed `admin/admin` demo login disclosure, sample customer/shopkeeper rows with password-like strings, and plain-text password persistence in the C++ coursework implementation. The 25 December 2026 documentation commits explicitly identify current customer/shopkeeper fixtures as fictional coursework data with reserved `example.com` addresses and invalid sample passwords.
- The owner confirms the password-like values and records are dummy/demo-based, not real account credentials or live service values. No rotation/revocation is required on that confirmation. Current source has removed the fixed default administrator login and now requires local `IMS_ADMIN_USERNAME` / `IMS_ADMIN_PASSWORD` configuration.
- Scope limitation: four commits returned by a focused commit search were reviewed; this does not prove every commit, branch, tag or unreachable Git object was scanned. SEC-08 account-wide history scanning remains open. No history rewrite was performed. Plain-text customer/shopkeeper password storage and compile/runtime QA remain separate limitations.


## Owner-wide indexed default-branch secret-pattern scan — 26 December 2026

- Listed **40 repositories** under the owner account; all 40 reported code-search index availability. Searched indexed code across the owner scope for `mongodb://`, `mongodb+srv://`, private-key markers, GitHub token prefixes, common API-key prefixes, `api_key`, `client_secret`, `access_token`, `JWT_SECRET`, `dev-secret`, `Admin@123`, `admin/admin`, `password123` and `YOUR_ORACLE_PASSWORD`.
- Reviewed returned matches. Database URI matches were local loopback examples or `.env.example` templates; API-key matches were environment variable references, an empty weather-app key slot, or placeholder documentation; `gsk_` was a documented placeholder; `password123` appeared in an auth-app sample/test fixture. No live credential was identified in the returned snippets, consistent with the owner's confirmation that the identified values are demo-based.
- **Actionable default-branch findings:** EduConnect `main` still contains the seeded demo administrator and `dev-secret` JWT fallback; its draft PR #1 contains the remediation. Personal AutiSmart `main` still contains the demo admin bootstrap; draft PR #3 contains environment-based bootstrap remediation. Team FYP AutiSmart `main` still contains the demo admin bootstrap; draft PR #2 addresses expert/child authorization, not that bootstrap. These are demo credential/configuration weaknesses, not evidence of real account credentials. Do not assume the draft fixes apply to `main` until approved and merged.
- Enumerated branch refs across all 40 repositories: **74 branches total**, including 34 non-default branches. This establishes the remaining branch-review inventory; the non-default branch contents and commit histories have not yet been scanned for secrets.
- **Scope:** this is indexed default-branch code search, not a full file-by-file scan, every branch/history scan, deployment secret audit, GitHub Secret Scanning alert review or third-party service audit. SEC-08 remains open. No secrets were rotated, no source branches were changed, and no history was rewritten.

## Non-default branch security review — 26 December 2026

- Enumerated branch refs across all 40 owner repositories: **74 refs total (40 default + 34 non-default)**. Read-only recursive Git-tree inventories were obtained for all 34 non-default branches; all tree responses were complete (not truncated). The separate notes-app retry confirmed only its default branch, so it adds no non-default branch.
- Targeted source/configuration inspection was performed on security-sensitive branches and representative files in the remaining branch families. This is **not** a full content scan of every blob or a complete all-commit/history scan; tree enumeration is not proof that every branch is secret-free.
- Confirmed non-default-branch findings (owner confirms demo values are synthetic, not real credentials):
  - EduConnect:chore/professionalization-snapshot retains a seeded local admin fixture and a dev-secret JWT fallback in the auth controller/middleware. Treat as unsafe for live use; the security PR branch contains remediation.
  - AutiSmart-Self-Test-:feature/group-improvements-resources-tracker-discussion-reports and the two backup/pre-force refs retain the demo administrator bootstrap. The feature branch backend server also prints the raw MONGO_URI and full database error/stack in its connection-failure path. The two backup refs resolve to the same commit SHA, so they are duplicate refs to identical content. The security PR branch replaces the bootstrap with environment-configured values and sanitizes connection-error output.
  - Fyp-Autismart:copilot/copy-project-from-fyp-autismart retains the demo administrator bootstrap and logs the raw MONGO_URI plus full database error/stack. The current security PR branch does not address the admin bootstrap; team review remains required.
  - syed-muhammad-ali-naqvi:immersive-v2-art-direction (PR #3, already merged in August 2026) still contains private academic grade details in components/autismart-data.ts at the surviving branch head. A fresh read of current main's same file found no grade/GPA/transcript keyword matches. The merged branch ref remains publicly readable; the current default-branch cleanup does not erase the earlier merged commit or this branch head. Do not reuse/publish the stale branch. Branch deletion or history rewrite is a separate owner decision; neither was performed.
- Other inspected branch families included the public profile cleanup branch (no grade/GPA/transcript keyword matches in its CV file), FAST resource hub, EduCore learning hub, 3D profile polish, Spanish Seekho, Taco de Paris recovery/backup, TEST-PR1 patch branches, and generated profile branches. Their inspected files showed no live credential; findings are limited to the specific files read, not all files in those branches.
- The six TEST-PR1 patch branches contain only a one-file README with test text. The two AutiSmart backup branch refs share one commit. No branch was deleted, rewritten, merged, or otherwise changed.
- **SEC-08 remains open:** indexed default-branch search + complete non-default branch tree inventory + targeted file inspections are evidence, not a comprehensive scan of all branch blobs, tags, historical Git objects, Actions/deployment secrets, GitHub Secret Scanning alerts or connected services. No live credential was identified in the targeted branch files reviewed, consistent with owner confirmation that previously discussed values were dummy/demo-only. No credential rotation or history rewrite was performed.
## Non-default branch comparison and dataset review — 26 December 2026

- Compared **all 34 non-default refs against their repository main branch** using GitHub's read-only compare endpoint. This establishes ahead/behind/diverged relationships and changed-file inventories, not a scan of every historical blob. Several refs are substantially stale; examples include old generated portfolio branches and Spanish Seekho branches. No branches were rebased, merged, deleted or force-updated.
- The AutiSmart-Self-Test- feature branch comparison shows a historical addition of an ASD facial-image training dataset, model checkpoint and Python inference/training code. The owner explicitly states that the dataset is not an issue; do not keep this as an open P0 finding or repeatedly request dataset provenance checks. The branch still has the separately recorded demo admin bootstrap and raw MongoDB URI/error logging.
- The same branch's Flask `/predict` endpoint currently checks the filename extension but has no visible authentication, request-size limit or rate limit in the inspected file; actual image-content validation is also absent. Existing SEC-05 records Flask endpoint protection and upload-content validation as open. No code was changed.
- `syed-muhammad-ali-naqvi:immersive-v2-art-direction` is a previously merged PR branch (PR #3); the branch head still contains private academic result details, while the current main version of the same data file has no grade/GPA/transcript keyword matches. This is a surviving stale branch ref, not an unmerged PR. Its prior merged commit remains in history; no history rewrite or branch deletion was performed.
- Compare results and targeted inspection are now recorded alongside the branch-tree inventory. SEC-08 remains open for full blob/history scanning, deployment/Actions secret stores, GitHub Secret Scanning alerts and connected services. SEC-05 continues to track the Flask inference endpoint controls; dataset provenance is not an open finding per the owner's clarification.

## SEC-08 access and scope checkpoint — 26 December 2026

- A read-only release-list check returned no releases for EduConnect, Personal AutiSmart and Team FYP AutiSmart. This is a limited result, not an owner-wide tag/release audit.
- The available GitHub read connector does not expose repository secret values or the sensitive repository/Actions secret APIs. GitHub secret values must not be read or copied into this audit. The connector also did not provide a usable owner-wide Secret Scanning alert inventory in this pass.
- Workflow collection/tag endpoints were not reliably available through the read connector for these repositories. Existing CI evidence for the three security PR branches remains the verified 35/35 result recorded above; it must not be generalized to every workflow or default branch.
- **Skipped as unavailable / non-essential through this connection:** reading Actions secret values, deployment environment secret values, and attempting to infer whether a secret exists from an inaccessible endpoint. These checks require the owner's GitHub Settings/Security UI or a properly authorized administrative integration. No secrets were exposed or changed.
- **Still required for a comprehensive SEC-08 close-out:** full commit/blob scanning across all refs and tags, owner-wide Secret Scanning alert review, and deployment/connected-service secret inventory. Prioritized next only if an authorized access path is available. No source changes, branch changes, PR merges, rotations or history rewrites were performed in this checkpoint.


## Targeted high-risk commit-history checkpoint — 26 December 2026

- Enumerated the default-branch commit lists for **EduConnect (14 commits)**, **Fyp-Autismart (38 commits)**, **ClinicOS (20 commits)** and **syed-muhammad-ali-naqvi (82 commits)**. The university-course-projects history endpoint returned a full first page of 100 commits, so its complete history exceeds the inspected page. Commit-list enumeration records metadata only; it does not itself scan historical file contents.
- Inspected selected high-risk EduConnect diffs: initial import, first public-upload/finalization commit, README initialization and latest status clarification. The historical initial release included a demo admin credential disclosure in the README and the seeded demo-admin/JWT fallback configuration that is still present on current main; owner confirms the previously identified values were demo-only. Current draft PR #1 contains remediation; it remains unmerged.
- Inspected selected Fyp-Autismart diffs: initial import, source-project copy, database-log hardening commits, academic-context README change, merge commit and latest privacy correction. The imported project history included demo admin bootstrap and a MongoDB URI logging issue; later commits removed URI logging. A documentation commit included private academic grade context, and the current latest privacy commit replaces a realistic child demo profile with generic placeholders. The current security PR #2 does not remediate the demo admin bootstrap. Owner confirms the previously identified password/config values were dummy/demo-only.
- **Boundary:** this is targeted diff inspection, not a scan of every changed blob in all 154+ commits, all historical refs, unreachable objects or all branches. ClinicOS's 20-commit review and the older portfolio privacy finding remain as separately recorded above. university-course-projects still needs deeper targeted history review beyond the previously completed ECommerce/Retail sample and Inventory four-commit review. SEC-08 remains open; no credential rotation, branch deletion, merge or history rewrite was performed.


## University coursework repository history checkpoint — 26 December 2026

- Enumerated both pages of the `university-course-projects` default-branch commit list: **134 commits** spanning 25 March to 25 December 2026. This is a complete commit-list enumeration for the current default branch as returned by the API; it is not a scan of every historical blob or non-default ref.
- Inspected the initial publication commit, the three-project import commit, Inventory Management initial import, selected Oracle-credential remediation commits, Inventory admin-login remediation, synthetic-fixture replacement/documentation commits, and the latest README scope reconciliation.
- Initial ECommerce Database and Retail Management `App.config` files contained obvious sample Oracle connection literals. Current default-branch configs contain placeholders, and the code/documentation now expects local environment configuration. Owner has explicitly confirmed the earlier values were dummy/demo-only, not live credentials; no rotation/revocation is required.
- Inventory Management initial import contained fictional customer/shopkeeper sample rows and plain-text password persistence. Later commits replaced the fixtures with explicitly synthetic placeholders and documented their demo-only status; the owner confirms these were fictional. Current admin login reads local `IMS_ADMIN_USERNAME` and `IMS_ADMIN_PASSWORD` rather than shipping a fixed default. Plain-text password persistence remains a coursework design limitation; it is not evidence of real-user data exposure.
- P2P Communication System's initial import included a fixed development encryption key in `src/utils/encryption.js`. A later commit replaced the helper with passphrase-derived AES-GCM (PBKDF2, 310,000 iterations, random salt and IV). Current helper explicitly says the chat UI does not call it, so do not claim end-to-end encryption is active in the application. Treat the old literal as a removed demo/development key, not a live account credential, consistent with the owner's confirmation that demo values are fictitious.
- The repository releases endpoint returned zero releases. The tags endpoint and Actions workflows endpoint were not accessible through the current GitHub read connector; no inference is made about tags or workflow configuration from those failed requests.
- **Boundary:** selected high-risk diffs were reviewed, not all 134 commit diffs or every file/blob in the repo. Existing ECommerce/Retail 30-commit samples and Inventory four-commit focused review are retained; this checkpoint adds initial-import and remediation evidence. SEC-08 remains open for comprehensive all-ref blob/history scanning and authorized GitHub security/secret-store review. No source code, branches, tags, credentials or history were changed.


## SchoolIEP security history checkpoint — 26 December 2026

- Enumerated the current default-branch commit list: 15 commits. Inspected the initial private upload and compared selected configuration, auth middleware, app setup, models and README files with current main.
- Initial `authMiddleware.js` accepted a hard-coded fallback JWT signing secret if `JWT_SECRET` was absent. Current `main` fails closed with HTTP 500 when the environment variable is missing; `.env.example` uses a replacement placeholder, not a secret. Initial CORS fallback was `*`; current main defaults to `http://localhost:5173`.
- Both initial and current `.env.example` files contain only local MongoDB loopback configuration and obvious placeholders. No real database endpoint or live credential was identified in these inspected files.
- Current README says the UI preview uses fictional sample data, the prototype is not certified for school records or compliance, and real children's personal/disability/medical/educational records must never be entered. Current source still lacks a login/token issuer and user model; JWT verification alone does not provide roles, school tenancy or record ownership. Request-body validation/allowlisting and child-record privacy controls remain essential before real-data use.
- **Boundary:** inspected initial commit and selected current files, not every file in all 15 commits. No source changes or history rewrite performed. Keep the prototype local/demo-only with fictional data.

## Stale merged 3D portfolio branch — follow-up checkpoint, 26 December 2026

- Reconfirmed `immersive-v2-art-direction` still exists as a public branch at `6f44e84b6d33dd8f8e79891698394a16b8ce45da`; PR #3 is merged. The branch's `components/autismart-data.ts` still contains the private FYP grade line, while current `main` has no grade/GPA/transcript match in that file.
- Because the branch commit is already an ancestor of the merged history, deleting the stale branch ref would remove the direct branch pointer but would **not** erase the sensitive line from the repository's reachable Git history. Actual historical removal would require a coordinated history rewrite and force-push, with impact on clones/forks and all contributors.
- No branch deletion, ref movement, or history rewrite was attempted. This is a consequential owner decision; obtain explicit approval and choose whether to leave the branch, fast-forward its ref to current `main` (does not scrub historical commit), delete only the stale ref (does not scrub historical commit), or plan a full coordinated history rewrite.
