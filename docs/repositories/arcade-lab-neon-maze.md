# Arcade Lab — Neon Maze Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/neon-maze/index.html)  
**Live route:** [Play Neon Maze](https://alishah1029384756.github.io/Arcade-Lab/games/neon-maze/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Puzzle / timed maze.
- **Players:** Single-player.
- **Format:** Navigate five generated neon mazes, collect every energy orb, unlock each exit and complete the full run as quickly as possible.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A strong procedural maze showcase with five solvable layouts per run, collectible gating and local best-time tracking. Random-generation edge cases and real-device directional-pad ergonomics still require testing.

## Verified gameplay and rules

Each level creates a 13×13 maze using randomized depth-first carving. A breadth-first traversal from the start identifies a farthest reachable cell for the exit. Each maze contains 5 + level-index energy orbs, all of which must be collected before the exit can be used. Each level has its own countdown (85, 80, 75, 70 and 65 seconds). Completing levels 1–4 loads the next maze; completing the fifth ends the run. Best completion time is measured across the full five-maze run and stored locally. The maze is regenerated for each new run.

## Controls

Keyboard: Arrow keys or WASD move one cell at a time; Escape or P pauses/resumes. Touch: use the on-screen directional pad; each pointer press triggers one movement step. Buttons provide start/next/resume, pause, sound and restart.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; randomized DFS maze carving; BFS distance traversal for exit placement; requestAnimationFrame with capped delta; keyboard events; pointerdown directional-pad controls; localStorage best completion time; Web Audio API; visibilitychange auto-pause.

## Data and privacy

Single-player timed maze game. Best total completion time is stored locally under arcadeLab.neonMaze.best. No backend, account or network API identified.

## Source-level observations

The maze generator carves a connected maze and uses BFS to choose a farthest reachable exit. Time limits reset for each level, while best-time measurement uses the full run duration from the first start. Best-score storage is guarded by try/catch. The game auto-pauses when the document becomes hidden. Direction-pad buttons react to pointerdown once per press; they do not implement a held/repeating movement loop, so mobile users tap for each step. Canvas has an accessible label, and direction buttons have explicit aria-labels.

## Quality observations and QA priorities

Verify generated maze connectivity and exit reachability across repeated random layouts; orb placement avoids start and exit; player cannot pass walls or leave the inner grid; exit remains locked until all orbs are collected; all five per-level timers and level transitions; full-run best-time calculation and localStorage persistence; pause/resume freezes countdown; hidden-tab pause; restart clears prior run and timer; rapid repeated direction input and 90ms movement lock; narrow-screen D-pad ergonomics and screen-reader control discoverability. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate procedural puzzle: randomized DFS maze generation, BFS farthest-exit selection, collectible placement, grid movement, per-level countdowns and full-run time tracking.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A strong procedural maze showcase with five solvable layouts per run, collectible gating and local best-time tracking. Random-generation edge cases and real-device directional-pad ergonomics still require testing.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
