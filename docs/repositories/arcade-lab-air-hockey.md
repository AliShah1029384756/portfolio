# Arcade Lab — Air Hockey Audit

**Audit date:** 23 December 2026  
**Source:** [Air Hockey game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/air-hockey/index.html)  
**Live route:** [Play Air Hockey](https://alishah1029384756.github.io/Arcade-Lab/games/air-hockey/)  
**Method:** Complete standalone source inspection. No browser/device QA performed.

## Classification
- **Category:** Sports / tabletop arcade.
- **Players:** One against CPU, or two players sharing one device.
- **Format:** First to five goals.
- **Implementation:** Standalone HTML/CSS/vanilla JavaScript Canvas 2D game.
- **Portfolio role:** Supporting interactive game demonstrating real-time input, puck physics approximation, CPU behavior and local multiplayer controls.

## Verified gameplay and controls
- First player controls the lower paddle; opponent is CPU by default.
- Optional local two-player mode changes the opponent to Player 2.
- Goal target is five; scores update after each goal and the match ends when either side reaches the target.
- Puck is served from table center with randomized direction.
- Paddles are constrained to their respective table halves.
- Puck bounces off side boundaries and non-goal sections of the end walls.
- Goal openings at either end score for the opposing player.
- Particle bursts and synthesized sound accompany collisions/goals.
- CPU tracks a predicted puck horizontal position while defending and returns toward a home position otherwise.

Controls:
- Touch/pointer: drag the lower paddle in CPU mode; in local mode, drag on the corresponding half of the table.
- Keyboard in CPU mode: WASD or arrow keys for Player 1.
- Keyboard in local mode: WASD for Player 1 and IJKL for Player 2.
- Space pauses during play.
- Buttons provide mode selection, start/resume, pause, restart and sound toggle.

## Technology and architecture
| Area | Verified source implementation |
|---|---|
| Markup / styling | Single HTML page with embedded CSS |
| Language | Vanilla JavaScript IIFE |
| Rendering | Canvas 2D, responsive dimensions |
| Animation | `requestAnimationFrame` with capped frame delta and substeps |
| Physics | Velocity, damping, wall bounce, paddle overlap correction and reflection |
| Input | Pointer Events, keyboard events |
| CPU | Simple predictive paddle target and easing |
| Audio | Web Audio oscillator tones |
| Effects | Canvas particle bursts |
| Responsive | ResizeObserver, DPR scaling and CSS breakpoints |
| Persistence | No score or settings persistence found |
| Backend / account | None |

## Quality observations
**Strengths:** clear first-to-five rules; both CPU and local multiplayer modes; responsive Canvas resizing that scales active game coordinates; paddle-half constraints; pointer capture; keyboard support; pause/restart; sound toggle; substepped puck movement to reduce tunnelling at ordinary speeds; exception fallback presents a restart overlay.

**Issues and verification needs:**
1. **Keyboard control labels are ambiguous:** hint text says WASD or arrow keys for the lower paddle, while the source maps both sets to Player 1. In local mode the second player uses IJKL, which is not explained in the visible local-mode hint.
2. **Pause/blur behavior:** window blur clears keys and pointers but does not automatically pause the match. Test whether a backgrounded tab can continue playing and whether this is intended.
3. **CPU behavior:** the CPU is a simple predicted-x/easing controller, not adaptive AI. Test difficulty, goal defense and edge cases; document it as a basic CPU opponent.
4. **Puck/paddle collision:** paddle movement is smoothed and puck collision is resolved by overlap correction plus velocity reflection/paddle motion influence. Test high-speed edge hits, corner contacts and repeated overlap.
5. **Goal boundaries:** goal scoring is based on the puck crossing the top/bottom edge inside a fixed-width opening. Test resizing and edge-of-goal behavior.
6. **Local multiplayer:** pointer player assignment depends on which half of the table is pressed. Test simultaneous pointers, pointer cancellation and touch ownership on real devices.
7. **Accessibility:** canvas game state and score changes are not announced through a live status region; visible focus and keyboard instructions need review.
8. **Persistence:** no persistent best score or match history was found. Scores reset when a new match starts.
9. **Testing:** no test suite or separate QA checklist was found in the inspected folder. No physical-device or browser run performed.

## Provisional assessment
- **Complexity:** Intermediate — real-time Canvas loop, paddle/puck motion, collision handling, CPU target logic and two-player input.
- **Core completion:** Playable match structure and win condition implemented in source; runtime behavior unverified.
- **Documentation:** No dedicated child README existed at audit time; this audit and a child README are added centrally/alongside the game.
- **Reliability / accessibility:** Not certified pending gameplay and device tests.
- **Portfolio readiness:** Good supporting sports-game project; CPU/local multiplayer breadth is useful, but quality claims should remain provisional until tested.

No numeric rank assigned. Complexity, completion, quality and portfolio readiness are assessed separately.

## QA and improvement roadmap
1. Test CPU and local modes, five-goal finish, pause/resume, restart, sound and score reset.
2. Verify touch drag, two simultaneous players, pointer cancellation, keyboard mappings and window/tab behavior.
3. Stress-test puck collisions, goal edges, resize during play and frame pacing.
4. Improve local-mode control instructions and add accessible score/state announcements.
5. Consider optional best-of-match history only if it improves the intended lightweight experience.

## Audit boundary
Static source inspection only. No source code changed, no automated tests or syntax checks run, and no browser/device, gameplay, performance or accessibility verification performed.
