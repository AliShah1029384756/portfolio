# CareBridge — Student-Built Healthcare Starter

> **Record status:** README and source tree inspected; PHP/MySQL runtime and security review outstanding.  
> **Original source:** https://github.com/aaa234-design/AI-Online-Doctor-Health-Assistant  
> **Portfolio preview:** https://alishah1029384756.github.io/AliShah1029384756/demos/carebridge/

## Identity and attribution

- **Type:** Student-built project; portfolio registry classifies it as student project / mentored.
- **Creator:** Student developer(s) associated with the source repository; exact names/contributions are **Unknown — verify**.
- **User's role:** Teaching, guidance and project mentorship. This is not an individually authored user project.
- **Domain:** Healthcare-adjacent web application / patient intake.
- **Lifecycle:** PHP/MySQL educational starter; live deployment unknown.
- **Quality ranking:** Not assigned.

## Product summary

CareBridge is a PHP 8+ and MySQL starter for recording patient intake information, symptoms, medical history and manually measured vital signs for later clinician review. It also includes a searchable medicine reference library. It does not diagnose, prescribe or calculate medication doses.

## Verified features from README

- Patient registration with generated patient ID.
- Symptom and medical-history intake.
- Manual temperature and blood-pressure entry.
- Searchable medicine reference information.
- Clinician review queue and status updates.
- Responsive dashboard interface.

## Technology and structure

- PHP 8+, MySQL 8+, Apache, PDO MySQL.
- `index.php`, `register.php`, `checkup.php`, `medicines.php`, `admin.php`.
- Shared `header.php`, `footer.php`, `config.php`, `assets/style.css`.
- `database/schema.sql` defines the database schema.

## Workflow and setup

The README describes local XAMPP/WAMP/LAMP setup: place the repository in the web root, create the database, import `database/schema.sql`, configure credentials in `config.php`, then open the local project URL.

## Medical, privacy and security boundaries

This is an educational starter, not a medical device or production clinical system. It does not diagnose, prescribe, calculate doses or recommend medicines from symptoms. Vitals are entered manually after measurement with suitable external devices. A qualified clinician must make diagnosis and treatment decisions.

The README specifically warns that the demo admin page is unprotected and must not be publicly deployed as-is. Before any real patient use, add authentication and role-based authorization, CSRF protection, HTTPS, encryption, consent/privacy notices, audit logs, backups, retention controls and applicable legal/regulatory review. No compliance or production security claim is made.

## Demo distinction

The portfolio preview is a browser adaptation. Its exact data wiring and parity with the PHP/MySQL implementation have not been independently tested. Do not imply that the preview is connected to a live clinical backend.

## Evidence and open questions

- README and source tree inspected on 2026-12-23.
- Student author(s), commit attribution and exact mentoring contribution: **Unknown — verify**.
- Current PHP compatibility, SQL validation, session security, CSRF protection and access control: **Unknown — verify**.
- Live deployment or real patient use: **Unknown — verify**.

## Career / teaching relevance

Shows mentoring context around PHP/MySQL, database-backed intake workflows, clinician review concepts and responsible healthcare software boundaries. Keep the student ownership explicit.

## Ranking

**Score:** Not assigned. **Confidence:** Medium for documented starter scope; low for security and production readiness.  
**Purpose fit:** Provisional — Teaching/Mentorship, PHP, MySQL, Healthcare Workflow Prototyping.

## Change log

- 2026-12-23 — Initial record created from the original repository README and source tree.
## Source review update — 25 December 2026

Reviewed current PHP handlers, database schema, README and configuration. Static review only; PHP/MySQL runtime, browser behavior and deployment were not tested.

### Additional verified findings
- `config.php` contains a local MySQL account configuration with username `root` and an empty password. This is a local-development default, not a safe deployment secret-management pattern.
- The clinician review page `admin.php` performs status and notes updates without any authentication or role/ownership check. Its visible warning correctly says not to expose it publicly; the warning does not enforce access control.
- No CSRF token validation is present in the inspected POST forms/handlers (`register.php`, `checkup.php`, `admin.php`).
- `checkup.php` exposes a dropdown populated with every patient record and accepts a selected patient ID; there is no authenticated patient identity or ownership boundary.
- PHP session startup is present, but no explicit secure/HttpOnly/SameSite cookie policy or session-ID rotation is configured in the inspected `config.php`.
- Prepared statements are used for the principal patient/checkup insertions, admin update and medicine search; output is generally passed through the shared HTML-escaping helper.

### Assessment
The project demonstrates a relational patient-intake workflow and prepared SQL statements, but the admin review route, patient data access and absence of CSRF/authentication make it unsuitable for real patient data or public deployment. Preserve the educational-only classification and do not claim clinical privacy/security compliance. No source files were changed and no tests were executed.
