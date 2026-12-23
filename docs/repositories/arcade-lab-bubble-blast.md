# Bubble Blast — Individual Game Audit

> **Audit date:** 23 December 2026  
> **Parent product:** [Arcade Lab](./arcade-lab.md)  
> **Game path:** `games/bubble-blast/`  
> **Live route:** https://alishah1029384756.github.io/Arcade-Lab/games/bubble-blast/  
> **Source status:** Source-level review of the complete game page, attribution and license files; no runtime or device QA performed.

## 1. Identity and provenance

- **Display name:** Bubble Blast
- **Original concept/source:** Bubble Shooter from [mashukui/web-games](https://github.com/mashukui/web-games/tree/main/bubble-shooter).
- **Original author:** mashukui (马哥python说), as stated in the included MIT notice.
- **Relationship:** Adapted and rebranded edition, not wholly original gameplay code.
- **Arcade Lab contribution evidenced in current page:** Arcade Lab navigation/branding, presentation integration, page metadata and added power-up/UI presentation. The attribution file says the original gameplay code is retained and presentation/navigation adapted.
- **License:** MIT; preserve the complete copyright and permission notice in `LICENSE-MIT.txt` and retain attribution.
- **Portfolio ownership wording:** User maintains the Arcade Lab adaptation/integration. Do not claim sole authorship of the underlying Bubble Shooter gameplay implementation.

## 2. Game category and player experience

- **Category:** Think & Strategy / Puzzle Arcade.
- **Genre:** Bubble shooter, colour matching, physics-inspired projectile aiming.
- **Objective:** Aim and fire coloured bubbles to match groups of at least three, clear the board and progress through levels.
- **Main loop:** Aim → shoot → attach projectile to the staggered grid → resolve same-colour groups → remove unsupported/floating bubbles → update score/level → continue.
- **Player modes:** One-player score-chasing game; no opponent or online multiplayer found.
- **Input:** Mouse movement/click, touch drag/release, keyboard left/right and Space (as described by the start overlay). Pause and power-up controls are DOM buttons.

## 3. Rules and scoring documented in source

- Hex/staggered bubble grid with 11 columns, six bubble colours, five initial rows.
- Match at least three connected bubbles of the same colour to pop the group.
- Bubbles no longer connected to the top row fall and are removed.
- Projectile colour is selected from colours currently present on the board, reducing impossible colour draws.
- Normal group scoring: removed group size × 10 × combo multiplier.
- Floating-bubble scoring: number of dropped bubbles × 20 × combo multiplier.
- Combo is capped at 9 and resets when a shot fails to create a qualifying match.
- Level progression is score-based: a new level is reached for each additional 500 points.
- Clearing the full board awards 500 points and creates a fresh board with a level-dependent row count.
- A new row is added after a number of shots; the threshold starts at eight and decreases with level, down to a minimum of four.
- Game-over condition is based on bubbles reaching the configured death line; exact gameplay balance and collision edge cases require testing.
- Best score is stored locally under `bubble_shooter_best_v1`.

## 4. Power-ups

Three power-up types are implemented:
- **Bomb:** Removes bubbles within a radius around the placed bubble, then removes unsupported bubbles.
- **Rainbow:** Chooses a nearby dominant colour (or the most common board colour) and resolves a match using that colour.
- **Lightning:** Clears the row where the bubble is placed, then removes unsupported bubbles.

Each power-up starts with two charges. Level progression can replenish charges up to three. Power selection is limited to active play and disabled while a projectile is in flight or charges are exhausted.

## 5. Technical implementation

| Layer | Evidence-backed implementation |
|---|---|
| Markup | Single standalone HTML document |
| Styling | Inline CSS; responsive sizing uses `min()`, `max()`, `100svh`, media queries and shared parent Arcade Lab theme is not linked in this page |
| Logic | Inline vanilla JavaScript IIFEs; no framework or module bundler identified |
| Rendering | HTML Canvas 2D, fixed logical board dimensions 480×640 |
| Board model | Staggered/offset grid represented by nested arrays |
| Matching | Graph traversal over neighboring cells |
| Floating detection | Reachability traversal from top row |
| Animation | Canvas rendering loop; exact runtime performance not measured |
| Input | Mouse, touch and keyboard handlers |
| Audio | Web Audio API oscillator/gain-generated sound effects; mute toggle |
| Persistence | localStorage best score |
| Sharing | Share Score button exists; exact share/fallback behavior requires complete runtime verification |
| Hosting | Static GitHub Pages route under Arcade Lab |
| Backend/database | None found or required by the inspected game source |
| External runtime dependency | No external gameplay API found in inspected HTML; fonts/assets are largely system/emoji based |

## 6. UI and experience features

- Start screen with rules and saved best score.
- HUD for score, best score, level and combo.
- Current/next bubble shooter presentation.
- Pause overlay with resume and quit actions.
- Game-over overlay with medal, score, new-record feedback, retry and share controls.
- Mute/sound toggle.
- Three visible power-up buttons and charge counters.
- Arcade Lab brand header and return-to-games link.
- Mobile viewport configuration, touch-oriented interaction and safe-area-aware viewport sizing.
- Canvas game area with responsive container sizing.
- Animated start icon and UI feedback.

## 7. Dependencies, assets and data

- No package manifest or build step is required for this standalone page.
- No server, account, authentication, remote leaderboard or cloud save was identified.
- localStorage stores a single best-score value under `bubble_shooter_best_v1`; it is browser/device-local and can be cleared by the user/browser.
- Audio is synthesized through Web Audio rather than a remote audio service.
- Bubble visuals are drawn on canvas; emoji are used in presentation.
- Included MIT license notice is part of the deliverable and must remain with substantial portions of the adapted source.

## 8. Quality, risks and items to verify

### Confirmed from source
- Attribution file names the upstream repository, original author, original game and MIT license.
- Full MIT notice is included.
- Game has core match-three, floating-bubble removal, scoring, levels, power-ups, pause, sound and local best-score features.
- Mobile and keyboard input paths are described/implemented in source.
- Game is a standalone static page with no backend dependency.

### Not verified
- Actual touch aiming accuracy and release behavior on Android devices.
- Keyboard focus and accessibility of canvas-based gameplay.
- Whether pause/quit/retry and all overlays transition correctly under every state.
- Whether all three power-ups resolve board state correctly at edge rows/columns.
- Collision, snap-to-grid and board parity correctness after rows are removed.
- Game-over/death-line behavior and level/row difficulty balance.
- Whether share works in browsers without Web Share API.
- localStorage failure/private-browsing handling.
- Performance and visual scaling on low-end phones.
- Current live deployment matches the audited source.

### Source-level review notes
- The document disables user scaling through `user-scalable=no`, which can impair pinch zoom/accessibility; review whether this restriction is necessary.
- The game page includes Chinese developer comments. These are source comments, not a user-facing localization feature.
- Several UI strings are hardcoded English; do not claim multilingual support based only on `data-i18n` attributes or the lightweight `WG` shim.
- The share action and full animation/input loop require runtime inspection before being declared fully working.
- localStorage access is read directly during startup; browsers/storage contexts that throw on access may prevent initialization.
- The source uses a single large HTML file, which is convenient for static hosting but makes future maintenance/testing harder.

## 9. Professional classification

| Dimension | Provisional assessment | Reason |
|---|---|---|
| Technical complexity | Intermediate | Canvas rendering, grid topology, projectile collision, graph traversal, game states and power-ups |
| Implementation completion | Feature-rich implementation present; runtime completion unverified | Broad feature set exists in source; no device QA evidence |
| Code originality | Adapted | Upstream gameplay code retained under MIT |
| Presentation/integration | Arcade Lab branded adaptation | Navigation, page styling and collection integration |
| Documentation | Partial | Attribution/license strong; no dedicated game README/QA checklist before this audit |
| Reliability | Unknown pending tests | No automated or manual QA evidence supplied |
| Accessibility | Needs review | Canvas-heavy controls and viewport zoom restriction |
| Portfolio suitability | Supporting game showcase, not a standalone original-game flagship | Good breadth/technical discussion, but provenance must be transparent |
| Production readiness | Not certified | Device, gameplay, accessibility, share and edge-case checks pending |

No numeric rank is assigned until the same rubric is applied to comparable Arcade Lab games.

## 10. Recommended upgrade roadmap

The user has expressed a preference for meaningful, substantial game upgrades rather than superficial reskins. Keep the existing adaptation intact while planning a distinct Arcade Lab evolution.

1. **Attribution and source boundary:** Keep the upstream MIT notice and document precisely which changes are Arcade Lab's.
2. **Gameplay identity:** Design a clearly differentiated progression system, original challenge structure or distinctive mechanic rather than changing only colours and labels.
3. **Level design:** Add curated board patterns, objective-based stages and fair difficulty progression with testable rules.
4. **Power-up balance:** Define charge economy, clear visual previews and consistent scoring; test every edge case.
5. **Mobile controls:** Add a visible aiming guide, touch feedback and comfortable controls without blocking the board.
6. **Accessibility:** Restore browser zoom, add keyboard focus visibility, readable contrast, reduced-motion behavior and non-colour-only cues.
7. **Persistence:** Validate localStorage access and version/namespace the save format if progression expands; do not erase existing best scores.
8. **Testing:** Create deterministic board fixtures and test matching, floating groups, row shifts, power-ups, level transitions, game over, pause/resume and score persistence.
9. **Performance:** Measure on representative Android devices and optimize rendering only where evidence shows a problem.
10. **Documentation:** Add rules, controls, attribution, known limitations and QA results to a child README.

## 11. Audit boundary

This is a source-based audit, not a legal opinion or a runtime certification. The MIT license text and attribution are preserved in the repository; any future redistribution should continue to include them. No application source, game rules, art, mechanics or license files were changed during this documentation task.
