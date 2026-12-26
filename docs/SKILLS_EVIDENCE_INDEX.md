# Evidence-Based Skills Index

> **Purpose:** Translate verified project work into defensible skills for the professional profile, CV, interviews and portfolio. This is an evidence index, not a claim of expert-level proficiency.
>
> **Review date:** 25 December 2026  
> **Primary evidence:** Arcade Lab parent audit, 28 child-game source audits, game READMEs, and `TECHNOLOGY_STACK_INDEX.md`.

## Arcade Lab — skills demonstrated

Arcade Lab is one personal browser-game collection containing 28 standalone games. The skills below are evidenced across the collection; they should not be interpreted as being implemented identically in every game.

| Skill area | Evidence-backed capability | Representative evidence | Safe profile wording |
|---|---|---|---|
| Browser game development | Building standalone, playable browser games with HTML, CSS and vanilla JavaScript | 28 child-game source audits and dedicated READMEs | Browser-based game development |
| Interactive UI engineering | DOM-based boards, buttons, game states, menus, score displays and responsive layouts | Connect Four, Tic Tac Toe, Memory Match, Sudoku, Sliding Puzzle | Interactive UI development |
| Canvas rendering | Drawing and updating real-time game scenes with Canvas 2D | Air Hockey, Ping Pong, Space Impact, Traffic Racer, Pixel Jumper | HTML5 Canvas 2D |
| Animation and game loops | Frame-driven updates using `requestAnimationFrame`, timing and visibility-aware pause behavior | Canvas-based action and sports games | Browser animation and game-loop implementation |
| Input handling | Combining keyboard, pointer, touch, swipe, pointer capture and responsive controls | Air Hockey, Neon Rail Rush, Fruit Frenzy, Pixel Jumper | Keyboard and touch interaction handling |
| Game logic and state | Implementing scoring, rules, win/loss states, difficulty, restart, pause and local multiplayer/CPU modes | Across the 28-game collection | Interactive state and rules implementation |
| Algorithms and problem solving | Implementing minimax/alpha-beta, heuristic decisions, BFS, DFS, recursive backtracking, flood fill and Manhattan-distance hints | Connect Four, Tic Tac Toe, Neon Maze, Sudoku, Minesweeper, Sliding Puzzle | Algorithmic problem solving through interactive applications |
| Physics and collision logic | Implementing movement, gravity, collision response and simple physics-based interactions | Sumo Showdown, Sling Puck, Bounce Quest, Car Parking Challenge | Game physics and collision logic |
| Browser storage | Persisting local best scores, settings, streaks or records with localStorage where implemented | 2048, Neon Snake, Traffic Racer, Word Quest and others | Browser-local data persistence |
| Web platform APIs | Using browser APIs such as Web Audio, ResizeObserver, Web Share, Clipboard, Vibration and Fullscreen where supported | Per-game technology records in the stack index | Browser API integration |
| Accessibility-aware interaction | Native buttons, keyboard-operable controls, focus/state communication and ARIA live/grid semantics in selected games | Memory Match, Tic Tac Toe, Word Quest, Sudoku | Accessibility-aware UI implementation (selected projects) |
| Responsive interaction design | Adapting game input and canvas/layout behavior for small screens and touch devices | Multiple games; source-level evidence only | Mobile-oriented interaction design |

## Productivity software — tools, not standalone skills

The owner's separately confirmed productivity applications are maintained in the Master Professional Profile and public Tools page: Microsoft Word, Excel, PowerPoint, Outlook, Access, OneNote, Visio and Teams. Microsoft Publisher is excluded because it has not been used. These application names belong in the software/tool inventory; do not duplicate them as skill labels or infer equal proficiency across the suite. Add distinct capabilities (for example, spreadsheet analysis or presentation authoring) only where the work itself supports them.

## Cross-project technologies to index

The Arcade Lab collection provides additional verified evidence for:

- HTML5, CSS3 and vanilla JavaScript.
- Canvas 2D and DOM-based rendering patterns.
- `requestAnimationFrame`, browser timers and visibility events.
- Pointer Events, pointer capture, keyboard and touch/swipe input.
- Web Audio API and localStorage.
- Selected browser APIs: ResizeObserver, Web Share, Clipboard, Vibration and Fullscreen.
- Algorithmic techniques: minimax with alpha-beta pruning, BFS, DFS, recursive backtracking, flood fill and Manhattan heuristic.

See [Technology Stack Index](TECHNOLOGY_STACK_INDEX.md) for the game-by-game associations and implementation boundaries.

## Important evidence boundaries

1. The 28 games are 28 child deliverables inside **one Arcade Lab repository**, not 28 separate GitHub repositories.
2. Source audits establish implementation evidence; they do not independently prove mastery, professional-level proficiency, browser compatibility or formal test coverage.
3. The user has confirmed that the games run. This is collection-level user confirmation, not a formal per-game test report.
4. Browser/device, accessibility, performance and edge-case QA must be described separately where not explicitly tested.
5. Some APIs are used only by selected games. Never imply every game uses Canvas, localStorage, Web Audio or the same input model.
6. Bubble Blast is an adaptation of MIT-licensed upstream work. Preserve attribution and do not present its upstream gameplay implementation as wholly original.
7. Do not assign skill levels such as Beginner/Intermediate/Advanced without a separate, explicit assessment rubric and evidence.

## Profile integration guidance

When updating the public GitHub profile, CV or portfolio:

- Add **Browser Game Development**, **Interactive UI Development**, **HTML5 Canvas**, **JavaScript Game Logic**, **Algorithmic Problem Solving**, **Responsive Touch/Keyboard Interaction**, and **Browser API Integration** only where relevant to the target role.
- Keep the main professional identity centered on full-stack software engineering and AI integration; Arcade Lab is supporting evidence of frontend, interaction, algorithmic and product-building breadth.
- Prefer one concise Arcade Lab project entry with a link to the collection and its audit/documentation, rather than listing all 28 games as separate portfolio projects.
- Do not add game-specific APIs or algorithms to the public skill list unless the corresponding source evidence remains available.

## Change log

| Date | Change |
|---|---|
| 2026-12-24 | Added Arcade Lab-derived skills from the completed 28/28 child-game source audits and parent audit; separated source evidence from proficiency and runtime QA claims. |
| 2026-12-25 | Clarified that SQLite evidence in SmartAttend AI and BODY ATLAS belongs to student-built/mentored work; removed it from personal implementation wording pending contribution evidence. |


## Cross-project skills evidence — AI agents and interactive 3D (24 December 2026)

The following capabilities are supported by the source-backed records for Personal AI Agent, Student Learning Agent and ALI — Beyond the Screen. They are evidence of implementation exposure, not a formal proficiency rating.

| Skill area | Evidence-backed capability | Representative source | Safe profile wording |
|---|---|---|---|
| AI agent orchestration | Constructing LangGraph ReAct agents and connecting model/tool cycles | `personal-ai-agent/agent/graph.py`; `student-learning-agent/agent/graph.py` | AI agent orchestration with LangGraph |
| LLM integration | Configuring Groq chat models through environment-based credentials and model settings | Both agents' `agent/graph.py` | LLM integration (Groq) |
| Tool integration | Defining callable tools for web search, Wikipedia, calculations, time lookup and Python snippets | Both agents' `agent/tools.py` | Tool-using AI application development |
| Prompt design | Maintaining role- and audience-specific system prompts | Both agents' `agent/prompts.py` | System prompt design for AI assistants |
| Python AI applications | Structuring CLI agent applications with modules, configuration and dependency manifests | Personal AI Agent; Student Learning Agent | Python application development for AI workflows |
| AI web interfaces | Building a Gradio Blocks chat interface with message history, per-thread IDs and clear controls | Student Learning Agent `app.py` | Gradio-based AI interface development |
| Interactive 3D frontend | Building a client-only 3D scene using Three.js, React Three Fiber and Drei | ALI — Beyond the Screen `DigitalScene.tsx` | Interactive 3D web development |
| Modern frontend engineering | Using Next.js App Router, React and TypeScript for a semantic single-page profile | ALI — Beyond the Screen `src/app/page.tsx` | React / Next.js / TypeScript development |
| Progressive enhancement | Lazy client-side scene loading, DOM/CSS fallback, responsive camera and reduced-motion handling | ALI — Beyond the Screen architecture and scene components | Performance-aware interactive UI design |
| Accessibility-aware interaction | Semantic DOM activation path and reduced-motion preference support for the 3D scene | ALI — Beyond the Screen `SceneLoader.tsx`, `DigitalScene.tsx` | Accessibility-aware interaction implementation |

### Important limits

- Both Python agents contain restricted-builtins code-execution helpers, but no adversarial sandbox/security validation has been performed. Do not advertise secure arbitrary-code execution or sandbox engineering from this evidence.
- Agent runtime, live Groq calls, Gradio hosting and current dependency/model compatibility remain unverified.
- The 3D profile's mobile, accessibility, WebGL and production performance claims still require real-device QA; source provisions are not formal conformance results.
- Student Result Calculator is student-owned external work and is excluded from personal skill evidence until the owner's exact contribution is verified.
- The older `syed-muhammad-ali-naqvi` 3D portfolio is separate from ALI — Beyond the Screen; do not merge their implementation evidence.

## Change log — 24 December 2026

- Added cross-project skills evidence for LangGraph ReAct agents, Groq integration, tool calling, prompt design, Python agent applications, Gradio UI, Next.js/React/TypeScript, Three.js/R3F, progressive enhancement and accessibility-aware interaction.
- Kept external student-owned work and unverified sandbox/security claims out of personal skill claims.


## Full-stack, AI, computer vision and product engineering evidence (24 December 2026)

This section focuses on the owner's own repositories and collaborative/team work. Student-owned and friend-owned deliverables remain excluded from personal skill claims unless the owner's exact contribution is independently verified.

| Skill area | Evidence-backed capability | Representative evidence | Safe profile wording |
|---|---|---|---|
| Full-stack application development | Building or contributing to React/Vite frontends and Node/Express backends with REST routes and data models | AutiSmart team FYP, personal AutiSmart experiment, ClinicOS, SchoolIEP, EduConnect | Full-stack web application development |
| Backend/API engineering | Express route/controller/middleware structure, REST endpoints, request handling and integration patterns | AutiSmart, ClinicOS, SchoolIEP, EduConnect, REST API | Node.js and Express API development |
| Database integration | MongoDB/Mongoose models in personal/team prototypes and browser-local storage in static apps; SQLite is evidenced only in student-built/mentored project records in the current archive | AutiSmart, ClinicOS, SchoolIEP and Spanish Seekho; SmartAttend AI and BODY ATLAS (student-owned/mentored) | MongoDB/Mongoose and browser-storage integration (project-dependent) |
| Authentication integration | JWT-based authentication flows and bcrypt password hashing appear in several project codebases | AutiSmart, ClinicOS, SchoolIEP, EduConnect, Auth App | Authentication integration in web prototypes |
| Real-time application features | Socket.IO-based real-time messaging/events and PeerJS-related P2P architecture | AutiSmart, P2P Communication System, Computer Networks chess | Real-time web communication integration |
| AI/LLM integration | Connecting Groq-hosted chat models to LangGraph agents and custom tools | Personal AI Agent, Student Learning Agent, AutiSmart | AI/LLM integration and tool orchestration |
| Computer vision integration | Webcam/image processing and YOLO inference workflow with OpenCV and Streamlit | VisionSpeak | Computer vision application integration (YOLO/OpenCV) |
| Python web applications | Flask APIs and Streamlit interfaces for local AI/learning utilities | VisionSpeak, AutiSmart inference service, personal experiments | Python application development (Flask/Streamlit) |
| Frontend product engineering | Static and component-based web interfaces, localization, responsive layout, browser storage and client-side APIs | Spanish Seekho, TACO DE PARIS, Bi’that website, small frontend apps, ALI — Beyond the Screen | Responsive frontend development |
| Interactive 3D web development | Client-side 3D scene composition, pointer interaction, progressive loading and fallback | ALI — Beyond the Screen | Interactive 3D web development (Three.js / React Three Fiber) |
| Software problem solving | Algorithms and game logic across 28 browser games; source evidence is separately indexed | Arcade Lab | Algorithmic problem solving and interactive application logic |

### Evidence and attribution limits

- The FYP is collaborative. Use the documented role **Full-Stack Development & AI Integration** without claiming sole ownership of the whole platform or every model/backend feature.
- The personal AutiSmart experiment and final team FYP are related but separate repositories; do not merge their feature or contribution claims.
- Some documented backends are prototypes with missing frontend integration, persistence or authorization. “Full-stack development” is supported as implementation exposure, not a blanket claim that each app is production-ready.
- Student-owned projects (SmartAttend AI, CareBridge, BODY ATLAS, Facial Expression, WordWise, AI Smart IQ Analyzer, Student Result Calculator) and friend-owned websites are not used as personal skill evidence without verified contribution boundaries.
- Do not claim clinical diagnosis, production healthcare deployment, secure sandbox execution, formal accessibility compliance or measured model accuracy without separate evidence.

## E-commerce platform setup — NEXORA (25 December 2026)

| Skill area | Evidence-backed capability | Representative evidence | Safe profile wording |
|---|---|---|---|
| Shopify store setup | Configuring a trial storefront, sample product catalogue, variants, collections and main navigation | NEXORA Shopify Admin readbacks: 15 active sample products, Desk/Travel collections with eight products each, five-item main menu | Shopify store setup (basic practical experience) |
| Storefront theme customization | Customizing a Horizon theme homepage and responsive presentation; documenting design decisions | NEXORA theme readback, saved pending theme changes and DESIGN.md contract | Shopify theme customization (basic practical exposure) |
| E-commerce catalogue organization | Structuring sample products into collections and linking collection destinations through navigation | NEXORA product/collection/menu readbacks | Product catalogue and collection setup |

**Limits:** NEXORA is a fictional, unpublished trial-store learning project. No sales, payment, shipping, tax, fulfilment, customer operations or advanced Shopify development are claimed. Real-device visual QA and user-operated product/menu exercises remain pending.

## Change log — 25 December 2026

- Clarified the boundary between owner-confirmed Microsoft productivity applications (Tools inventory) and evidence-backed capabilities (Skills index); Publisher remains excluded.


## Computer Science teaching and student project mentorship — owner-confirmed (26 December 2026)

The owner confirms teaching Computer Science to both First Year (Class XI) and Second Year (Class XII) college students, including a newly introduced/revised course. The owner reports revising and teaching the complete college Computer Science book/syllabus, explaining topics, revising content with students and guiding practice.

### Curriculum topic coverage reference — PECTAA/Punjab Board 2026–27

**Class XI — Computer Science & Entrepreneurship**
- Introduction to Software Development
- Python Programming
- Algorithms and Problem Solving
- Computational Structures
- Data Analytics
- Emerging Technologies
- Legal and Ethical Aspects of Computing Systems
- Online Research and Digital Literacy
- Entrepreneurship in the Digital Age

**Class XII — Computer Science & Entrepreneurship**
- Computer Networks
- Computational Thinking and Algorithms
- Object-Oriented Programming using Python
- Development of Graphical User Interfaces
- Code Testing and Debugging
- Data and Analytics
- Hypothesis Testing
- Applications of Computer Science
- Cybersecurity and Safe Digital Collaboration

The unit lists are curriculum references for documenting teaching breadth. The 2026–27 PECTAA Smart Syllabus/ALP notices specify selected examination exclusions; do not imply excluded topics were assessed in board preparation. Official curriculum reference: [PECTAA Curriculum & Compliance](https://pectaa.edu.pk/curriculum-compliance/); Class XI notification reference: [PECTAA Grade 11 Smart Syllabus notification](https://cti.ac.pk/files/pectaa-smart-syllabus-grade-11-2026-2027.pdf).

### Student GitHub projects — mentorship, not personal authorship

Eight named student GitHub project examples are recorded in the portfolio's Student Projects & Mentorship collection:
1. SmartAttend AI
2. Facial Expression Recognition
3. VisionSpeak — Student Project
4. CareBridge / AI Online Doctor
5. BODY ATLAS
6. WordWise
7. AI Smart IQ Analyzer
8. Student Result Calculator

The user's role is teaching, guidance and mentorship. Keep each student's authorship, repository ownership and actual contribution distinct. Do not count these as the user's personal software products or use their stacks as personal implementation evidence without separate contribution proof.

### Evidence-backed teaching capabilities

- Computer Science instruction for Class XI and Class XII.
- Syllabus coverage, topic explanation and structured revision.
- Guided student practice and academic support.
- Student project supervision, technical guidance and GitHub project mentorship.
- Explaining programming, software and computing concepts to learners.

No student counts, pass rates, grades, learning gains or other impact metrics are claimed.


## Expanded student project mentorship capabilities — owner-confirmed (26 December 2026)

In addition to teaching Class XI/XII Computer Science and guiding eight student GitHub projects, the owner confirms providing project-direction mentorship that included:
- **Problem identification and framing:** helping students recognize problems, define what needs solving and connect a project idea to a practical use case.
- **AI literacy and assisted development:** explaining how students can use AI tools as learning, ideation, coding and problem-solving support, with the student retaining understanding and responsibility for their work.
- **AI orchestration concepts:** introducing the idea of coordinating AI models/tools and multi-step tasks into a purposeful workflow.
- **Workflow automation concepts:** explaining how repetitive or multi-step processes can be structured and automated.
- **Project application guidance:** discussing where these concepts may fit into student projects and helping students reason about possible implementation approaches.

**Attribution boundary:** These are owner-confirmed teaching/mentorship activities and conceptual guidance. They do not establish that every student project contains AI orchestration or automation, nor that the owner personally implemented each student's AI features. Keep these skills under teaching, technical mentorship, AI literacy and workflow-concept guidance unless separate implementation evidence exists.
