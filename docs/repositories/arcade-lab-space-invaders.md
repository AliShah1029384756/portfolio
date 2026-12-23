# Arcade Lab — Space Invaders Audit

**Audit date:** 23 December 2026  
**Source:** [Space Invaders standalone page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/space-invaders/index.html)  
**Live route:** [Play Space Invaders](https://alishah1029384756.github.io/Arcade-Lab/games/space-invaders/)  
**Method:** Complete standalone source inspection. No browser/device QA performed.

## Classification
- **Category:** Arcade / fixed-screen shooter.
- **Players:** One.
- **Format:** Survive enemy fire and clear progressively faster alien waves.
- **Implementation:** Standalone HTML/CSS/vanilla JavaScript Canvas 2D.
- **Portfolio role:** Strong supporting game candidate for real-time combat loop, enemy formations, projectile collision, power-ups and mobile input.

## Verified gameplay
- Player ship moves horizontally along the lower playfield and fires upward.
- Nine-column alien formations begin with five rows; row count increases by wave, capped at six.
- Formation moves horizontally, reverses at side boundaries and descends when reversing. Movement speed increases with wave and as aliens are eliminated.
- Aliens fire downward at intervals that shorten as waves progress. If the formation descends to the player's danger line, the run ends.
- Player has three lives, with an extra-life cap of five. Temporary invulnerability follows a hit.
- Three destructible shield barriers protect the player; enemy projectiles damage them, while player shots are blocked by them.
- Seven collectible power-ups: extra life, double ship, rapid fire, shield, spread shots, freeze and bomb. Effects have source-defined durations; bomb removes enemy shots and blasts a randomized subset of remaining aliens.
- Score, local best, wave/lives and active power status appear in the HUD.

Controls:
- Keyboard: Left/Right arrows or A/D; Space fires; P/Escape pauses.
- Mobile: drag across the playfield to steer, or use left/right/fire hold buttons.
- Buttons: start/resume, pause, restart and sound toggle.
- Window blur and document visibility changes pause the game and clear held keyboard/button input.

## Technology and architecture
| Area | Verified implementation |
|---|---|
| Markup / styling | Standalone HTML with embedded CSS |
| Language | Vanilla JavaScript IIFE |
| Rendering | Canvas 2D, logical scene 480×640 |
| Animation | `requestAnimationFrame`, delta-time update |
| Enemies | Row/column formation, horizontal movement and descent |
| Combat | Player/enemy projectiles, destructible shields and hit/invulnerability state |
| Power-ups | Seven drop types with timed effects |
| Input | Keyboard, Pointer Events and hold buttons |
| Audio / effects | Web Audio oscillator tones, Canvas particles, screen shake |
| Responsive | `ResizeObserver`, device-pixel-ratio scaling, mobile controls/layout |
| Persistence | `localStorage` key `arcade-space-best` |
| Backend / account | None |

## Quality observations
**Strengths:** multi-wave progression; adaptive formation speed; enemy firing; destructible cover; seven power-up types; extra lives and invulnerability; mobile drag and hold controls; local best score; pause/restart and visibility/blur handling; score and wave HUD.

**Issues and verification needs:**
1. **Main animation loop:** the loop schedules another animation frame continuously, including ready/paused/over states, to keep rendering the scene. This is intentional-looking but means the canvas keeps consuming animation work while idle; consider pausing the render loop when static.
2. **Delayed wave sound:** `nextWave()` schedules a second beep with `setTimeout` but does not retain/cancel the timer. Test if a pending sound can fire after restart or page state changes.
3. **Wave progression:** wave formation and speed scale with wave number; test late-wave speed, alien descent and whether the player has enough reaction time.
4. **Power-up stacking and random drops:** effects may overlap/replace timers; life drops at maximum do not increase lives. Test stacking, drop fairness and bomb target selection.
5. **Collision order:** shots, enemy shots, player and shield collisions are processed in sequential loops; test simultaneous collisions and edge cases around shield/player overlap.
6. **Touch controls:** pointer drag and hold buttons use Pointer Events; verify simultaneous steering/fire, interrupted presses, multi-touch and small-screen thumb reach.
7. **Accessibility:** Canvas carries a short label; game instructions are in adjacent HTML, but state changes/score/wave announcements and keyboard focus need review. Reduced-motion CSS does not stop canvas animation.
8. **Persistence:** only best score is persisted locally; no account, cloud leaderboard or cross-device sync.
9. **No automated tests or independent runtime/device QA** were performed for this audit.

## Provisional assessment
- **Complexity:** Intermediate — enemy formation behavior, multiple projectile types, shields, seven power-ups, timed effects and responsive controls.
- **Core completion:** Substantial game loop and wave progression are implemented in source.
- **Documentation:** No dedicated child README existed at audit time; this audit and README are added in this batch.
- **Reliability / accessibility:** Not certified pending actual gameplay and device tests.
- **Portfolio readiness:** Strong supporting candidate by feature breadth; do not call it fully tested or production-grade until QA is evidenced.

No numeric rank assigned. Feature count alone is not proof of polish or reliability.

## Roadmap
1. Run desktop and Android play tests through multiple waves, all power-ups, shields, life loss and game-over.
2. Stress-test late-wave difficulty, collision ordering and simultaneous inputs.
3. Consider stopping the animation loop when the scene is static.
4. Track/cancel delayed audio callbacks during reset if required.
5. Improve accessible state announcements and document verified browser/device coverage.

## Audit boundary
Static source review only. No application source changed; no browser, syntax, performance, device, gameplay or accessibility tests performed.
