# Arcade Lab — Sling Puck Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/sling-puck/index.html)  
**Live route:** [Play Sling Puck](https://alishah1029384756.github.io/Arcade-Lab/games/sling-puck/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Physics / sports / quick duel.
- **Players:** Two local players or one player against CPU.
- **Format:** Five pucks per side; clear all five to the opponent's half through the centre gate.
- **Implementation:** Single HTML page, embedded CSS, vanilla JavaScript and Canvas 2D.
- **Portfolio role:** Interactive physics/pointer-input example with local multiplayer and a simple CPU opponent.

## Verified gameplay

- Local two-player and CPU modes are available.
- Each side begins with five pucks.
- A puck is selected by proximity, pulled backwards and released; pull distance determines launch power.
- Pucks move with velocity and friction, collide with other pucks and bounce from outer/centre-gate boundaries.
- The first side to move all five of its pucks onto the opponent's half wins.
- CPU mode automatically selects an available orange puck and launches it toward a randomized target near the centre gate.
- Pause/resume, reset match and sound controls are present.
- Canvas is resized with ResizeObserver and orientation-change handling; device-pixel ratio is capped.

## Controls and accessibility

- Mouse: click-drag a puck and release.
- Touch: touch-drag a puck and lift to launch; touchcancel is handled.
- Start Game, Pause, Reset Match and Sound are regular buttons.
- Canvas has an accessible label describing the drag-and-release interaction.
- No keyboard-based puck selection or launch alternative was identified.
- The canvas game state and score do not appear to have a dedicated live announcement beyond the toast text.

## Technology and architecture

| Area | Verified implementation |
|---|---|
| Structure | Standalone `games/sling-puck/index.html` |
| Language | Vanilla JavaScript |
| Rendering | Canvas 2D, cached board background and puck sprites |
| Animation | `requestAnimationFrame` with capped frame delta |
| Physics | Velocity, friction, pairwise puck collision, wall and centre-gate bounds |
| Input | Mouse events and touch events with non-passive touch handlers |
| CPU | Automatic puck selection and randomized launch targeting |
| Responsive | ResizeObserver, orientation-change handler and DPR cap |
| Effects | Elastic sling visualization and Web Audio tones |
| Persistence | No localStorage or persistent match data found |
| Backend / account | None found |

## Quality observations and QA priorities

1. **Pointer model:** implementation uses separate mouse/touch events rather than Pointer Events. Test modern mobile browsers, stylus input, pointer cancellation and multi-touch behavior.
2. **Release lifecycle:** mouse release is attached to window; touchend/touchcancel are attached to window. Test release outside the canvas and interrupted gestures.
3. **CPU behavior:** CPU fires one available puck at a time using a randomized target; assess whether the opponent feels fair and responsive over repeated matches.
4. **Physics stability:** test dense puck clusters, simultaneous collisions, high-speed contact, centre-gate edges and wall rebounds.
5. **Scoring boundaries:** test pucks crossing the centre gate at both edges, near the wall, and at very low/high velocity to ensure each puck changes side reliably.
6. **Pause and lifecycle:** no document visibility-change pause was identified. Test backgrounding during an active match and decide whether automatic pause is desirable.
7. **Accessibility:** provide keyboard alternatives for drag-only puck interaction and live announcements for score/match completion; test canvas scaling and focus behavior.
8. **No automated tests or runtime evidence** were found in the inspected source.

## Provisional assessment

- **Complexity:** Intermediate — multiple moving bodies, pairwise collision handling, elastic drag/release input and CPU launch logic.
- **Core implementation:** Local/CPU modes, five-puck scoring, collision/boundary handling and responsive canvas setup are present in source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; scoring edges, touch lifecycle, physics and keyboard/screen-reader alternatives need QA.
- **Portfolio readiness:** A distinctive tabletop physics game with strong interaction potential; mobile gesture and scoring QA remain outstanding.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
