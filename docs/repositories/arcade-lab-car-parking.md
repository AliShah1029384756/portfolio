# Arcade Lab — Car Parking Challenge Audit

**Audit date:** 23 December 2026  
**Parent product:** [Arcade Lab](https://github.com/AliShah1029384756/Arcade-Lab)  
**Game source:** [games/car-parking/](https://github.com/AliShah1029384756/Arcade-Lab/tree/main/games/car-parking)  
**Live route:** [Car Parking Challenge](https://alishah1029384756.github.io/Arcade-Lab/games/car-parking/)  
**Audit type:** Static source inspection; no runtime or physical-device test performed.

## 1. Classification and role

- **Category:** Sports / Driving puzzle (parent homepage category should be checked against the current card metadata).
- **Format:** Single-player, top-down precision-parking challenge.
- **Implementation:** Standalone HTML page with embedded CSS and JavaScript; Canvas 2D rendering.
- **Portfolio role:** Supporting interactive game showcase. It demonstrates a custom physics-like movement loop, collision handling, touch controls and level design, but should not be called a production-grade driving simulator.

## 2. Verified gameplay

The source defines five hand-authored courses. Each course supplies a starting position/orientation, a parking-bay position/orientation, rectangular barriers and cone coordinates.

The player must:
1. Steer left/right and drive forward or reverse.
2. Navigate around barriers and traffic cones.
3. Enter the marked parking bay.
4. Match the bay's indicated orientation within the implemented angular tolerance.
5. Come nearly to a complete stop and remain aligned for 1.5 seconds.

The implementation tracks elapsed time and collision/hit count. Completing a course advances to the next; clearing the fifth displays a completion screen and offers a replay. A clean/slow park is encouraged by the introductory copy, but there is no visible star-rating or grade calculation in the inspected source.

## 3. Controls and interaction

- Keyboard: WASD and arrow keys.
- Space: pause/resume.
- Touch/pointer: four hold controls (left, right, reverse, drive).
- Visibility change: the game pauses when the document becomes hidden.
- Sound: synthesized oscillator tones through Web Audio, with a sound toggle.

Pointer events use pointer capture and release on pointer-up/cancel/lost capture. The control buttons expose clear text labels and large touch targets in the CSS. Actual behavior across Android browsers, multi-touch devices and keyboard focus has not been tested.

## 4. Technology and architecture

| Area | Source-verified implementation |
|---|---|
| Markup | Single standalone `index.html` |
| Styling | Embedded CSS; responsive shell and control sizing |
| Language | Vanilla JavaScript in an IIFE, strict mode |
| Rendering | Canvas 2D, fixed logical scene 600×800, scaled to the arena |
| Animation | `requestAnimationFrame` loop with capped frame delta |
| Input | Keyboard events and Pointer Events |
| Audio | Web Audio oscillator-generated tones |
| Responsive behavior | `ResizeObserver`, device-pixel-ratio scaling, CSS media query |
| Persistence | No game-progress or best-score persistence found in inspected source |
| Backend / account | None |
| External game engine | None |
| Deployment | Static GitHub Pages-compatible page; no server required |

The game has a self-contained level-data array and local movement/collision/update/render functions. It is not part of a shared central game engine. The parent Arcade Lab technology inventory must not imply every child game shares identical implementation details.

## 5. Quality observations and risks

### Strengths
- Five distinct hand-authored course layouts with varied bay orientations.
- Clear objective and readable HUD for level, time and hits.
- Keyboard and on-screen touch controls are both implemented.
- Uses a capped animation delta to reduce large frame-step jumps.
- Collision checks cover the playfield boundary, rectangular obstacles and cones.
- Includes pause, restart, sound toggle and document-visibility pause behavior.
- Reduced-motion CSS disables transitions; no unnecessary external runtime dependency.

### Source-level issues to test or improve
1. **Parking progress indicator draw order:** the progress bar is drawn during the update step, then `draw()` clears and redraws the canvas. Consequently, the intended hold-progress bar is erased in the same frame and is not visibly rendered.
2. **Delayed course transition:** a `setTimeout` is used after successful parking but its handle is not tracked/cancelled. A rapid restart or other state change during this short delay could allow a stale transition overlay to appear.
3. **Collision response:** collision handling rolls the car back using the updated angle and velocity rather than a saved previous position. This is a simple arcade response, not robust continuous collision detection; fast corner contacts and obstacle-edge cases need play testing.
4. **Course geometry and fairness:** obstacle clearance, bay tolerances and difficulty progression have not been validated through actual play on different screen sizes.
5. **Touch reliability:** pointer capture/release, simultaneous steering and drive, interrupted touches, and browser gesture behavior need physical Android/iOS testing.
6. **Accessibility:** keyboard focus visibility, screen-reader communication of game state, non-colour-only cues and reduced-motion behavior during the animation loop need review. The canvas itself has only a brief accessible label.
7. **Timing and scoring:** time and hit count are displayed, but there is no persistent best score, explicit medal/rating system or documented scoring formula.
8. **Automated tests:** no test suite or automated gameplay test was found in the inspected standalone page.
9. **QA evidence:** README says JavaScript syntax was checked, but this audit did not independently run a browser, device, performance or gameplay test.

## 6. Provisional assessment

| Dimension | Assessment | Reason |
|---|---|---|
| Implementation complexity | Beginner–Intermediate | Custom canvas game loop, movement, collision, levels and pointer controls |
| Feature completeness | Core loop implemented | Five courses and basic game states exist; progression polish and QA remain |
| Documentation | Basic README; central audit added | README explains rules and controls but not implementation details |
| Visual presentation | Promising source-level design | Consistent Arcade Lab palette and responsive layout; not visually/device-tested |
| Reliability | Not yet verified | Collision, delayed transitions and input edge cases need runtime testing |
| Accessibility | Needs review | Canvas-led interaction and limited state announcements |
| Portfolio readiness | Supporting project, provisional | Demonstrates practical browser-game development; do not claim fully tested or simulator-grade |

No numeric rank is assigned at this stage. Technical complexity, completion, quality and portfolio readiness are separate dimensions and must not be collapsed into a single score.

## 7. Recommended roadmap

**Priority 1 — correctness**
- Render the parking hold-progress indicator after the scene redraw (or draw it inside the render function).
- Track and cancel the delayed level-transition timeout on restart and state changes.
- Improve collision resolution using a saved previous position and test obstacle corners.

**Priority 2 — game feel**
- Play-test and tune acceleration, reverse, steering, friction, bay tolerance and obstacle spacing.
- Add explicit feedback when the car is correctly aligned and holding still.
- Consider a clear per-level result summary (time and hits) without inventing an unimplemented rating system.

**Priority 3 — mobile/accessibility**
- Test touch controls on narrow and tall devices, including interrupted and simultaneous pointer input.
- Add visible keyboard focus and accessible status announcements for pause, level completion and errors.
- Verify canvas scaling and hitbox consistency at multiple device pixel ratios.

**Priority 4 — evidence**
- Run syntax checks and browser gameplay QA for all five courses.
- Record device/browser coverage, defects and retest results.
- Add screenshots or a short gameplay capture only after verified play testing.

## 8. Audit boundary

This record is based on the current README and static inspection of `games/car-parking/index.html`. No source code was changed. No browser execution, mobile device test, performance profiling, accessibility audit, security test or independent gameplay verification was performed. Treat all quality ratings as provisional until those checks are completed.
