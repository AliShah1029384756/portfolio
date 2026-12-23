# New Project Intake & Maintenance Workflow

## Trigger

Use this workflow whenever a new repository, website, game, app, API, AI experiment, substantial demo, or meaningful project update is created.

## New project registration

0. **Classify by work purpose, not repository ownership**
   - Use [PROJECT_TAXONOMY.md](PROJECT_TAXONOMY.md) to select a primary section and secondary tags.
   - Register university coursework, learning hubs, client/friend/community deliverables, live websites, games, student-guided projects and substantial experiments even when they share a repository or have no standalone repository.
   - Record recipient/client purpose and delivery context for work made for others.
   - Link demos and case studies as assets; do not create duplicate project records for presentation pages.
   - Keep independently scoped website variants separate even when they share a repository.

1. **Identify the project**
   - Choose a stable canonical name and unique slug.
   - Record repository, live URL, demo URL, and related repositories.
   - Decide whether it is a standalone project, collection, hub, experiment, coursework item, or student/mentored project.

2. **Establish attribution**
   - Record who created the work and the owner's exact role.
   - Identify team members or student-built contributions where relevant.
   - Write the public-safe attribution statement.

3. **Inspect the actual product**
   - Read README and repository structure.
   - Inspect entry points, key modules, dependencies, configuration, workflows, and tests.
   - Run or browse the product when tools and environment allow.
   - Record what could not be verified.

4. **Create the detailed record**
   - Copy PROJECT_DOCUMENTATION_TEMPLATE.md.
   - Save it as docs/repositories/<project-slug>.md.
   - Fill all applicable sections using evidence.
   - Keep planned features separate from implemented features.

5. **Register it**
   - Add one canonical row to PROJECT_CATALOGUE.md.
   - Add/update the repository entry in REPOSITORY_TRACKER.md.
   - Add relationships to hubs, collections, predecessor projects, and related work.

6. **Assess and rank**
   - Score using PROJECT_RANKING_FRAMEWORK.md only after sufficient inspection.
   - If evidence is incomplete, mark Provisional — not yet rankable.
   - Add purpose-specific fit and confidence.
   - Do not automatically promote a new project to the portfolio homepage.

7. **Verify the record**
   - Check links, names, dates, attribution, technology claims, and demo behavior.
   - Confirm the record distinguishes real app functionality from simulation or mock data.
   - Record review date and evidence.

## Meaningful update workflow

When an existing project changes:
1. Inspect the changed repository and deployed version as appropriate.
2. Update only affected sections in its detailed record.
3. Add a dated entry to the record change log.
4. Update catalogue status, links, and ranking if warranted.
5. Update tracker status and next action.
6. Verify the committed files.

## Status vocabulary

- **IDEA** — concept only; no meaningful implementation.
- **ACTIVE** — currently being developed.
- **PROTOTYPE** — early working or partial implementation.
- **DEPLOYED** — accessible deployment exists; this does not by itself mean production-ready.
- **MAINTAINED** — deployed or usable project with ongoing upkeep.
- **FROZEN** — intentionally preserved; no current work planned.
- **ARCHIVED** — no longer active and retained for reference.
- **HOLD** — intentionally deferred.
- **UNVERIFIED** — status or operation could not be confirmed.

Repository-level tracker labels may retain their existing meanings, but project lifecycle status should use this vocabulary.

## Quality gates before a project can be featured

- Accurate ownership and attribution
- Working source or credible demo
- Clear purpose and audience
- Honest feature and limitation descriptions
- Responsive and accessible experience where relevant
- No exposed secrets or private data
- Evidence-backed technology and impact claims
- Ranking and purpose-fit assessment
- Current live links and screenshots

## Do not

- Add a project to the featured portfolio simply because it is new.
- Give a high rank before inspecting the implementation.
- Duplicate a project because it appears in both a standalone repository and a collection.
- Treat a student-guided project as solely authored by the mentor.
- Claim a simulated demo is the original production system.
- Leave the catalogue and tracker stale after a meaningful change.
