# Student Management System — C++ Coursework

> **Record status:** README and folder contents inspected; build/runtime QA and attribution remain outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Student%20Management%20System  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-student-management/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-student-management.html

## Identity and attribution

- **Deliverable:** C++ console application and report for OOP / Software Engineering coursework.
- **Individual/team contribution:** **Unknown — verify**.

## Verified scope

The folder README describes:
- Student-record viewing.
- Student-record insertion.
- Student-record update.
- C++ source file `final-1.cpp`.
- A PDF project report.

## Technology

- C++.
- Console application.
- g++ build/run instructions in the README.

## Browser preview boundary

The portfolio preview uses fictional sample records and browser-local storage. It is not the original C++ executable and is not connected to a university database.

## Remaining verification

1. Review the project report for assignment scope and team attribution.
2. Build and run the C++ source.
3. Test record insertion, viewing, update, invalid input and persistence behavior.
4. Verify that the browser adaptation does not overstate original functionality.
5. Confirm academic term and individual contribution.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for the documented feature scope; implementation quality and attribution remain to be verified.

## Change log

- 2026-12-23 — Initial record created from README and folder inventory.

### Archive README cross-check — 25 December 2026

The current archive README describes a C++ console application for student-record viewing, insertion and update, with a project report PDF. The separate browser preview is a sample-data adaptation, not the original executable. This source check does not establish individual/team authorship, course term, or successful runtime behavior; verify these before using it as personal achievement evidence.

### Direct C++ source audit — 25 December 2026

Inspected `final-1.cpp` directly. The implementation is a fixed-size, in-memory student-record exercise with a menu for viewing/inserting/updating records and queries over sections, course codes, CGPA and marks. The source initializes 100 sample slots using pseudo-random values and assigns fixed roll-number/course/section ranges; it is not connected to a real student database.

Static findings and correctness risks:

- **No persistence:** records live only in arrays during one process. Insertions and edits are lost when the program exits; no file/database read or write is implemented.
- **Fixed capacity and unsafe indexing:** arrays have 101 elements and are intended for indices 0–100, but several input paths accept unchecked roll numbers (insert and individual-field edits) or accept 101 (full-record alter). Values outside the valid range can access memory out of bounds. The view path restricts to 1–100, while other paths are inconsistent.
- **Highest-CGPA logic is incorrect:** the loop compares against and overwrites `cgpa[1]` while scanning, rather than maintaining a separate maximum and matching roll number. It can corrupt the first student's CGPA and report an incorrect student/value.
- **Lowest-CGPA loop has an out-of-bounds read:** the loop reaches index 100 but compares `cgpa[i+1]`, reading index 101 beyond the array. It also resets `cgpa[1]` to a hard-coded 2, changing the stored sample value.
- **Mid-term filter stops early:** option 8 prints the first matching student and immediately breaks, despite the menu promising students with marks below 50.
- **Input validation is incomplete:** menu choice uses numeric extraction without recovery for non-numeric input; several record and marks update paths accept unbounded values. CGPA, semester, section, course and marks are not consistently range-checked. Failed stream extraction can leave the input stream unusable.
- **Record semantics are weak:** insertion overwrites an array slot without checking whether a record already exists; there is no explicit record-existence flag, so default/empty slots and initialized sample slots are not distinguished reliably.
- **Random sample data:** `rand()` is used without a visible seed, producing pseudo-random demonstration marks/CGPAs. Results are not deterministic across all runtime environments and are not genuine student data.
- **Menu/control-flow issue:** the repeat prompt is shown after each operation; selecting exit (16) does not leave the loop immediately, but reaches the repeat prompt first. The outer loop and final exit check make the exit path awkward and can cause another iteration depending on the response.
- **Query/reporting defects:** section/course reports use hard-coded index ranges that do not fully align with the initial assignment ranges (boundary gaps/overlaps). Highest/lowest and filtering functions should be independently tested before trusting their output.
- **Platform dependency:** `system("pause")` is Windows-specific; the README's generic g++ command may therefore not work unchanged on non-Windows environments.

The source-level findings above are static inspection, not runtime-observed results. No compilation, execution, memory-safety test or numerical regression test was performed. The PDF report was present in the repository, but its academic scope/team attribution was not established in this pass; no report claims are inferred from its filename. Individual contribution remains unconfirmed.
