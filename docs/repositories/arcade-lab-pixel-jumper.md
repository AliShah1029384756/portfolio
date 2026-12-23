# Arcade Lab — Pixel Jumper Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/pixel-jumper/index.html)  
**Live route:** [Play Pixel Jumper](https://alishah1029384756.github.io/Arcade-Lab/games/pixel-jumper/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Arcade / endless vertical platformer.
- **Players:** Single-player.
- **Format:** Climb an endless vertical platform course, bounce automatically on landing, collect gems and chase a personal height record.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A visually distinctive mobile-friendly vertical climber with keyboard/touch input, procedural content and local records. Collision edge cases and long-run generation stability need runtime testing.

## Verified gameplay and rules

The player moves horizontally with acceleration, friction and capped horizontal speed. Landing on a platform while descending triggers an automatic bounce; spring platforms provide a stronger bounce, while moving platforms oscillate horizontally. The player can use a second mid-air jump once before landing resets the jump count. Horizontal movement wraps across the left and right screen edges. The camera follows the player upward once the player reaches the upper portion of the viewport; platforms and gems shift with the camera while new platforms are generated above. Gems increase the gem counter. Falling below the visible playfield ends the run. Height is derived from the highest camera displacement; the best height is saved locally.

## Controls

Keyboard: Left/Right arrows or A/D steer; Space or Up Arrow triggers the extra mid-air jump; P or Escape pauses/resumes. Touch: hold LEFT or RIGHT to steer and tap DOUBLE JUMP for the second jump. Pause, Sound and Restart buttons are available. Pointer capture is used for held direction controls and released on pointerup, pointercancel or lostpointercapture.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; procedural platform/gem generation; moving/spring platform physics; camera scrolling; Pointer Events and pointer capture; keyboard state; localStorage best height; Web Audio API; visibilitychange auto-pause; responsive canvas presentation.

## Data and privacy

Single-player endless platform game. Best height is stored locally under arcadeLab.pixelJumper.best. No backend, account or network API identified.

## Source-level observations

The game includes explicit touch controls, keyboard alternatives, pointer lifecycle cleanup, capped animation delta and hidden-tab auto-pause. Best-score reads/writes are guarded by try/catch. The canvas has an accessible label but no equivalent semantic description of current gameplay state or platform positions. A platform landing check uses the player's previous and current vertical positions and horizontal overlap; edge and high-speed landing cases should be tested. Procedural generation and camera recycling need long-run stability checks.

## Quality observations and QA priorities

Verify automatic bounce on normal/spring platforms; moving-platform collision at both movement extremes; one extra jump per airtime and reset on landing; horizontal edge wrapping; camera threshold and world shift; platform/gem generation as the player climbs; gem pickup and height scoring; fall/game-over threshold; best-height persistence; pause/resume and hidden-tab pause; simultaneous touch steering and jump; pointer cancellation; keyboard focus and preventDefault behavior; portrait/landscape sizing and long-session memory/performance. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate endless platformer with continuous physics, auto-bounce, double-jump state, moving/spring platforms, procedural world extension, camera scrolling and local best-score persistence.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A visually distinctive mobile-friendly vertical climber with keyboard/touch input, procedural content and local records. Collision edge cases and long-run generation stability need runtime testing.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
