# Project Taxonomy & Documentation Architecture

> **Purpose:** Define how every distinct piece of software, educational work, website, game, hub, client/friend deliverable, demo, case study and experiment is captured without omissions or double-counting.

## 1. The core rule

The archive documents **work and deliverables**, not just GitHub repositories.

A project may have no separate repository. It may live inside a folder, be deployed independently, be a website made for another person/business, be a university submission, be a student-guided build, or exist as a browser demo. It still belongs in the archive when it represents meaningful work.

Use one canonical record per distinct project/deliverable. Link every related repository, live URL, demo, case study, screenshot, design, deployment and collection to that record.

## 2. Primary catalogue sections

Every record receives one primary section, plus any number of secondary tags. Choose by the project's main purpose and context, not only by its technology.

### A. University & Coursework
- FAST-NUCES coursework, semester projects, labs, FYP and academic group work.
- University Course Projects is a parent collection.
- Substantial independently identifiable assignments receive their own records and link back to the parent collection.
- Preserve course context, team/individual contribution, academic purpose and the distinction between coursework and independently maintained products.

### B. Education, Learning Hubs & Resources
- Learning platforms, course/lesson collections, resource hubs, educational websites, teaching utilities and learning apps.
- Hubs are documented as parent products; substantial independently usable tools or applications receive child records.
- Record target learners, curriculum/content structure, language, learning flow, teaching purpose and evidence of use.
- Examples in the current inventory include EduCore Open Learning Hub, Web Dev Learning Hub, FAST-NUCES Resource Hub, Spanish Seekho and education-focused school resources.

### C. Personal Products & Independent Builds
- Independently initiated products, personal software, full-stack apps, AI experiments, APIs, tools and utilities.
- Keep separate records for genuinely distinct implementations, even when names or domains overlap (for example, the team AutiSmart FYP and the personal AutiSmart experiment).

### D. Client, Friend & Community Deliverables
- Websites, online stores, profiles, landing pages, digital experiences and tools made for a friend, business, school, organization or community.
- These count as real delivery work even if the user does not own the business or domain.
- Record recipient/client context, intended audience, business/community purpose, exact user responsibilities, scope agreed, delivered features, handover/approval, live URL and maintenance responsibility.
- Never imply ownership of the client's business, brand or content. Do not publish private contact, credentials or confidential information.
- Examples include TACO DE PARIS Website 01 and Website 02, the aaa234-design portfolio website, and the Bi’that Boys School website.

### E. Games & Interactive Experiences
- Arcade Lab as a parent game platform/collection.
- Each substantial standalone game as its own child record, with controls, rules, game loop, difficulty, scoring, mobile behavior, local multiplayer/CPU behavior, storage and QA evidence.
- Small experiments may remain grouped under a collection when they do not justify independent records.
- Preserve third-party asset/code attribution and licenses.

### F. AI, Data & Computer Vision
- AI/ML, computer vision, data, intelligent assistants and model-driven experiments.
- This is also a secondary technical tag; a student project or university project remains in its primary section based on its ownership/context.
- Record model/library/version, inference location, dataset provenance, evaluation evidence, privacy and model limitations.

### G. Student-Built & Mentored Work
- A cross-cutting attribution view, not a way to reclassify student projects as the mentor's own.
- Keep student-built records in their natural primary section (for example, Education, AI or University) and tag them **Student-built / Mentored**.
- State the student's implementation ownership and the user's actual role: teaching, supervision, requirements, debugging support, review or mentorship.
- Use a separate mentorship collection/index to make these projects discoverable for teaching CVs and educator portfolios.

### H. Portfolio, Identity & Professional Presence
- Personal portfolio, CV/profile sites, 3D identity experiences, professional microsites and presentation platforms.
- A portfolio's project cards, case studies and embedded demos are linked artefacts, not automatically new software projects.

### I. Experiments, Practice & Technical Collections
- Small learning exercises, frontend collections, prototypes, proof-of-concepts and short-lived experiments.
- Group related small examples under a collection when independent records would add noise.
- Promote an item to a standalone record when it has a distinct purpose, meaningful functionality, its own demo/repository or substantial implementation.

## 3. Project record vs repository vs delivery asset

These are different entities and must not be conflated:

| Entity | Meaning | Documentation treatment |
|---|---|---|
| Project | A distinct product, assignment, game, website or experiment with a purpose | One canonical project record |
| Repository | A code container that may hold one or many projects | Tracked separately; linked from relevant records |
| Website variant | A distinct independently designed/deployed website experience | Separate record if it has distinct scope and purpose |
| Hub / collection | A parent platform that organizes multiple resources or projects | Parent record plus linked child records |
| Demo / simulation | A way to preview or demonstrate a project | Linked delivery asset; separate record only if independently meaningful |
| Case study | A narrative explanation of a project | Linked evidence/presentation asset, not a duplicate project |
| Screenshot / video / design | Evidence or presentation material | Linked asset with date/context |
| Student project | Work implemented by a student with mentoring/guidance | Project record with explicit attribution and mentoring role |
| Client/friend deliverable | Work made for an external recipient | Project record with recipient context and delivery/handover evidence |

## 4. Demo and case-study policy

Every project record should list all known presentation assets:
- Original source repository and important folder paths.
- Production/live website or application.
- Browser demo, simulation or static preview.
- Portfolio project page.
- Detailed case study.
- Screenshots, videos, design files and release notes.
- External/client handover or approval evidence, when available.

Do not create duplicate project records merely because the same project has a live URL, demo, portfolio page and case study. Conversely, do not collapse distinct websites into one record merely because they share a repository.

Always label the demo relationship accurately:
- Original deployed application.
- Same codebase preview.
- Browser adaptation.
- Simulation / mock data.
- Illustrative-only UI.
- Separate prototype.

## 5. Required cross-cutting metadata

Every record should include:
- Primary section and secondary tags.
- Project purpose and why it was created.
- Intended audience and actual recipient/client/community context, if applicable.
- Ownership and exact contribution.
- Repository/folder path(s), live URL, demo URL and case-study URL.
- Status: idea, active, prototype, deployed, maintained, frozen, archived or unverified.
- What is implemented vs planned.
- Verification evidence and review date.
- Known limitations, privacy/security risks and operational dependencies.
- Relationship to parent hub, collection, coursework, client or other project.
- Purpose-specific relevance (CV, portfolio, teaching, client delivery, applications, case study, product opportunity).

## 6. Catalogue views

The master catalogue is organized by primary section. In addition, maintain filtered views:
- All work / master inventory.
- University & Coursework.
- Education, Learning Hubs & Resources.
- Personal Products & Independent Builds.
- Client, Friend & Community Deliverables.
- Games & Interactive Experiences.
- AI, Data & Computer Vision.
- Student-Built / Mentored Work.
- Portfolio & Professional Presence.
- Experiments & Collections.
- Live websites and deployed products.
- Demos, case studies and other delivery assets.

These are views over the same canonical records, not duplicate records.

## 7. Intake completeness rule

A new website, game, learning hub, client delivery, coursework item, student project, experiment or substantial demo is not considered registered until:
1. Its purpose and primary category are identified.
2. Its ownership and user role are accurately described.
3. A canonical record exists or it is explicitly linked to a parent collection.
4. All known source/live/demo/case-study URLs are attached.
5. The master catalogue is updated.
6. The repository tracker is updated where repository state is relevant.
7. Unknowns and verification tasks are visible.

Do not assume the original 46 portfolio registry entries represent the full body of work. Reconcile the complete project history and all active/live/demo deliverables.
