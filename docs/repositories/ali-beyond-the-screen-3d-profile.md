# ALI — Beyond the Screen: 3D Digital Profile

## Identity and attribution
- **Repository:** https://github.com/AliShah1029384756/ali-3d-profile
- **Type:** Personal portfolio / interactive digital identity website.
- **Domain:** Personal branding, frontend engineering and interactive 3D web experiences.
- **Status:** Active development; project plan and architecture are present. This is distinct from the older `syed-muhammad-ali-naqvi` 3D portfolio repository.
- **Attribution:** Personal project repository; commit-level attribution has not been audited.

## Product summary
A mobile-first personal digital profile that combines professional identity, career journey, selected projects and skills with a Three.js-based interactive 3D scene. The architecture keeps essential content and navigation in semantic HTML/React UI so the profile remains usable without WebGL.

## Source-confirmed scope
- Next.js App Router application with a responsive single-page profile.
- Hero, identity, journey, skills, selected creations, innovation/focus and contact sections.
- Journey content includes BS Computer Science, teaching/hostel-warden work and Atlas Honda digital-marketing internship.
- Selected project cards include Spanish Seekho, AutiSmart, VisionSpeak, Arcade Lab, EduConnect and SmartAttend-AI.
- Client-only 3D scene with an animated icosahedron core, wireframe shells, orbital rings and satellites.
- Pointer-driven scene orientation and click/tap activation pulse.
- Responsive camera distance and reduced decorative scene counts on compact screens.
- Dynamic client loading with a CSS/DOM fallback when WebGL is unavailable.
- Reduced-motion preference handling.
- Keyboard/assistive-technology activation path through a semantic DOM button.
- No authentication, database or paid API is part of the documented initial release.

## Verified technology inventory
| Area | Evidence |
|---|---|
| Framework | Next.js 15 App Router |
| Language | TypeScript with strict mode configured |
| UI | React 19 |
| 3D rendering | Three.js, React Three Fiber, Drei |
| Motion | Motion library |
| Styling | CSS in `src/app/globals.css`; Tailwind configured |
| Icons | lucide-react |
| Build tooling | npm scripts, TypeScript, PostCSS |
| Hosting target | Vercel; repository architecture identifies connected deployment |
| Backend/data | No authentication, database or backend identified in the initial static profile architecture |

Versions are taken from the repository's package manifest/architecture notes and should be refreshed if dependencies change.

## Mobile, accessibility and performance principles
- Mobile usability is explicitly a first-class requirement.
- WebGL is progressive enhancement; core profile content and navigation remain in the DOM.
- Scene loading is isolated and a fallback is provided.
- Renderer DPR and decorative point counts are capped/reduced for performance.
- Reduced-motion preferences stop continuous scene movement.
- Touch scrolling and horizontal scene interaction are deliberately balanced.
- The real profile photograph is deferred to the final identity phase.

These are source/design provisions; they do not by themselves prove real-device performance or accessibility conformance.

## Verification status
- **Completed:** README, architecture, project plan, package manifest, main page and 3D scene source inspected.
- **Project-plan evidence:** build/typecheck work is documented in the repository's own project plan; verify current branch state before making a fresh release claim.
- **Pending:** current production deployment verification, narrow Android touch QA, low-end device/WebGL performance, keyboard/screen-reader testing, reduced-motion testing, social preview image, final content/link review and real-photo integration when approved.
- **Not claimed:** full accessibility compliance, cross-device performance certification or final production readiness.

## Portfolio positioning
A distinctive personal identity/portfolio experience that combines semantic profile content with interactive 3D. Keep it separate from the older 3D portfolio repository and use mobile performance, graceful fallback and accessibility as release gates.

## Relationships
- Older portfolio repository: [syed-muhammad-ali-naqvi](https://github.com/AliShah1029384756/syed-muhammad-ali-naqvi), documented separately in [portfolio-3d.md](portfolio-3d.md).
- Central professional identity and portfolio source content should remain consistent with the master profile records.

## Reconciliation update — 25 December 2026

- Re-fetched the current repository README from `ali-3d-profile`; it still describes ALI — Beyond the Screen as an immersive, mobile-first 3D personal digital identity, with Next.js App Router, TypeScript, React Three Fiber/Three.js, responsive content-first layout, WebGL fallback and a six-stage roadmap.
- The README's run/build instructions are `npm install`, `npm run dev`, `npm run typecheck` and `npm run build`; these instructions were read, not executed in this reconciliation.
- Canonical identity remains separate from the older `syed-muhammad-ali-naqvi` portfolio. No repository merge or deletion is appropriate.
- Deployment, mobile touch, low-end WebGL, accessibility, social preview and final content checks remain pending; no new release-readiness claim is made.


## Additional metadata/source review — 2026-12-25

Re-inspected the current App Router page, root metadata and Three.js scene.

- The page uses native <details>/<summary> mobile navigation alongside semantic section anchors; this is a lightweight browser-native disclosure pattern rather than a custom menu state machine.
- The current Next.js metadata defines Open Graph title, description and type, and a Twitter summary_large_image card, but neither metadata object supplies a social preview image. A large-image card declaration alone does not provide an image asset; social sharing imagery remains an outstanding release task.
- The scene's reduced-motion hook subscribes to prefers-reduced-motion changes and the animation loop skips rotation when reduced motion is active. This is source-level support, not a tested accessibility result.
- Journey and project summaries are hard-coded in the page. Keep education/employment dates and the attribution of student-guided projects synchronized with the canonical profile records before release.

**Verification boundary:** Static source review only; no Next.js build, Vercel deployment, social-card fetch, Android/browser, WebGL or assistive-technology test was executed. No application source changed.
