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

- The README documents a fixed default administrator credential; it is not reproduced here.
- This credential pattern is not secure authentication and must not be reused in a real service.
- File-based storage and local coursework workflows are not a production inventory backend.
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
