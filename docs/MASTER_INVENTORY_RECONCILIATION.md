# Master Inventory Reconciliation

> **Reconciliation date:** 25 December 2026  
> **Purpose:** establish one reconciled view of the documentation archive, original portfolio registry, current GitHub repository inventory, and separately documented deliverables.  
> **Scope:** inventory and identity/relationship reconciliation only. This is not a full technical, runtime, visual, security, or contribution audit.

## Executive result

The archive contains **91 Markdown files** under `docs/repositories/`. These are not 91 independent products and are not 91 owner repositories.

| Measure | Verified result | Meaning |
|---|---:|---|
| Detailed Markdown files | **91** | Files in `docs/repositories/` on the archive default branch |
| Original portfolio registry entries | **46** | Original `projects-data.js` catalogue records |
| File references used by those 46 entries | **47** | AutiSmart intentionally points to two distinct repository records |
| Supplemental non-Arcade records | **13** | Added deliverable, archive, relationship, or disposition records beyond the original 46 |
| Arcade Lab records | **29** | One parent record plus 28 child-game records |
| Legacy duplicate pointers | **2** | ClinicOS and SchoolIEP historical summaries; not canonical audits |
| Canonical documentation files | **89** | 47 original-catalogue references + 13 supplemental records + 29 Arcade records |
| Connected-account repositories | **40** | Current inventory re-fetch; exact names match the 40-row tracker inventory |
| University archive folders | **16/16** | Each folder has a canonical record or explicit relationship mapping |

**Important:** 46 catalogue entries, 40 GitHub repositories, 91 Markdown files, and the number of distinct deliverables are different measures. A repository can contain multiple deliverables; one catalogue item can point to more than one repository; external/student-owned work can have a record without belonging to the owner's GitHub account.

## 1. Reconciliation of the original 46-entry catalogue

- The 46 numbered entries in `PROJECT_CATALOGUE.md` were checked against their referenced record filenames.
- **All 47 referenced Markdown files exist** in `docs/repositories/`.
- The extra file reference is intentional: AutiSmart has two separate records:
  - `fyp-autismart.md` — collaborative FAST-NUCES final-year project.
  - `autismart-personal-experiment.md` — separate personal/experimental repository.
- No missing detailed-record file was found among the original 46 catalogue entries.
- This confirms file coverage only. It does not mean every project has complete runtime QA, verified individual contribution, production readiness, or a final quality ranking.

## 2. Supplemental records beyond the original 46

These 13 files are additional to the 47 file references used by the original catalogue:

| Record | Classification / relationship |
|---|---|
| `ali-beyond-the-screen-3d-profile.md` | Current personal 3D digital-profile project; separate from the older 3D portfolio and conventional portfolio |
| `artificial-intelligence-coursework.md` | University coursework/document-only submission; report contents and individual authorship still require inspection |
| `bank-testing.md` | Separate Java/JUnit coursework and QA-automation repository |
| `high-impact-student-projects.md` | Underlying guide/content repository; distinct from its presentation hub |
| `hussain-abbas-portfolio-website.md` | Friend-owned portfolio; preserve recipient ownership and student-project attribution |
| `nexora-shopify-storefront.md` | Fictional, unpublished Shopify learning storefront; no separate owner GitHub repository |
| `portfolio-3d.md` | Older immersive 3D portfolio repository; intentionally on hold and distinct from the newer 3D profile |
| `student-learning-agent.md` | Separate student-focused AI learning-assistant prototype; related architecture does not make it the Personal AI Agent |
| `taco-de-paris-website-01.md` | Website 01 in the shared TACO DE PARIS repository |
| `taco-de-paris-website-02.md` | Separate Website 02 in the same TACO DE PARIS repository |
| `test-pr1.md` | Placeholder/disposition record; not an independent product |
| `university-course-projects-hub.md` | Presentation/navigation layer for the university archive; distinct from the underlying coursework collection |
| `web-dev-learning-track.md` | Underlying curriculum/learning material; distinct from the student-facing Web Dev Learning Hub |

## 3. Arcade Lab record reconciliation

- `arcade-lab.md` is the parent product/repository record.
- The other **28** Arcade Lab files are child-game records.
- Parent + child records = **29 Markdown files**, but Arcade Lab remains **one GitHub repository/product family**, not 29 repositories.
- The 28/28 game README/source audits are complete. The owner has confirmed basic game launch/playability. Do not repeat those audits or describe them as pending.
- Any separate edge-case, accessibility, performance, or device-specific QA must remain a distinct evidence-based workstream.

## 4. Duplicate and legacy record handling

Two filename pairs normalize to the same project identity:

| Legacy pointer | Canonical record | Decision |
|---|---|---|
| `clinicOS.md` | `ClinicOS.md` | Keep legacy pointer for archive history; use only the canonical source-backed audit for current status, scoring and claims |
| `schoolIEP.md` | `schooliep.md` | Keep legacy pointer for archive history; use only the canonical source-backed audit for current status, scoring and claims |

These are **two retained legacy pointers**, not two unresolved duplicate project identities. Do not delete or merge them without a separate history-preservation decision.

## 5. GitHub repository inventory reconciliation

- Re-fetched the connected GitHub account repository list on 25 December 2026.
- Current result: **40 repositories**.
- Compared the current 40 names against the 40-row inventory in `REPOSITORY_TRACKER.md`: **40/40 exact matches**.
- No missing tracker repository names and no stale tracker repository names were found.
- The tracker’s dated visibility breakdown is **39 public / 1 private**.
- The older 31-row table remains a historical status map, not a complete inventory.

### Repository-to-record identity exceptions and aliases

A literal one-file-per-repository comparison is not appropriate. These mappings are intentional:

| Repository / identity | Canonical documentation treatment |
|---|---|
| `AliShah1029384756` | Main GitHub profile/identity hub; not a standalone product record |
| `AutiSmart-Self-Test-` | `autismart-personal-experiment.md` |
| `Fyp-Autismart` | `fyp-autismart.md`; separate team FYP identity |
| `ali-3d-profile` | `ali-beyond-the-screen-3d-profile.md` |
| `syed-muhammad-ali-naqvi` | `portfolio-3d.md`; older 3D implementation, not the newer profile |
| `taco-de-paris-website` | Two distinct deliverables: Website 01 and Website 02 |
| `Arcade-Lab` | Parent record plus 28 child-game records |
| `university-course-projects` | One umbrella coursework archive with 16 folder-level projects |
| `high-impact-student-projects` / `high-impact-student-projects-hub` | Content/guide repository and presentation hub are distinct |
| `web-dev-learning-track` / `web-dev-learning-hub` | Curriculum material and presentation hub are distinct |
| `university-course-projects` / `university-course-projects-hub` | Coursework source archive and public navigation layer are distinct |

## 6. University archive reconciliation

- The `university-course-projects` README index lists **16 coursework folders**.
- The current repository tree contains **16 folders**.
- All **16/16** map to existing canonical documentation records.
- Four archive copies have corresponding standalone technical repositories: E-commerce Website, P2P Communication System, Compiler Project, and Bus Schedule Optimizer.
- The standalone Chess Game and the Chess Game folder copy are one codebase and one canonical project record.
- Computer Networks multiplayer chess is a separate implementation and retains its own record.
- Snake Game remains attributed to its credited third-party author; it is not claimed as original user-authored source.
- Archive membership does not establish sole authorship. Individual/team contributions remain unknown until evidence confirms them.

## 7. Ownership and attribution safeguards

The inventory contains several ownership classes; they must not be collapsed into a single “personal projects” category:

- **Personal projects:** e.g. VisionSpeak, Spanish Seekho, ClinicOS, SchoolIEP, Personal AI Agent, Student Learning Agent, and the separate 3D profile work. Exact contribution claims still depend on the relevant source/commit evidence.
- **Team coursework / FYP:** final AutiSmart FYP and other group coursework. Keep team attribution; do not infer individual contribution from repository ownership alone.
- **Student-built / mentored / externally owned work:** SmartAttend AI, CareBridge, BODY ATLAS, AI Facial Expression Recognition, Student Result Calculator, VisionSpeak Student, and other externally owned records. Preserve student ownership and describe the user's role as teaching, guidance, or mentorship only where supported.
- **Friend-owned work:** Hussain Abbas portfolio remains the friend's personal portfolio; the user is documented as builder, not owner.
- **Client/community delivery:** TACO DE PARIS and Bi’that school website records retain recipient/context and delivery boundaries.
- **Third-party source:** Snake Game retains its original credited authorship.
- **Collections, hubs and archives:** do not count a presentation layer, content repository, academic collection, demo, or case study as a duplicate standalone implementation unless it has independent purpose and evidence.

No new ownership claim is created by this inventory pass. Where commit-level or task-level contribution remains unknown, keep it explicitly marked for verification rather than assigning sole authorship.

## 8. Reconciliation findings and remaining boundaries

### Closed at inventory level

- [x] 91 Markdown files counted from the current archive tree.
- [x] 46 original catalogue entries checked against their record-file references.
- [x] All 47 referenced record files found.
- [x] 13 supplemental records identified outside the original 46 references.
- [x] 28 Arcade Lab child records plus parent identified; completed audits preserved.
- [x] Two legacy duplicate-pointer files identified and their canonical targets confirmed.
- [x] 40/40 connected-account repository names matched to the master tracker.
- [x] University archive folder mapping confirmed at 16/16.
- [x] Known ownership and relationship boundaries carried forward.

### Not claimed complete by this report

- Individual contribution/commit attribution for every team or coursework project.
- Full runtime/build, live deployment, mobile-device, accessibility, performance, or visual QA.
- Every external repository's current visibility or ownership beyond the evidence already recorded.
- Production readiness, security clearance, or portfolio suitability for all projects.
- Exhaustive reconciliation of every live demo, case study, LinkedIn field and public profile claim. The GitHub README and portfolio CV/About/Skills/Projects/Sites surfaces have since been reviewed against the Master Professional Profile; LinkedIn remains owner-side publishing work.

## 9. Finalization phase — updated 26 December 2026

The Profile & Skills Evidence Audit classification is complete for all **87/87 original Tools-page labels** across six owner-confirmed batches. The Master Professional Profile and Skills/Technology indexes are established. The GitHub profile README and portfolio CV/About/Skills/Projects/Sites surfaces have been read back against the canonical profile; the CV teaching and internship-employer wording and BI coursework qualifiers have been aligned. LinkedIn remains an owner-side publishing step because the available connection is lookup-only.

The 40/40 repository README/documentation quality pass is also complete; do not restart it without a concrete new source change.

Continue with [Documentation Finalization Dashboard](DOCUMENTATION_DASHBOARD.md) and [GitHub Professionalization & Remediation Register](GITHUB_PROFESSIONALIZATION_AUDIT.md). Remaining work is bounded profile publishing plus the explicitly open privacy/security and runtime/deployment/accessibility gates. The main portfolio website redesign is separate.
