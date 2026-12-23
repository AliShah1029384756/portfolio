# VisionSpeak

> **Audit status:** Source-level review complete; runtime execution and hardware QA not performed.  
> **Canonical repository:** https://github.com/AliShah1029384756/VisionSpeak  
> **Browser preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/visionspeak/

## 1. Identity and scope

- **Project type:** Personal, independently developed application.
- **Domain:** Computer vision, accessibility-oriented interaction and desktop software.
- **Primary runtime:** Windows 10 laptop/desktop with webcam and speakers.
- **Purpose:** Detect a selected set of everyday objects from a live webcam feed and announce object names in English or Urdu.
- **Attribution:** Personal project; repository evidence supports the user's developer/creator attribution.
- **Quality rank:** Not assigned. Runtime evidence and formal evaluation are still missing.

## 2. Verified implemented features

Source inspection of `app.py`, `detector.py` and `voice.py` confirms:

- Streamlit dashboard with sidebar controls and live camera view.
- Start/stop controls for webcam index 0; DirectShow capture flag is used on Windows.
- Requested camera frame size of 960×540.
- Adjustable detection confidence from 0.10 to 0.90, default 0.45.
- YOLO inference configured for CPU with image size 640.
- Bounding-box visualization and filtered object labels.
- Supported classes: person, cell phone, laptop, bottle, wine glass, book, chair, dining table, keyboard, mouse, clock, scissors and remote. UI aliases wine glass as “Glass” and dining table as “Table”.
- English/Urdu language selection and automatic speech toggle.
- Urdu label mapping for the supported display names; Urdu output requires an installed Windows Urdu speech voice.
- Voice test button and voice status/error display.
- Background daemon speech worker with a queue; queue submissions are limited when the queue already contains three or more items.
- An object is announced when first detected and can be announced again after it has been absent for more than 1.5 seconds. Last-seen state is pruned after 10 seconds.
- Detector instance is cached as a Streamlit resource.
- No application database, user accounts or user-progress persistence were found in the inspected source.

## 3. Architecture and source map

| File | Verified responsibility |
|---|---|
| `app.py` | Streamlit UI, session state, camera lifecycle, confidence/language/voice controls, detection rendering and announcement timing. |
| `detector.py` | Loads the local YOLO11n weight file, runs Ultralytics prediction on CPU, filters the supported COCO classes and returns annotated frames plus detections. |
| `voice.py` | Thread-safe voice status, speech queue, daemon worker, pyttsx3 engine, Windows COM initialization attempt and language/voice selection. |
| `download_model.py` | Downloads the YOLO11n weight file from the Ultralytics assets release URL when it is absent. |
| `requirements.txt` | Declares Streamlit, Ultralytics, OpenCV and pyttsx3 version ranges. |
| `setup.bat` | Creates a virtual environment, upgrades pip, installs requirements and downloads the model. |
| `run.bat` | Activates the virtual environment and launches Streamlit bound to 127.0.0.1. |
| `models/README.md` | Explains that model weights are downloaded locally and intentionally excluded from Git. |
| `.gitignore` | Excludes virtual environment, Python cache, local environment files, logs and generated runs. |

### Verified dependency declarations

| Direct dependency | Declared range | Use |
|---|---|---|
| `streamlit` | `>=1.37,<2.0` | Dashboard/UI and Streamlit fragment refresh. |
| `ultralytics` | `>=8.3,<9.0` | YOLO11n model loading and inference. |
| `opencv-python` | `>=4.9,<5.0` | Webcam capture and image conversion. |
| `pyttsx3` | `>=2.90,<3.0` | Local text-to-speech. |

Python 3.11 (64-bit) and Windows 10 are documented setup targets. Exact resolved package versions and model checksum are not pinned in the repository.

## 4. Setup and user workflow

1. Install Python 3.11 (64-bit) and add it to PATH.
2. Clone/download the repository.
3. Run `setup.bat` while internet is available. It creates `.venv`, installs requirements and downloads `models/yolo11n.pt`.
4. Run `run.bat`.
5. Select English or Urdu, test the voice, enable/disable automatic announcements, adjust confidence and start the webcam.
6. After dependency and model setup, the README intends the local app to work offline.

The model binary is not committed; the repository contains only `models/README.md`. Reproducible execution therefore depends on the download URL remaining available and the downloaded artifact matching the expected model.

## 5. Demo and deployment boundary

The GitHub Pages browser preview is explicitly an illustrative/simulated preview. It does **not** run the original YOLO11n model, webcam inference pipeline or Windows speech engine. It must not be described as a live AI inference demo.

The original app is a local Windows application launched through Streamlit at 127.0.0.1; GitHub Pages is only the preview surface, not its runtime host.

## 6. Source-level risks and limitations

- **No runtime verification:** No Windows laptop, webcam, speaker or installed voice environment was exercised during this audit.
- **Model reproducibility:** Model weights are downloaded dynamically; no checksum or committed artifact is present.
- **Voice dependency:** Urdu speech only works if Windows exposes a compatible Urdu voice. English falls back to the first available voice if metadata matching fails.
- **Speech backlog:** The queue limits additional requests once three items are waiting; announcements can be dropped when the queue is full.
- **Camera lifecycle:** The app releases the camera on the explicit Stop action. Cleanup on browser/session termination was not demonstrated by source review.
- **Camera failure recovery:** A failed frame read displays an error but does not automatically release/reopen the camera.
- **CPU performance:** Inference is forced to CPU, so throughput depends on laptop hardware and image complexity.
- **Class coverage:** The application filters a fixed subset of pretrained COCO labels; it is not a general-purpose object recognizer and has no custom training pipeline.
- **No automated tests:** No test suite or test command is declared in the repository.
- **Dependency reproducibility:** Requirements specify broad ranges rather than a lockfile or exact versions.
- **Licensing:** README directs users to review Ultralytics licensing terms before redistribution or commercial use. Confirm the current terms for the exact model/package version and intended distribution.
- **Privacy:** The inspected application reads webcam frames locally and does not show a remote inference service or database. This is a source-level observation, not a formal privacy/security certification.

## 7. Technology and tooling inventory

| Category | Verified item | Evidence / role | Version status |
|---|---|---|---|
| Language | Python | Application modules and setup scripts | Python 3.11 (64-bit) documented target |
| UI framework | Streamlit | Dashboard, controls and fragment refresh | Range `>=1.37,<2.0` |
| Computer vision | OpenCV | Webcam capture, frame conversion | Range `>=4.9,<5.0` |
| Detection | Ultralytics YOLO11n | Pretrained model inference | Package range `>=8.3,<9.0`; model artifact not pinned |
| Speech | pyttsx3 | Local speech queue and voice output | Range `>=2.90,<3.0` |
| Runtime platform | Windows 10 | Original desktop target | Exact Windows build unverified |
| Model | `yolo11n.pt` | Downloaded to `models/` | Not committed; checksum unknown |
| Environment | Python virtual environment | `.venv` created by setup script | Confirmed in script |
| Package tooling | pip | Upgrade/install requirements in setup | Exact version not pinned |
| Automation | Windows batch files | Setup and launch | `setup.bat`, `run.bat` |
| Source hosting | GitHub | Repository and code history | Confirmed |
| Preview hosting | GitHub Pages | Illustrative browser preview only | Not the original app runtime |
| Storage | None identified | No app database or persistence found in inspected source | Not applicable |
| IDE/editor | Unknown | No editor configuration establishes a specific IDE | Unverified |

## 8. Portfolio and career relevance

Useful evidence for:
- Python application development.
- Integration of a pretrained computer-vision model.
- Real-time webcam processing and visual annotation.
- Local/offline-oriented application packaging.
- Accessibility-oriented bilingual voice interaction.
- Separation of UI, detection and speech responsibilities.

Do not claim original model training, custom dataset creation, measured accuracy, production deployment, formal accessibility compliance or verified offline reliability without additional evidence.

## 9. Audit assessment

| Dimension | Current assessment | Confidence |
|---|---|---|
| Purpose and product identity | Clear and focused | High |
| Source documentation | README improved; source map documented | High |
| Technical integration | Streamlit + OpenCV + YOLO + TTS integration is visible in source | High |
| Feature completeness | Core flow appears implemented in source | Medium |
| Runtime reliability | Not executed on target hardware | Unknown |
| Model accuracy | No project-specific evaluation evidence | Unknown |
| Testing | No automated test suite identified | High |
| Security/privacy | Local camera flow observed; no formal review | Low |
| Portfolio readiness | Promising focused technical case study; demo/runtime distinction must remain explicit | Medium |
| Numeric rank | Deferred | — |

**Provisional positioning:** A focused intermediate-level computer-vision integration project with accessibility-oriented interaction. This is a qualitative description, not a measured proficiency or final portfolio rank.

## 10. Remaining verification

- Execute setup on a supported Windows 10/11 laptop.
- Verify dependency installation and model download; record exact resolved versions and model checksum.
- Test webcam start/stop, camera permission denial, failed frame read and repeated session lifecycle.
- Test English voice selection, Urdu voice availability, queue saturation and speech timing.
- Measure detection speed and evaluate representative supported objects under varied lighting/distance.
- Confirm the live browser preview remains clearly labelled as simulated.
- Review current Ultralytics licensing for intended distribution.
- Capture genuine screenshots/video from the original running application if available.

## 11. Evidence and change log

- Repository source inspected on 2026-12-23: `README.md`, `app.py`, `detector.py`, `voice.py`, `download_model.py`, `requirements.txt`, `setup.bat`, `run.bat`, `models/README.md`, `.gitignore`.
- README documentation updated on 2026-12-23 to remove duplicated portfolio links and add source-verified architecture/features.
- No application source code was changed.
- Runtime, hardware, security, performance and model-accuracy tests were not performed.
