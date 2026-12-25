# Expense Tracker

## Canonical identity

- **Repository:** [AliShah1029384756/expense-tracker](https://github.com/AliShah1029384756/expense-tracker)
- **Live preview:** [HTML Preview](https://htmlpreview.github.io/?https://github.com/AliShah1029384756/expense-tracker/blob/main/index.html)
- **Project type:** Browser-based frontend application
- **Primary domain:** Personal finance / expense tracking
- **Role:** Small standalone practice application; not a banking integration or accounting platform.

## Purpose

Record income and expenses, calculate totals and net balance, categorize transactions, and review a locally stored transaction history.

## Verified implementation

Source inspected: `index.html`, `app.js`, and `style.css`.

- Add income and expense transactions with a description, positive amount, type and category.
- Categories: General, Food, Transport, Shopping, Bills, Health, Salary and Other.
- Calculate total income, total expenses and net balance (income minus expenses).
- Display transaction description, category, date and signed amount.
- Sort transaction history newest-first by creation timestamp.
- Delete individual transactions or clear all after confirmation.
- Show an empty-state message when there are no transactions.
- Submit using Enter from the description or amount field.
- Persist the transaction array as JSON in localStorage under `expense_tracker`.
- Format amounts with a hard-coded dollar sign and two decimal places.
- The page uses Google Fonts Syne and Inter; CSS includes a transaction-entry fade animation.

## Technology and architecture

| Layer | Verified technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3, including embedded page-level styles |
| Logic | Vanilla JavaScript |
| Persistence | Browser localStorage API |
| Browser integration | DOM APIs, event listeners, event delegation and confirm dialog |
| Typography | Google Fonts: Syne and Inter |

No framework, backend, remote database, banking API, authentication, package manifest, build system, automated tests or CI/CD configuration was found in the inspected repository. No specific IDE/editor is identified.

```text
HTML dashboard and transaction form
       ↓
Vanilla JavaScript transaction array
       ↓
Validation + totals + history rendering
       ↓
JSON persistence ↔ browser localStorage
```

## Quality and risk observations

Static source observations; runtime reproduction has not been performed:

1. **Unsafe rendering:** Transaction descriptions and categories are interpolated into `innerHTML`. User-controlled text should be rendered safely to avoid HTML/script injection.
2. **Monetary precision:** Amounts are calculated with JavaScript floating-point numbers. A financial app should use integer minor units or a decimal arithmetic approach.
3. **Currency assumption:** The dollar sign is hard-coded; no currency selection, locale handling or conversion exists.
4. **Validation:** Invalid description/amount only moves focus to an input; there are no accessible inline error messages. The amount check does not explicitly reject every non-finite value.
5. **No edit workflow:** Existing transactions can be deleted but not edited.
6. **No analytics/filtering:** Monthly charts, category/date filters, reports and export are not implemented.
7. **Potential ID collision:** IDs use `Date.now()`; two records created in the same millisecond could theoretically collide.
8. **Local-only storage:** Clearing browser data can erase records. There is no account, sync, backup, import/export or recovery.
9. **Mobile behavior unverified:** The form row uses three columns and there are no dedicated narrow-screen rules. Mobile readiness must be tested rather than assumed.
10. **No automated tests:** Calculation, validation, persistence, deletion, accessibility and security are not covered by a test suite in this repository.

This is a learning/demo project, not a substitute for a reliable accounting or financial record system.

## Provisional evaluation

| Dimension | Assessment |
|---|---|
| Technical complexity | Beginner to lower-intermediate frontend |
| Feature scope | Useful small CRUD-style finance dashboard |
| Completion | Core add, list, delete and clear flows implemented |
| UX | Dashboard summary, categories and transaction history; mobile QA pending |
| Reliability | Local persistence exists; numeric precision and validation need improvement |
| Security | Unsafe HTML interpolation is a notable concern |
| Documentation | README expanded and verified against source |
| Portfolio readiness | Supporting project, not a flagship |

**Portfolio position:** Supporting project. It demonstrates transaction modeling, array calculations, form validation, dynamic rendering and browser persistence. It should not be described as a full personal-finance platform, bank-connected app or production accounting system.

No numerical score or final rank is assigned. Complexity, completion, quality and portfolio readiness remain separate evaluation dimensions.

## Recommended next steps

1. Render transaction text safely.
2. Adopt precision-safe monetary calculations and currency-aware formatting.
3. Improve validation and accessible feedback.
4. Add editing, filters and date/category reports if scope warrants them.
5. Add export/backup and robust mobile layouts.
6. Test transaction calculations, edge cases, persistence and deletion in a browser.

## Evidence and status

- README expanded after inspecting all three application source files.
- README read-back verified after commit.
- No application source code was changed.
- No runtime, mobile, accessibility or security test is claimed.
- No license file was identified; unrestricted reuse should not be assumed.

**Documentation status:** README expanded and verified.  
**Audit status:** Static source review complete; runtime/mobile QA pending.  
**Classification:** Supporting project.
## Focused source re-audit — 25 December 2026

Re-read the current `app.js` and confirmed the following source-level issues:
- Transaction description is interpolated into `li.innerHTML`, so user-entered text can be interpreted as markup. Replace this with DOM nodes and `textContent`.
- The amount check uses `isNaN(amount)` and `amount <= 0`; it does not explicitly require `Number.isFinite(amount)`. A robust numeric boundary should reject non-finite values and use integer minor units for currency.
- The transaction ID and `createdAt` are obtained from separate `Date.now()` calls. This can produce slightly different timestamps; ID collision is also theoretically possible when multiple entries are created in one millisecond.
- Stored localStorage JSON is parsed at startup without a recovery path for malformed or manually edited data. A corrupt value can prevent the app from initializing.

No source files were changed. Static review only; browser/XSS tests were not run.
