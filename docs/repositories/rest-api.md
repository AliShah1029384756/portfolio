# REST API — Task Manager

## Canonical identity

- **Repository:** [AliShah1029384756/rest-api](https://github.com/AliShah1029384756/rest-api)
- **Project type:** Backend REST API
- **Primary domain:** Backend development / API engineering
- **Portfolio role:** Supporting technical proof; demonstrates core REST and Express fundamentals.

## Purpose

A small CRUD Task Manager API built to practice Node.js server execution, Express routing, JSON middleware, request validation, HTTP methods and status codes.

## Verified implementation

Source inspected: `server.js`, `package.json`, `.gitignore`.

### Endpoints

| Method | Endpoint | Behavior |
|---|---|---|
| GET | `/api/tasks` | List tasks; optional completed filter |
| GET | `/api/tasks/:id` | Retrieve one task |
| POST | `/api/tasks` | Create task |
| PUT | `/api/tasks/:id` | Update title and/or completed state |
| DELETE | `/api/tasks/:id` | Delete task |

### Data model

`{ id, title, completed, createdAt }`

The application starts with three sample tasks. IDs increment from 4 for newly created tasks. All records are held in a JavaScript array in process memory.

### Validation and response behavior

- Create requires a non-empty string title and trims whitespace.
- Update validates title when supplied and requires completed to be boolean when supplied.
- Missing task returns 404.
- Invalid title/completed values return 400.
- Successful creation returns 201.
- Unknown routes return JSON 404.
- List response includes success, count and data.
- Single-task and mutation responses include success and data.

## Technology and architecture

| Layer | Verified technology |
|---|---|
| Runtime | Node.js |
| Framework | Express `^4.18.2` |
| Development utility | Nodemon `^3.0.2` |
| JSON parsing | Express `express.json()` |
| Storage | In-memory JavaScript array |
| Port | `process.env.PORT` or 3000 |
| Package scripts | `npm start`, `npm run dev` |

No database, ORM, authentication, authorization, frontend, test framework, security middleware or deployment configuration was found. No IDE/editor is identified.

```text
HTTP request
    ↓
Express + JSON middleware
    ↓
REST route
    ↓
Input validation
    ↓
In-memory task operation
    ↓
JSON response + status code
```

## Quality observations and risks

Static source findings; live endpoint testing has not been performed:

1. **Volatile data:** All task changes disappear when the process restarts.
2. **No database:** No persistence, schema or migration strategy.
3. **Loose ID parsing:** `parseInt` is used without strict positive-integer validation; malformed IDs can be interpreted ambiguously.
4. **Loose filter parsing:** Any `completed` query value other than exact `true` is treated as false rather than rejected.
5. **Limited payload schema:** No title length limit or broader request schema.
6. **No centralized error middleware:** Malformed JSON and unexpected exceptions do not have a custom consistent response handler.
7. **No access control:** All routes are unauthenticated.
8. **No security middleware:** No rate limiting, security headers or explicit CORS policy is configured.
9. **Single-file architecture:** Routes, data and startup logic live in `server.js`.
10. **No automated tests:** CRUD, validation, filters and edge cases are not covered.
11. **Deployment unverified:** Only local execution is documented.

## Provisional evaluation

| Dimension | Assessment |
|---|---|
| Technical complexity | Beginner to lower-intermediate backend |
| API coverage | Complete basic CRUD route set |
| Completion | Core in-memory API flows implemented |
| Validation | Basic title and boolean validation |
| Persistence | Not implemented |
| Security | No authentication or hardening |
| Architecture | Simple single-file learning structure |
| Documentation | README expanded and verified against source |
| Portfolio readiness | Useful supporting backend proof |

**Portfolio position:** Stronger backend fundamentals evidence than a basic frontend exercise, but not a flagship backend system. Describe it accurately as a small Express CRUD API with in-memory storage. Do not claim database integration, authentication, production deployment or automated testing.

No numerical score or final ranking is assigned. Complexity, completion, quality and portfolio readiness remain separate measures.

## Recommended next steps

1. Strictly validate IDs and completion query values.
2. Add centralized error handling and consistent validation.
3. Add integration tests for all routes and edge cases.
4. Add persistent database storage.
5. Add authentication/authorization only if multi-user requirements exist.
6. Add security controls and API documentation before production deployment.
7. Split routes/controllers/services when the application grows.

## Evidence and status

- README expanded after inspecting server, package configuration and ignore rules.
- README read-back verified after commit.
- No application source code was changed.
- No runtime, endpoint, security or deployment test is claimed.
- No license file was identified; unrestricted reuse should not be assumed.

**Documentation status:** README expanded; central audit updated.  
**Audit status:** Static source review complete; runtime/API QA pending.  
**Classification:** Supporting backend technical proof.
## Focused source re-audit — 25 December 2026

Re-read the current `server.js` and confirmed:
- `parseInt(req.params.id)` accepts numeric prefixes such as `2abc` as ID 2. Validate the complete route parameter as a positive integer.
- The `completed` filter maps every value other than exact `true` to false, so invalid query values are silently treated as `false` rather than rejected.
- The update route accepts an empty object and returns success without changing a field. Decide whether no-op updates should be rejected.
- There is no explicit request-body size limit, schema layer, authentication or rate limiting in the inspected server.
- JSON parsing middleware is present, but there is no custom error middleware for malformed JSON or unexpected route errors.
- Data and the next-ID counter remain process-local and reset on restart.

No source files were changed. Static review only; no HTTP integration tests were run.
