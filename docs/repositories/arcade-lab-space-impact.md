# Arcade Lab — Space Impact Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/space-impact/index.html)  
**Live route:** [Play Space Impact](https://alishah1029384756.github.io/Arcade-Lab/games/space-impact/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Arcade / horizontal space shooter.
- **Players:** Single-player.
- **Format:** Pilot a starfighter through enemy waves, hold fire to shoot, dodge incoming projectiles and collect energy drops to restore shields.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A substantial mobile-capable shooter with direct touch drag, D-pad/fire controls, keyboard fallback, enemy variety and escalating waves. Combat edge cases, input ergonomics and scaling/performance need runtime QA.

## Verified gameplay and rules

The player ship moves within a bounded 560×620 playfield. Enemies spawn at the right edge and move left with vertical oscillation. Standard enemies have one hit point; heavy enemies have three and award more points. Enemies periodically fire aimed projectiles toward the player's current vertical position. Hold fire to emit player shots at a fixed cooldown. Destroying enemies awards score; some defeated enemies drop cyan energy pickups that restore one shield (up to five) and award bonus points. Player damage removes one shield and grants a short invulnerability window. Wave number increases every 450 score points and raises enemy speed/spawn pressure. The run ends when shields reach zero. Best score is stored locally.

## Controls

Keyboard: Arrow keys or WASD to move; hold Space to fire; P or Escape pauses/resumes. Touch: use the on-screen four-way D-pad and hold FIRE, or drag the ship directly within the playfield. Pause, Restart and Sound On/Off buttons are available. Pointer capture is used for held D-pad/fire controls and for ship dragging; pointerup, pointercancel and lostpointercapture release drag/held state. The canvas and touch controls have accessible labels.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped frame delta; entity arrays for player bullets, enemies, enemy shots, pickups and particles; circle-distance collision; score-based wave/spawn scaling; Pointer Events and pointer capture; keyboard state; localStorage best score; Web Audio API; visibilitychange auto-pause; responsive layout and on-screen D-pad/fire controls.

## Data and privacy

Single-player shooter. Best score stored locally under arcadeLab.spaceImpact.best. No backend, account or network API identified.

## Source-level observations

The game uses an explicit ready/running/paused/over state, cancels RAF on pause, resets input state on restart, and auto-pauses when the document is hidden. Local best-score access is guarded. Ship invulnerability is time-based and visually indicated by blinking. Touch supports both dedicated held controls and direct ship dragging. Enemy wave is derived from score, while heavy enemy probability and spawn interval scale with wave. The update loop can continue processing later collision/entity loops during the same frame after damage sets state to over; inspect terminal-frame collision behavior when several threats overlap. A fixed logical canvas is scaled by CSS; test pointer-to-canvas coordinate mapping on different aspect ratios and high-DPR screens.

## Quality observations and QA priorities

Test all four movement directions and bounds; D-pad simultaneous movement/fire; direct drag and pointer cancellation; keyboard WASD/arrows and Space fire cadence; enemy standard/heavy HP and score awards; enemy aimed-shot collision; ship collision and 1.3-second invulnerability; energy pickup shield cap of five and bonus points; wave thresholds at 450 score increments; best-score persistence; game-over with overlapping threats; pause/resume, hidden-tab pause and restart input reset; mobile portrait layout, touch targets, canvas coordinate mapping and performance under dense waves. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Advanced arcade action loop with multiple entity types, projectile combat, enemy archetypes, timed damage immunity, collectible shield restoration, dynamic wave scaling, multi-input control and persistent local records.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A substantial mobile-capable shooter with direct touch drag, D-pad/fire controls, keyboard fallback, enemy variety and escalating waves. Combat edge cases, input ergonomics and scaling/performance need runtime QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
