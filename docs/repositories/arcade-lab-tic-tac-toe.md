# Arcade Lab — Tic Tac Toe Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/tic-tac-toe/index.html)  
**Live route:** [Play Tic Tac Toe](https://alishah1029384756.github.io/Arcade-Lab/games/tic-tac-toe/)  
**Method:** Complete standalone HTML/CSS/JavaScript source inspection. No browser/device QA performed.

## Classification

- **Category:** Board strategy / quick duel.
- **Players:** One against CPU or two local players.
- **Format:** 3×3 turn-based game; three in a row wins, a full board without a winner draws.
- **Implementation:** Single HTML page with embedded CSS/JavaScript and shared Arcade Lab theme stylesheet.
- **Portfolio role:** Supporting example of deterministic game-state handling, rule evaluation and adversarial search.

## Verified gameplay

- Local two-player mode and solo CPU mode are available.
- X always starts; in CPU mode the human is X and the CPU is O.
- The eight possible horizontal, vertical and diagonal winning lines are checked after each move.
- A completed line highlights its three cells and updates the match scoreboard.
- A full board without a winning line is recorded as a draw.
- CPU difficulty has three settings:
  - **Easy:** chooses a random empty cell.
  - **Smart:** checks for an immediate CPU win, blocks an immediate player win, prefers the center, then a random available corner or remaining cell.
  - **Expert:** evaluates possible moves recursively using minimax.
- The scoreboard tracks X wins, O wins and draws for the current page session.
- New Round clears the board while retaining the session scoreboard; Reset Score clears the scoreboard.
- Sound can be toggled; tones are synthesized through Web Audio API.

## Controls and accessibility

- Tap or click an empty cell to play.
- Keyboard **1–9** selects the corresponding cell; **Escape** starts a new round.
- Board cells are semantic buttons with row/column and current-state labels.
- The status region uses `aria-live="polite"`.
- Focus-visible styling and reduced-motion CSS are present.
- Cells are disabled when occupied, when a round is complete, while the CPU is thinking or during the CPU's turn.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/tic-tac-toe/index.html` |
| Language | Vanilla JavaScript IIFE, strict mode |
| Board | Nine-cell array and eight fixed winning combinations |
| Rules | Win-line scan and full-board draw detection |
| CPU | Random Easy; tactical/positional Smart; recursive minimax Expert |
| State | In-memory board, current turn, mode, level, round and session scoreboard |
| UI | Semantic button grid, status/substatus and score labels |
| Audio | Web Audio oscillator tones |
| Styling | Responsive embedded CSS plus shared `arcade-theme.css` |
| Accessibility | Accessible cell labels, live status, focus-visible and reduced-motion styling |
| Persistence | No localStorage or other persistent score storage found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **Expert CPU performance:** test minimax responsiveness on lower-end phones; the full search is small for 3×3 but no memoization is present.
2. **CPU correctness:** verify Expert never misses a forced win/block and cannot be beaten from a correctly played position.
3. **Smart difficulty expectations:** test tactical forks and fork prevention; the heuristic only checks immediate wins/blocks before positional preferences.
4. **Round transition:** test repeated new-round/reset-score actions while the CPU timer is pending.
5. **Score integrity:** test wins and draws across multiple rounds, mode changes and page reloads; scoreboard is session-only by design.
6. **Keyboard interaction:** verify number-key selection, focus retention after rerender and Escape behavior with assistive technology.
7. **Responsive layout:** test narrow portrait screens, landscape orientation and enlarged text.
8. **No automated tests or runtime evidence** were found in the inspected standalone page.

## Provisional assessment

- **Complexity:** Beginner-to-intermediate — compact board logic with three CPU strategies, including minimax.
- **Core implementation:** Local/CPU modes, win/draw states, score tracking and accessible button-based input are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and device checks remain pending.
- **Portfolio readiness:** A clear small-scope example of game logic and CPU strategy; CPU difficulty and interaction QA remain outstanding.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No source code changed, no browser execution, syntax test, automated test, device test, performance profiling or formal accessibility audit performed.
