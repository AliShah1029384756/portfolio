# WordWise — Student-Built Multilingual Dictionary

> **Record status:** README and source tree inspected; external API availability and cross-browser QA outstanding.  
> **Original source:** https://github.com/aaa234-design/WordWise  
> **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/wordwise/

## Identity and attribution

- **Type:** Student-built project; portfolio registry classifies it as student project / mentored.
- **Creator:** Student developer(s) associated with the source repository; exact names/contributions are **Unknown — verify**.
- **User's role:** Teaching, guidance and project mentorship, not sole authorship.
- **Domain:** Language learning / browser-based educational utility.
- **Lifecycle:** Static browser app with GitHub Pages workflow; current deployment status unknown.
- **Quality ranking:** Not assigned.

## Product summary

WordWise is a responsive browser-based English dictionary and multilingual learning tool. It combines dictionary definitions, phonetics, example sentences, translations, saved vocabulary, PDF text extraction/OCR and browser speech features.

## Verified features from README

- English dictionary lookup with multiple meanings and parts of speech.
- Phonetic spelling, dictionary audio and example sentences where supplied by the provider.
- Translation of words, definitions and examples into a broad set of languages, including Urdu, Arabic, Spanish, French, Punjabi and others.
- Browser/device text-to-speech with optional installed-voice selection.
- Recent searches, favourites and saved meanings stored in local browser storage.
- Paragraph/sentence translation panel.
- PDF text extraction using PDF.js; scanned-page OCR using Tesseract.js with English and Urdu OCR data, limited to up to 20 pages per upload.
- Browser speech recognition for voice input in supported browsers.
- Responsive layout and loading/empty/error states.

## Technology and architecture

- HTML, CSS and vanilla JavaScript.
- Public APIs: Free Dictionary API for definitions/phonetics/audio; MyMemory Translation API for translations.
- Web Speech API for speech synthesis and supported-browser speech recognition.
- PDF.js and Tesseract.js loaded from public CDNs for PDF extraction/OCR.
- `index.html`, `style.css`, `app.js`.
- GitHub Actions deployment workflow under `.github/workflows/deploy.yml`.

## Data, privacy and external dependencies

Search history, favourites, saved meanings and voice preferences are stored in local browser storage and are not synced between devices. Dictionary and translation requests are sent to public API providers. PDF/OCR libraries load from public CDNs and require internet access. Speech recognition may send audio to the browser vendor's recognition service.

Translation coverage and quality depend on MyMemory; listed languages do not guarantee every language pair is supported. Browser speech voices depend on the user's device/OS. OCR and machine translations may contain errors and require human checking for important material.

## Demo distinction

The portfolio browser preview connects to the same public APIs according to the portfolio registry. API availability, rate limits and feature parity should be rechecked before relying on it in a presentation.

## Evidence and open questions

- README, source tree and deployment workflow inspected on 2026-12-23.
- Exact student author(s), commit attribution and mentorship contribution: **Unknown — verify**.
- Current GitHub Pages deployment, workflow success and API health: **Unknown — verify**.
- Accessibility, keyboard navigation, mobile speech behavior and PDF/OCR edge cases: **Unknown — verify**.

## Career / teaching relevance

Strong supporting example for mentoring a student through a multilingual frontend application, browser APIs, local persistence, public API integration, PDF/OCR libraries and honest communication of external-service limitations.

## Ranking

**Score:** Not assigned. **Confidence:** Medium for documented implementation scope; medium-low for external API/runtime quality until tested.  
**Purpose fit:** Provisional — Teaching/Mentorship, Frontend, Localization, Browser APIs, EdTech.

## Change log

- 2026-12-23 — Initial record created from the original repository README and source tree.

## Additional static source review — 2026-12-25

Reviewed the current original repository `app.js` and `index.html`.

- Dynamic dictionary words, phonetics and history entries are passed through an HTML-escaping helper before insertion into HTML templates. This is a positive output-encoding control in the inspected paths.
- Recent searches, favourites, saved meanings and voice preferences use browser localStorage. Initial history/favourite/meaning reads catch malformed JSON, but subsequent writes and voice-setting reads/writes are not consistently guarded against storage exceptions or quota restrictions.
- Speech synthesis depends on voices supplied by the browser/operating system; voice preference labels are heuristic name matching, not verified speaker gender. Actual voice availability and language coverage vary by device.
- Dictionary, translation, PDF.js and Tesseract.js capabilities rely on external services/CDN resources. The app cannot guarantee provider uptime, translation quality, OCR accuracy or offline availability for those features.
- Search history is capped at 25 words in the current source. Saved information remains local to the browser and can be cleared by the user/device; no account synchronization is implemented.

**Attribution boundary remains unchanged:** Student-built external repository; the user's role is guidance/mentorship, not sole authorship. **Verification boundary:** Static source inspection only; no live API, OCR, speech, PDF, browser or cross-device tests were run.
