# Retail Management System — C# WinForms and Oracle Coursework

> **Record status:** README and source inventory inspected; database/runtime and security validation outstanding.  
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

- Multiple forms contain hard-coded Oracle connection credentials. They are intentionally not reproduced here; rotate any credentials that may have been used beyond local testing.
- The inspected Seller login handler checks whether a seller name exists but does not validate the entered password.
- Admin login uses hard-coded credentials.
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


## Security remediation update — 24 December 2026

- Replaced hard-coded Oracle connection strings in current source with the local `ORACLE_CONNECTION_STRING` environment variable; checked-in `App.config` now contains placeholders only.
- Admin login now reads `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` from the local process environment. Seller login query now checks both username and password.
- Seller passwords are still stored/compared as plain text in this coursework implementation. This is not production authentication.
- README now documents local-only configuration and warns that previously committed credentials must be rotated/revoked if they were ever valid.
- **Pending:** confirm credential rotation/revocation where applicable, inspect Git history, compile/run against a disposable Oracle database and verify all forms. No build/runtime test is claimed.
