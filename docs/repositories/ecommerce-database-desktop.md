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
- Current forms read the Oracle connection from local `ORACLE_CONNECTION_STRING`; checked-in `App.config` contains placeholder values only.
- Admin login reads `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` from the local process environment.
- Seller login now checks both username and password. Seller passwords are still stored/compared in plain text; this is coursework-only, not production authentication.
- Rotate/revoke any Oracle credential that was ever valid and inspect Git history; current-tree cleanup does not erase prior commits.
- Do not present the application as secure production authentication or a production e-commerce platform.

## Browser preview boundary

The browser preview uses fictional data and local browser storage. It does not execute C#/.NET, connect to Oracle, provide real authentication or process payments. Its CRUD behavior is illustrative.

## Remaining verification

1. Confirm rotation/revocation of any previously valid Oracle credentials and inspect Git history.
2. Configure a disposable Oracle database with the expected schema.
3. Validate the reconstructed Product form and all CRUD handlers.
4. Validate the environment-based Admin/Seller authentication, parameter binding and connection lifecycle.
5. Build with a compatible Windows/.NET/Oracle environment.
6. Confirm group attribution and original coursework scope.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for UI/workflow scope; low for database correctness and security until repaired and tested.

## Change log

- 2026-12-23 — Initial record created from README and source-repair notes.
- 2026-12-25 — Reconciled original security cautions with current source remediation; credential history/rotation and runtime checks remain pending.


## Security remediation update — 24 December 2026

- Replaced hard-coded Oracle connection strings in current source with the local `ORACLE_CONNECTION_STRING` environment variable; checked-in `App.config` now contains placeholders only.
- Admin login now reads `COURSEWORK_ADMIN_USERNAME` and `COURSEWORK_ADMIN_PASSWORD` from the local process environment. Seller login query now checks both username and password.
- Seller passwords are still stored/compared as plain text in this coursework implementation. This is not production authentication.
- README now documents local-only configuration and warns that previously committed credentials must be rotated/revoked if they were ever valid.
- **Pending:** confirm credential rotation/revocation where applicable, inspect Git history, compile/run against a disposable Oracle database and verify all forms. No build/runtime test is claimed.

### Archive README cross-check — 25 December 2026

The current archive README documents a C# WinForms desktop e-commerce management coursework app using .NET Framework 4.7.2, Entity Framework 6 and Oracle Managed Data Access. Described workflows include Admin/Seller login, category and seller CRUD, product CRUD/filtering, cart, bill creation/history and print preview. The archive also documents a reconstructed Product_Form code-behind; that repair is explicitly not recovered original author code and has not been verified against a live Oracle schema. Individual contribution and group attribution remain unconfirmed.
