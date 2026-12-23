# Project Ranking Framework

## Purpose

Rank projects consistently without pretending that one ranking fits every use. The framework supports shortlisting for a CV, portfolio, GitHub profile, applications, case studies, teaching, and product opportunities.

**A score is an assessment aid, not an objective measure of a person's ability.** Scores must be backed by evidence and reviewed when the project changes.

## Step 1 — Eligibility and integrity checks

Before scoring, confirm:
- Project identity and source repository are clear.
- Ownership and collaboration are accurately attributed.
- Shipped features are separated from planned or simulated features.
- Links and demo status are checked.
- No unsupported claims or private information are included.

A project with unclear ownership or unverified claims may be marked **Provisional — not yet rankable**.

## Step 2 — Score seven dimensions

Score each dimension from 1 to 5.

| Dimension | Weight | What is assessed |
|---|---:|---|
| Technical depth | 20% | Engineering complexity, architecture, algorithms, integrations, data and systems design |
| Functionality & completeness | 20% | Working core workflows, coherent scope, edge cases, completeness against stated goals |
| Originality & differentiation | 15% | Distinctive idea, thoughtful execution, meaningful differentiation |
| Real-world value | 15% | Relevance of problem, usefulness to intended users, credible impact evidence |
| Quality & reliability | 15% | UX, responsive behavior, accessibility, testing, performance, security and stability |
| Evidence & verifiability | 10% | Reproducible demos, source clarity, tests, screenshots, documentation and verified claims |
| Delivery & maintainability | 5% | Setup, deployment, CI/CD, code organization, maintainability and operational clarity |

### Score anchors

- **1 — Minimal:** very small or mostly incomplete; little evidence.
- **2 — Early:** basic implementation; major gaps or weak verification.
- **3 — Solid:** useful working scope; reasonable quality and evidence, with known limitations.
- **4 — Strong:** well-executed, reliable, clearly differentiated, and supported by good evidence.
- **5 — Exceptional:** unusually strong execution for its scope, thoroughly verified, maintainable, and demonstrably valuable.

Weighted score = sum of (dimension score ÷ 5) × dimension weight.

## Step 3 — Interpret the score

| Tier | Score | Meaning |
|---|---:|---|
| S | 90–100 | Exceptional flagship candidate |
| A | 80–89 | Strong showcase candidate |
| B | 70–79 | Good supporting project |
| C | 55–69 | Supporting / learning evidence |
| D | Below 55 | Archive / practice evidence; normally not a featured choice |

Do not force a project into a higher tier to fill a portfolio section. A low score is useful information, not a failure.

## Step 4 — Add purpose-specific fit

A project's overall quality is separate from its relevance to a particular use. For each intended purpose, record fit as Excellent, Strong, Relevant, Weak, Not suitable, or Not assessed.

Assess separately for:
- Full-stack software engineering CV
- Frontend / web development CV
- Backend / systems CV
- AI / computer vision CV
- Healthcare technology portfolio
- EdTech / education portfolio
- General personal portfolio
- GitHub pinned repositories
- Internship / job application
- Teaching / mentorship portfolio
- Case study / technical presentation
- Product / startup exploration

A technically strong game may be a poor fit for a healthcare application; a modest but directly relevant project may be a better selection. The selection record must explain this.

## Step 5 — Confidence and evidence

- **High:** source, functionality, ownership and key claims have been inspected and verified.
- **Medium:** most information is supported, but some runtime, usage, or technical details remain unverified.
- **Low:** based mainly on old notes, incomplete source, or an unverified demo.

Always store scoring date, evidence links, unverified assumptions, and the reason for score changes.

## Step 6 — Selection workflow

1. Define the audience, role, purpose, and constraints.
2. Filter out projects with incorrect attribution, weak relevance, or unverified claims.
3. Sort by purpose-specific fit, then overall score and evidence confidence.
4. Select a balanced set; avoid several near-duplicate projects.
5. Tailor each description to the audience while preserving factual accuracy.
6. Re-check the source record before publishing.

## Important fairness rules

- A student-built project mentored by the owner must be scored and presented as mentored/student work, not as a solo build.
- Coursework and practice projects can demonstrate learning but should not be presented as production products.
- A polished static demo does not prove the original backend is deployed.
- A project with real users or measured outcomes may have stronger impact evidence, but do not invent adoption.
- Do not use GitHub stars, commit counts, or visual polish alone as project-quality scores.
- Re-score only when new evidence or meaningful changes justify it.
