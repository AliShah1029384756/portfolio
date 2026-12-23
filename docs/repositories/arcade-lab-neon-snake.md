# Arcade Lab — Neon Snake Audit

**Audit date:** 23 December 2026  
**Source:** [Neon Snake standalone page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/neon-snake/index.html)  
**Live route:** [Play Neon Snake](https://alishah1029384756.github.io/Arcade-Lab/games/neon-snake/)  
**Method:** Complete standalone HTML/CSS/JavaScript source inspection. No browser/device QA performed.

## Classification
- **Category:** Classic arcade / grid-based snake.
- **Players:** One.
- **Format:** Collect food, grow, avoid walls and self-collision; score-driven speed progression.
- **Implementation:** Standalone HTML/CSS/vanilla JavaScript Canvas 2D.
- **Portfolio role:** Supporting showcase for deterministic grid movement, input buffering, responsive canvas scaling and local best-score persistence.

## Verified gameplay
- A 24×24 grid is used; the snake starts with four segments moving horizontally.
- Food appears in a free interior grid cell. Collecting it adds 10 points and one segment.
- Hitting the boundary or the snake's own body ends the run.
- Level increases every 50 points. The movement interval decreases with level, down to a minimum of 54 ms.
- Three difficulty settings change the starting movement interval: Easy 145 ms, Normal 112 ms and Hard 86 ms.
- Score, best score and level are displayed. Best score is saved locally.
- Food collection creates particle feedback and optional synthesized sound.

Controls:
- Desktop: Arrow keys or WASD.
- Mobile: swipe in a direction or use the on-screen directional pad.
- Pause: Space, Escape or Pause button.
- Restart: Restart button; game-over dialog offers replay.
- Difficulty can be changed from the on-page buttons.

## Technology and architecture
| Area | Verified implementation |
|---|---|
| Structure | Single HTML page with embedded CSS and JavaScript |
| Language | Vanilla JavaScript IIFE, strict mode |
| Rendering | Canvas 2D, 24×24 logical grid |
| Animation | `requestAnimationFrame` with accumulated fixed-step movement |
| Input | Keyboard, Pointer Events/swipe and directional pad |
| Responsive | Canvas backing store scaled by device-pixel ratio (capped at 2); ResizeObserver not used |
| Effects | Canvas food particles and Web Audio oscillator tones |
| Persistence | `localStorage` key `arcadeLab.neonSnake.best` |
| Backend / account | None |

## Quality observations
**Strengths:** clear grid rules; reverse-direction prevention; body collision correctly excludes the tail cell when not eating; free-cell food placement; three difficulty choices; score-based speed progression; touch swipe and D-pad; local best; pause/restart; responsive square canvas; visible keyboard focus styles.

**Issues and verification needs:**
1. **Difficulty changes:** selecting a new difficulty while playing resets the movement accumulator but applies the new interval on the next frame; verify this feels immediate and fair.
2. **D-pad input:** direction is set on pointerdown; pointercancel/release do not need to clear a held state, but test repeated taps, multi-touch and browser gesture behavior.
3. **Swipe handling:** the arena captures the pointer and uses pointerup displacement; test interrupted/cancelled swipes and diagonal gestures on real devices.
4. **Food placement:** scans all interior cells and builds a free-cell array on each food spawn. This is simple and safe for the 24×24 board, but should handle a nearly full board as designed.
5. **Level scaling:** speed increases every 50 points to a 54 ms floor; test whether late-game speed remains playable and whether difficulty settings remain meaningfully distinct at high levels.
6. **Pause semantics:** the movement loop stops while paused, so level speed and game state freeze. Test visibility pause/resume and keyboard focus after overlays.
7. **Reduced motion:** CSS disables CSS animation/transitions, while Canvas particles and the game loop continue during active play. Consider honoring reduced-motion preference for in-game effects.
8. **Accessibility:** canvas label and labelled D-pad controls exist; score/state announcements and full keyboard/screen-reader flow need testing.
9. **No automated tests or browser/device gameplay QA** were run during this audit.

## Provisional assessment
- **Complexity:** Beginner–Intermediate — grid simulation, fixed-step timing, collision rules, input buffering, responsive canvas and local persistence.
- **Core completion:** Complete basic snake loop with difficulty, pause and replay in source.
- **Documentation:** No dedicated child README existed at audit time; this audit and README are added in this batch.
- **Reliability / accessibility:** Not certified; device and assistive-technology tests pending.
- **Portfolio readiness:** Good supporting classic arcade project; use as evidence of browser-game fundamentals rather than advanced game-engine architecture.

No numeric rank assigned. Complexity, completion, quality and portfolio readiness remain separate.

## Roadmap
1. Test all three difficulties, level speed cap, wall/self collision and full-board food handling.
2. Test swipe/D-pad/keyboard input on Android and desktop, including interrupted pointer events.
3. Review reduced-motion behavior and accessible score/state announcements.
4. Capture gameplay evidence only after repeatable QA and record browser/device coverage.

## Audit boundary
Static source inspection only. No source code changed, no runtime/syntax/device/performance/accessibility testing performed.
