# Arcade Lab — Rapid Roll Audit

**Audit date:** 23 December 2026  
**Source:** [Rapid Roll game folder](https://github.com/AliShah1029384756/Arcade-Lab/tree/main/games/rapid-roll)  
**Live route:** [Play Rapid Roll](https://alishah1029384756.github.io/Arcade-Lab/games/rapid-roll/)  
**Method:** README and complete standalone HTML/JavaScript source inspection. No browser/device QA performed.

## Classification
- **Category:** Endless / retro-inspired arcade survival.
- **Players:** One.
- **Type:** Original Nokia-era-inspired endless track survival concept; README explicitly distinguishes it from Pixel Jumper, Sky Hopper, Traffic Racer and Space Impact.
- **Portfolio role:** Supporting showcase for a compact Canvas game loop, procedural track generation and touch input.

## Verified gameplay
The player steers a glowing ball horizontally while platform rows scroll down the Canvas. Rows are procedurally assembled with one or two gaps, optional spike/bumper hazards and collectible sparks. Speed rises with distance; a gap or hazard collision ends the run. The HUD shows distance, sparks and local best distance.

Controls:
- Desktop: Left/Right arrows or A/D.
- Mobile: hold the large left/right buttons.
- Pointer: drag horizontally across the playfield.
- Pause: button, P or Escape.
- Restart: button.

The page also implements a ready/how-to-play/paused/game-over flow, particle pickup feedback, synthesized Web Audio tones, and auto-pause when the document becomes hidden.

## Technology and architecture
| Area | Verified source implementation |
|---|---|
| Structure | Single self-contained `index.html` |
| Styling | Embedded CSS; mobile-first stage and touch controls |
| Language | Vanilla JavaScript IIFE |
| Rendering | Canvas 2D, logical 420×620 scene |
| Animation | `requestAnimationFrame`, capped frame delta |
| Track | Procedural row generation with random gaps/hazards/coins |
| Input | Keyboard, Pointer Events and hold buttons |
| Audio | Web Audio oscillator tones |
| Persistence | `localStorage` key `arcadeLab.rapidRoll.best` |
| Backend / account | None |
| Dependencies | No external game engine or runtime library visible |

## Quality observations
**Strengths:** compact self-contained implementation; three input styles; speed progression; local best score; pause/restart and visibility handling; clear source QA checklist; catches localStorage access errors.

**Items to verify or improve:**
1. The source updates the HUD only when `Math.floor(distance) % 5 === 0`; inspect whether this produces acceptable display cadence and no missed updates around distance transitions.
2. Collision detection checks the row intersecting the ball's fixed vertical position. Test high-speed gap/hazard timing and whether every generated row is fair and avoidable.
3. Procedural generation is random and has no explicit guaranteed-safe-lane/sequence validation; test impossible or overly dense combinations.
4. The drag control uses pointer coordinates but does not capture the pointer on the Canvas; test dragging outside the playfield and pointer cancellation.
5. The game-over and pause overlays, keyboard focus, touch release and duplicate animation-loop prevention require real browser testing.
6. Best score is local to the current browser/device; no cross-device leaderboard or cloud persistence exists.
7. Reduced-motion CSS affects transitions, but the Canvas animation itself continues normally while a run is active; assess user preference and provide a reduced-motion mode if needed.
8. Physical Android and desktop browser checks in the README remain unchecked.

## Provisional assessment
- **Complexity:** Beginner–Intermediate — Canvas loop, procedural rows, input handling and local persistence.
- **Core completion:** Implemented endless-run loop and essential game states.
- **Documentation:** Good child README and explicit manual QA checklist; this audit adds central source-backed detail.
- **Reliability / accessibility:** Not certified; runtime and device tests remain pending.
- **Portfolio readiness:** Suitable as a supporting browser-game project, not a flagship claim until fairness and device QA are evidenced.

No numeric rank assigned. Complexity, completion, quality and portfolio readiness are separate dimensions.

## QA and improvement roadmap
1. Run the README checklist on Android portrait and desktop, including touch cancellation, drag outside the canvas, keyboard, pause/resume, restart and visibility auto-pause.
2. Test long runs for frame pacing, procedural fairness, collision edge cases and score/best persistence.
3. Consider guaranteed-safe generation rules and a visible explanation of hazards/pickups.
4. Improve keyboard focus and announce state transitions accessibly.
5. Record browser/device evidence and only then mark QA complete.

## Audit boundary
Static source review only. No game code changed, no gameplay execution or performance/accessibility/device tests performed. The README's syntax-check claim was not independently rerun in this audit.
