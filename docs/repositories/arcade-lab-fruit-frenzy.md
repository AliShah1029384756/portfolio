# Arcade Lab — Fruit Frenzy Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/fruit-frenzy/index.html)  
**Live route:** [Play Fruit Frenzy](https://alishah1029384756.github.io/Arcade-Lab/games/fruit-frenzy/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Swipe arcade.
- **Players:** Single-player.
- **Format:** Slice fruit with touch or pointer swipes, chain combos, collect special fruit and avoid bombs across four modes.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** Test each mode's bomb/missed-fruit rules; special fruit probability/effects and power expiry; combo timeout; Arcade timer and missed-fruit penalties; Classic life loss and bomb end; Pause/Resume/Restart and mode lock during active run; swipe interpolation across fast movements; pointer cancellation and tab backgrounding; resize/orientation; per-mode best-score persistence; reduced-motion and accessibility alternatives. No browser/device tests performed.

## Verified gameplay and rules

Classic has three lives and a bomb ends the run; missed fruit costs a life. Arcade is a 60-second score challenge; bombs penalize score and missed fruit costs time. Zen removes bombs and lives. Training uses slower fruit and no bombs. Special fruit can grant double score, slow motion, shield or bonus. Score increases combo/level and best score is stored per mode.

## Controls

Swipe across the canvas using pointer/touch. Choose Classic, Arcade, Zen or Training before starting. Controls include Start, Pause/Resume, Restart, Sound and blade style.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D; Pointer Events and pointer capture; requestAnimationFrame; ResizeObserver and DPR-capped canvas; localStorage per-mode best scores; Web Audio; optional vibration API.

## Data and privacy

Four-mode single-player swipe arcade game. Per-mode best scores persist locally. No server API or account system identified.

## Source-level observations

Source inspection notes: canvas has an accessible label but no keyboard slicing alternative or semantic equivalent for active fruit. Pointer cancel is handled. No document visibility-change pause was identified, so gameplay may continue while backgrounded depending on browser throttling. Game state and score are drawn/rendered through canvas and HUD.

## Quality observations and QA priorities

Intermediate real-time arcade interaction: pointer-path interpolation, moving entities, collision detection, combo/score systems, power-ups and four distinct mode rules.

## Provisional assessment

- **Complexity:** Visually distinctive swipe game with a strong mode set and mobile pointer support. Keyboard/accessibility alternatives and background lifecycle behavior should be reviewed before claiming full accessibility or device readiness.
- **Core implementation:** The principal gameplay loop, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** Fruit Frenzy

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
