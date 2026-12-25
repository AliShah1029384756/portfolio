# Inventory Management System — C++ OOP Coursework

> **Record status:** README and folder structure inspected; build/runtime QA remains outstanding.  
> **Primary category:** University & Coursework  
> **Source folder:** https://github.com/AliShah1029384756/university-course-projects/tree/main/Inventory%20Management%20System  
> **Browser adaptation:** https://alishah1029384756.github.io/AliShah1029384756/demos/university-inventory/  
> **Case study:** https://alishah1029384756.github.io/AliShah1029384756/projects/university-inventory.html

## Identity and attribution

- **Deliverable:** Role-based inventory management application for OOP coursework.
- **Individual/team attribution and exact contribution:** **Unknown — verify**.

## Product summary

A file-based C++ console application with Administrator, Shopkeeper and Customer workflows. It uses local text files rather than a database.

## Verified source scope

- Administrator operations for shopkeeper, customer and product records.
- Shopkeeper registration/sign-in and management of own products.
- Customer registration/sign-in, wallet amount entry, product browsing and cart handling.
- Cart quantity changes, item removal and checkout.
- Bill summary includes 2% sales tax and fixed 200 delivery charges, as documented in the README.
- Checkout includes stock and cash validation.
- Plain-text data files for shopkeepers, customers, products and cart state.
- OOP concepts listed include inheritance, virtual functions, polymorphism, static members, operator overloading and friend functions.

## Technology

- C++.
- Visual Studio C++ project/solution.
- File-based persistence with plain text files.
- Console runtime according to the README.

## Security and limitations

- The current source no longer contains a fixed default administrator login. It reads `IMS_ADMIN_USERNAME` and `IMS_ADMIN_PASSWORD` from local environment variables and denies administrator access when they are not configured.
- Both current repository README files document this local-only setup and no default credential.
- File-based storage and local coursework workflows are not a production inventory backend.
- The tracked `customer.txt` and `shopkeeper.txt` files were confirmed by the owner as dummy data. The current tree now contains clearly synthetic fixtures with reserved `example.com` email addresses and non-personal placeholder contact/address values. Older commits may retain the former dummy rows; history cleanup is separate and has not been performed.
- Customer and shopkeeper passwords are currently stored in plain text in the local text files and compared directly during sign-in. This is confirmed in `IMS.cpp`; do not use real accounts or real/reused passwords.
- Administrator credentials are environment-configured, but customer/shopkeeper authentication is not production-secure. Password hashing and a compatible storage-format migration have not been implemented.
- Build/runtime correctness and data-file recovery behavior remain unverified.

## Browser preview boundary

The portfolio demo uses fictional data and local in-memory state. It does not execute the original C++ application or provide secure authentication.

## Remaining verification

1. Build the Visual Studio solution and verify the documented console entry point.
2. Test all three role workflows, CRUD, cart, stock validation and checkout.
3. Verify file persistence, malformed-file recovery and ID uniqueness.
4. Check arithmetic, tax and delivery-charge rules.
5. Confirm coursework team/individual attribution.

## Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for documented scope; build/runtime correctness and security require verification.

## Change log

- 2026-12-23 — Initial record created from README and folder inventory.
- 2026-12-25 — Reconciled the security section with current `IMS.cpp` and README files; no default admin credential is present in the current source.


## Security remediation update — 24 December 2026

- Removed the hard-coded `admin/admin` administrator comparison from the current C++ source.
- Administrator credentials are now read from local `IMS_ADMIN_USERNAME` and `IMS_ADMIN_PASSWORD` environment variables; access fails when they are not configured.
- Removed the default credential disclosure from both repository README files and documented the local coursework-only configuration.
- **Pending:** compile and test the updated C++ application, verify Windows/Visual Studio environment setup and confirm no default credential remains in any current tracked file. This is basic coursework authentication, not production security.


## P0 data-file review — 25 December 2026

- Read-only inspection found person-like sample fields in `customer.txt` and `shopkeeper.txt`; exact values were not copied into this archive.
- The owner confirmed the records were dummy data. Both files have since been replaced in the current tree with clearly synthetic demo fixtures, and both repository README files now state the demo-only boundary.
- **Current-tree privacy concern: remediated.** Older Git commits may still contain the former dummy rows; history cleanup remains a separate, approval-gated decision.


- 2026-12-25 — Owner-confirmed dummy records replaced with clearly synthetic fixtures; README boundaries and archive status updated. Plain-text password storage and Git-history review remain separate limitations.


- 2026-12-25 — Source-level fixture compatibility check: both deserializers expect 11 pipe-delimited fields; the new synthetic rows preserve that shape. Runtime validation remains outstanding.


## Password-storage source review — 25 December 2026

- `Person::toStorageRow()` serializes the password field directly into each customer/shopkeeper record; `fromStorageRow()` reads it back, and sign-in compares the entered password directly with the stored value.
- The checked-in records are synthetic, but this storage design would expose real user passwords if real accounts were used. Treat this as a coursework-only implementation and never populate it with real credentials.
- A future fix needs a deliberate password-hashing approach and migration plan for existing text records, followed by compile/runtime tests. No untested authentication rewrite was made in this pass.

### Archive README cross-check — 25 December 2026

The current README describes a Visual Studio C++/WinForms-style coursework application with Administrator, Shopkeeper and Customer workflows, file-based persistence, product/cart/checkout operations and OOP concepts. The README explicitly says group roll numbers should be added before final submission, so group attribution is plausible but the actual members and the user's contribution are not verified. Existing source review also confirms plaintext password persistence; keep this labelled coursework-only and do not use real credentials.

### Direct C++ source audit — 25 December 2026

Inspected `IMS.h`, `IMS.cpp` and `MyForm.cpp`. The source supports the README's three-role workflow and OOP structure. Additional implementation findings:

- **Plain-text credentials:** customer/shopkeeper passwords are written into pipe-delimited text rows and compared directly during login. The admin environment-variable check also compares plaintext values. This remains coursework-only, not secure authentication.
- **Unescaped storage delimiter:** user-entered names, descriptions, addresses and other text fields are serialized with `|` separators without escaping. A field containing that character shifts columns on reload; newline characters can also split a record. No robust schema/version or escaping layer is present.
- **Malformed-file handling:** product and cart deserializers call `stoi`/`stod` without local exception handling. A malformed numeric field can throw during `loadAll()`; `main` catches the exception only at the outermost level and terminates the application rather than skipping/recovering the bad row. Numeric ID suffix parsing also uses `stoi` without overflow handling.
- **Persistence error handling:** save functions open files with truncation and write rows but do not check whether the file opened or whether writes completed. A path/permission/disk error can therefore leave data unsaved or risk truncation without a clear user-facing failure.
- **Checkout address:** checkout prompts for a shipment address but explicitly discards it. No order/shipment record is created, so the address is not retained and this is not a delivery-management workflow.
- **Cart/stock behavior:** adding an item merges quantities without immediately checking the combined quantity against stock; checkout later revalidates stock and blocks an over-stock cart. Updating a cart item bounds the new quantity by current stock. The final checkout stock check is present, but there is no transaction/locking layer for concurrent users or multiple running instances.
- **Wallet and order persistence:** wallet cash is entered at login and held only in the current session. Checkout reduces that in-memory value; there is no persisted wallet ledger, order history or payment integration.
- **Input/business validation:** prompts enforce non-empty text and numeric ranges in many flows, but names/emails/contacts are not format-validated, and usernames are compared case-sensitively. Product price/quantity may be zero. No currency, rounding policy or configurable tax/delivery rules are defined beyond the fixed coursework values.
- **ID width:** ID formatting uses `setw(4)` / `setw(2)` as minimum widths, not hard maximums. IDs will grow beyond the documented four-digit shape once the serial exceeds 9999; category codes are currently constrained by the five-option menu.
- **Deletion relationships:** deleting a shopkeeper also deletes their products; deleting a customer removes their cart; deleting a product removes cart references. These are explicit source behaviors, but there is no order-history/audit trail to preserve deleted relationships.
- **Platform boundary:** `MyForm.cpp` uses Windows headers, `AllocConsole` and `freopen_s`; the documented Visual Studio/Windows build path is consistent with this entry point. A Linux build should not be assumed without a platform-specific entry-point change.

These are static source-review observations and inferred edge cases, not runtime-observed failures. No Visual Studio compilation, interactive run, malformed-file test or checkout regression test was performed. Individual/team attribution also remains unconfirmed; the source still contains placeholder roll-number comments.
