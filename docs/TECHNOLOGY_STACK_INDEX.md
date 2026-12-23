# Technology Stack Index

> Cross-project lookup for verified languages, developer tools, frameworks, libraries, databases, APIs, runtimes, platforms, build/test tools and deployment services. This index is populated only from project-level evidence. It is not a list of everything the owner knows or has ever used.

## Verification rules

- Add an item only when its use in a named project is supported by repository files, manifests/lockfiles, source imports/usages, build/deployment configuration, runtime evidence, or a reliable owner-confirmed project record.
- Separate **product/runtime technologies** from **developer/workflow tools**.
- Separate direct dependencies from transitive dependencies; do not claim a package is actively used solely because it appears in a lockfile.
- Record version only when explicitly evidenced. Otherwise use **Not pinned / not verified**.
- Record role and evidence path for every project association.
- Distinguish **Confirmed**, **Likely — verify**, and **Unknown — verify**. Only Confirmed entries appear in the verified index tables.
- If a tool was merely available or mentioned but actual use is unknown, do not claim it was used.
- Keep secrets, private endpoints, tokens, credentials and private user data out of this index.
- Update this index whenever a detailed project record gains verified stack information.

## Search by technology

### Programming languages
| Technology | Project(s) | Role / evidence |
|---|---|---|
| HTML, CSS, JavaScript | Spanish Seekho; TACO DE PARIS Websites 01/02; Bi’that Boys School Website; EduConnect | Static web interfaces; project records under repositories/. |

### Frameworks and libraries
| Technology | Project(s) | Role / evidence |
|---|---|---|
| Streamlit (>=1.37,<2.0); OpenCV (>=4.9,<5.0); Ultralytics (>=8.3,<9.0); pyttsx3 (>=2.90,<3.0) | VisionSpeak | Direct requirements.txt ranges; Streamlit dashboard, webcam capture, CPU YOLO11n inference and local text-to-speech. Exact resolved versions not pinned. |
| Express ^4.21.2; Mongoose ^7.8.7; bcryptjs ^2.4.3; jsonwebtoken ^9.0.0; helmet ^8.1.0; express-rate-limit ^7.5.0; express-mongo-sanitize ^2.2.0; xss-clean ^0.1.4; hpp ^0.2.3; multer ^1.4.5-lts.2; nodemailer ^6.9.1 | EduConnect | Package declarations verified. Feature controllers use in-memory store, not Mongoose models; Nodemailer is not wired to actual email sending. |

### Developer and design tools
| Tool | Project(s) | Actual use / evidence |
|---|---|---|
| GitHub | Spanish Seekho; VisionSpeak; TACO DE PARIS Websites 01/02; Bi’that Boys School Website; EduConnect | Repository/source hosting; no specific IDE/editor has been verified. |

### Databases and storage
| Technology | Project(s) | Data role / evidence |
|---|---|---|
| localStorage | Spanish Seekho; TACO DE PARIS Website 01/02 | Browser-local learner preferences/progress and cart state. |

### APIs and external services
| Service | Project(s) | Integration purpose / evidence |
|---|---|---|
| MongoDB / Mongoose | EduConnect; ClinicOS; SchoolIEP | EduConnect: connection attempted but feature controllers use in-memory store. ClinicOS: three Mongoose models. SchoolIEP: five Mongoose models and five domain route groups; frontend not integrated. |

### Runtimes, platforms and deployment
| Technology | Project(s) | Runtime / deployment role / evidence |
|---|---|---|
| WhatsApp link handoff | TACO DE PARIS Websites 01/02 | Prepares order handoff to restaurant; not an order-processing backend. |
| Word Explorer external lookup/translation | Spanish Seekho | External definitions/translation lookups; provider identity Unknown — verify. |

### Build, test and CI/CD
| Technology | Project(s) | Role / evidence |
|---|---|---|
| Python 3.11 (64-bit); Windows 10; GitHub Pages | VisionSpeak; Spanish Seekho; TACO DE PARIS Websites 01/02; Bi’that Boys School Website; EduConnect | VisionSpeak original runtime is a local Windows Streamlit app; its Pages preview is illustrative only. Remaining listed projects use static Pages deployment or preview. |

## Project-to-stack matrix

| Canonical project | Languages | Frameworks / libraries | Developer tools | Database / APIs | Platform / deployment | Verification |
|---|---|---|---|---|---|---|
| Spanish Seekho | HTML, CSS, JavaScript | No framework confirmed | IDE unknown; GitHub | localStorage; external Word Explorer provider unknown | GitHub Pages | README/source-backed; deeper API/version verification pending |
| VisionSpeak | Python | Streamlit >=1.37,<2.0; OpenCV >=4.9,<5.0; Ultralytics >=8.3,<9.0; pyttsx3 >=2.90,<3.0 | IDE unknown; Windows batch scripts; pip; venv | Downloaded YOLO11n weights; no app database identified | Windows 10 local runtime; GitHub Pages illustrative preview only | Source inspected; runtime/hardware/model QA pending |
| TACO DE PARIS — Website 01 | HTML, CSS, JavaScript | Vanilla JS | IDE unknown; GitHub | localStorage; WhatsApp handoff | GitHub Pages; GitHub Actions checks | Repository record; workflow versions pending |
| TACO DE PARIS — Website 02 | HTML, CSS, JavaScript | Vanilla JS | IDE unknown; GitHub | localStorage; WhatsApp handoff | GitHub Pages | Repository record; device QA pending |
| Bi’that Boys Higher Secondary School Website | HTML, CSS, JavaScript | No framework confirmed | IDE unknown; GitHub | Static JSON data files; no backend/database documented | GitHub Pages; GitHub Actions | Repository record; deployment workflow versions pending |
| EduConnect | HTML, CSS, JavaScript; Node.js | Express 4; Mongoose connection attempt; bcryptjs/JWT; Helmet, rate-limit, sanitization middleware; Multer | IDE unknown; GitHub; nodemon | In-memory feature store; Nodemailer declared but email not implemented | GitHub Pages sample-data preview only; backend deployment unverified | Source inspected; runtime/security QA pending |
| ClinicOS | JavaScript / JSX; HTML; CSS; Node.js | React 18; React Router 6; Vite 5; Express 4; Mongoose 8; jsonwebtoken | IDE unknown; GitHub; nodemon | MongoDB models for sessions, therapist profiles, treatment plans; JWT middleware | GitHub Pages sample-data preview only; backend deployment unverified | Source inspected; no runtime/build/test QA |
| SchoolIEP | JavaScript / JSX; HTML; CSS; Node.js | React 18; React Router 6; Vite 5; Express 4; Mongoose 8; jsonwebtoken | IDE unknown; GitHub; nodemon | MongoDB models for Student, Parent, IEP, Goal, ProgressReport; JWT verification only | GitHub Pages sample-data demo; backend deployment unverified | Source inspected; no runtime/build/test QA; frontend disconnected |

## Coverage and change log

| Date | Project(s) reviewed | Change | Evidence |
|---|---|---|---|
| 2026-12-23 | Documentation system | Established stack taxonomy and evidence rules. | PROJECT_DOCUMENTATION_TEMPLATE.md; PROJECT_KNOWLEDGE_BASE.md |
| 2026-12-23 | Spanish Seekho | Confirmed static HTML/CSS/vanilla JS, localStorage, Web App Manifest, Service Worker API, browser SpeechSynthesis, GitHub Pages; external Word Explorer provider remains unknown. | Recursive source tree; index.html; app.js; manifest.webmanifest; sw.js; README.md |
| 2026-12-23 | Spanish Seekho, VisionSpeak, TACO DE PARIS Websites 01/02, Bi’that Boys School Website, EduConnect | Updated source-backed package versions and corrected MongoDB persistence/email integration claims; runtime/security validation still pending. | docs/repositories/*.md; repository READMEs and source-tree evidence |
| 2026-12-23 | ClinicOS | Added verified React/Vite/Express/Mongoose/JWT stack; distinguished backend models/routes from demo-only frontend and recorded missing auth route. | ClinicOS backend/frontend package manifests, route/model files and AuthContext/components |
| 2026-12-23 | SchoolIEP | Added verified React/Vite/Express/Mongoose/JWT stack; recorded 32 protected routes, five models, missing token issuer/RBAC and disconnected static frontend. | SchoolIEP backend/frontend package manifests, route/model files, auth middleware and React screens |
| 2026-12-23 | VisionSpeak | Verified exact direct dependency ranges, Windows batch setup, CPU YOLO11n flow, speech worker and illustrative-only Pages preview. | VisionSpeak requirements.txt, app.py, detector.py, voice.py, setup/run scripts and README |

| AutiSmart-Self-Test- | JavaScript / JSX; Python | React 19; Vite 7; Express 5; Mongoose 9; Socket.IO; Groq SDK; PyTorch; torchvision; Flask | GitHub; Kaggle notebook | MongoDB; Firebase dependencies declared; child/assessment/chat models | Flask ViT-B/16 experiment; model weights absent from Git tree; deployment unverified | Source inspected; no runtime/model/security QA |

| Fyp-Autismart | JavaScript / JSX | React 19; Vite 7; Express 5; Mongoose 9; JWT; Groq SDK; Firebase; Nodemailer; Twilio; PDFKit | GitHub; ESLint; nodemon | MongoDB; User, Child, Assessment, AssessmentResult, Activity, ChildQuiz | Vercel SPA rewrite; original backend deployment unverified | Source inspected; no build/lint/runtime/security QA |


## Arcade Lab — Child-game technology evidence (23 Dec 2026)

These are child-level associations, not a claim that every Arcade Lab game uses the same stack. Each association is grounded in the corresponding standalone source audit.

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Rapid Roll | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, localStorage, ResizeObserver | Procedural endless track game; local best score only; no backend. |
| Neon Rail Rush | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, localStorage, ResizeObserver, Web Share API, Clipboard API, Vibration API, Fullscreen API | Three-lane runner with local progression/challenges; optional browser capabilities are feature-dependent; no backend/account. |
| Air Hockey | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, ResizeObserver | CPU/local multiplayer tabletop game; no persistence/backend found. |
| Car Parking Challenge | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, ResizeObserver | Five-course precision-parking game; no backend/persistence found. |
| Bubble Blast | HTML, CSS, JavaScript, Canvas 2D, Web Audio API, localStorage | Adapted MIT-licensed game; preserve upstream attribution and license. |

**Evidence limitation:** The table records APIs used in these inspected pages, not verified browser compatibility, runtime test results or universal Arcade Lab architecture. See each child audit for specific QA boundaries.


## Arcade Lab — Child-game technology evidence, batch 02 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Brick Breaker | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, localStorage | Paddle/ball game with multi-ball and timed power-ups; local best only; no backend. |
| Space Invaders | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, ResizeObserver, Pointer Events, Web Audio API, localStorage | Wave shooter with enemy projectiles, shields and timed power-ups; local best only; no backend. |
| Neon Snake | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, Web Audio API, localStorage | 24×24 grid simulation with fixed-step movement and local best; no backend. |

All three are separate standalone implementations. These associations do not imply automated test coverage or verified browser compatibility; see their individual source audits.


## Arcade Lab — Child-game technology evidence, batch 03 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Connect Four | HTML, CSS, vanilla JavaScript, DOM button grid, Web Audio API | 7×6 board strategy game with local/CPU modes, minimax and alpha-beta pruning; in-memory board/history; no backend or persistent storage found. |
| Ping Pong | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, pointer capture, Web Audio API, ResizeObserver | CPU/local first-to-five table-tennis game; responsive canvas and visibility pause; no backend or persistent score storage found. |
| Tic Tac Toe | HTML, CSS, vanilla JavaScript, DOM button grid, Web Audio API | 3×3 local/CPU strategy game with heuristic and minimax CPU modes, session-only scoreboard, keyboard controls and reduced-motion CSS; no backend or persistent storage found. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 04 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Penalty Shootout | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, pointer capture, Web Audio API | CPU/local penalty shootout with charge meter, keeper control, regulation and sudden death; in-memory match state; no backend/persistent scores found. |
| Sumo Showdown | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, keyboard events, Pointer Events, Web Audio API | CPU/local best-of-three ring physics duel with touch pads and visibility pause; no backend/persistent match state found. |
| Sling Puck | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, mouse/touch events, ResizeObserver, Web Audio API | Local/CPU elastic-launch puck game with collision handling and responsive canvas; no backend/persistent scores found. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 05 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| 2048 | HTML, CSS, vanilla JavaScript, DOM grid, Pointer Events, localStorage, Web Audio API | 4×4 number-merging puzzle with keyboard/swipe input, undo and locally persisted best score; no backend identified. |
| Bounce Quest | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, keyboard events, localStorage, Web Audio API | Three-level platform game with touch controls, gravity/platform collision, hazard respawn and local best-time persistence; visibility pause implemented. |
| Fruit Frenzy | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, ResizeObserver, localStorage, Web Audio API, optional Vibration API | Four-mode swipe arcade game with combo scoring, bombs, special fruit and per-mode local best scores; no backend identified. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 06 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Bubble Blast | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, localStorage, Web Audio API, Clipboard API | Staggered-grid bubble shooter with connected-group/floater logic, three powers and local best score; adapted source attribution/license retained. |
| Minesweeper | HTML, CSS, vanilla JavaScript, DOM/CSS Grid, Set, iterative flood-fill stack, setInterval | Three-difficulty minefield with first-click safety, reveal/flag modes and elapsed timer; no persistence/backend identified. |
| Neon Maze | HTML, CSS, vanilla JavaScript, Canvas 2D, DFS maze generation, BFS traversal, requestAnimationFrame, keyboard/pointer input, localStorage, Web Audio API | Five-stage procedural maze with collectibles, timed levels, pause and locally stored best full-run time. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 07 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Memory Match | HTML, CSS, vanilla JavaScript, DOM buttons, CSS Grid/transforms, setInterval, setTimeout, Web Audio API, ARIA live region | Three-difficulty card-pair puzzle with native keyboard-operable cards and elapsed timer; no persistence/backend identified. |
| Pixel Jumper | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, pointer capture, keyboard events, localStorage, Web Audio API, visibilitychange | Endless vertical platformer with procedural platform generation, camera scrolling, double jump, touch controls and local best height. |
| Reflex Race | HTML, CSS, vanilla JavaScript, native buttons, Pointer Events, keyboard events, performance.now(), setTimeout, Web Audio API, visibilitychange | Reaction-time duel with CPU/local multiplayer, false starts, first-to-three scoring and explicit timer cleanup; no persistence/backend identified. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 08 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Sky Hopper | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, keyboard events, localStorage, Web Audio API, devicePixelRatio scaling, visibilitychange | One-touch flight game with physics, obstacle collision, score-based difficulty, medals and local best score. |
| Sliding Puzzle | HTML, CSS, vanilla JavaScript, DOM buttons, CSS Grid, setInterval, setTimeout, localStorage, touch events, keyboard events, visibilitychange | 3×3/4×4/5×5 sliding-number puzzle with solvable shuffle, undo, Manhattan-heuristic hint, timer and per-size records. |
| Space Impact | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, Pointer Events, pointer capture, keyboard events, localStorage, Web Audio API, visibilitychange | Multi-entity space shooter with enemy waves, projectiles, touch D-pad/direct drag, held fire, shields and local best score. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.


## Arcade Lab — Child-game technology evidence, batch 09 (23 Dec 2026)

| Child game | Confirmed technologies / APIs | Role and boundary |
|---|---|---|
| Sudoku | HTML, CSS, vanilla JavaScript, DOM buttons, CSS Grid, recursive backtracking, Set-based pencil notes, setInterval, visibilitychange, ARIA grid/cell labels | Generated unique-solution 9×9 puzzle with three clue-removal levels, hints, mistake limit, pause and timer. No persistence/backend identified. |
| Traffic Racer | HTML, CSS, vanilla JavaScript, Canvas 2D, requestAnimationFrame, performance.now(), Pointer Events, keyboard events, localStorage, Web Audio API, visibilitychange | Three-lane endless driving with procedural traffic, lane steering, collision, distance scaling, rechargeable nitro and local best distance. |
| Word Quest | HTML, CSS, vanilla JavaScript, DOM grid/buttons, dictionary Sets, duplicate-aware feedback, keyboard events, localStorage, Date.now(), Web Share API, Clipboard API, aria-live | Six-attempt five-letter guessing puzzle with daily/practice modes, streak and share/copy result. |

These are source-level technology associations only. They do not establish browser compatibility, runtime performance, automated test coverage or physical-device behavior. Refer to the individual source audits for limitations and QA priorities.

**Documentation milestone:** all 28 Arcade Lab game folders now have both a dedicated README and an individual central source audit. Browser/device QA remains pending.
