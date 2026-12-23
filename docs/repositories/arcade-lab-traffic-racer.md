# Arcade Lab — Traffic Racer Source Audit

**Audit date:** 23 December 2026  
**Source:** [Standalone game page](https://github.com/AliShah1029384756/Arcade-Lab/blob/main/games/traffic-racer/index.html)  
**Live route:** [Play Traffic Racer](https://alishah1029384756.github.io/Arcade-Lab/games/traffic-racer/)  
**Method:** Static inspection of the complete standalone HTML/CSS/JavaScript source. No browser/device QA performed.

## Classification

- **Category:** Arcade / endless three-lane driving.
- **Players:** Single-player.
- **Format:** Drive a three-lane highway, dodge cars and trucks, overtake traffic and use rechargeable nitro to extend your distance record.
- **Implementation:** Standalone HTML page with embedded styles and vanilla JavaScript.
- **Portfolio role:** A polished concept with touch swipe, dedicated mobile controls, keyboard support, nitro and local best distance. Collision feel, responsive canvas input mapping and sustained mobile performance need physical-device QA.

## Verified gameplay and rules

The road has three lanes and the player begins in the centre. Traffic cars spawn in a random lane; approximately 18% are trucks with larger collision dimensions and slower movement. The player changes one lane left or right. Distance increases continuously with speed, and each traffic vehicle passed adds a small distance bonus and increments overtakes. Traffic collision ends the run. Base speed is 250 logical units per second; difficulty rises with distance and affects target speed and spawn interval, with a capped difficulty factor. Nitro starts full at 100, drains at 34 units per second while held and recharges at 7 units per second when not active. Nitro adds a speed boost while available. Best distance is saved locally. Pause cancels the animation frame and releases nitro; resume starts a fresh frame timing baseline.

## Controls

Mobile: swipe horizontally on the playfield to change lanes, or use LEFT/RIGHT controls; hold NITRO for a boost. Desktop: Left/Right arrows or A/D change lanes; hold Space for nitro; P or Escape pauses/resumes. Start Engine, Pause, Restart and Sound On/Off controls are provided. Pointer Events handle steering swipes and nitro press/release, including pointerup, pointercancel and lostpointercapture for nitro.

## Technology and architecture

Standalone HTML/CSS/vanilla JavaScript; Canvas 2D with fixed 420×650 logical playfield; requestAnimationFrame loop using performance.now() and capped delta; three-lane road rendering; procedural car/truck spawning; lane interpolation; axis-aligned collision checks; distance-based speed/spawn scaling; nitro energy drain/recharge; Pointer Events; keyboard events; localStorage best distance; Web Audio API; visibilitychange auto-pause; responsive CSS and touch controls.

## Data and privacy

Single-player endless driving game. Best distance stored locally under arcadeLab.trafficRacer.best. No backend, account or external game API identified.

## Source-level observations

The game uses ready/running/paused/over states and explicitly cancels RAF on pause. Visibility change auto-pauses active play. Nitro input is released on pointerup, pointercancel and lostpointercapture, and keyboard Space release. Canvas uses fixed logical coordinates; verify responsive CSS scaling and pointer mapping on varied viewport ratios. On collision, finish() changes state to over inside the traffic loop; the loop then completes the current frame's HUD/draw work and only schedules another RAF if still running. Best-score comparison/message should be checked when a run ties the previous best. No explicit keyboard help text or canvas aria-label was identified in the inspected portion; confirm full accessibility presentation.

## Quality observations and QA priorities

Test three-lane steering bounds and swipe thresholds; button/keyboard lane changes; nitro hold/release on pointerup, pointercancel, lost capture and keyboard keyup; nitro drain/recharge and boost speed; car/truck spawn mix and movement; overtakes counted once and distance bonus; collision boundaries for cars and trucks; distance-based difficulty and spawn pressure; pause/resume without large time step; hidden-tab auto-pause; restart resets all run state; best distance persistence and tied-record messaging; canvas sizing and pointer mapping across portrait/landscape/DPR; dense-traffic performance and accessible control instructions. No browser/device QA performed.

## Provisional assessment

- **Complexity:** Intermediate endless driving game with three-lane state, procedural traffic, interpolated steering, collision detection, distance-based difficulty, nitro resource management, animation lifecycle and local records.
- **Core implementation:** The principal game rules, controls and progression described above are present in the inspected source.
- **Documentation:** Dedicated child README added in this batch.
- **Reliability / accessibility:** Not certified; runtime and physical-device QA remain pending.
- **Portfolio readiness:** A polished concept with touch swipe, dedicated mobile controls, keyboard support, nitro and local best distance. Collision feel, responsive canvas input mapping and sustained mobile performance need physical-device QA.

No numeric rank assigned. Complexity, implementation completeness, quality and portfolio readiness are separate dimensions.

## Audit boundary

Static source inspection only. No browser execution, syntax test, automated test, physical-device test, performance profiling or formal accessibility audit performed. No game source or mechanics changed.
