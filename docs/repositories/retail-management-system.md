# Retail Management System — C# WinForms and Oracle Coursework

> **Record status:** Current source remediation and README correction verified; credential-history/rotation and database/runtime validation remain outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Retail%20Management%20System  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-retail-management/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-retail-management.html

## Identity and attribution

- **Deliverable:** Retail management desktop application for Database Systems coursework.
- **Individual/team contribution:** **Unknown — verify**.

## Product summary

A C# Windows Forms application using Oracle Managed Data Access for category, product and seller administration and sales/billing workflows.

## Verified source scope

- Splash/loading and Admin/Seller role selection.
- Category listing, add, update and delete.
- Product listing, category filtering, add, update and delete.
- Seller listing, add, update and delete.
- Sales cart with product selection and line totals.
- Bill record creation, bill history and print preview.

## Technology

- C#.
- .NET Framework 4.7.2.
- Windows Forms.
- Oracle Managed Data Access.
- Entity Framework package/configuration references.

## Important source and security qualifications

- Current forms read the database connection from the local `ORACLE_CONNECTION_STRING` environment variable; checked-in `App.config` contains placeholder values only.
- Admin credentials are read from local `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` environment variables.
- Seller login now validates both the entered username and password in its database query.
- Seller passwords are still stored/compared in plain text; this is not production-grade authentication. Rotate/revoke any Oracle credential that was ever valid and inspect Git history.
- Some handlers have inconsistent Oracle parameter names and connection cleanup; database behavior requires runtime validation.
- An HTML/CSS/JavaScript scaffold labelled EduConnect is unrelated legacy material and is not part of this Retail Management System project.
- Do not present the archived application as production-ready authentication or a secure commercial retail platform.

## Browser preview boundary

The portfolio browser preview uses fictional sample records and localStorage. It does not execute C#/WinForms or connect to Oracle; role selection is a UI preview only.

## Remaining verification

1. Rotate/revoke exposed database credentials and remove hard-coded secrets.
2. Configure a disposable Oracle database and validate schema compatibility.
3. Repair authentication, parameter binding and connection lifecycle.
4. Build in a compatible Windows/.NET/Oracle environment.
5. Confirm group attribution and course requirements.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for documented workflows; low for secure runtime and database correctness until repaired and tested.

## Change log

- 2026-12-23 — Initial record created from README and source inventory.
- 2026-12-25 — Reconciled the record with current source: environment-based Oracle/Admin configuration and Seller username+password validation are present; plain-text Seller password storage and runtime/history checks remain.


## Security remediation update — 24 December 2026

- Replaced hard-coded Oracle connection strings in current source with the local `ORACLE_CONNECTION_STRING` environment variable; checked-in `App.config` now contains placeholders only.
- Admin login now reads `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` from the local process environment. Seller login query now checks both username and password.
- Seller passwords are still stored/compared as plain text in this coursework implementation. This is not production authentication.
- README now documents local-only configuration and warns that previously committed credentials must be rotated/revoked if they were ever valid.
- **Pending:** confirm credential rotation/revocation where applicable, inspect Git history, compile/run against a disposable Oracle database and verify all forms. No build/runtime test is claimed.

### Archive README cross-check — 25 December 2026

The current archive README documents a C# WinForms/Oracle coursework app with category, product and seller administration plus sales, bills and print preview. It also explicitly identifies an HTML/CSS/JS scaffold labelled EduConnect in this folder as unrelated legacy material; do not attribute that scaffold or its features to the Retail Management System. README-level feature coverage does not establish the user's individual contribution or successful database runtime. Existing security limitations (including plaintext Seller passwords) remain.
