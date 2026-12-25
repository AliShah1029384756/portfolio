# Bi’that Boys Higher Secondary School Website

> **Record status:** Source-inspected; public content approval and live-site QA must be confirmed separately.  
> **Canonical repository:** https://github.com/AliShah1029384756/bithat-boys-school-website  
> **Live website:** https://alishah1029384756.github.io/bithat-boys-school-website/

## 1. Identity and attribution

- **Project type:** Community/institutional website.
- **Institution:** Bi’that Boys Higher Secondary School, Rajoa Sadat, Chiniot.
- **Creator role:** Website design and development (as listed in the original portfolio registry).
- **Context:** The school community where the creator teaches; do not imply employment by or ownership of the institution.
- **Lifecycle:** Deployed static website; ongoing content and approval status require confirmation.
- **Quality rank:** Not assigned under the new evidence-based framework.

## 2. Product summary

A mobile-first English-language institutional information website whose primary subject is the Boys campus. The repository explicitly keeps the Boys campus as the main institution and presents other Al-Bi’that Trust institutions separately. It is a static GitHub Pages project with no paid API, subscription, backend, or hosted database requirement.

## 3. Verified website structure and features

Repository README/source tree identify:
- `index.html` — main institutional homepage and school information.
- `trust.html` — separate Trust/institution context.
- `assets/css/style.css` — responsive styling.
- `assets/js/main.js` — mobile navigation and accessible school-photo lightbox.
- `data/notices.json` — reserved structured notices data; README says current notices are maintained in `index.html`.
- `data/results.json` — empty/disabled results data pending school approval.
- `manifest.webmanifest` — web-app manifest.
- `robots.txt` and `sitemap.xml` — crawler guidance and discovery.
- `404.html` — branded not-found page.
- `.github/workflows/pages.yml` — GitHub Pages deployment workflow.
- Mobile quick-contact bar for call, WhatsApp and directions.
- School emblem assets in JPG and SVG formats.

## 4. Product and content principles

The README establishes these safeguards:
- Publish only verified information approved for public use by the school.
- Do not publish private student data.
- Official student results require explicit school approval.
- Admissions dates, fees, current class availability, school timings, hostel eligibility, staff names, enrolment figures and official results must not be presented as confirmed until the school verifies them.
- The Boys campus remains the main subject; other Trust institutions are secondary/separately identified.

## 5. Technology and hosting

- HTML, CSS and JavaScript.
- Static GitHub Pages hosting.
- GitHub Actions deployment from the main branch.
- No backend or database hosting is required for the documented current architecture.

Exact workflow success history, accessibility audit results, browser compatibility and performance metrics: **Unknown — verify**.

## 6. Contact and content verification warning

The repository README currently lists:
- Phone / WhatsApp: +92 318 7408699.
- Email: `info.bithatschool@gmail.com`, with the README itself stating that the official address still requires school confirmation.
- Facebook: https://www.facebook.com/Bithat.school/

The owner-confirmed Boys Campus email is `info.bithatschool@gmail.com`; current README, missing-information checklist, homepage structured data, contact link and footer were updated and the live deployment was fetched to confirm the corrected mailto link. Keep the Trust's contact details separate.

## 7. Deployment and evidence

- Repository: https://github.com/AliShah1029384756/bithat-boys-school-website
- Live site: https://alishah1029384756.github.io/bithat-boys-school-website/
- Official references recorded in README: https://albithattrust.org/ and https://www.facebook.com/Bithat.school/
- Source evidence: README, index.html, trust.html, assets, data files and Pages workflow.
- Exact latest deployment status and current school content approval: **Unknown — verify**.

## 8. Risks and remaining checks

1. Email address: updated to the owner-confirmed `info.bithatschool@gmail.com`. Continue to reconfirm other public contact details with authorized school staff before future changes.
2. Confirm which admissions, fees, timings, hostel and staff details are approved for publication.
3. Keep student results disabled until explicit school authorization and a safe publishing process exist.
4. Test mobile navigation, quick-contact links, map directions and lightbox.
5. Check all images for permission/appropriate usage and optimize their size.
6. Verify sitemap, canonical/social metadata and deployed Pages workflow.
7. Confirm the separation between the Boys campus and other Trust institutions remains clear.

## 9. Career and portfolio relevance

Potential evidence for:
- Building a real-world institutional website for a community organization.
- Mobile-first information architecture and contact flows.
- Static-site deployment and CI workflow.
- Responsible content governance and privacy-aware publishing.
- Translating stakeholder requirements into a maintainable public website.

## 10. Ranking

**Overall score:** Not yet assigned.  
**Confidence:** Medium for repository structure and stated project principles; lower for current content accuracy and live behavior until approval and deployment checks are completed.  
**Purpose-specific fit:** Provisional — Frontend, Community Websites, Responsive Web, Static Deployment.  
**Reason:** Source structure is clear, but content approval, live QA and accessibility/performance evidence are outstanding.

## 11. Change log

- 2026-12-23 — Initial record created from repository README and recursive source-tree inspection.

## 12. Detailed technology and tooling inventory

| Category | Verified item | Role / evidence | Version |
|---|---|---|---|
| Languages | HTML, CSS, JavaScript | Static school pages, responsive styling, navigation and lightbox; README/source tree | Browser standards; no language version pinned |
| Web app metadata | Web App Manifest (manifest.webmanifest) | Browser-installation metadata | Web standard |
| Structured data | JSON files (notices.json, results.json) | Reserved structured content; results currently empty/disabled according to record | JSON |
| Hosting | GitHub Pages | Static public website hosting | Not applicable |
| CI/CD | GitHub Actions | .github/workflows/pages.yml deploys Pages from the main branch | Action/runtime versions require workflow-file inspection |
| Browser platform APIs | DOM, responsive CSS and lightbox interaction | Client-side site behavior | Browser-provided |
| Backend/database | None documented | Current architecture is static; no hosted backend/database is required | — |
| Developer platform | GitHub | Source repository and workflow hosting | Not applicable |
| IDE/editor, design tools, automated tests | Unknown — verify | No specific local authoring or test tool established by current record | — |

**Tooling boundary:** A web manifest does not by itself prove a fully tested installable/offline PWA. No framework, CMS, database or specific IDE is confirmed in this record.

## Reconciliation update — 25 December 2026

- Re-fetched the current repository README. It continues to define the Boys campus as the primary institution, with Trust/other institutions kept separate; static GitHub Pages deployment; a mobile quick-contact bar; accessible photo lightbox; reserved notices/results data; and explicit school-approval/privacy safeguards.
- The README now lists the owner-confirmed Boys Campus email `info.bithatschool@gmail.com`, phone/WhatsApp and official Facebook page. Earlier professionalization audit recorded the corrected email in source and live deployment.
- Results remain empty/disabled pending school approval. Admissions, fees, timings, hostel eligibility, staff and other changeable institutional facts must not be treated as verified merely because they appear in drafts or older material.
- Current deployment workflow success, complete mobile behavior, image permissions and school approval of all public content remain separate checks; this source reconciliation does not close them.


## Additional navigation/content-source review — 2026-12-25

Re-inspected the current homepage, mobile-navigation/lightbox JavaScript, notices data and Pages workflow.

- The mobile navigation script toggles the menu's .open state, updates aria-expanded and the button label, closes on navigation-link selection, and supports Escape. This confirms the intended interaction exists in source; it does not establish successful real-device behavior.
- The photo lightbox includes previous/next controls, Escape close, arrow-key navigation, focus return and a simple Tab focus loop. A complete accessibility review (including dialog semantics, focus behavior under all conditions and screen-reader announcements) is still needed.
- data/notices.json currently contains lastUpdated: null and an empty notices array. The README says current notices are embedded in index.html; do not imply the JSON file is a functioning live notices feed.
- The homepage social preview uses an image hosted on the Al-Bi’that Trust website. Its availability and permission for reuse are external dependencies; the file is not locally bundled in this repository.

**Verification boundary:** Static source review only. No school approval, image-permission confirmation, workflow run, live notice check, mobile browser or lightbox accessibility test was performed. No school content/source changed.
