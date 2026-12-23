# Arcade Lab — Neon Rail Rush Audit

**Audit date:** 23 December 2026  
**Source:** [Neon Rail Rush folder](https://github.com/AliShah1029384756/Arcade-Lab/tree/main/games/neon-rail-rush)  
**Live route:** [Play Neon Rail Rush](https://alishah1029384756.github.io/Arcade-Lab/games/neon-rail-rush/)  
**Method:** README, QA checklist and complete standalone source inspection. No browser/device QA performed.

## Classification
- **Category:** Arcade / three-lane endless runner.
- **Players:** One.
- **Build declared in README:** 2.0.0; page footer says Build 2.1. This version-label mismatch should be reconciled.
- **Portfolio role:** More feature-rich supporting showcase; not to be described as a fully QA-approved release.

## Verified gameplay
Three-lane runner with lane switching, jump/double-jump and slide actions. Trains require lane avoidance, barriers require jumping, and overhead signs require sliding. Coin lines increase coin count and combo; near-misses add rewards. Pickups include magnet, shield, jet, slow-motion and coin-rain effects. Run speed increases with distance. The run ends on an unavoided obstacle; summary shows distance, coins, near-misses, best combo, score and medals.

The source also implements:
- Four on-screen controls and swipe gestures.
- Keyboard: arrows/WASD; Escape pauses.
- Pause/resume/restart and fullscreen where supported.
- Sound and vibration toggles.
- Three selectable runner skins with unlock costs.
- Daily challenge and weekly five-run challenge.
- Local wallet, best distance, settings, skin unlocks and challenge state.
- Share-score through Web Share or clipboard fallback.
- Auto-pause on blur/document visibility change.
- Responsive portrait and short-landscape layouts.

## Technology and architecture
| Area | Verified source implementation |
|---|---|
| Structure | Standalone HTML with embedded CSS and JavaScript |
| Rendering | Canvas 2D with logical 420×640 coordinates |
| Animation | `requestAnimationFrame`, capped frame delta |
| Input | Pointer swipe, on-screen pointer buttons, keyboard |
| Audio / haptics | Web Audio API and `navigator.vibrate` where available |
| Responsive | `ResizeObserver`, device-pixel-ratio scaling, visualViewport and fullscreen events |
| Persistence | Browser `localStorage` under `arcadeLab.neonRailRush.v2.` plus legacy best-score migration |
| External services | Web Share / clipboard browser capabilities only |
| Backend / account | None; local device data only |

## Quality observations
**Strengths:** detailed child README and source QA checklist; consistent three-lane coordinate model; distinct obstacle rules; double jump; pickups; combo/near-miss systems; local progression; responsive portrait/landscape CSS; manual Android/desktop release gate is explicitly documented.

**Issues and verification needs:**
1. **Version mismatch:** README calls this build 2.0.0 while the page footer says Build 2.1. Confirm intended release version and align documentation.
2. **Challenge date semantics:** daily challenge uses UTC ISO date, while weekly calculation uses UTC week boundaries. This is deterministic but may not match the player's local calendar; decide and document the intended timezone.
3. **Near-miss logic:** train near-miss is detected when the player is in a neighboring lane within a narrow distance band; barrier/sign near-miss is detected when the player is still in the same lane but performs the corresponding action. Validate that scoring feels fair and cannot be repeatedly exploited.
4. **Pickup/collision balance:** magnet, jet, shield and coin-rain alter collision/collection behavior; test overlapping pickups, shield consumption, and hazard timing during jump/slide.
5. **Persistence resilience:** localStorage reads/writes are guarded, but malformed stored values, storage-disabled/private modes and migration edge cases need tests.
6. **Economy and challenge correctness:** test skin unlock costs, wallet deductions, daily reward once-per-day, weekly reward once-per-week and reload persistence. Challenge UI should be checked for accurate progress and reward messaging.
7. **Input handling:** touch buttons trigger on pointerdown and are action presses rather than hold controls; verify thumb reach, repeated input and gesture cancellation. Test swipe thresholds and simultaneous gestures.
8. **Share behavior:** Web Share cancellation/error and clipboard fallback require browser testing.
9. **Accessibility:** canvas-led gameplay, status text updates, focus order, keyboard focus visibility, colour-only cues and screen-reader state announcements need review.
10. **QA status:** the supplied checklist marks source checks complete but all manual device/browser checks pending. Do not claim tested performance, mobile playability or deployment verification from static source alone.

## Provisional assessment
- **Complexity:** Intermediate — multi-system runner with obstacle rules, pickups, local economy, challenges and responsive Canvas rendering.
- **Core completion:** Feature-rich implementation present; release verification pending.
- **Documentation:** README and QA checklist exist; build version needs alignment.
- **Reliability / accessibility:** Not certified until manual checks pass.
- **Portfolio readiness:** Strong supporting project candidate because of breadth of implemented systems, but only after mobile/desktop QA and version cleanup.

No numeric rank assigned. Feature breadth does not itself prove polish, fairness or reliability.

## QA and improvement roadmap
1. Reconcile build version and define daily/weekly timezone policy.
2. Complete every pending item in `games/neon-rail-rush/QA-CHECKLIST.md` on Android Chrome and desktop.
3. Add targeted tests for collision rules, challenge rewards, local economy, migration and storage failures.
4. Review accessibility and input affordances.
5. Capture verified gameplay evidence and update the QA checklist with device/browser results.

## Audit boundary
Static review of current README, QA checklist and game source. No app code changed, no syntax checker rerun, and no live browser/device, performance, accessibility or gameplay test performed.
