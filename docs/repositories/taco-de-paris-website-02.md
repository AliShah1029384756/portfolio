# TACO DE PARIS — Website 02

> **Record status:** Source-inspected; separate website concept in the shared repository. Fresh mobile/runtime QA and stakeholder selection remain to be confirmed.  
> **Primary category:** Client, Friend & Community Deliverables  
> **Canonical repository:** https://github.com/AliShah1029384756/taco-de-paris-website  
> **Project location:** `website-02/`  
> **Live website:** https://alishah1029384756.github.io/taco-de-paris-website/website-02/

## 1. Identity, ownership and delivery context

- **Deliverable:** TACO DE PARIS — Website 02, a distinct redesigned restaurant website.
- **Recipient / stakeholder:** TACO DE PARIS, Málaga, Spain.
- **Creator role:** Website design and development by the user, based on the project context.
- **Repository relationship:** Shares a GitHub repository with Website 01 but has its own directory, HTML, CSS, JavaScript, cart logic, metadata and deployment path.
- **Purpose:** A separate alternative experience for restaurant review; the restaurant's final selection/acceptance is **Unknown — verify**.
- **Ranking:** Not assigned.

## 2. Product summary

A mobile-first, tourist-oriented restaurant website intended to help local and international visitors quickly understand the menu, prices, location, opening hours and ordering options. The design plan describes an “Urban Editorial / Málaga Street Food” direction and explicitly aims to avoid presenting stock imagery as real restaurant food.

## 3. Verified scope and features

The Website 02 plan and source identify:

- Separate responsive page and mobile navigation.
- Spanish, English and French language controls.
- Six menu categories and a menu dataset planned around 65 products with verified EUR prices.
- Menu category navigation and search.
- Cart drawer with item quantities, subtotal and persistent cart storage.
- Pickup/delivery selection, delivery address validation and WhatsApp order handoff.
- Delivery minimum of €10, delivery area within 3 km and fee confirmation by the restaurant.
- No online payment; cash/card preference is communicated.
- Tourist-facing explanation of French Tacos.
- Restaurant story/location section, Google Maps directions, hours, visitor guide and FAQs.
- Restaurant structured data, canonical URL, Open Graph/Twitter metadata, `robots.txt` and `sitemap.xml`.
- Real shop photograph and original logo are referenced from the parent repository's shared assets.
- The cart translation dictionary in the inspected source includes Spanish, English and French labels.

## 4. Verified business information encoded in the plan/source

- TACO DE PARIS, C/ Puerta de Buenaventura, 2, Málaga, Spain.
- Daily hours: 15:00–07:00 the following day.
- Takeaway and delivery only; no dine-in.
- Delivery area within 3 km; €10 minimum for delivery only.
- Delivery fee is confirmed by the restaurant, not invented by the website.
- Cash and card; no online payment.
- Halal options are mentioned without claiming formal certification.
- WhatsApp: +34 622 456 838.
- Map link: https://maps.app.goo.gl/JDP1Z9PTPxXP8dSb7

These are project-documented business details and should be reconfirmed before future public edits.

## 5. Technology and architecture

- HTML, CSS and vanilla JavaScript.
- Separate files: `website-02/index.html`, `styles.css`, `app.js`, `cart.js`, `robots.txt` and `sitemap.xml`.
- Static GitHub Pages deployment; no backend, online payment integration or paid runtime service is described.
- Shared logo/shop assets are referenced from the parent `assets/` folder to avoid duplication.

## 6. Evidence boundaries

- The source and plan establish the intended feature scope; they do not prove every interaction has passed current device testing.
- The plan calls for complete translation review, mobile QA, accessibility, performance, SEO and launch checks. Completion of every gate must not be assumed from the presence of the code.
- Live cart behavior, all 65 product records/prices, mobile menu, translation completeness, order validation, image loading and stakeholder acceptance: **Unknown — verify**.
- Do not describe the site as a production restaurant backend, payment gateway, order-tracking platform or automated delivery system.

## 7. Remaining verification

1. Test mobile navigation, category tabs, search, product options, cart drawer and keyboard focus.
2. Verify every menu item, price, description and stock state with the restaurant.
3. Test the cart in ES/EN/FR from product selection through WhatsApp handoff.
4. Confirm pickup/delivery rules, address validation and WhatsApp number.
5. Validate social image reachability, canonical URL, structured data and deployed Pages path.
6. Confirm stakeholder review and which website concept the restaurant intends to use.

## 8. Portfolio relevance

Potential evidence for mobile-first front-end product design, multilingual UX, menu/catalogue rendering, client-side cart state, local persistence, input validation, WhatsApp ordering, tourist-oriented content design and SEO/social metadata.

## 9. Ranking

**Overall score:** Not assigned.  
**Confidence:** Medium for the coded structure and documented scope; runtime, content accuracy, translation quality and client acceptance require further evidence.  
**Potential fit:** Frontend Development, Multilingual UX, Responsive Web, Small-Business Digital Products.

## 10. Change log

- 2026-12-23 — Initial separate record created after inspecting Website 02 plan, directory tree, HTML and cart implementation. Website 01 remains a separate canonical project.

## 11. Detailed technology and tooling inventory

| Category | Verified item | Role / evidence | Version |
|---|---|---|---|
| Languages | HTML, CSS, JavaScript | Website UI, responsive styles, menu, cart and ordering behavior; website-02/index.html, styles.css, app.js, cart.js | Browser standards; no language version pinned |
| JavaScript model | Vanilla JavaScript | No application framework is identified in the inspected record | Not applicable |
| Browser storage | localStorage | Persistent cart state is described in the Website 02 source-backed scope | Browser-provided |
| External service | WhatsApp link handoff | Order handoff; not a server-side order-processing API | External service |
| Hosting | GitHub Pages | Static deployment under the website-02/ path | Not applicable |
| Shared assets | Parent repository assets/ | Shared logo/shop image assets are referenced rather than duplicated | Not applicable |
| Database/backend | None documented | No server-side database or payment backend is described | — |
| Build/package manager | No build step/package manager established | Static source structure; package tooling not established by current record | — |
| Developer platform | GitHub | Repository/source management | Not applicable |
| IDE/editor, design tools, browser test automation | Unknown — verify | No specific authoring or automated browser-testing tool is established | — |

**Tooling boundary:** The three-language UI and cart dictionary do not establish complete translation coverage or successful runtime behavior. Do not claim a framework, database, payment integration or specific IDE without evidence.

## Reconciliation update — 25 December 2026

- Re-fetched the parent repository README and confirmed that Website 02 remains a separate experience in `website-02/`, while the repository root remains Website 01.
- Existing source audit records the separate HTML/CSS/vanilla-JavaScript files, cart module, multilingual ES/EN/FR cart labels, local cart persistence and WhatsApp handoff.
- A previous professionalization audit records the source-level mobile-menu and cart-translation fixes as present. This does not close live-device QA, language-switching, persistent-cart or WhatsApp-message verification.
- No client selection/acceptance or production ordering test is claimed.


## Shared CI scope and cart-safety review — 2026-12-25

- The parent repository's current .github/workflows/validate.yml reads only root app.js, index.html and styles.css. It does not run node --check on website-02/app.js or website-02/cart.js, nor does it validate Website 02's HTML, translations, cart rules or metadata. A green parent workflow is not evidence that Website 02 passed CI.
- The Website 02 cart code escapes dynamic item names and IDs before rendering cart rows through innerHTML. Stored cart restoration also applies basic shape/type/range checks and caps the number of restored entries. These are positive source-level controls, not a complete trust boundary or end-to-end test.
- The implementation persists cart data in browser localStorage and hands orders to WhatsApp; it does not create a server-side order record or verify restaurant acceptance. The customer must still confirm availability and delivery fee directly with the restaurant.

**Recommended next technical gate:** Add separate syntax and required-feature checks for both Website 02 JavaScript files, while preserving the root Website 01 checks. Then run mobile browser tests for language switching, cart restore, delivery validation and WhatsApp message content.

**Verification boundary:** Static workflow/source inspection only; no CI run, browser test, WhatsApp order or stakeholder acceptance was performed. Website 01 was not changed.
