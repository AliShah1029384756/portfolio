# TACO DE PARIS — Website 01

> **Record status:** Repository-inspected; live behavior and stakeholder acceptance require a fresh release check.  
> **Primary category:** Client, Friend & Community Deliverables  
> **Canonical repository:** https://github.com/AliShah1029384756/taco-de-paris-website  
> **Project location:** Repository root  
> **Live website:** https://alishah1029384756.github.io/taco-de-paris-website/

## 1. Identity, ownership and delivery context

- **Deliverable:** Original TACO DE PARIS restaurant website (Website 01).
- **Recipient / stakeholder:** TACO DE PARIS, Málaga, Spain.
- **Creator role:** Website design and development by the user, based on the project context.
- **Relationship to Website 02:** A distinct earlier website experience. Website 02 is maintained in the separate `website-02/` directory and must not replace or be merged into this record.
- **Lifecycle:** Published as a static GitHub Pages website; current stakeholder selection/acceptance and maintenance responsibility: **Unknown — verify**.
- **Ranking:** Not assigned.

## 2. Product summary

A mobile-first restaurant information and ordering website for a takeaway/delivery business in Málaga. It presents restaurant details, a category-based food menu, service rules and a WhatsApp-based order handoff. It is a static front-end experience rather than an online payment or restaurant-management platform.

## 3. Verified scope and features

The repository README and root source identify:

- Responsive landing page and mobile navigation.
- Spanish / English language selector with remembered preference.
- Restaurant information, opening hours and takeaway/delivery details.
- Category-based menu with product descriptions and EUR prices.
- Cart interactions: add items, adjust quantities, remove items and calculate subtotal.
- Pickup and delivery order types.
- Delivery-only €10 minimum and required delivery address.
- Delivery area stated as within 3 km; delivery fee is confirmed by the restaurant rather than fabricated.
- WhatsApp order summary sent to **+34 622 456 838**.
- Cash/card payment preference; no online payment processing.
- Search/social metadata, Restaurant structured data, `robots.txt` and `sitemap.xml`.
- Keyboard focus styling, skip navigation and reduced-motion support, as described by the README.

## 4. Verified business information encoded in project documentation

- Business: TACO DE PARIS.
- Address: C/ Puerta de Buenaventura, 2, Málaga, Spain.
- Opening schedule: daily, 15:00–07:00 the following day.
- Service: takeaway and delivery; no dine-in.
- Delivery area: within 3 km; €10 minimum for delivery only.
- Pickup: no minimum order.
- Payment preference: cash and card.
- Halal options are stated; no formal certification claim is made.
- WhatsApp: +34 622 456 838.

These are repository-documented business facts, not independently re-confirmed operational details for the current date. Confirm with the restaurant before future content changes.

## 5. Technology and architecture

- HTML, CSS and vanilla JavaScript.
- Static GitHub Pages hosting; no backend, paid API or runtime dependency is described.
- Root files include `index.html`, `styles.css`, `app.js`, `assets/`, `robots.txt` and `sitemap.xml`.
- A GitHub Actions workflow checks JavaScript syntax and required menu/ordering hooks on pushes and pull requests to `main`, according to the README.

## 6. Evidence boundaries

- Source/README evidence supports the implemented feature descriptions.
- A successful build is not required for the static root implementation, but actual device/browser testing was not performed as part of this archive pass.
- Current ordering delivery, menu accuracy, WhatsApp handoff, accessibility, performance and business acceptance: **Unknown — verify**.
- Do not describe this as an online payment gateway, POS, delivery dispatch system or restaurant backend.

## 7. Remaining verification

1. Re-test the complete mobile navigation and cart/order journey on current Android and desktop browsers.
2. Verify all product names, prices, descriptions and availability with the restaurant.
3. Confirm hours, delivery radius, minimum order, address and WhatsApp number before publication changes.
4. Verify language completeness and keyboard/screen-reader behavior.
5. Confirm the latest GitHub Pages deployment and social preview rendering.
6. Record stakeholder approval and ongoing maintenance ownership if available.

## 8. Portfolio relevance

Potential evidence for responsive restaurant websites, bilingual UI, menu data presentation, front-end cart state, form validation, WhatsApp conversion flow, static deployment and stakeholder-specific delivery.

## 9. Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for repository structure and documented feature scope; live operation, content currency, accessibility and stakeholder acceptance still require verification.  
**Potential fit:** Frontend Development, Responsive Web, Small-Business Websites, Static Deployment.

## 10. Change log

- 2026-12-23 — Initial canonical record created after inspecting repository README, root source and Website 02 separation.

## 11. Detailed technology and tooling inventory

| Category | Verified item | Role / evidence | Version |
|---|---|---|---|
| Languages | HTML, CSS, JavaScript | Static restaurant website, styling, menu/cart and ordering interactions; root source files | Browser standards; no language version pinned |
| JavaScript model | Vanilla JavaScript | No application framework is identified in the inspected record | Not applicable |
| Browser storage | localStorage | Language preference and cart state, as described in the source-backed scope | Browser-provided |
| External service | WhatsApp link handoff | Sends a prepared order summary to the restaurant; not a backend order API | External service |
| Hosting | GitHub Pages | Static site hosting | Not applicable |
| CI | GitHub Actions | README documents JavaScript syntax and required-hook checks on push/PR to main | Workflow/runtime version requires workflow-file inspection |
| Developer platform | GitHub | Repository and source management | Not applicable |
| Database/backend | None documented for this static implementation | No server-side order database or payment backend is described | — |
| IDE/editor, design tools, browser test automation | Unknown — verify | No specific local authoring/testing tool established by current record | — |
| Build/package manager | No build step/package manager established | Root static files are served directly; package manifest not established by current record | — |

**Tooling boundary:** This is a static front-end ordering experience with a WhatsApp handoff, not an online payment gateway or restaurant backend. Do not claim React, Node.js, a database or a specific IDE without separate evidence.

## Reconciliation update — 25 December 2026

- Re-fetched the current root README from the canonical repository. It still identifies the root website as Website 01 and describes static HTML/CSS/JavaScript, bilingual Spanish/English UI, cart/subtotal, pickup/delivery rules, WhatsApp handoff, SEO/social metadata and GitHub Actions syntax/hook checks.
- README currently records the restaurant address, operating schedule, service rules and WhatsApp contact. These remain repository-documented values, not independently re-confirmed business operations.
- Website 02 remains isolated in `website-02/`; Website 01 is not to be overwritten or merged.
- No current browser/device journey, restaurant approval or workflow execution was performed in this source reconciliation. Existing runtime and stakeholder checks remain pending.


## Shared CI scope review — 2026-12-25

The repository's current .github/workflows/validate.yml checks JavaScript syntax and required menu/order/SEO/accessibility markers only in the root Website 01 files (app.js, index.html, styles.css, robots.txt, sitemap.xml). It does not inspect the separate website-02/ implementation. A green run of this workflow therefore provides evidence only for the root Website 01 checks, not Website 02 quality or functionality.

The cart implementation escapes dynamic item names and identifiers before inserting cart rows into innerHTML, which is a useful output-encoding control in the inspected path. This does not replace full validation of menu data, order handoff or browser behavior.

**Verification boundary:** Workflow/source inspection only; no Actions run or browser order journey was executed. Website 01 remains separate and unchanged.
