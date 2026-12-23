# AutiSmart — Personal Experimental Repository

> **Record status:** Repository README, dependency manifests and source tree inspected; runtime/model evaluation is not verified.  
> **Canonical repository:** https://github.com/AliShah1029384756/AutiSmart-Self-Test-

## 1. Identity and attribution

- **Project name:** AutiSmart — AI-Powered Autism Support & Early Detection Platform (repository's own description).
- **Type:** Separate personal experimental/independent codebase.
- **Attribution:** Personal repository associated with the user; verify commit history and exact individual contribution before making claims about authorship of inherited or reused modules.
- **Domain:** Healthcare-adjacent assistive software, AI/ML experimentation and full-stack web development.
- **Lifecycle:** Experimental; current deployment and maintenance status unknown.
- **Quality rank:** Not assigned.

**Critical separation:** This repository is not the final FAST-NUCES team FYP repository `Fyp-Autismart`. Do not combine their feature lists, team attribution, model implementation, dates or architecture into one project record.

## 2. Product summary

The repository README describes a full-stack platform concept for autism-community support, screening-related workflows, personalized therapy-oriented activities, interactive learning, expert-caregiver communication and progress analytics.

The README describes an image-based autism screening experiment using a Vision Transformer (ViT-B/16) through a Flask service. This is a repository claim, not evidence of clinically valid autism detection. No diagnostic accuracy or clinical validation is established by the inspected materials.

## 3. Features described in the repository README

- Image-upload screening experiment with a ViT-B/16 model served through Flask.
- AI-assisted quiz generation using Groq/Llama 3.3.
- Recommendation concepts based on behaviour and activity history.
- Emotion Explorer content.
- Therapy-oriented games, including attention, memory, emotion, pattern, communication, visual and auditory activities.
- Caregiver, expert and admin role concepts.
- Expert-caregiver communication using Socket.IO.
- Notifications and progress/reporting dashboards.
- PDF reports and chart-based analytics.
- Authentication and role-based access.
- File upload and Firebase storage claims.

These items are documented in the repository README. They have not all been independently verified as operational in the current source or a running deployment.

## 4. Technology evidence

### Backend dependencies
The inspected `backend/package.json` includes:
- Node.js / Express 5
- MongoDB / Mongoose
- JWT and bcryptjs
- Nodemailer
- Groq SDK
- Firebase / Firebase Admin
- Multer
- Socket.IO
- PDFKit
- Axios and Twilio

A dependency being present does not prove that every associated integration is active or correctly configured.

### ML service
The repository contains:
- `ML/flask_api.py`
- `ML/requirements.txt`
- `ML/vit-alexnet-densenet-mobilenet-regnet.ipynb`

The inspected ML requirements include Flask, PyTorch, torchvision and Pillow. The notebook filename indicates experimentation with multiple model families, but does not establish training methodology, model quality, reproducibility or clinical performance.

### Frontend/backend layout
The source tree contains separate `frontend/`, `backend/` and `ML/` areas. Exact active runtime wiring, service contracts and data flow require a deeper code review.

## 5. AI/ML claims and responsible-use restrictions

- ViT-B/16 image screening is described in README; no validated performance metrics were verified.
- A model prediction must not be presented as a diagnosis.
- Do not publish accuracy, precision, recall, sensitivity, specificity, dataset size, fairness or clinical efficacy claims without reproducible evaluation evidence.
- Autism is not responsibly represented as a definitive binary label from a single image without appropriate clinical evidence and safeguards.
- Any future public demo should clearly label itself as an educational experiment, avoid collecting real child images, and use synthetic/sample data.
- A qualified clinical/research review would be necessary before any real-world screening use.

## 6. Data, privacy and security

The README describes child-related profiles, uploaded images, expert-caregiver communication, reports and authentication. These imply sensitive-data risks.

Before any deployment or public demonstration:
1. Audit whether uploaded images are stored, transmitted, retained or deleted.
2. Confirm access controls and child/caregiver ownership enforcement.
3. Review authentication, session handling, role authorization and rate limiting.
4. Verify Firebase storage rules and avoid public access to sensitive uploads.
5. Check Socket.IO authorization and message access boundaries.
6. Ensure logs, sample data and exported reports contain no real child data.
7. Keep credentials and environment secrets outside Git.
8. Provide consent, privacy and retention policies if any real user data is ever handled.

No privacy compliance, clinical safety or production security certification is claimed.

## 7. Evidence and open questions

- Repository: https://github.com/AliShah1029384756/AutiSmart-Self-Test-
- README, backend package manifest, ML requirements and source tree inspected on 2026-12-23.
- Model notebook present: `ML/vit-alexnet-densenet-mobilenet-regnet.ipynb`.
- Live deployment: **Unknown — verify**.
- Model weights/checkpoints and provenance: **Unknown — verify**.
- Dataset source, consent, licensing and train/test split: **Unknown — verify**.
- Reproducible metrics and external evaluation: **Unknown — verify**.
- Current frontend build and backend runtime health: **Unknown — verify**.
- Exact personal implementation contribution versus reused/copied components: **Unknown — verify through commit history and code review**.

## 8. Career relevance

Potentially useful as:
- Independent full-stack experimentation.
- AI/ML service integration.
- Exploring computer-vision model serving.
- Connecting frontend, backend and Python ML components.
- Healthcare-adjacent product exploration with responsible-use awareness.

Use the label **personal experiment/prototype** unless runtime and evaluation evidence supports a stronger status. Do not position it as a clinically validated screening product.

## 9. Ranking

**Overall score:** Not yet assigned.  
**Confidence:** Medium for repository structure and documented dependencies; low for model validity and actual end-to-end feature operation.  
**Purpose-specific fit:** Provisional — AI/ML Experimentation, Full Stack, Computer Vision Integration, Healthcare Product Exploration.  
**Reason:** The source tree establishes an ML service and full-stack codebase, but model provenance, metrics, runtime integration and data safeguards are unverified.

## 10. Relationship to final team FYP

- **This record:** Personal experimental repository `AutiSmart-Self-Test-`.
- **Separate record:** Collaborative FAST-NUCES final FYP `Fyp-Autismart`.
- Similar naming and overlapping product concepts do not make them the same deliverable.
- Their source code, team members, roles, capabilities, architecture, model claims and deployment status must remain separately documented.

## 11. Change log

- 2026-12-23 — Initial record created from repository README, backend package manifest, ML requirements and source-tree inspection.
