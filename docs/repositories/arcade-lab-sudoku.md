# Arcade Lab — Sudoku Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/sudoku/index.html)  
**Live route:** [Play Sudoku](https://alishah1029384756.github.io/Arcade-Lab/games/sudoku/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Logic / number-placement puzzle.
- **Players:** Single-player.
- **Format:** Solve a generated 9×9 Sudoku by filling every row, column and 3×3 box without repeating numbers. Three difficulty levels add pencil notes, hints, mistakes and a timer.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A substantial Sudoku implementation with three clue-count levels, uniqueness-aware puzzle generation, notes, hints, pause and responsive number pad. Generation performance and keyboard/screen-reader grid navigation need runtime QA.

## Verified gameplay and rules

The game generates a valid completed 9×9 solution by shuffling row bands, rows within bands, column stacks, columns within stacks and digits. It then removes clues while retaining a unique solution. Easy removes 34 cells, Medium 45 and Hard 52. Select an editable cell and enter a digit 1–9. In Notes mode, digits toggle as pencil candidates. Erase clears an editable cell. A hint reveals the solution digit in a selected or first available empty cell; three hints are available. Entering a digit that differs from the generated solution increments the mistake count; the game ends at three mistakes. Filling every cell to match the generated solution wins. Timer starts when Start Puzzle is pressed, pauses with the pause overlay and stops on win/loss. New game or difficulty change generates a fresh puzzle.

## Controls

Tap/click a cell, then tap a number on the on-screen 1–9 pad. Keyboard: 1–9 enters digits, Backspace/Delete erases, N toggles Notes and Escape pauses/resumes. Use Easy, Medium or Hard, New, Notes, Erase, Hint and Pause controls. Cells are native buttons with row/column/value aria-labels; the board has role=grid and an accessible label. Visible focus styling is provided.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; DOM-created native button grid; CSS Grid; randomized valid Sudoku solution construction; recursive backtracking solution counter with a two-solution cutoff to preserve uniqueness; candidate calculation; pencil-note Sets; setInterval timer; visibilitychange auto-pause; responsive CSS and reduced-motion media query; ARIA grid/cell labels and focus-visible styling.

## Data and privacy

Single-player puzzle. Timer, board, mistakes, hints and notes are held in memory for the current game. No localStorage, backend, account or external API identified.

## Source-level observations

Puzzle generation tests uniqueness after each tentative clue removal, retaining a single-solution puzzle. Difficulty is defined by removed clue count (34/45/52), not a calibrated human-solving difficulty metric. Entry is checked against the generated solution, so a number that is locally legal but not the solution is still counted as a mistake. The grid uses 81 native buttons with role=gridcell but no roving tabindex or arrow-key grid navigation; keyboard entry is global and cell selection remains click/tap based. The visibility handler pauses active play. Timer is cleared on new game and completion. No persistence is present.

## Quality observations and QA priorities

Verify generated grids are valid and uniquely solvable at all three clue-removal settings; measure generation time on low-end mobile devices; test all row/column/box constraints; distinguish legal-but-not-solution entries from actual Sudoku conflicts; confirm three-mistake loss, three hints and hint selection behavior; notes toggle/add/remove and erase; timer start/pause/resume/stop and hidden-tab pause; difficulty/new-game reset; keyboard input and focus behavior; screen-reader navigation through 81 cells; mobile number-pad and board touch sizing; reduced-motion behavior. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Advanced logic puzzle generation using randomized valid Sudoku construction, recursive uniqueness checking, clue removal, cell state, candidate notes, hints, mistake limit and timer lifecycle.
- **Core implementation:** The principal game rules, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A substantial Sudoku implementation with three clue-count levels, uniqueness-aware puzzle generation, notes, hints, pause and responsive number pad. Generation performance and keyboard/screen-reader grid navigation need runtime QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
