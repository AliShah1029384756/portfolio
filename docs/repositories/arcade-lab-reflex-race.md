# Arcade Lab — Reflex Race Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/reflex-race/index.html)  
**Live route:** [Play Reflex Race](https://alishah1029384756.github.io/Arcade-Lab/games/reflex-race/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Reaction / local-versus party game.
- **Players:** One player vs CPU or two local players.
- **Format:** Race to tap when the signal turns green, avoid false starts and beat the CPU or a second player in a first-to-three match.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A strong quick-play party game supporting local two-player and CPU modes, keyboard and touch input, and clear false-start rules. CPU difficulty calibration and physical-device timing should be validated.

## Verified gameplay and rules

Choose 2 Players or VS CPU. Each round begins with a randomized wait of approximately 1.7–4.3 seconds. Tapping before the green signal is a false start and awards a point to the opponent. Once green appears, the first valid tap wins the round. In CPU mode, the simulated opponent responds after a randomized 210–600 ms delay. The first player to three points wins the match. Local two-player mode records each player's reaction times and displays average reaction time; CPU mode labels the opponent as CPU. Timers are cleared when a round resolves, a new match starts or the page becomes hidden.

## Controls

Touch/pointer: tap the corresponding player's lane when it turns green. Local keyboard: A or Space for Player 1; L for Player 2. Choose 2 Players or VS CPU before starting. Start Match and New Match reset scores; Sound toggles synthesized effects. When the page is hidden during waiting or signal phases, the round is cancelled and the player is prompted to start again.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; native buttons and Pointer Events; keyboard events; performance.now() high-resolution reaction timing; randomized setTimeout round/CPU timers; Web Audio API; responsive two-lane layout; aria-live status; visibilitychange timer cleanup.

## Data and privacy

Local versus or CPU reaction game. Scores and reaction-time samples exist in memory for the current match only. No localStorage, backend, account or network API identified.

## Source-level observations

The round uses a roundResolved guard to prevent duplicate scoring, and clearTimers() cancels wait, CPU and next-round timers. False starts award the point to the opponent. In CPU mode, the second lane is hidden and the CPU wins automatically if the simulated response fires before the player taps. Keyboard support is provided for both local players. When the document becomes hidden during waiting/go, timers are cleared and the round returns to idle rather than silently continuing. Average reaction values are shown for local players; CPU is labelled rather than assigned a fabricated measured average.

## Quality observations and QA priorities

Test randomized wait boundaries; false start by each player and correct point assignment; taps immediately before/after green; simultaneous near-identical taps and roundResolved guard; CPU reaction distribution and match balance; first-to-three match and overlay/rematch; mode change restrictions during active rounds; timer cleanup on restart and visibility change; keyboard mapping and focus behavior; pointer/touch lane responsiveness; reaction-time precision and display rounding; mobile two-lane sizing and accessibility announcements. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate timing-based competitive game with randomized signal scheduling, false-start rules, CPU response simulation, high-resolution reaction timing, multi-round scoring and lifecycle timer cancellation.
- **Core implementation:** The main game loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A strong quick-play party game supporting local two-player and CPU modes, keyboard and touch input, and clear false-start rules. CPU difficulty calibration and physical-device timing should be validated.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
