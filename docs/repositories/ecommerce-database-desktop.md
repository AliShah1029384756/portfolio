# E-Commerce Database — C# WinForms and Oracle Coursework

> **Record status:** README and source-repair notes inspected; database/runtime validation outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/ECommerce%20Database  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-ecommerce-database/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-ecommerce-database.html

## Identity and attribution

- **Deliverable:** Desktop e-commerce management coursework application.
- **Course label:** Database Systems.
- **Individual/team contribution:** **Unknown — verify**.

## Product summary

A Windows desktop application for managing product categories, sellers, products and sales/billing workflows through a C# WinForms interface connected to Oracle.

## Verified source scope

The README identifies:
- Login with Admin/Seller role selection.
- Category listing and CRUD.
- Seller listing and CRUD.
- Product listing, category filter/search and CRUD.
- Selling workflow with category-filtered products, cart line totals and bill creation.
- Bill history and print preview.

## Technology

- C#.
- Windows Forms.
- .NET Framework 4.7.2.
- Entity Framework 6 package/configuration references.
- Oracle Managed Data Access.

## Important source and security qualifications

- The archive was missing `Product_Form.cs` despite a project reference. A reconstructed code-behind was added and explicitly labelled as a compatibility repair, not recovered original author code.
- The reconstructed form has not been validated against a live Oracle schema.
- Other archived forms contain hard-coded database connection details. Credentials are intentionally not repeated here; rotate any credentials that may have been used outside local testing.
- The inspected Seller login handler does not verify the entered password.
- Do not present the application as secure production authentication or a production e-commerce platform.

## Browser preview boundary

The browser preview uses fictional data and local browser storage. It does not execute C#/.NET, connect to Oracle, provide real authentication or process payments. Its CRUD behavior is illustrative.

## Remaining verification

1. Review and remove/rotate all exposed connection details before any execution.
2. Configure a disposable Oracle database with the expected schema.
3. Validate the reconstructed Product form and all CRUD handlers.
4. Repair authentication and database parameter/connection handling.
5. Build with a compatible Windows/.NET/Oracle environment.
6. Confirm group attribution and original coursework scope.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for UI/workflow scope; low for database correctness and security until repaired and tested.

## Change log

- 2026-12-23 — Initial record created from README and source-repair notes.


## Security remediation update — 24 December 2026

- Replaced hard-coded Oracle connection strings in current source with the local `ORACLE_CONNECTION_STRING` environment variable; checked-in `App.config` now contains placeholders only.
- Admin login now reads `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` from the local process environment. Seller login query now checks both username and password.
- Seller passwords are still stored/compared as plain text in this coursework implementation. This is not production authentication.
- README now documents local-only configuration and warns that previously committed credentials must be rotated/revoked if they were ever valid.
- **Pending:** confirm credential rotation/revocation where applicable, inspect Git history, compile/run against a disposable Oracle database and verify all forms. No build/runtime test is claimed.
