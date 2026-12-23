# SmartAttend AI — Student-Built Project

> **Record status:** README and source tree inspected; local runtime and biometric workflow not independently tested.  
> **Original source:** https://github.com/aaa234-design/SmartAttend-AI  
> **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/smartattend-ai/

## Identity and attribution

- **Type:** Student-built Class 12 project; portfolio registry classifies it as student project / mentored.
- **Creator:** Student developer(s) associated with the source repository; exact names and individual contribution split are **Unknown — verify**.
- **User's role:** Teaching, guidance and project mentorship. Do not claim sole authorship or describe it as the user's independently built product.
- **Domain:** Education technology / attendance automation.
- **Lifecycle:** Local Windows/Streamlit starter; deployed status unknown.
- **Quality ranking:** Not assigned.

## Product summary

A classroom attendance-management starter using webcam-captured face samples, OpenCV LBPH recognition, Streamlit and SQLite. It is designed for teacher-managed student registration and period-wise attendance, rather than continuous CCTV surveillance.

## Verified features from README

- Teacher login with a demo password; README instructs setting `TEACHER_PASSWORD` before real use.
- Student registration with roll number, class and section.
- Webcam photo capture for face samples.
- LBPH face-recognition model training.
- Configurable class periods and automatic/manual period selection.
- Period-wise attendance with duplicate prevention.
- Period finalization to mark remaining students absent.
- Attendance history and CSV export.

## Technology and source structure

- Python, Streamlit, OpenCV LBPH, SQLite.
- `app.py` — Streamlit application entry point.
- `database.py` — database module.
- `face_recognition.py` — recognition/training module.
- `requirements.txt`, `setup.bat`, `run.bat`.
- `data/students/` and `models/` are runtime data/model directories; their contents are excluded from Git.

## Workflow and limitations

The README describes a local Windows setup using Python 3.11, setup/run batch files and a local Streamlit address. It uses camera snapshots, not continuous CCTV streaming. Face recognition is not liveness detection. Face samples, database and trained model are stored locally and excluded from Git.

## Privacy, safety and reliability checks

Before any real classroom use, verify secure teacher authentication, access control, consent/notice for face-data collection, data deletion, backup, retention and protection of local files. Face recognition can produce false matches and should not be the sole basis for attendance disputes or disciplinary decisions. No accuracy, bias or liveness testing evidence was verified.

## Demo distinction

The portfolio browser preview simulates the attendance workflow. It does not run the original Python/OpenCV LBPH model. Do not present the browser adaptation as live face recognition.

## Evidence and open questions

- README and source tree inspected on 2026-12-23.
- Exact student author(s), commit attribution and user mentorship scope: **Unknown — verify**.
- Model training dataset, recognition thresholds, evaluation metrics and false-accept/false-reject rates: **Unknown — verify**.
- Live deployment and real classroom usage: **Unknown — verify**.

## Career / teaching relevance

Useful as evidence of teaching project supervision, guiding a student through a practical Python/AI workflow, and translating classroom needs into a working prototype. The student's implementation must remain clearly attributed to the student.

## Ranking

**Score:** Not assigned. **Confidence:** Medium for documented feature scope; low for operational and biometric reliability.  
**Purpose fit:** Provisional — Teaching/Mentorship, Python Education, Introductory Computer Vision, EdTech.

## Change log

- 2026-12-23 — Initial record created from the original repository README and source tree.
