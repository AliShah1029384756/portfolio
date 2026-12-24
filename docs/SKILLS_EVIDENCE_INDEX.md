# Evidence-Based Skills Index

> **Purpose:** Translate verified project work into defensible skills for the professional profile, CV, interviews and portfolio. This is an evidence index, not a claim of expert-level proficiency.
>
> **Review date:** 24 December 2026  
> **Primary evidence:** Arcade Lab parent audit, 28 child-game source audits, game READMEs, and `TECHNOLOGY_STACK_INDEX.md`.

## Arcade Lab — skills demonstrated

Arcade Lab is one personal browser-game collection containing 28 standalone games. The skills below are evidenced across the collection; they should not be interpreted as being implemented identically in every game.

| Skill area | Evidence-backed capability | Representative evidence | Safe profile wording |
|---|---|---|---|
| Browser game development | Building standalone, playable browser games with HTML, CSS and vanilla JavaScript | 28 child-game source audits and dedicated READMEs | Browser-based game development |
| Interactive UI engineering | DOM-based boards, buttons, game states, menus, score displays and responsive layouts | Connect Four, Tic Tac Toe, Memory Match, Sudoku, Sliding Puzzle | Interactive UI development |
| Canvas rendering | Drawing and updating real-time game scenes with Canvas 2D | Air Hockey, Ping Pong, Space Impact, Traffic Racer, Pixel Jumper | HTML5 Canvas 2D |
| Animation and game loops | Frame-driven updates using `requestAnimationFrame`, timing and visibility-aware pause behavior | Canvas-based action and sports games | Browser animation and game-loop implementation |
| Input handling | Combining keyboard, pointer, touch, swipe, pointer capture and responsive controls | Air Hockey, Neon Rail Rush, Fruit Frenzy, Pixel Jumper | Keyboard and touch interaction handling |
| Game logic and state | Implementing scoring, rules, win/loss states, difficulty, restart, pause and local multiplayer/CPU modes | Across the 28-game collection | Interactive state and rules implementation |
| Algorithms and problem solving | Implementing minimax/alpha-beta, heuristic decisions, BFS, DFS, recursive backtracking, flood fill and Manhattan-distance hints | Connect Four, Tic Tac Toe, Neon Maze, Sudoku, Minesweeper, Sliding Puzzle | Algorithmic problem solving through interactive applications |
| Physics and collision logic | Implementing movement, gravity, collision response and simple physics-based interactions | Sumo Showdown, Sling Puck, Bounce Quest, Car Parking Challenge | Game physics and collision logic |
| Browser storage | Persisting local best scores, settings, streaks or records with localStorage where implemented | 2048, Neon Snake, Traffic Racer, Word Quest and others | Browser-local data persistence |
| Web platform APIs | Using browser APIs such as Web Audio, ResizeObserver, Web Share, Clipboard, Vibration and Fullscreen where supported | Per-game technology records in the stack index | Browser API integration |
| Accessibility-aware interaction | Native buttons, keyboard-operable controls, focus/state communication and ARIA live/grid semantics in selected games | Memory Match, Tic Tac Toe, Word Quest, Sudoku | Accessibility-aware UI implementation (selected projects) |
| Responsive interaction design | Adapting game input and canvas/layout behavior for small screens and touch devices | Multiple games; source-level evidence only | Mobile-oriented interaction design |

## Cross-project technologies to index

The Arcade Lab collection provides additional verified evidence for:

- HTML5, CSS3 and vanilla JavaScript.
- Canvas 2D and DOM-based rendering patterns.
- `requestAnimationFrame`, browser timers and visibility events.
- Pointer Events, pointer capture, keyboard and touch/swipe input.
- Web Audio API and localStorage.
- Selected browser APIs: ResizeObserver, Web Share, Clipboard, Vibration and Fullscreen.
- Algorithmic techniques: minimax with alpha-beta pruning, BFS, DFS, recursive backtracking, flood fill and Manhattan heuristic.

See [Technology Stack Index](TECHNOLOGY_STACK_INDEX.md) for the game-by-game associations and implementation boundaries.

## Important evidence boundaries

1. The 28 games are 28 child deliverables inside **one Arcade Lab repository**, not 28 separate GitHub repositories.
2. Source audits establish implementation evidence; they do not independently prove mastery, professional-level proficiency, browser compatibility or formal test coverage.
3. The user has confirmed that the games run. This is collection-level user confirmation, not a formal per-game test report.
4. Browser/device, accessibility, performance and edge-case QA must be described separately where not explicitly tested.
5. Some APIs are used only by selected games. Never imply every game uses Canvas, localStorage, Web Audio or the same input model.
6. Bubble Blast is an adaptation of MIT-licensed upstream work. Preserve attribution and do not present its upstream gameplay implementation as wholly original.
7. Do not assign skill levels such as Beginner/Intermediate/Advanced without a separate, explicit assessment rubric and evidence.

## Profile integration guidance

When updating the public GitHub profile, CV or portfolio:

- Add **Browser Game Development**, **Interactive UI Development**, **HTML5 Canvas**, **JavaScript Game Logic**, **Algorithmic Problem Solving**, **Responsive Touch/Keyboard Interaction**, and **Browser API Integration** only where relevant to the target role.
- Keep the main professional identity centered on full-stack software engineering and AI integration; Arcade Lab is supporting evidence of frontend, interaction, algorithmic and product-building breadth.
- Prefer one concise Arcade Lab project entry with a link to the collection and its audit/documentation, rather than listing all 28 games as separate portfolio projects.
- Do not add game-specific APIs or algorithms to the public skill list unless the corresponding source evidence remains available.

## Change log

| Date | Change |
|---|---|
| 2026-12-24 | Added Arcade Lab-derived skills from the completed 28/28 child-game source audits and parent audit; separated source evidence from proficiency and runtime QA claims. |
