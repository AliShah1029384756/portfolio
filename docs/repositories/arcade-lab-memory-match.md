# Arcade Lab — Memory Match Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/memory-match/index.html)  
**Live route:** [Play Memory Match](https://alishah1029384756.github.io/Arcade-Lab/games/memory-match/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Memory / matching puzzle.
- **Players:** Single-player.
- **Format:** Flip cards to find matching pairs, track your moves and time, and choose from three difficulty levels.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A clear, accessible-button-based memory game with three difficulty levels and useful live status feedback. Delayed mismatch callback cleanup and background timer behavior deserve focused QA.

## Verified gameplay and rules

Easy uses 8 pairs (16 cards), Medium 10 pairs (20 cards) and Hard 12 pairs (24 cards). The deck is shuffled from a symbol set and rendered as a four-column grid. The first selected card remains revealed; a second selection increments the move count. Matching pairs remain face up and become disabled. Non-matching cards stay visible briefly (850 ms) before turning face down. The timer begins on the first card flip and stops when every pair is found. A completion dialog reports pairs, moves and elapsed seconds. Changing difficulty or choosing New Game rebuilds the deck and resets the timer and counters.

## Controls

Tap/click any face-down card to reveal it. Select a second card to test a match. Use Easy, Medium or Hard to change pair count; New Game or Play Again resets the current difficulty. Sound On/Off toggles synthesized tones. Cards are native buttons with changing aria-labels; the status line uses aria-live.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; DOM-created native button cards; CSS Grid and 3D CSS transforms; Fisher–Yates-style in-place shuffle; setInterval elapsed timer; setTimeout mismatch delay; Web Audio API; responsive CSS; aria-live status and aria-pressed sound state.

## Data and privacy

Single-player memory puzzle. No localStorage, backend, account or network API identified. Deck, moves and timer exist only in memory for the current game.

## Source-level observations

Native button cards provide keyboard activation and accessible face-down/face-up labels. The live status region announces prompts and match progress. The mismatch timeout is not stored or cleared by setup(); if a player restarts or changes difficulty during the 850 ms mismatch delay, the old callback may operate on card indices in the newly built board. This is a source-level lifecycle risk requiring reproduction, not a confirmed bug. No visibilitychange timer pause was found, so background timer behavior should be checked.

## Quality observations and QA priorities

Test pair counts and board layout at each difficulty; ensure no duplicate or missing symbols; verify one-card/two-card selection and move counting; match and mismatch flows; restart/difficulty change during the 850 ms mismatch delay; completion dialog and timer stop; keyboard focus after cards become disabled; timer behavior when tab is backgrounded; narrow-screen card target size and orientation; sound toggle and audio activation policies. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Foundational memory puzzle with shuffled deck generation, selection locking, matching state, delayed mismatch reversal and elapsed-time completion.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A clear, accessible-button-based memory game with three difficulty levels and useful live status feedback. Delayed mismatch callback cleanup and background timer behavior deserve focused QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
