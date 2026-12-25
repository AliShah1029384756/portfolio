# Notes App

## Canonical identity

- **Repository:** [AliShah1029384756/notes-app](https://github.com/AliShah1029384756/notes-app)
- **Live preview:** [HTML Preview](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/notes-app/blob/main/index.html)
- **Project type:** Browser-based frontend application
- **Primary domain:** Productivity / note-taking
- **Relationship:** Standalone small practice application; not a parent hub or backend service.

## Purpose

A local note-taking workspace for creating, searching, editing and deleting notes. Its implementation demonstrates frontend state handling, browser persistence, filtering and a split-pane editor.

## Verified implementation

Source inspected: `index.html`, `app.js`, and `style.css`.

- Create blank notes, select/open existing notes, edit title and body, and delete with a confirmation dialog.
- Automatically save changes after a 600 ms debounce.
- Persist the notes array as JSON in browser localStorage under the `notes_app` key.
- Search note titles and bodies.
- Sort the visible list by most recent `updatedAt`.
- Show note title, a body preview, update date, character count and save feedback.
- Reopen the first stored note on application startup when notes exist.
- Present a sidebar and editor workspace with a dark visual design and Google Fonts (Syne and Inter).

## Technology and architecture

| Layer | Verified technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3; external stylesheet plus embedded page-level styles |
| Logic | Vanilla JavaScript |
| Persistence | Browser localStorage API |
| Browser integration | DOM APIs, event listeners, browser confirm dialog |
| Typography | Google Fonts: Syne and Inter |

There is no backend, remote database, authentication, framework, package manifest, build system, automated test suite or CI/CD workflow in the inspected repository.

```text
HTML interface
    ↓
Vanilla JavaScript state and event handlers
    ↓
Notes array (id, title, body, createdAt, updatedAt)
    ↓
JSON serialization ↔ browser localStorage
```

## Quality and risk observations

These are static source observations; they have not been confirmed through runtime testing:

1. Note titles and previews are inserted into list items using `innerHTML`. User-controlled text should be rendered safely as text to avoid HTML/script injection risks.
2. Autosave uses a shared timeout and resolves the active note when the timer fires. Switching or deleting notes while a timer is pending may cause the most recent edits to be lost or applied to an unintended active note.
3. The sidebar has a fixed width and the nested app uses full-viewport height. Mobile/narrow-screen behavior is not verified; do not describe the app as responsive until tested.
4. localStorage is device/browser/origin-specific. There is no sync, account, backup, import/export or recovery.
5. Empty titles are allowed; the list displays them as “Untitled”.
6. No automated tests are included. Functional, accessibility, security and cross-device testing remain unverified.

## Evaluation — provisional

| Dimension | Current evidence-based assessment |
|---|---|
| Technical complexity | Beginner to lower-intermediate frontend |
| Feature scope | Small, useful CRUD application |
| Completion | Core flows are implemented; edge cases remain |
| UX presentation | Deliberate split-pane design and save feedback; mobile usability unverified |
| Reliability | Persistence implemented; pending-save edge case needs testing |
| Security | User-content rendering through `innerHTML` is a notable issue |
| Documentation | Expanded README and this central record now describe implementation and limitations |
| Portfolio readiness | Supporting project, not a flagship case study |

**Portfolio position:** Supporting project. It can demonstrate basic frontend CRUD, search, browser storage and debounced input handling. It should not be presented as a production-grade notes platform or as evidence of backend/cloud engineering.

No numerical score or final ranking is assigned in this pass. Technical complexity, implementation completion, quality and portfolio readiness must remain separate measures.

## Recommended next steps

1. Replace unsafe HTML interpolation with safe text rendering.
2. Make pending autosave behavior deterministic when changing or deleting notes.
3. Test CRUD, search, reload persistence and edge cases in a real browser.
4. Verify mobile layout and keyboard/focus accessibility.
5. Add export/import only if there is a clear product goal.

## Evidence and status

- README was expanded after inspecting all three application source files.
- README read-back was verified after commit.
- No application source code was changed.
- No runtime test is claimed.
- No license file was identified in the inspected repository; reuse permissions should not be assumed.

**Documentation status:** README expanded and verified.  
**Audit status:** Static source review complete; runtime and mobile QA pending.  
**Classification:** Supporting project.
## Focused source re-audit — 25 December 2026

Re-read the current `app.js` and confirmed a concrete autosave race:
- The 600 ms timer calls `autoSave()`, which looks up the *current* `activeId` and reads the shared editor fields when it fires. If the user switches to another note, deletes a note, or creates a new note before the timer fires, unsaved text from the previous note can be written into the newly active note.
- `openNote()`, `createNote()` and `deleteNote()` do not clear or flush a pending `saveTimer`.
- The note title and body are interpolated into list `innerHTML`, creating a stored HTML/script injection risk when a note contains markup.
- localStorage JSON parsing at startup has no corruption recovery; malformed stored data can stop initialization.

Recommended fix: cancel/flush pending edits against the note ID captured when scheduling the save, and render note content through `textContent`. No source files were changed. Static review only; no browser race-condition or security test was run.
