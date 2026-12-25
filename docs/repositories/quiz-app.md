# Quiz App

## Canonical identity

- **Repository:** [AliShah1029384756/quiz-app](https://github.com/AliShah1029384756/quiz-app)
- **Live preview:** [HTML Preview](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/quiz-app/blob/main/index.html)
- **Project type:** Browser-based frontend application
- **Primary domain:** Education / quiz and knowledge practice
- **Role:** Small standalone learning project; not a standardized assessment platform.

## Purpose

A timed general-knowledge quiz for practicing question-state management, countdown timers, event-driven answer selection, scoring and result presentation.

## Verified implementation

Source inspected: `index.html`, `app.js`, and `style.css`.

- Ten built-in general-knowledge questions, each with four options.
- Question order shuffled at the beginning of each run.
- 15-second timer per question.
- Urgent timer styling at five seconds or less.
- Timeout records an unanswered question as incorrect.
- Correct and incorrect answer feedback; correct option is revealed.
- Options are disabled after an answer.
- Correct answer earns 10 base points plus remaining seconds.
- Running score, question counter and progress bar.
- 1.2-second feedback delay before next question.
- Results show final score, correct count and wrong count.
- Result message uses four percentage bands: 100%, at least 70%, at least 40%, and below 40%.
- Play Again resets state and starts a newly shuffled run.
- CSS includes screen fade-in and urgent-timer pulse animations.

## Technology and architecture

| Layer | Verified technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3; external stylesheet and embedded page-level styles |
| Logic | Vanilla JavaScript |
| Browser APIs | DOM APIs, event listeners, setInterval, setTimeout, clearInterval |
| Typography | Google Fonts: Syne and Inter |

No framework, backend, database, authentication, score persistence, external question API, package manifest, build system, automated test suite or CI/CD configuration was found. No IDE/editor is identified.

```text
Static JavaScript question bank
          ↓
Shuffle and reset quiz state
          ↓
Render question + start countdown
          ↓
Answer or timeout → feedback + scoring
          ↓
Advance through ten questions
          ↓
Calculate and display final results
```

## Quality and risk observations

Static source findings; runtime reproduction has not been performed:

1. **Shuffle quality:** `sort(() => Math.random() - 0.5)` is not a statistically uniform shuffle; Fisher–Yates is preferable.
2. **Accessibility:** Answer choices are clickable `li` elements, not semantic buttons. Keyboard navigation and assistive-technology support need improvement.
3. **Transition lifecycle:** The 1.2-second next-question transition uses `setTimeout` without retaining its handle. Repeated interactions or navigation during the delay are not explicitly managed.
4. **Fixed question bank:** Ten questions are hard-coded; no categories, difficulty selection, quiz-length configuration or authoring interface.
5. **No persistence:** Scores and history are not saved; no leaderboard exists.
6. **No pause/reduced-motion options:** Timer cannot be paused and reduced-motion preferences are not explicitly handled.
7. **Mobile readiness unverified:** A 900px breakpoint adjusts the hero and stats, but real-device layout and touch behavior have not been tested.
8. **No automated tests:** Timer, scoring boundaries, timeouts, result thresholds and restart are not covered by a test suite.

The app is a learning/demo quiz, not a validated exam or psychometric assessment.

## Provisional evaluation

| Dimension | Assessment |
|---|---|
| Technical complexity | Beginner to lower-intermediate frontend |
| Feature scope | Complete small timed quiz loop |
| Completion | Main start, quiz, timeout, scoring, result and restart flows are implemented |
| UX | Distinct screens, immediate feedback and animated timer states |
| Reliability | Timer interval cleanup exists; delayed transition lifecycle needs hardening |
| Accessibility | Semantic answer controls and keyboard support need work |
| Documentation | README expanded and verified against source |
| Portfolio readiness | Supporting project, not a flagship |

**Portfolio position:** Supporting project. It demonstrates timed interactions, state transitions, scoring logic, dynamic rendering and basic animation. Do not describe it as an adaptive learning system, online leaderboard or standardized test.

No numerical score or final ranking is assigned. Complexity, completion, quality and portfolio readiness remain separate measures.

## Recommended next steps

1. Implement Fisher–Yates shuffle.
2. Use semantic answer buttons and full keyboard support.
3. Track and clear pending transition timeouts safely.
4. Add category/difficulty selection only if product scope warrants it.
5. Add persistent results with an explicit privacy/storage design.
6. Test scoring, timeout, result boundaries, restart and mobile accessibility.

## Evidence and status

- README expanded after inspecting all three application source files.
- README read-back verified after commit.
- No application source code was changed.
- No runtime, accessibility or mobile test is claimed.
- No license file was identified; unrestricted reuse should not be assumed.

**Documentation status:** README expanded and verified.  
**Audit status:** Static source review complete; runtime/mobile QA pending.  
**Classification:** Supporting project.
## Focused source re-audit — 25 December 2026

Re-read the current `app.js` and confirmed:
- Answer options are generated as `li` elements with click listeners, not semantic buttons. Keyboard activation and assistive-technology behavior are not established.
- `selectAnswer()` does not guard against repeated calls after the first selection. The timer is cleared, but an already queued or repeated click can invoke `revealAnswer()` again before the 1.2-second transition completes, potentially incrementing score more than once.
- The transition timeout handle is not stored or cancelled. The restart control is only on the result screen in the inspected flow, but transition lifecycle remains unguarded.
- Shuffle uses `sort(() => Math.random() - 0.5)`, which is biased compared with Fisher–Yates.
- The question bank and answers are entirely client-side; this is a casual practice quiz, not a secure exam.

No source files were changed. Static review only; timer, scoring, accessibility and browser tests were not run.
