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

### Direct C# source audit — 25 December 2026

Inspected Project.csproj, Program.cs, Login.cs, Seller.cs, Category.cs, Selling.cs, Product_Form.cs and App.config. The project is a Windows Forms .NET Framework 4.7.2 application with Oracle Managed Data Access references. Entity Framework 6 is configured/referenced, but the inspected CRUD forms primarily issue direct ODP.NET SQL commands; the presence of EF packages does not establish that the application uses EF for its data workflows.

Static source findings:

- **Startup bypasses login:** Program.Main() starts Selling directly rather than the splash/login flow. The normal Admin/Seller role-selection screen is not the configured startup path; Login and Form1 exist but are not launched by the current entry point.
- **Admin/Seller access boundary:** Admin credentials are compared against environment variables, while seller credentials are queried from the database in plaintext. Seller passwords remain unhashed; the app is not suitable for real accounts.
- **Seller update parameter mismatch risk:** the UPDATE statement uses placeholders :Name, :Age, :MobileNo, :Password, :ID, while supplied OracleParameter names are SellerName, SellerAge, SellerMobileNo, SellerPassword, SellerID. With ODP.NET default positional binding this may bind by order, but correctness depends on binding configuration/order and needs an integration test; explicitly enable BindByName and match names to avoid ambiguity.
- **Connection lifecycle inconsistent:** several Category/Selling methods call Open() before entering try/finally or close only on success. Exceptions can leave the shared connection open; later actions may fail. Other methods use try/finally more carefully, but patterns differ.
- **Selling grid/cart mismatch:** Selling.populate() binds OrderDGV to a DataTable containing Name and Quantity; AddProductbtn_Click() then calls Rows.Add() and accesses columns ID, ProductNameColumn, QuantityColumn, PriceColumn and TotalColumn. Adding rows to a data-bound grid is unsupported in the usual WinForms binding mode, and the queried source does not supply those cart columns. Use a separate cart data source/grid or explicitly unbind.
- **Price and total arithmetic:** selling price and quantity are parsed as integers, so fractional prices are unsupported. Multiplication uses int and can overflow. Cart total is in-memory only; no currency precision/rounding policy is implemented.
- **Stock/order persistence:** inspected selling and bill handlers do not decrement product stock or persist individual bill line items. A bill stores only ID, name, date and total, not normalized order details.
- **Bill integrity:** bill ID is manually entered and only checked for non-empty text. The handler does not validate a non-empty cart, verify total against persisted lines, or use a transaction covering stock and bill writes.
- **Product repair boundary:** Product_Form.cs is explicitly reconstructed. It uses parameterized commands and basic numeric validation, but assumed table/column names and designer bindings have not been tested against the actual schema. Zero quantity/price are allowed.
- **Category CRUD robustness:** commands are generally parameterized, but populate() has no try/finally; add/update/delete catch exceptions without consistently closing the connection on failure. Grid click handling assumes a selected row exists.
- **Seller validation:** seller add does not validate required fields before insert; update checks empty values but not numeric/mobile formats. Exceptions are displayed directly to users. Plaintext passwords remain a critical limitation.
- **Schema/configuration:** no verified schema/migration/seed script was established in the reviewed files. App.config has a placeholder connection string, while forms read ORACLE_CONNECTION_STRING. EF provider configuration exists, but inspected forms use direct SQL rather than a demonstrated EF context.

These are static code-review findings and inferred integration risks, not observed runtime failures. No Visual Studio/MSBuild compilation, Oracle connection, schema validation, login, CRUD, checkout or print test was performed. Product_Form remains a labelled repair, not recovered original source. Team/individual attribution remains unverified.
