# Arcade Lab — Connect Four Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/connect-four/index.html)  
**Live route:** [Play Connect Four](https://alishah1029384756.github.io/Arcade-Lab/games/connect-four/)  
**Method:** Complete standalone HTML/CSS/JavaScript source inspection. No browser/device QA performed.

## Classification

- **Category:** Board strategy / quick duel.
- **Players:** One against CPU or two local players.
- **Format:** Gravity-based 7-column × 6-row Connect Four.
- **Implementation:** Single HTML page with embedded styles and vanilla JavaScript; shared Arcade Lab theme stylesheet.
- **Portfolio role:** Supporting interactive project demonstrating board-state modelling, win detection, CPU decision-making and search/pruning.

## Verified gameplay

- Two modes: local two-player and solo versus computer.
- Three CPU levels: Easy, Smart and Expert.
- Players alternate dropping a disc into a non-full column; the disc occupies the lowest available row.
- A player wins by connecting at least four discs horizontally, vertically or diagonally.
- A full board without a winner produces a draw.
- Winning discs are highlighted and the status area announces turn, match completion or result.
- New Game resets the board and move history.
- Undo restores the previous board state. In CPU mode, the undo logic attempts to remove the CPU response and the preceding human move as one turn.
- Sound can be toggled; tones are synthesized with Web Audio API.

## Controls and accessibility

- Click/tap a board cell or the column-arrow button to select a column.
- Keyboard keys **1–7** select columns.
- Board cells and column controls are real buttons with accessible labels; keyboard focus styling is present.
- Board interaction is disabled for occupied cells, completed games, CPU thinking and CPU turns.
- No dedicated touch gesture is required beyond tap.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/connect-four/index.html` |
| Language | Vanilla JavaScript in an IIFE |
| Board | 6 rows × 7 columns represented by nested arrays |
| Rules | Landing-row search, four-direction win detection and full-board draw check |
| CPU | Random Easy; immediate win/block plus center/corner heuristics for Smart; depth-limited minimax with alpha-beta pruning for Expert |
| History | In-memory board snapshots and player turn for undo |
| UI | DOM-generated button grid, column controls and status text |
| Audio | Web Audio oscillator tones |
| Styling | Embedded CSS plus shared `arcade-theme.css` |
| Persistence | No localStorage or other persistent score/state found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **CPU difficulty and responsiveness:** measure Expert search latency on lower-end mobile devices; minimax depth is greater for Expert and no memoization is visible.
2. **CPU strategy validation:** test immediate win, forced block, double-threat and full-column scenarios across all three levels.
3. **Undo semantics:** test undo after one human/CPU exchange, multiple exchanges, a human move in local mode and attempts immediately after game end.
4. **Input consistency:** verify board-cell and column-arrow selection produce identical outcomes, including full columns and rapid repeated taps.
5. **Draw/win edge cases:** test all four directions, overlines, simultaneous threats and a completely filled board.
6. **Accessibility:** test screen-reader announcement order, keyboard-only operation and focus retention after board rerender.
7. **Responsive layout:** verify the board and side panel at narrow portrait widths and landscape orientation.
8. **No automated tests or runtime evidence** were found in the inspected standalone page.

## Provisional assessment

- **Complexity:** Intermediate — grid-state rules plus CPU search and undo history.
- **Core implementation:** Main game loop, local/CPU modes, win/draw handling and three CPU levels are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and device checks remain pending.
- **Portfolio readiness:** A useful strategy-game example; CPU behavior, undo edge cases and responsive/accessibility behavior need real testing before stronger quality claims.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No source code changed, no browser execution, syntax test, automated test, device test, performance profiling or formal accessibility audit performed.
