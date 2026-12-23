# EduConnect

## Role

Earlier education-support full-stack project and an important predecessor in the user's education-domain product work.

## Purpose

EduConnect was designed to unify student discussion, counseling, learning resources, profiles, and progress context in one role-aware platform.

## Core Features

- Authentication/access control
- Forum/community threads
- Counseling requests
- Resource discovery/bookmarking
- Progress tracking/analytics
- Profile management
- Admin monitoring

## Technology

- Node.js
- Express.js
- MongoDB/Mongoose
- HTML/CSS/JavaScript frontend
- JWT/bcrypt authentication
- Security middleware including Helmet/rate limiting and request sanitization
- Nodemailer/multer utilities

## Architecture

Modular Express application using route boundaries, controllers, middleware, utilities, public frontend assets, and configuration/DB connectivity.

## Relationship to Later Projects

EduConnect is an **earlier education-support project**, not the same product as EduCore, SchoolIEP, or AutiSmart.

It is useful as evidence of the evolution of the user's thinking around education workflows:

`EduConnect → education-support workflows → SchoolIEP / broader learning products`

The final profile should avoid implying that these projects are one codebase unless that is actually true.

## Audit

README was already professional and no obvious TODO marker was found. The repository should be treated as a historical/standalone project unless a future audit identifies a concrete improvement worth making.

## Portfolio relevance (qualitative context only — not a formal score)

Useful as an earlier education-focused full-stack project that shows product evolution; this is not a formal ranking.

## Status

**AUDITED / DOCUMENTED**


## Taxonomy and ecosystem relationships

- **Primary category:** Education, Learning Hubs & Resources.
- **Secondary tags:** EdTech, student support, counseling workflow, community forum, full-stack application, role-aware access.
- **Canonical repository:** https://github.com/AliShah1029384756/EduConnect
- **Portfolio case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/educonnect.html
- **Browser preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/educonnect/ — standalone sample-data preview; README explicitly says authentication, email and backend are not connected.
- **Canonical role:** Earlier full-stack student-support platform. Keep separate from EduCore resource discovery, Spanish Seekho language learning, SchoolIEP and the AutiSmart team FYP.
- **Source evidence:** Current README describes Express route/controller/middleware architecture, MongoDB/Mongoose, JWT/bcrypt, security middleware, forum, counseling requests, resource bookmarks, progress and admin monitoring.
- **Important implementation boundary:** `package.json` has a placeholder test script that exits with an error. No automated test suite or production backend deployment is established by this inspection.
- **Formal ranking:** Not assigned under the central ranking framework; prior qualitative positioning is not a verified score.
- **Remaining checks:** Inspect route/controller behavior, authorization boundaries, validation, security middleware, database setup, environment configuration, tests and runtime deployment. Treat counseling as coordination/support workflow, not clinical advice or diagnosis.

## Detailed technology and tooling inventory

| Category | Verified item | Role / evidence | Version |
|---|---|---|---|
| Backend runtime | Node.js | Server runtime; README and backend project structure | Exact version Unknown — verify |
| Backend framework | Express.js | Route/controller/middleware application structure | Exact version Unknown — verify |
| Database | MongoDB | Persistent application data store | Server version/configuration Unknown — verify |
| ODM | Mongoose | MongoDB model/schema integration | Exact version Unknown — verify |
| Frontend | HTML, CSS, JavaScript | Public frontend assets | No framework confirmed in current record |
| Authentication | JSON Web Tokens (JWT) | Token-based authentication mechanism described by README/source summary | Package/version and exact flow require code review |
| Password security | bcrypt | Password hashing dependency/use described by README/source summary | Exact version and call sites require code review |
| Security middleware | Helmet, rate limiting, request sanitization utilities | HTTP security headers and request protection; exact packages/configuration need source verification | Unknown — verify |
| Email utility | Nodemailer | Email utility integration described in project documentation | Provider/configuration and actual delivery tests Unknown — verify |
| File upload utility | Multer | File upload handling utility described in project documentation | Storage destination and validation Unknown — verify |
| Developer platform | GitHub | Source repository | Not applicable |
| Demo hosting | GitHub Pages | Static sample-data preview only; not the connected backend/auth/email application | Not applicable |
| Test tooling | Placeholder test script exits with an error | package.json evidence noted in project audit; no automated test suite established | — |
| IDE/editor and local developer tools | Unknown — verify | No specific IDE or local debugging tool established | — |

**Tooling boundary:** The GitHub Pages preview is a separate sample-data presentation and does not prove the original Node/Express/MongoDB backend is deployed. Package versions, exact middleware names/configuration, environment setup, database schema, API route coverage and actual email/upload behavior require further source inspection.
