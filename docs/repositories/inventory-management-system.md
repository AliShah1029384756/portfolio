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
- The tracked `customer.txt` and `shopkeeper.txt` files contain personal-looking sample fields (including contact and health-related information). Their authenticity is **Unknown — owner confirmation required**; do not assume they are synthetic. If they are real or uncertain, replace them with clearly fabricated fixtures and assess Git-history cleanup.
- Environment-based credential comparison is still basic coursework authentication, not production security.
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

- Read-only inspection of tracked `customer.txt` and `shopkeeper.txt` found person-like names, contact/location fields, a health-related field and password-like values. Exact values are not reproduced here.
- Their synthetic/real status is unknown. Do not treat these as safe demo fixtures until confirmed. If real or uncertain, replace with clearly fabricated fixtures, remove contact/health values, assess Git-history cleanup, and rotate any password-like values that were ever used.
- **Owner confirmation required before changing these files.** No data-file contents were modified in this pass.
