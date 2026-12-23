# AI Facial Expression Recognition — Student-Built Experiment

> **Record status:** README and source tree inspected; inference behavior, model quality and runtime QA outstanding.  
> **Original source:** https://github.com/aaa234-design/Facial-Expression-Project  
> **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/facial-expression/

## Identity and attribution

- **Type:** Student-built project; portfolio registry classifies it as student project / mentored.
- **Creator:** Student developer(s) associated with the source repository; exact names/contributions are **Unknown — verify**.
- **User's role:** Teaching, guidance and project mentorship; do not claim sole authorship.
- **Domain:** Computer vision / expression-pattern estimation.
- **Lifecycle:** Local Flask experiment; live deployment unknown.
- **Quality ranking:** Not assigned.

## Product summary

A Flask application that analyzes visible facial-expression patterns from a live webcam or uploaded image using DeepFace and OpenCV. It returns one or more predicted expression categories with confidence scores and annotated output.

## Verified features from README

- Live webcam frame analysis.
- JPG/PNG image upload.
- Multiple-face analysis as returned by the detector.
- Seven output categories: angry, disgust, fear, happy, sad, surprise and neutral.
- Confidence scores and annotated image output.

## Technology and source structure

- Python, Flask, DeepFace and OpenCV.
- `app.py` — Flask application.
- `templates/index.html` — web interface.
- `static/script.js` and `static/style.css` — browser behavior and presentation.
- `requirements.txt` pins OpenCV to version 4 (`opencv-python>=4.8,<5`) because the project expects the bundled Haar cascade data.
- README notes DeepFace may download model weights on first use and camera access on deployed sites requires HTTPS.

## Important interpretation and safety boundaries

The system estimates visible facial-expression patterns; it cannot reliably determine a person's actual internal emotional state, intent, personality or mental health. Predictions can be affected by lighting, pose, image quality and model bias. Do not use it for consequential decisions about people. A confidence score is not proof that the predicted emotion is correct.

## Privacy

The README says camera frames and uploaded images are sent to the local Flask server for analysis and are not intentionally saved by the project. Verify this in code before repeating as a guarantee, and ensure logs, temporary files and hosting layers do not retain images unexpectedly.

## Demo distinction

The portfolio preview uses illustrative sample outputs, not live inference. It must not be represented as running DeepFace/OpenCV or analyzing the visitor's face.

## Evidence and open questions

- README and source tree inspected on 2026-12-23.
- Exact student author(s), commit attribution and mentoring scope: **Unknown — verify**.
- Model backend/version, thresholds, test dataset and evaluation metrics: **Unknown — verify**.
- Actual persistence behavior and security of image upload handling: **Unknown — verify**.
- Live deployment and reproducible runtime: **Unknown — verify**.

## Career / teaching relevance

Useful as a mentored introduction to Python web apps, computer vision libraries, model-serving workflows and communicating AI limitations responsibly. Student ownership must remain explicit.

## Ranking

**Score:** Not assigned. **Confidence:** Medium for documented feature scope; low for model quality and privacy/runtime guarantees.  
**Purpose fit:** Provisional — Teaching/Mentorship, Python, Computer Vision, AI Literacy.

## Change log

- 2026-12-23 — Initial record created from the original repository README and source tree.
