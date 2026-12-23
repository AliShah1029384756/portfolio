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
| Streamlit; OpenCV; Ultralytics; pyttsx3 | VisionSpeak | Desktop UI, computer vision, YOLO11n inference integration and text-to-speech. Exact versions not verified. |
| Express.js; Mongoose; bcrypt; Helmet/rate-limit/sanitization utilities; Nodemailer; Multer | EduConnect | Backend framework, ODM, authentication/security, email and upload utilities. Exact package names/configuration and versions require source-level confirmation. |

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
| MongoDB | EduConnect | Application persistence; exact schema and deployment status require verification. |

### Runtimes, platforms and deployment
| Technology | Project(s) | Runtime / deployment role / evidence |
|---|---|---|
| WhatsApp link handoff | TACO DE PARIS Websites 01/02 | Prepares order handoff to restaurant; not an order-processing backend. |
| Word Explorer external lookup/translation | Spanish Seekho | External definitions/translation lookups; provider identity Unknown — verify. |

### Build, test and CI/CD
| Technology | Project(s) | Role / evidence |
|---|---|---|
| Python 3.11 (64-bit); Windows 10; GitHub Pages | VisionSpeak; Spanish Seekho; TACO DE PARIS Websites 01/02; Bi’that Boys School Website; EduConnect | VisionSpeak is a Windows desktop app with a separate illustrative Pages preview; remaining listed projects use static Pages deployment or preview. |

## Project-to-stack matrix

| Canonical project | Languages | Frameworks / libraries | Developer tools | Database / APIs | Platform / deployment | Verification |
|---|---|---|---|---|---|---|
| Spanish Seekho | HTML, CSS, JavaScript | No framework confirmed | IDE unknown; GitHub | localStorage; external Word Explorer provider unknown | GitHub Pages | README/source-backed; deeper API/version verification pending |
| VisionSpeak | Python | Streamlit, OpenCV, Ultralytics, pyttsx3 | IDE unknown; batch setup scripts | Local model/runtime; no app database identified | Windows 10; GitHub Pages preview only | README/source-backed; runtime QA pending |
| TACO DE PARIS — Website 01 | HTML, CSS, JavaScript | Vanilla JS | IDE unknown; GitHub | localStorage; WhatsApp handoff | GitHub Pages; GitHub Actions checks | Repository record; workflow versions pending |
| TACO DE PARIS — Website 02 | HTML, CSS, JavaScript | Vanilla JS | IDE unknown; GitHub | localStorage; WhatsApp handoff | GitHub Pages | Repository record; device QA pending |
| Bi’that Boys Higher Secondary School Website | HTML, CSS, JavaScript | No framework confirmed | IDE unknown; GitHub | Static JSON data files; no backend/database documented | GitHub Pages; GitHub Actions | Repository record; deployment workflow versions pending |
| EduConnect | HTML, CSS, JavaScript; Node.js | Express, Mongoose, JWT/bcrypt and utility middleware | IDE unknown; GitHub | MongoDB; Nodemailer; Multer | GitHub Pages sample-data preview only; backend deployment unverified | README/source-backed; code/runtime validation pending | |

## Coverage and change log

| Date | Project(s) reviewed | Change | Evidence |
|---|---|---|---|
| 2026-12-23 | Documentation system | Established stack taxonomy and evidence rules. | PROJECT_DOCUMENTATION_TEMPLATE.md; PROJECT_KNOWLEDGE_BASE.md |
| 2026-12-23 | Spanish Seekho, VisionSpeak, TACO DE PARIS Websites 01/02, Bi’that Boys School Website, EduConnect | Added first six project-to-stack summaries and verified technology categories; editor/tool versions and several dependency versions remain Unknown — verify. | docs/repositories/*.md; repository READMEs and source-tree evidence |
