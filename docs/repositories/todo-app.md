# Todo App

## Role

Small frontend productivity application demonstrating practical task-state management and browser persistence.

## Purpose

Provide a simple task-management workflow while demonstrating core frontend concepts.

## Features

- Add tasks
- Delete individual tasks; edit/rename is not implemented
- Mark tasks complete
- Filter all/active/completed tasks
- Clear completed tasks
- Remaining-item count
- Input length constraint
- Persistent task storage through `localStorage`

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- Browser `localStorage`
- Google Fonts

## Architecture

Static browser application with no backend/database. Task state is managed client-side and persisted locally.

## Audit Decision

The README already clearly describes the learning purpose, stack, CRUD workflows and persistence. The implementation has a polished enough presentation for a small practice project. No major redesign is justified.

The repository contains a `TODO` search match in its documentation/indexed files, but this was not treated as evidence of an unfinished production feature; the README's listed future improvements are intentional roadmap items.

## Portfolio Position

**Low-medium.** Better than a basic tutorial exercise because it demonstrates CRUD, filtering and persistence, but it should remain a supporting project rather than a featured portfolio piece.

## Useful Learning Evidence

Good evidence for:

- DOM manipulation
- UI state management
- CRUD thinking
- Client-side persistence
- Filtering logic
- Responsive frontend presentation

## Future Ideas

Existing README ideas include due dates, priority levels and drag-and-drop ordering. These are optional enhancements, not required for the current project to be considered complete.

## Status

**DOCUMENTED / FROZEN / SUPPORTING PROJECT**

## Additional static review — 2026-12-25

Current `app.js` confirms the core CRUD workflow uses DOM node creation and `textContent` for task text, avoiding direct HTML interpolation of user-entered task names. Additional reliability gaps:

- Initial `JSON.parse(localStorage.getItem('tasks'))` is not protected by a try/catch. Corrupt or manually edited storage can stop the app before initial render.
- Parsed storage is not schema-validated. The app assumes an array of task objects with usable `id`, `text` and `completed` fields; malformed entries can break filtering/rendering.
- IDs use `Date.now()`; two tasks created within the same millisecond can share an ID, making find/toggle behavior ambiguous.
- `localStorage.setItem` is not guarded against quota/security exceptions, so persistence failure can interrupt an action before render completes.

**Verification boundary:** Current source files reviewed; no browser, storage-corruption, duplicate-ID or mobile runtime tests were executed. No application source was changed.
