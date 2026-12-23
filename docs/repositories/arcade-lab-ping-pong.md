# Arcade Lab — Ping Pong Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/ping-pong/index.html)  
**Live route:** [Play Ping Pong](https://alishah1029384756.github.io/Arcade-Lab/games/ping-pong/)  
**Method:** Complete standalone HTML/CSS/JavaScript source inspection. No browser/device QA performed.

## Classification

- **Category:** Sports / physics / quick duel.
- **Players:** One against CPU or two local players.
- **Format:** Vertical table-tennis rally; first to five points wins.
- **Implementation:** Self-contained HTML page with embedded CSS/JavaScript and Canvas 2D rendering.
- **Portfolio role:** Supporting example of real-time animation, pointer input, collision response and local multiplayer.

## Verified gameplay

- Local two-player and CPU modes are available.
- The first player to reach five points wins; the match overlay shows the final score and offers a rematch.
- Paddle movement influences the ball's outgoing angle.
- Ball speed increases after paddle hits, subject to a cap based on playfield dimensions.
- Ball bounces from the left and right table boundaries; missing a paddle awards a point to the opponent.
- Particle effects and synthesized sound accompany collisions and scoring.
- Pause/resume, restart and sound controls are present.
- Active play is paused when the browser document becomes hidden.

## Controls

- Touch/pointer drag controls the paddle on the player's half of the canvas.
- In CPU mode, the lower half is controlled by the player and the CPU tracks the ball on the upper half.
- In local mode, the lower and upper halves control Player 1 and Player 2 respectively.
- Keyboard: **A/D** controls Player 1; **Left/Right arrows** controls Player 2 in local mode and the human paddle in CPU mode.
- Pointer capture is used while dragging; pointer-up, pointer-cancel and lost-pointer-capture release the active pointer mapping.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/ping-pong/index.html` |
| Language | Vanilla JavaScript in an IIFE |
| Rendering | Canvas 2D with responsive logical dimensions and device-pixel-ratio scaling |
| Animation | `requestAnimationFrame` loop with capped frame delta |
| Physics | Ball velocity, wall reflection, paddle overlap checks and angle/speed response |
| CPU | Tracks projected ball position with a simple paddle-following target |
| Input | Pointer Events, pointer capture, keyboard listeners and multi-pointer map |
| Effects | Canvas particles and Web Audio oscillator tones |
| Resize | ResizeObserver with window-resize fallback |
| Lifecycle | Pause/resume, restart and visibility-change pause |
| Persistence | No persistent score or settings storage found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **CPU challenge:** the CPU follows a projected ball position with a simple heuristic; test whether it remains fair and beatable across device sizes and rally speeds.
2. **Physics stability:** test fast rallies, paddle-edge contacts, simultaneous pointer input and collision tunnelling at the maximum ball speed.
3. **Resize during play:** validate that scaling the playfield and paddle/ball positions during an active rally does not create overlaps or unfair points.
4. **Touch ergonomics:** test upper/lower player zones, pointer capture, multi-touch and accidental page gestures on physical phones.
5. **Pause and visibility:** test pause/resume, tab switching, restart during a rally and rematch after a completed match.
6. **Canvas accessibility:** the canvas has an accessible label, but the live gameplay is not represented as a semantic DOM board; assess keyboard-only and assistive-technology alternatives.
7. **Reduced motion:** verify whether particle effects and continuous animation should respect reduced-motion preferences.
8. **No automated tests or runtime evidence** were found in the inspected standalone page.

## Provisional assessment

- **Complexity:** Intermediate — real-time Canvas loop, pointer-driven paddles and collision/velocity updates.
- **Core implementation:** CPU/local modes, first-to-five scoring, pause/restart and responsive canvas setup are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; physical-device and runtime checks remain pending.
- **Portfolio readiness:** A strong visual arcade demonstration; physics, CPU balance, touch behavior and canvas accessibility need testing.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No source code changed, no browser execution, syntax test, automated test, device test, performance profiling or formal accessibility audit performed.
