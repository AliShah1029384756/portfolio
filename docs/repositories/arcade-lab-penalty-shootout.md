# Arcade Lab — Penalty Shootout Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/penalty-shootout/index.html)  
**Live route:** [Play Penalty Shootout](https://alishah1029384756.github.io/Arcade-Lab/games/penalty-shootout/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Sports / football / quick duel.
- **Players:** One against CPU or two local players.
- **Format:** Five-kick penalty shootout with sudden death if tied.
- **Implementation:** Single HTML page, embedded CSS, vanilla JavaScript and Canvas 2D.
- **Portfolio role:** Interactive sports game demonstrating pointer input, animation, scoring logic and CPU opponent behavior.

## Verified gameplay

- CPU and local two-player modes are available.
- The match starts with five kicks per side and can continue to sudden death when regulation remains tied.
- Players aim within the goal area; shot power affects accuracy variance and ball travel duration.
- During CPU shots, the player can move the goalkeeper to attempt a save.
- Goal, saved and wide outcomes update the score and kick indicators.
- The match can finish early when remaining kicks make the result mathematically decisive.
- New Match resets score, kick history, round, turn, shot and keeper state.
- Sound can be toggled; effects are synthesized through Web Audio API.

## Controls and accessibility

- Tap or drag on the pitch to select the target.
- Hold the SHOOT button to charge power and release to kick; a click handler also supports a quick shot.
- Drag the goalkeeper during the defending phase.
- Keyboard **A / Left Arrow** and **D / Right Arrow** move the keeper; **Space** charges/releases a shot.
- Canvas has an accessible label; score/status text includes a polite live status region.
- No semantic keyboard-operable alternative for all canvas aim/keeper interactions was identified.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/penalty-shootout/index.html` |
| Language | Vanilla JavaScript IIFE |
| Rendering | Canvas 2D at a 420×500 logical coordinate space |
| Animation | `requestAnimationFrame` with capped frame delta |
| Input | Pointer Events, pointer capture, keyboard listeners and button pointer events |
| Gameplay | Aim target, charge meter, animated shot, keeper positioning and shot resolution |
| CPU | Randomized shot placement and keeper target selection |
| Rules | Five-kick regulation, early mathematical finish and sudden death |
| Effects | Canvas particles and Web Audio oscillator tones |
| Persistence | No localStorage or persistent match data found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **Pending callback safety:** shot resolution schedules `nextKick` with `setTimeout`; reset/mode changes do not visibly cancel this pending callback. Test rapid New Match or mode changes immediately after a shot. Consider tracking and clearing the timeout in a future bug-fix task.
2. **Sudden-death correctness:** test repeated tied rounds, one-sided scoring, early finish boundaries and local two-player turn/defender role transitions.
3. **Keeper fairness:** verify CPU keeper prediction and player keeper movement are applied consistently at the shot's impact point.
4. **Power/aim behavior:** test short/long holds, pointer leaving the button, pointer cancellation, quick click, and visibility change during charge.
5. **Responsive canvas:** the canvas has fixed intrinsic dimensions and CSS aspect ratio; verify scaling and touch target precision on narrow phones and landscape screens.
6. **Accessibility:** provide/verify keyboard and assistive-technology alternatives for canvas aiming and keeper positioning; test live announcements and focus order.
7. **Lifecycle:** test page backgrounding, reset during an active shot and mode switching during scheduled transitions.
8. **No automated tests or runtime evidence** were found in the inspected source.

## Provisional assessment

- **Complexity:** Intermediate — animated canvas sports game with phase/turn state, scoring and CPU behavior.
- **Core implementation:** CPU/local modes, shot charging, keeper movement, regulation and sudden-death logic are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; callback lifecycle, touch, runtime and accessibility checks remain pending.
- **Portfolio readiness:** A clear sports-game showcase; lifecycle and interaction QA should be completed before making stronger quality claims.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
