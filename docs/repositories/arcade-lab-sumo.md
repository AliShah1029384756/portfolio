# Arcade Lab — Sumo Showdown Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/sumo/index.html)  
**Live route:** [Play Sumo Showdown](https://alishah1029384756.github.io/Arcade-Lab/games/sumo/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Sports / physics / quick duel.
- **Players:** One against CPU or two local players.
- **Format:** Best-of-three rounds in a circular sumo ring.
- **Implementation:** Single HTML page, embedded CSS, vanilla JavaScript and Canvas 2D.
- **Portfolio role:** Interactive example of real-time physics-like movement, CPU steering, keyboard/touch controls and round-state management.

## Verified gameplay

- CPU and local two-player modes are available.
- A match is best of three; first to two round wins takes the match.
- Each round begins with a countdown.
- Players move within a circular ring, build a shove charge and release it to apply a momentum boost in their movement direction.
- Player-to-player overlap is resolved with positional separation and a velocity impulse.
- Ring exit is detected when a player crosses the boundary with sufficient outward speed.
- CPU steers toward Player 1 and uses distance/charge heuristics to time shoves.
- Pause/resume, restart and sound controls are present.
- The game pauses when the document becomes hidden.

## Controls and accessibility

- Player 1: **W/A/S/D** movement; hold **F** to charge a shove.
- Player 2: **Arrow keys** movement; hold **L** to charge a shove.
- On-screen directional pads and SHOVE buttons are provided for touch input.
- **Escape** toggles pause while a match is running.
- On-screen controls are semantic buttons with accessible labels for directional actions.
- Canvas has an accessible label; game-state updates are primarily drawn into the canvas rather than exposed as a dedicated live semantic status.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/sumo/index.html` |
| Language | Vanilla JavaScript IIFE |
| Rendering | Canvas 2D, 720×600 logical arena |
| Animation | `requestAnimationFrame` with capped frame delta |
| Physics | Velocity acceleration, damping, speed cap, player collision and ring-boundary resolution |
| CPU | Distance-based steering and charge/proximity heuristic |
| Input | Keyboard state set and pointer-driven on-screen controls |
| Match state | Best-of-three score, round countdown, round winner and match winner |
| Effects | Particle bursts and Web Audio oscillator tones |
| Lifecycle | Pause/resume, restart and visibility-change pause |
| Persistence | No persistent score/state storage found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **Delayed round transitions:** round and match outcomes use `setTimeout` callbacks. Test restarting or switching modes while a transition callback is pending; consider clearing timers during reset.
2. **CPU balance:** test steering, shove timing and difficulty/fairness against different player movement patterns.
3. **Physics edge cases:** test simultaneous shove, high-speed contact, ring-edge collisions, corner-equivalent positions and repeated overlap resolution.
4. **Round-state integrity:** verify best-of-three scoring, countdown, winner overlays, restart and pause/resume at every transition.
5. **Touch controls:** test simultaneous directional/shove inputs, pointer cancellation, multi-touch and whether held controls reliably release when the pointer leaves a button.
6. **Accessibility:** canvas-rendered game state is not fully represented in semantic DOM; test screen-reader feedback, keyboard focus and alternatives for users unable to use the canvas.
7. **Responsive behavior:** test canvas scaling and control-pad layout on small portrait screens and landscape devices.
8. **No automated tests or runtime evidence** were found in the inspected source.

## Provisional assessment

- **Complexity:** Intermediate — two-agent movement, collision response, ring-boundary logic and match progression.
- **Core implementation:** CPU/local modes, charged shove, best-of-three scoring, pause and restart are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; delayed callbacks, touch behavior, physics and semantic feedback need QA.
- **Portfolio readiness:** Distinctive sports/physics demonstration with clear mechanics; physical-device and transition testing remain outstanding.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
