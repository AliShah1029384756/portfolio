# EduCore Open Learning Hub

## Role

General/public open-learning platform. It is intentionally separate from the FAST-specific resource hub.

## Purpose

EduCore organizes free educational material into a searchable, student-friendly discovery experience for a broad audience.

## Audience

- School and college students
- University learners
- Entry-test learners
- CS/SE/IT students
- Urdu/English learners
- Learners seeking structured learning paths

## Main Features

- Resource search and filters
- Subject/category browsing
- Learning paths
- Bookmarks
- Continue-learning history
- Local progress tracking
- Urdu/English metadata
- Responsive/accessibility-focused interface
- Contribution workflow
- Curated JSON-based dataset

## Technology

- HTML5
- CSS3
- Vanilla JavaScript
- JSON data
- Browser localStorage
- Font Awesome
- GitHub Pages

## Architecture

Static frontend + curated data files + browser-local personalization. No mandatory account/backend is required for core discovery.

## Documentation Work

README was refined to clarify product positioning, architecture, privacy/localStorage behavior, curation principles, contribution workflow, maintenance, roadmap, and the distinction from FAST-NUCES Resources.

## Portfolio relevance (qualitative context only — not a formal score)

Qualitatively relevant as a substantial learning product; this is not a verified ranking score. Demonstrates product thinking, information architecture, frontend work, data curation, educational impact, and independent initiative.

## Status

**DOCUMENTED / FROZEN**


## Taxonomy and ecosystem relationships

- **Primary category:** Education, Learning Hubs & Resources.
- **Secondary tags:** Open educational resources, resource discovery, multilingual metadata, learning paths, student support, static web application.
- **Live product:** https://alishah1029384756.github.io/educore-open-learning-hub/
- **Related projects:** FAST-NUCES Resource Hub (separate FAST-specific audience); Spanish Seekho (separate language-learning product); Web Development Learning Hub (separate structured curriculum).
- **Canonical role:** Broad/public discovery layer for external educational resources. It does not host or claim ownership of the linked third-party courses and materials.
- **Source evidence:** Current README describes 387 unique resource destinations, local bookmarks/history/progress, search/filtering, JSON datasets and browser-local storage. The repository description says 400+ curated resources; these counts are not reconciled here and should be treated as README-reported, not independently measured.
- **Formal ranking:** Not assigned under the central ranking framework. Earlier qualitative portfolio positioning is not a verified score.
- **Remaining checks:** Dataset link health, resource quality/freshness, local persistence, keyboard/screen-reader behavior, mobile UX and live deployment.

## Additional static review — 2026-12-25

Reviewed current `app.js`, `learning-dashboard.js` and both GitHub Actions workflows.

- Browser-local settings and learning history are intentionally stored in localStorage. Dashboard history parsing is guarded and capped to 12 saved items; rendered title and URL values are HTML-escaped. The dashboard does not provide account sync or cross-device progress.
- The quality workflow checks JavaScript syntax and validates dataset structure, required fields, URL shape, resource types, dates, duplicate URLs/titles and a known typo. It does not establish that external learning resources are reachable, accurate, age-appropriate or still educationally useful.
- The scheduled link-check workflow runs Lychee weekly, but explicitly accepts HTTP 403, 429 and 999 and sets `fail: false`; therefore it is advisory and cannot be treated as a blocking guarantee that links work.
- Dataset validation reports counts but does not verify the instructional quality, ownership/licensing, accessibility or suitability of each linked resource. Some app-level curated additions are embedded directly in JavaScript, so the canonical dataset and UI additions need to be considered together during content maintenance.
- Learning dashboard stores external URLs from clicked links after checking for HTTP(S), but localStorage remains user-editable and should not be treated as trusted application data.

**Verification boundary:** Static source/workflow inspection only. CI workflows were not run, external links were not crawled, and no browser/localStorage/mobile/accessibility tests were executed. No application source was changed.
