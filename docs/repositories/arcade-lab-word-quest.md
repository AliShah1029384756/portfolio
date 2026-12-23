# Arcade Lab — Word Quest Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/word-quest/index.html)  
**Live route:** [Play Word Quest](https://alishah1029384756.github.io/Arcade-Lab/games/word-quest/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Word / daily guessing puzzle.
- **Players:** Single-player.
- **Format:** Guess a hidden five-letter word in six attempts. Colour feedback shows correct-position, misplaced and absent letters, with daily and practice modes plus shareable results.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A complete word-guessing experience with daily/practice modes, colour-coded feedback, on-screen/physical keyboards and sharing. Daily completion/streak semantics and accessible board navigation deserve refinement and QA.

## Verified gameplay and rules

Each puzzle has six rows of five letters. Submit a five-letter guess that exists in the built-in VALID word set. Exact-position letters become green/correct; letters present elsewhere in the answer become yellow/present, accounting for repeated letters by consuming matched answer positions; remaining letters are absent. The on-screen keyboard updates its letter colours using the strongest known state. Guessing the answer wins; using all six guesses loses and reveals the answer. Daily mode selects a word by UTC-like epoch-day index (Math.floor(Date.now()/86400000) modulo the fixed WORDS array); practice mode selects a random word from that array. A streak increments on a win and resets on a loss. Share Result creates a coloured-square summary and uses Web Share where available, otherwise clipboard copy.

## Controls

Use the on-screen QWERTY keyboard or a physical keyboard. Letters enter the current row; Enter submits; Backspace removes the last letter. New Practice starts a random practice round. Share Result opens the native share sheet or copies a result summary. The message area uses aria-live; the board has role=grid and an accessible label; keyboard keys are native buttons.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; fixed six-by-five DOM grid; built-in answer and accepted-word sets; duplicate-aware Wordle-style feedback algorithm; dynamically generated native QWERTY buttons; global keyboard handling; localStorage streak; Date.now() day-index daily selection; Web Share API with Clipboard API fallback; aria-live status; responsive CSS.

## Data and privacy

Streak stored locally under arcadeLab.wordquest.streak. The current board and result are in memory only. Daily word selection is deterministic from the current epoch day and bundled word list; no server/account or network API identified. Sharing sends/copies the result text and current page URL only when the user activates Share Result.

## Source-level observations

Daily mode selects the same deterministic word for all players on a given epoch day, but there is no stored daily-completion guard or saved daily board; reloading resets the puzzle and a win can increment the streak again on the same day. Practice streak also increments on each win and is stored in the same streak key, so it is not a strict consecutive-daily-day streak. The displayed six-by-five board cells are div elements with role=gridcell, not individually focusable buttons; keyboard input is global and the on-screen keyboard buttons are accessible controls. Share result uses navigator.share when present and clipboard fallback otherwise. No visibility lifecycle or timer is needed.

## Quality observations and QA priorities

Test answer selection and daily word stability across timezone/day boundaries; verify six attempts, incomplete guess and invalid-word rejection; duplicate-letter feedback edge cases; keyboard colour precedence; keyboard and on-screen input/backspace/enter; win/loss overlays and practice reset; streak semantics across repeated wins, losses, reloads and daily/practice mode switches; localStorage-disabled behavior; Web Share and clipboard fallback; screen-reader announcements and board navigation; mobile keyboard sizing and viewport fit. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate word puzzle with bundled dictionary validation, duplicate-aware feedback, keyboard state ranking, daily deterministic selection, practice randomization, streak persistence and native sharing/copy fallback.
- **Core implementation:** The principal game rules, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A complete word-guessing experience with daily/practice modes, colour-coded feedback, on-screen/physical keyboards and sharing. Daily completion/streak semantics and accessible board navigation deserve refinement and QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
