# Student Result Calculator — Student-Owned Guided Showcase

## Identity and attribution
- **Original repository:** https://github.com/aaa234-design/Student-Result-Calculator
- **Owner:** `aaa234-design` (external/student-owned repository).
- **Portfolio case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/student-result-calculator.html
- **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/student-result-calculator/
- **Type:** Student-built educational utility; external source repository.
- **Attribution boundary:** The original application belongs to the student repository owner. The portfolio labels it as a student project/guided showcase. The exact extent of the user's mentoring, technical guidance or contribution to the original source is **Unknown — verify**. Do not claim sole authorship.
- **Status:** Original README/source and portfolio preview/case study inspected; student-owned project.

## Product summary
An offline-first student marks and result calculator. It supports student identity details, flexible subject rows, marks validation, grade and pass/fail calculation, saved records, class filtering, print-to-PDF reports and JSON export.

## Source-confirmed capabilities
- Seven default subjects with editable names and maximum marks; additional subjects can be added.
- Obtained marks validated against each subject's maximum.
- Total marks, percentage, grade and overall pass/fail calculation.
- Separate 40% pass threshold for each subject.
- Multiple student records with class/roll information and class filtering.
- Current-result and class/all-record print-to-PDF flows using the browser print dialog.
- Client-side JSON export.
- Browser-local persistence; records remain on the same browser/device and are not synchronized to a server.

The grade scale and pass rule are implementation details, not an endorsement for official institutional grading. Schools must confirm their own policy before relying on results.

## Technology and implementation
| Area | Confirmed evidence |
|---|---|
| Original application | HTML, CSS and vanilla JavaScript in a single-page browser application |
| Persistence | Browser localStorage |
| Export | Client-side JSON export |
| Reports | Browser print stylesheet / print-to-PDF |
| Backend | None identified; app is designed for offline/local use |

The portfolio demo is a separate preview/presentation asset in the owner's profile repository. It does not connect to the student's source repository or any cloud backend.

## Verification and limitations
- **Completed:** External README and `index.html` inspected; portfolio demo and case-study page inspected.
- **Pending:** Confirm exact student contribution and the user's mentoring/guidance role; test original app across browsers and verify storage/export/print edge cases.
- **Privacy:** Student records are stored locally in the browser. Avoid entering real student personal data into public/shared devices or screenshots.
- **Not claimed:** Cloud sync, central database, institution-approved grading, or sole authorship by the portfolio owner.

## Portfolio positioning
Include only under a clearly labelled student-built / guided-work section. It demonstrates educational problem-solving and mentorship/showcase context, not a personal solo project unless a specific original contribution is independently evidenced.

## Relationships
- Part of the wider student-project and mentorship showcase.
- Portfolio case study and demo are presentation assets, not separate projects.

## Additional static source review — 2026-12-25

Reviewed the current student-owned `index.html` implementation.

- The calculation path checks that at least one subject exists and validates finite positive maximum marks plus obtained marks within the subject maximum. Individual subject pass/fail is calculated separately from the overall grade.
- Saved student records are persisted in browser localStorage. The save/list/report paths parse stored JSON without a protective try/catch or schema migration, so malformed or manually edited storage can prevent records from rendering or being saved.
- Storage writes are not consistently guarded against quota/security exceptions. Record IDs use `Date.now()`, so rapid saves can theoretically collide.
- Student names and other saved record values are inserted into DOM table cells using `textContent` in the inspected records list, while subject names are HTML-escaped in the result breakdown. This is a positive output-encoding choice in those paths.
- The calculator's grade thresholds and 40% per-subject pass policy are implementation choices, not a verified school/board policy. Institutions must configure or confirm their own grading rules before using it for official decisions.

**Attribution boundary remains unchanged:** External student-owned project; exact user contribution is unknown and must not be described as sole authorship. **Verification boundary:** Static source review only; no browser, numeric regression, print/PDF or storage-corruption tests were run.
