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

### Direct C# source audit — 25 December 2026

Inspected Project.csproj, Program.cs, Login.cs, Seller.cs, Category.cs, Product_Form.cs, Selling.cs and App.config. The project targets .NET Framework 4.7.2 with Windows Forms and Oracle Managed Data Access. Entity Framework packages/provider configuration are present, but inspected form workflows use direct ODP.NET SQL commands; actual EF-based data access was not established.

Static source findings:

- **Startup bypasses login:** Program.Main() launches Selling directly. Form1 splash and Login role selection are not the configured startup path, so the documented Admin/Seller authentication flow is not enforced by normal application startup.
- **Plaintext seller credentials:** Login queries Seller by Name and Password; Seller CRUD writes the password directly. No password hashing or secure credential handling is implemented.
- **Seller update parameter-name mismatch:** UPDATE placeholders are :Name, :Age, :MobileNo, :Password and :ID, but OracleParameter names are SellerName, SellerAge, SellerMobileNo, SellerPassword and SellerID. Default positional binding may align values by order, but the code relies on binding mode/order; explicitly set BindByName and use matching names.
- **Delete parameter mismatch:** Seller delete SQL uses :Id while parameter is named SellerId. With default positional binding the single value may bind, but name-based binding can fail; make placeholder and parameter names consistent.
- **Connection lifecycle:** Category.populate(), Product_Form.FillCategory()/populate() and Selling.populate()/FillCategory() open shared connections without finally/disposal protection. Add/update/delete handlers often close only on success. Exceptions can leave connections open and break subsequent actions. Seller uses try/finally more consistently.
- **Product form validation:** add/update parse IDs and quantities with int.Parse; malformed input throws and is only shown as a generic exception. No consistent positive-ID, nonnegative quantity, decimal-price or category validation exists. Price is passed as text with a comment that the database column is VARCHAR, so numeric range/precision is not guaranteed.
- **Product category filter:** searchcategory_SelectionChangeCommitted reads selectcategory.SelectedValue rather than the searchcategory selection, so the selected filter may not match the user's choice. Category selection handlers are otherwise empty.
- **Grid selection assumptions:** Category and Product grid click handlers index SelectedRows[0] and fixed cell positions without checking row index/selection; header clicks or no selected row can throw.
- **Sales cart/data-grid issue:** Selling.populate() binds OrderDGV to a query returning only Name and Quantity. AddProductbtn_Click() then adds a row with cart-only columns (ID, ProductNameColumn, QuantityColumn, PriceColumn, TotalColumn). A data-bound grid generally cannot accept Rows.Add(), and the queried source does not contain those columns. Product selection and cart should use separate grids/data sources.
- **Sales arithmetic:** price and quantity use int parsing and int multiplication; fractional prices are unsupported and large totals can overflow. Cart state and total are held only in memory.
- **Inventory/order integrity:** the inspected selling workflow does not decrement product stock or save individual bill line items. Bill insert stores ID, name, date and amount only. No transaction ties cart details, stock changes and bill creation together.
- **Bill validation:** handler checks only that Bill ID is non-empty. It does not verify cart contents, validate amount/date/name fields, or prevent a bill from being created without persisted line details.
- **Category CRUD:** SQL uses parameters, but add/update/delete and populate() have no consistent finally/disposal path. Grid selection is assumed. Database exceptions are displayed directly.
- **Configuration:** App.config retains a placeholder Oracle connection string while forms use ORACLE_CONNECTION_STRING. No verified schema/migration/seed file was identified in this inspected source set.
- **Scope boundary:** the separate EduConnect HTML/CSS/JS scaffold in this directory remains unrelated legacy material and is not part of this C# retail application.

These are static code-review findings and inferred risks, not observed runtime failures. No Visual Studio/MSBuild build, Oracle schema/connection, authentication, CRUD, cart, bill or print test was performed. Individual/team contribution remains unconfirmed; no production-readiness claim is justified.
