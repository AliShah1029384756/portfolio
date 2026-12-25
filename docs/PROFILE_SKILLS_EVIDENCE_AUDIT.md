# Profile & Skills Evidence Audit

> **Review date:** 25 December 2026  
> **Scope:** public GitHub profile README, portfolio CV, Skills page, Tools & Technologies page, and their links to the canonical professional profile, skills evidence index, technology stack index, and source-backed project records.  
> **Method:** compare public claims with current project records and documented implementation boundaries. A dependency declaration, student-owned project, or illustrative preview is not automatically personal implementation evidence.

## Executive result

The core professional positioning is supported: **full-stack software development, practical AI integration, healthcare/EdTech prototypes, computer-vision application integration, interactive frontend work, and CS teaching/mentorship**.

The audit found several public claims that needed correction and a larger evidence-mapping gap in the Tools page.

| Area | Result |
|---|---|
| Core positioning | Supported by multiple personal, collaborative and coursework records, with project boundaries |
| GitHub profile README | Removed MySQL, SQLite and Firebase from the personal stack summary; retained supported core technologies |
| CV | Removed unsupported RBAC/MySQL claims and clarified incomplete prototype authentication |
| Tools page | Removed MySQL, SQLite and Firebase from the personal tool inventory; clarified student-guided hardware context |
| Skills page | Broad capability categories align with evidence; hardware/mentorship boundary should remain visible |
| Tools page evidence coverage | 144 visible technology/tool/method/capability labels; 57 have direct normalized text matches in the three central evidence indexes, while 87 still need a named project association or an explicit learning/mentorship classification |

The 57/87 result is a **text-match triage**, not proof that all 87 labels are false. Some may be aliases, course tools, learning resources, or project evidence not yet indexed. Do not automatically delete them; map or reclassify them.

## 1. Core professional capability crosswalk

| Public capability | Canonical evidence | Safe wording / boundary |
|---|---|---|
| Full-stack web development | Fyp-Autismart, personal AutiSmart experiment, ClinicOS, SchoolIEP, EduConnect, REST API | Full-stack application development and prototypes; distinguish team role and incomplete integrations |
| Frontend engineering | Spanish Seekho, TACO DE PARIS Websites 01/02, Bi’that website, small apps, ALI — Beyond the Screen | Responsive frontend development; HTML/CSS/JavaScript and selected React/Next.js projects |
| Backend/API development | Node/Express routes, controllers and middleware in AutiSmart, ClinicOS, SchoolIEP, EduConnect and REST API | Node.js/Express API development; persistence, authentication and deployment differ by project |
| Database/data modelling | MongoDB/Mongoose models in AutiSmart, ClinicOS and SchoolIEP; browser localStorage in Spanish Seekho and static apps | MongoDB/Mongoose and browser-storage integration; do not imply every prototype has complete persistence |
| Authentication integration | JWT/bcrypt patterns in FYP, EduConnect, ClinicOS and SchoolIEP; Auth App signup/login + bcrypt tests | Authentication patterns in web prototypes; not production identity/security engineering or complete RBAC |
| AI agent orchestration | Personal AI Agent and Student Learning Agent: LangGraph ReAct, Groq model configuration, tools and prompts | AI agent orchestration and LLM/tool integration; runtime, hosting and code-execution security remain unverified |
| Computer-vision integration | VisionSpeak: Python, Streamlit, OpenCV, Ultralytics YOLO, local speech output | Computer-vision application integration (OpenCV/YOLO); do not claim validated accuracy or research-level model training |
| Interactive browser development | Arcade Lab: 28 child-game source audits and READMEs, Canvas 2D, DOM, game loops, input and algorithms | Browser game development, Canvas 2D, JavaScript game logic and algorithmic problem solving; one collection/repository |
| Interactive 3D frontend | ALI — Beyond the Screen: Next.js, React, TypeScript, Three.js, React Three Fiber and Drei | Interactive 3D web development; real-device/WebGL QA remains pending |
| Analytics / BI learning | Owner-confirmed PL-300 coursework, Power BI, Power Query, DAX and Microsoft Fabric learning | Power BI coursework / BI learning; no PL-300 certification claim |
| Shopify | NEXORA Admin readbacks: 15 sample products, two collections and five menu destinations; Horizon theme changes | Basic practical Shopify store setup and theme customization; fictional, unpublished trial store, not commercial operations |
| Teaching / mentorship | Owner-confirmed CS teaching and hostel responsibilities; student project guidance | CS education, practical lab guidance and mentorship; keep student authorship separate |

## 2. Ownership and evidence boundaries

- **Collaborative FYP:** Fyp-Autismart is a team project. The documented personal role is Full-Stack Development & AI Integration; do not claim sole authorship of the whole system.
- **Personal AutiSmart experiment:** separate repository and code lineage from the team FYP. Do not merge the two evidence sets.
- **Student-owned / mentored projects:** SmartAttend AI, CareBridge, BODY ATLAS, Facial Expression Recognition, WordWise, AI Smart IQ Analyzer, Student Result Calculator, VisionSpeak Student and the hand-gesture hardware projects remain student work. The user's teaching/guidance role is not equivalent to personal implementation ownership.
- **Hardware mentorship:** Hand Gesture Control Car / “NRF24L01 + ADXL345 Controller” is a student-guided STEM project. The known build context includes Arduino UNO, ADXL345, NRF24L01 wireless modules, L298N motor driver, motors, chassis and batteries. Do not present it as a personal product or as independent advanced embedded-systems expertise.
- **Friend/client/community work:** Hussain Abbas portfolio, TACO DE PARIS and Bi’that school website must retain recipient/context and ownership boundaries.
- **Third-party source:** Snake Game keeps its original credited authorship.

## 3. Public claims corrected in this pass

### GitHub profile README

- Removed MySQL, SQLite and Firebase from the visual technology-icon list and the personal data/storage summary.
- The current evidence associates MySQL with student-owned CareBridge, SQLite with student-built/mentored SmartAttend AI and BODY ATLAS, and Firebase only with declared AutiSmart dependencies whose active use is not confirmed.
- Kept MongoDB/Mongoose and browser localStorage, which have personal/team project evidence.

### CV

- Removed **RBAC** and **MySQL** from the general technical skills list.
- Replaced the ClinicOS “RBAC / multi-role access” claim with a source-accurate description: therapist profiles, sessions, treatment plans and progress workflows; backend login and ownership authorization remain incomplete.
- Described the team FYP in terms of registration/login workflows and role-aware admin features rather than implying fully validated role-based authorization.
- Replaced “end-to-end applications” with “full-stack applications and prototypes” to reflect documented integration and runtime gaps.
- Removed the unverified “400+” EduCore resource count; the archive records a source discrepancy between 387 unique destinations and a 400+ repository description.

### Tools & Technologies page

- Removed MySQL, SQLite and Firebase from the personal tool inventory pending independent user-owned implementation evidence.
- Clarified that Arduino, ADXL345 and nRF24L01 examples relate to student-built STEM projects the user guided, not sole authorship.
- Other unmapped tool labels remain a verification queue; they have not been silently treated as false or removed.

## 4. Claims requiring further evidence mapping

The Tools page contains 144 visible labels spanning technologies, developer tools, coursework software, learning resources, workflow methods and capabilities. A normalized direct-text comparison found 57 matches in the central evidence indexes and 87 without a direct match.

The following high-priority labels require explicit project/role mapping or a learning-only classification before being promoted as personal skills:

- **Data / AI:** Chart.js, jQuery, MongoDB Compass, MongoDB Atlas, Groq API (alias candidate for Groq SDK), MediaPipe, TensorFlow, Keras, scikit-learn, TensorBoard, Hadoop, NumPy, RStudio, Desmos, MATLAB, Excel.
- **Testing / engineering tools:** Postman, Draw.io, Lucidchart, JUnit 5, Jest, Vitest, Maven, JaCoCo, Jenkins CI, Apache POI, OpenCSV, RIP Mutation Testing, Selenium, PlantUML, Figma, JMeter.
- **Operating systems / infrastructure:** Linux, Ubuntu, VirtualBox, Bash/Shell, WSL, Kali Linux, VMware Workstation Pro, Docker (basic), AWS EC2, Prometheus, Grafana, Ceph, Sensu.
- **Networking / hardware:** Wireshark, Cisco Packet Tracer, Cisco tools, Proteus, ADXL345, nRF24L01. Arduino/ADXL345/nRF24L01 are already known to be student-mentorship context.
- **Developer environments / learning platforms:** VS Code, Anaconda, Code::Blocks, Electron, Pygame, Lex & Yacc, Dev-C++, Visual Studio, Jupyter Notebook, GNU Octave, EMU8086, NASM, Google Colab, GeeksforGeeks, Programiz, W3Schools, LeetCode (limited use), Replit, OnlineGDB.
- **Design / productivity / workflow:** Adobe Photoshop, Adobe Illustrator, Microsoft Office, Repository navigation, File inspection & editing, Code review, Commit workflows, Excel/CSV analysis, KPI & metrics, Dashboards, Data visualisation, Prompt engineering, AI orchestration, Code generation, Debugging, Independent cross-review, Research & synthesis, Project planning.

This queue is not a removal list. For each label, record one of: **Personal implementation**, **Team/coursework contribution**, **Student-mentorship exposure**, **Learning/familiarity only**, **Alias/duplicate**, or **Remove — no evidence**.

## 5. Skills page review

The Skills page presents broad capability groups rather than a long list of named technologies. They map to the evidence above:

- Web & App Development → personal/team web projects and static sites.
- Programming & Problem Solving → coursework, source-backed algorithms and Arcade Lab.
- AI & Computer Vision → AutiSmart and VisionSpeak with prototype/model limits.
- Data & Analytics → Power BI coursework and learning.
- Databases & Backend Systems → prototype APIs and data models; avoid production claims.
- Embedded & Hardware Projects → keep clearly framed as student-guided STEM work.
- Teaching & Technical Guidance → owner-confirmed CS teaching, lab guidance and student support.

No visual redesign of the Skills page was required in this evidence pass.

## 6. Remaining work

1. Map the 87 labels without direct central-index matches to named records, owner-confirmed learning, student mentorship, or removal.
2. Reconcile every CV project stack and project description against its canonical record, especially team contribution and prototype limitations.
3. Add missing confirmed project-to-technology associations to `TECHNOLOGY_STACK_INDEX.md`; do not add technologies based only on a dependency declaration.
4. Add only defensible capability statements to `SKILLS_EVIDENCE_INDEX.md`; do not assign proficiency levels without an explicit rubric.
5. Recheck LinkedIn separately when that public surface is in scope; no LinkedIn content was changed in this pass.

## 7. Verification log

| Date | Surface | Result |
|---|---|---|
| 2026-12-25 | GitHub profile README | Removed MySQL, SQLite and Firebase from personal stack summary |
| 2026-12-25 | Portfolio CV | Removed RBAC/MySQL, corrected ClinicOS and AutiSmart authentication wording, softened full-stack scope, removed unverified EduCore count |
| 2026-12-25 | Tools page | Removed MySQL, SQLite and Firebase; clarified student-guided hardware attribution |
| 2026-12-25 | Skills page | Broad capability groups cross-referenced; no page rewrite needed |


## Step 2 progress — Batch 1: Data, AI and numerical tools (25 December 2026)

**Batch scope:** 16 labels from the 87-item unmatched queue. Classification uses the current Master Profile v6.0, canonical project records and source-level boundaries. This is an evidence classification, not a proficiency rating.

| Tools-page label | Classification | Evidence / decision | Public-profile treatment |
|---|---|---|---|
| Chart.js | **Unverified — hold** | Master Profile v6.0 associates it with the Expense Tracker, but the current canonical Expense Tracker record and inspected app source document no chart or Chart.js integration. | Do not claim implementation or keep it as a verified stack item unless a separate source is identified. |
| jQuery | **Academic coursework** | Master Profile v6.0 records jQuery/AJAX in Web Programming coursework. No named personal project implementation is established. | Coursework exposure only; not a core practical skill claim. |
| MongoDB Compass | **Exposure / confirm** | Master Profile v6.0 lists practical tooling but explicitly marks usage depth as Confirm; no named project usage is mapped. | Keep out of verified skills until actual use is confirmed. |
| MongoDB Atlas | **Exposure / confirm** | Same v6.0 tooling note as Compass; usage depth is not recorded. | Keep out of verified skills until actual use is confirmed. |
| Groq API | **Project-based integration** | Personal AI Agent and Student Learning Agent records confirm Groq-hosted model configuration; the collaborative AutiSmart FYP also records AI-assisted quiz integration. | Retain as Groq API / LLM integration. Do not imply building the API or claim a separate Groq SDK without evidence. |
| MediaPipe | **Project/experiment mention — attribution unresolved** | Master Profile v6.0 mentions computer-vision experiments and an older AutiSmart record marked confirm. SmartAttend-AI is student-owned/mentored; current VisionSpeak source confirms OpenCV/YOLO, not MediaPipe. | Do not present as personal implementation until the exact project and personal contribution are verified. |
| TensorFlow | **Academic coursework** | Master Profile v6.0 records TensorFlow in Deep Learning for Perception and Generative AI practical assignments. | Coursework exposure; no advanced research or production model claim. |
| Keras | **Academic coursework** | Same deep-learning coursework evidence as TensorFlow. | Coursework exposure; no advanced research or production model claim. |
| scikit-learn | **Remove from verified list — no evidence located** | Not found in the current Master Profile v6.0 skill-use table or the retrieved canonical project evidence for this batch. | Do not claim until a specific course/project/source is supplied. |
| TensorBoard | **Remove from verified list — no evidence located** | Not found in the current Master Profile v6.0 skill-use table or the retrieved canonical project evidence for this batch. | Do not claim until a specific course/project/source is supplied. |
| Hadoop | **Remove from verified list — no evidence located** | Not found in the current Master Profile v6.0 skill-use table or the retrieved canonical project evidence for this batch. | Do not claim until a specific course/project/source is supplied. |
| NumPy | **Project-based — source association pending** | Master Profile v6.0 associates NumPy with Bus Schedule Optimizer and ML work, but the current Bus Schedule Optimizer canonical record does not yet name NumPy. | Keep as provisional coursework/project exposure; add to the verified technology index only after the project source association is confirmed. |
| RStudio | **Coursework environment; individual contribution unresolved** | Master Profile v6.0 associates R/RStudio with the Probability semester project. The canonical record identifies a group R/Shiny project but explicitly leaves the user's individual contribution unknown. | Coursework/group-project exposure only; do not imply sole authorship of the application. |
| Desmos | **Academic / tool exposure** | Master Profile v6.0 records mathematics and engineering coursework use. | Coursework exposure; not a core software engineering skill. |
| MATLAB | **Academic / tool exposure** | Master Profile v6.0 records mathematics, engineering and circuit-related coursework exposure. | Coursework exposure; not a core software engineering skill. |
| Excel | **General tool use / BI learning support** | Master Profile v6.0 records general tool use; broader BI coursework covers data cleaning, transformation, modelling and KPI/dashboard learning. | General productivity and introductory BI support; do not imply advanced Excel analytics without specific evidence. |

### Batch 1 outcome

- **16/16 labels classified.**
- **1** project-based integration retained (Groq API).
- **5** coursework/tool exposure classifications: jQuery, TensorFlow, Keras, Desmos and MATLAB.
- **3** exposure/attribution holds: MongoDB Compass, MongoDB Atlas and MediaPipe.
- **1** project association pending: NumPy.
- **4** labels withheld from verified personal skills pending evidence: Chart.js, scikit-learn, TensorBoard and Hadoop.
- Excel retained only as general tool use / BI learning support.

**Important correction:** the Chart.js association in the master profile conflicts with the current Expense Tracker source record, which documents no chart implementation or Chart.js dependency. The older association is not sufficient to claim current implementation.

### Next batch

Continue with **Testing & Engineering Tools** from the unmatched queue: Postman, Draw.io, Lucidchart, JUnit 5, Jest, Vitest, Maven, JaCoCo, Jenkins CI, Apache POI, OpenCSV, RIP Mutation Testing, Selenium, PlantUML, Figma and JMeter. Preserve existing source-backed records and distinguish coursework, learning and actual implementation.



## Step 2 progress — Batch 2: Testing & Engineering Tools (25 December 2026)

**Classification principle:** The owner's explicit confirmation of use is valid evidence and is recorded as **owner-confirmed**. Repository/course sources provide additional corroboration, not a prerequisite for accepting the owner's statement. Technology category and use context are recorded separately. Where the exact project or context is not known, say so without marking the tool unverified or implying non-use.

| Tools-page label | Classification | Evidence / decision | Public-profile treatment |
|---|---|---|---|
| Postman | **Owner-confirmed use** | The owner has confirmed using Postman. The exact project/course and depth are not separately specified in this record. | Record as practical API-testing tool use; do not infer advanced automation or load-testing expertise. |
| Draw.io | **Owner-confirmed use** | The owner has confirmed using Draw.io. The exact diagram/project context is not separately specified in this record. | Record as diagramming-tool familiarity/use; do not infer a particular deliverable. |
| Lucidchart | **Owner-confirmed use** | The owner has confirmed using Lucidchart. The exact diagram/project context is not separately specified in this record. | Record as diagramming-tool familiarity/use; do not infer a particular deliverable. |
| JUnit 5 | **Owner-confirmed use; coursework context** | The Master Professional Profile records Java/JUnit in university project/coursework technologies, and the owner has confirmed use. The exact version/test suite is not independently source-mapped here. | Record Java testing experience; avoid claiming advanced testing expertise. |
| Jest | **Owner-confirmed use** | The owner has confirmed using Jest. The exact project/course and test scope are not separately specified in this record. | Record as JavaScript testing-tool use; do not infer extensive test coverage. |
| Vitest | **Owner-confirmed use** | The owner has confirmed using Vitest. The exact project/course and test scope are not separately specified in this record. | Record as JavaScript testing-tool use; do not infer extensive test coverage. |
| Maven | **Owner-confirmed use** | The owner has confirmed using Maven. The exact Java project/build configuration is not separately specified in this record. | Record as Java build-tool familiarity/use; avoid implying advanced build engineering. |
| JaCoCo | **Owner-confirmed use** | The owner has confirmed using JaCoCo. The exact project and coverage workflow are not separately specified in this record. | Record as test-coverage tooling exposure; do not infer a particular coverage result. |
| Jenkins CI | **Owner-confirmed use** | The owner has confirmed using Jenkins CI. The exact pipeline/project and operational scope are not separately specified in this record. | Record CI-tool exposure/use; do not imply production CI/CD ownership. |
| Apache POI | **Owner-confirmed use** | The owner has confirmed using Apache POI. The exact Java/file-processing task is not separately specified in this record. | Record Java document/spreadsheet-processing library use; avoid inventing a project. |
| OpenCSV | **Owner-confirmed use** | The owner has confirmed using OpenCSV. The exact Java/CSV task is not separately specified in this record. | Record CSV-processing library use; avoid inventing a project. |
| RIP Mutation Testing | **Owner-confirmed use; Software Testing coursework context** | The owner has confirmed using RIP Mutation Testing. Software Testing is also recorded as BSCS coursework; the exact assignment and mutation-testing workflow are not separately mapped. | Record mutation-testing tool exposure/use; do not invent test results. |
| Selenium | **Owner-confirmed use** | The owner has confirmed using Selenium. The exact browser-automation project/course and scope are not separately specified in this record. | Record browser-automation tool use; do not infer production automation expertise. |
| PlantUML | **Owner-confirmed use** | The owner has confirmed using PlantUML. The exact diagram/project context is not separately specified in this record. | Record text-based diagramming tool use; do not infer a particular deliverable. |
| Figma | **Owner-confirmed use** | The owner has confirmed using Figma. The exact file, project and design workflow are not separately specified in this record. | Record design/prototyping tool use; do not infer advanced product-design proficiency. |
| JMeter | **Owner-confirmed use** | The owner has confirmed using JMeter. The exact performance-test scenario and scope are not separately specified in this record. | Record performance/load-testing tool exposure/use; do not claim measured production capacity. |

### Batch 2 outcome

- **16/16 labels recorded as owner-confirmed use.**
- This records the owner's statement as valid evidence; it does not imply that every tool has a source-mapped project, equal proficiency, or production-level experience.
- Context is retained where already known (Java/JUnit coursework and Software Testing coursework); otherwise it is explicitly left unspecified rather than downgraded or treated as non-use.
- Public wording should describe the relevant tool category and practical exposure without inventing projects, deliverables, metrics or depth.

### Method update for all remaining batches

For each technology, preserve these distinct fields. Owner-confirmed use is accepted as evidence; source mapping can enrich the record but is not required to recognize the owner's statement:
1. **Technology category/use:** what the technology is for (e.g. testing, diagramming, CI/CD, data processing).
2. **Learning/use context:** university course/lab, academic project, personal project, self-learning, internship, teaching or general tool use.
3. **Attribution:** personal implementation, team/coursework contribution, student-mentorship exposure or unknown.
4. **Evidence confidence:** owner-confirmed, source-confirmed, both, indirect context, or genuinely not established. Never use 'not found in repository' to negate owner-confirmed use.
5. **Public claim level:** implementation, coursework exposure, familiarity only, or exclude.

Do not force every label into a personal project. Do not ask the owner to recover all historical Classroom material. Use the available canonical records and existing owner-confirmed context; mark gaps honestly.
