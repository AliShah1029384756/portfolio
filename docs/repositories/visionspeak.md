# VisionSpeak

> **Record status:** Source-inspected; runtime behavior not independently executed in this audit.  
> **Canonical repository:** https://github.com/AliShah1029384756/VisionSpeak  
> **Browser preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/visionspeak/

## 1. Identity

- **Project type:** Personal project.
- **Attribution:** Creator and developer.
- **Domain:** Accessibility, computer vision and desktop utility software.
- **Primary platform:** Windows 10 desktop/laptop.
- **Lifecycle:** Existing project; current maintenance status requires confirmation.
- **Quality rank:** Not assigned under the new evidence-based framework.

## 2. Product summary

VisionSpeak is a local webcam-based object-awareness application. It uses a pretrained YOLO11n model to detect selected everyday objects, draw bounding boxes, show labels, and announce detected object names using Windows text-to-speech. The README describes English and Urdu voice options and operation without internet after initial setup/model download.

## 3. Verified capabilities from README

- Live laptop webcam detection.
- Object labels and bounding boxes.
- English and Urdu speech announcements through Windows text-to-speech.
- Voice-test control and visible voice error messages.
- Adjustable confidence threshold.
- CPU mode; NVIDIA GPU is not required.
- Local Windows 10 operation.
- No custom model training required.
- Supported object examples include person, mobile phone, laptop, bottle, glass, book, chair, table, keyboard, mouse, clock, scissors and remote.
- README documents limitations inherited from the pretrained COCO model, including class-label mapping for wine glass/dining table and lack of a general-purpose pen class.

## 4. Technology and architecture

Repository README identifies:
- Python
- Streamlit
- OpenCV
- Ultralytics YOLO11n
- pyttsx3

Source tree includes:
- `app.py` — application entry point (exact responsibilities should be confirmed by code review).
- `detector.py` — detection module (exact interfaces require code review).
- `voice.py` — speech module (exact interfaces require code review).
- `download_model.py` — model download helper.
- `requirements.txt` — Python dependencies.
- `setup.bat` and `run.bat` — Windows setup and launch scripts.
- `models/README.md` — model directory guidance.

The repository README says setup creates a virtual environment, installs dependencies and downloads the model. Full module contracts and error-handling behavior: **Unknown — verify**.

## 5. User workflow

1. Install Python 3.11 (64-bit) and add it to PATH.
2. Download/clone the repository.
3. Run `setup.bat` while internet is available.
4. Run `run.bat`.
5. Choose English or Urdu, test voice, and start the camera.
6. After setup and model download, the application is intended to work offline.

## 6. Demo distinction

The portfolio browser preview is explicitly illustrative. It does **not** execute the original YOLO11n model or Windows speech engine. Do not present the browser preview as proof of live computer-vision inference.

## 7. Limitations, licensing and safety

- Requires a webcam and compatible Windows environment for the original application.
- Urdu announcements depend on an Urdu Windows speech voice being installed.
- Detection is limited by the pretrained model's classes and performance.
- Lighting, camera quality and CPU performance may affect results; README provides practical exhibition troubleshooting.
- The README notes that Ultralytics licensing terms should be reviewed before redistribution or commercial use.
- Privacy handling for camera frames and any persistence/network behavior requires code-level verification before making privacy claims.

## 8. Evidence and deployment

- Source: https://github.com/AliShah1029384756/VisionSpeak
- Browser preview: https://alishah1029384756.github.io/AliShah1029384756/demos/visionspeak/
- README and source-tree evidence inspected on 2026-12-23.
- Live Windows execution, model checksum/version, test results and current release commit: **Unknown — verify**.

## 9. Career and portfolio relevance

Potential evidence for:
- Python application development.
- Integrating pretrained computer-vision models.
- Real-time camera workflows.
- Accessibility-oriented voice interaction.
- Packaging and setup automation for a local desktop application.

## 10. Ranking

**Overall score:** Not yet assigned.  
**Confidence:** Medium for stated architecture and workflow; low-to-medium for runtime quality until executed.  
**Purpose-specific fit:** Provisional — AI/CV, Python, Accessibility, Desktop Software.  
**Reason:** Repository documentation and file structure support the product description, but runtime validation and code-level review are still required.

## 11. Change log

- 2026-12-23 — Initial record created from repository README and recursive source-tree inspection.
