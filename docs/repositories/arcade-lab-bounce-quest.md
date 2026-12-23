# Arcade Lab — Bounce Quest Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/bounce-quest/index.html)  
**Live route:** [Play Bounce Quest](https://alishah1029384756.github.io/Arcade-Lab/games/bounce-quest/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Platform adventure.
- **Players:** Single-player.
- **Format:** Roll and bounce through three platform levels, collect every star, avoid spikes and reach the exit portal.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** Test platform landing from above and side contact; spike collision and respawn invulnerability; jump input only while grounded; simultaneous left/right and jump; level transition while RAF loop active; pause/resume and restart; hidden-tab pause; best-time persistence and level completion order; narrow portrait and landscape touch ergonomics. No browser/device tests performed.

## Verified gameplay and rules

The player accelerates horizontally with friction, jumps while grounded, falls under gravity, lands on platforms, collects stars and must collect all stars before the portal activates. Spikes or falling below the playfield trigger a respawn with temporary invulnerability. Clearing the first two levels advances to the next; completing all three records the fastest elapsed time.

## Controls

Keyboard: A/D or Left/Right to move; Space, W or Up to jump. Touch: hold LEFT/RIGHT and tap JUMP. Pause/resume, restart and sound controls are provided.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; requestAnimationFrame with capped delta; Pointer Events and pointer capture; keyboard state; Web Audio; localStorage best completion time; visibilitychange auto-pause.

## Data and privacy

Three-level single-player platform game. Best completion time is persisted locally. No backend or account system was identified.

## Source-level observations

Source inspection notes: death causes a checkpoint-style respawn at the current level start, not a life decrement or game-over. The camera variable is reset to zero and player x is clamped to the fixed canvas width, so the current levels are bounded screens rather than scrolling worlds. Touch controls are semantic buttons and hold state is cleared on pointerup/cancel/lostpointercapture.

## Quality observations and QA priorities

Intermediate platformer: real-time movement, gravity, platform collision, hazard checks, collectible gating and multi-level progression.

## Provisional assessment

- **Complexity:** A good mobile-friendly platforming showcase with explicit touch controls and a three-level goal. Collision edges, respawn behavior and physical-device controls need runtime testing.
- **Core implementation:** The principal gameplay loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** Bounce Quest

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
