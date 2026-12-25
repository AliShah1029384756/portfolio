# AI Smart IQ Analyzer — Student-Built Reasoning Quiz

> **Record status:** README and source tree inspected; quiz logic and user-facing wording review outstanding.  
> **Original source:** https://github.com/aaa234-design/AI-Smart-IQ-Analyzer  
> **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/iq-test/

## Identity and attribution

- **Type:** Student-built project; portfolio registry classifies it as student project / mentored.
- **Creator:** Student developer(s) associated with the source repository; exact names/contributions are **Unknown — verify**.
- **User's role:** Teaching, guidance and project mentorship; do not claim sole authorship.
- **Domain:** Educational reasoning quiz / interactive experiment.
- **Lifecycle:** Local Streamlit app; deployment unknown.
- **Quality ranking:** Not assigned.

## Product summary

A beginner-friendly five-question multiple-choice reasoning quiz built with Python and Streamlit. It covers logical, numerical, pattern and verbal reasoning and gives a score with answer explanations.

## Verified features from README

- Name entry and welcome screen.
- Five multiple-choice questions.
- Automatic scoring (one point per correct answer).
- Performance category and feedback.
- Answer review with explanations.
- Retake option.
- No internet connection required for the basic local version, according to README.

## Technology and source structure

- Python and Streamlit.
- `app.py` — application.
- `requirements.txt` — Python dependencies.
- Local execution through `streamlit run app.py`.

## Critical measurement limitation

The repository explicitly says this is an educational mini-quiz, not a standardized psychometric assessment. Five questions cannot reliably measure actual IQ. Results represent performance on those five questions only and must not be interpreted as a clinical or scientifically valid IQ score. Avoid labels or marketing that imply a real IQ measurement.

## Demo distinction

The portfolio adaptation is interactive and runs in the browser; it is not the original Streamlit runtime. It should be described as an adaptation of a five-question reasoning quiz.

## Evidence and open questions

- README and source tree inspected on 2026-12-23.
- Exact student author(s), commit attribution and mentoring scope: **Unknown — verify**.
- Question quality, scoring validity, accessibility and runtime behavior: **Unknown — verify**.
- Live deployment: **Unknown — verify**.

## Career / teaching relevance

A small, focused mentored project demonstrating beginner Python/Streamlit learning, quiz interaction, scoring and feedback design. It is supporting teaching evidence, not a psychometric or AI-science achievement.

## Ranking

**Score:** Not assigned. **Confidence:** Medium for documented scope; low for educational measurement validity (explicitly not an IQ test).  
**Purpose fit:** Provisional — Teaching/Mentorship, Python Education, Interactive Learning.

## Change log

- 2026-12-23 — Initial record created from the original repository README and source tree.

## Source-level review update — 25 December 2026

Original repository inspected directly:
- `app.py`, `requirements.txt`, `README.md`; repository contains only these three tracked files.
- The application is deterministic Python/Streamlit logic. No AI model, ML inference, external AI API or adaptive question engine is present in the inspected source. The “AI” wording is a project title, not evidence of AI functionality.
- Five questions and their correct answers are hard-coded in `QUESTIONS`; scoring is a direct equality comparison and each question contributes one point.
- `performance(score)` maps the five possible score bands to fixed labels and feedback. This is quiz feedback, not a validated IQ scale.
- The app checks that all five questions are answered before accepting submission and provides explanations in the result review.
- Retake-state issue: the Retake Test handler removes `started`, `submitted`, `answers` and `name`, but does not clear the Streamlit radio widget state keys `q1` through `q5`. Because those widget keys are reused, prior selections can remain populated on a retake rather than presenting a guaranteed fresh attempt. The name input widget state is also not explicitly reset.
- No persistence, account system, database, analytics, timer, question randomization or test-validation methodology is implemented in the inspected code.
- Dependency declaration is `streamlit>=1.32,<2.0`; no lockfile or test framework/script is present.
- The README and in-app notices correctly warn that five questions cannot measure actual IQ. Preserve this limitation prominently; avoid clinical, psychometric or scientifically validated IQ claims.

## Verification boundary

This was a static source review only. No Streamlit runtime, automated tests, browser/mobile checks or deployment verification were performed. Application source was not changed. The retake issue is a source-level finding and has not been reproduced in a running app.
