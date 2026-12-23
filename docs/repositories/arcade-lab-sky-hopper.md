# Arcade Lab — Sky Hopper Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/sky-hopper/index.html)  
**Live route:** [Play Sky Hopper](https://alishah1029384756.github.io/Arcade-Lab/games/sky-hopper/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** One-touch arcade / endless obstacle dodger.
- **Players:** Single-player.
- **Format:** A one-touch flight challenge: flap to stay airborne, pass through pipe gaps, avoid collisions and build a personal-best score.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A focused, recognizable one-touch arcade game with responsive canvas, keyboard fallback, medals and local best score. Difficulty thresholds, touch ergonomics and keyboard focus behavior need runtime QA.

## Verified gameplay and rules

The player bird remains horizontally fixed while obstacle pipes scroll from right to left. Gravity continuously accelerates downward velocity; each flap sets a strong upward velocity. Passing fully beyond a pipe awards one point. Scroll speed increases with score up to a cap, while the gap narrows in score-based steps to a minimum. Collision with the top boundary, ground or either pipe ends the run. Medal thresholds are Bronze at 10, Silver at 20 and Gold at 30. The best score is updated during the run and stored locally.

## Controls

Mobile: tap the playfield to flap. Desktop: Space, Up Arrow, W or click/tap the playfield. Escape pauses/resumes. Start Flight, Pause, Restart and Sound On/Off controls are provided. The canvas has an accessible label describing the tap/Space interaction.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; circle-versus-rectangle collision checks; procedural pipe spacing/placement; particle effects; Pointer Events; keyboard events; localStorage; Web Audio API; devicePixelRatio-aware canvas resize (capped at 2); visibilitychange auto-pause; responsive CSS and reduced-motion media query.

## Data and privacy

Single-player endless score challenge. Best score stored locally under arcadeLab.skyHopper.best. No backend, account or external game API identified.

## Source-level observations

The game has a compact state model (ready/playing/paused/over), explicit RAF cancellation on pause/end, hidden-tab auto-pause, localStorage error handling and a labelled canvas. The start button restarts a run from paused/over states as appropriate. Canvas uses a fixed logical 420×640-style coordinate space scaled to its responsive display. Keyboard listeners are document-wide, so Space/Up/W may be intercepted while focus is elsewhere; verify expected behavior around interactive controls. Pipe gap and speed progression are score-derived and should be checked at threshold boundaries. No explicit best-score storage versioning or reset-best control is present.

## Quality observations and QA priorities

Test tap/click/keyboard flap on start and during play; verify gravity/flap feel and top/ground collision; pipe collision at edges and narrow gaps; exactly one score per passed pipe; speed/gap progression at scores 8, 10, 20 and 30; medal thresholds; local best persistence and storage-disabled behavior; pause/resume without time jump; hidden-tab auto-pause; repeated restart and RAF cleanup; responsive canvas/DPR scaling and touch behavior; keyboard focus interaction; reduced-motion preference and screen-reader canvas label. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate one-button physics game with continuous velocity, scrolling procedural obstacles, score-dependent difficulty, collision detection, canvas rendering, particles and local best-score persistence.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A focused, recognizable one-touch arcade game with responsive canvas, keyboard fallback, medals and local best score. Difficulty thresholds, touch ergonomics and keyboard focus behavior need runtime QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
