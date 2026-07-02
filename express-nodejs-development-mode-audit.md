# Express / Node.js — Development Mode Audit Checklist

Use this checklist **while the backend is running locally in development mode** (`nodemon`, `npm run dev`, local database), before staging or production deployment. The goal is to catch runtime errors, bad config, leaks, and unsafe defaults early.

For every item found, record:

- What the issue is
- Severity (Critical / High / Medium / Low)
- File / route / module location
- Steps to reproduce
- Recommended fix

---

## 1. Dev Server Health

Check:

- Server boots with zero errors/warnings in terminal
- Nodemon/dev watcher restarts cleanly on file changes without leaving zombie processes
- Server listens on the correct dev port with no conflicts
- Environment correctly reports `NODE_ENV=development`
- `.env` file loaded correctly and matches `.env.example`
- No missing environment variables silently defaulting to `undefined`
- Startup logs don't print secrets (DB passwords, API keys, JWT secrets)

---

## 2. Dev Logging & Debugging

Check:

- Request logging middleware active (e.g., morgan in `dev` format) and readable
- Errors log full stack traces in development (but never in production responses)
- `console.log` statements used for debugging are marked/tracked for removal before production
- Debugger statements (`debugger;`) not left in code
- Logs include enough context (route, method, params) to trace an issue

---

## 3. Routes & Endpoint Testing

Test manually via Postman/Insomnia/Thunder Client or automated dev scripts:

- Every route responds with correct status codes for success and failure cases
- Every route validates required parameters and rejects malformed input
- Auth-protected routes correctly reject unauthenticated requests (401)
- Role-protected routes correctly reject unauthorized users (403)
- Non-existent routes return a proper 404, not a server crash
- Malformed JSON body doesn't crash the server (should return 400)
- Large payloads are rejected gracefully, not causing a hang or crash

---

## 4. Database Connection (Dev)

Check:

- Local DB connection is stable, no repeated reconnect attempts logged
- Connection pool doesn't exhaust under repeated local testing
- Seed/mock data is clearly separated from real schema logic
- Migrations run cleanly on a fresh local database
- Queries return expected shape/type (no unexpected `null`/`undefined` fields)
- Dev DB is not accidentally pointing to staging/production credentials

---

## 5. Middleware Behavior

Check:

- CORS is configured permissively enough for local frontend dev, but the config is clearly flagged as dev-only (not copy-pasted into prod config)
- Body parser limits don't block legitimate dev testing payloads unexpectedly
- Authentication middleware correctly attaches user/session data to `req`
- Error-handling middleware is registered last and catches thrown errors from async routes
- Rate limiting (if present) doesn't block normal dev testing (should be env-conditional)

---

## 6. Async & Error Handling

Check:

- All async route handlers wrapped in try/catch or a catch-all wrapper (no unhandled promise rejections)
- Unhandled promise rejections and uncaught exceptions are logged clearly in dev, not silently swallowed
- Manually triggered errors (bad input, forced DB failure) return proper error responses, not raw stack traces to the client
- Third-party API failures (mocked/forced) are handled gracefully, not crashing the server

---

## 7. Authentication Flow (Dev)

Check:

- Signup/login/logout flows work end-to-end locally
- JWT/session tokens generated correctly and decode with expected payload
- Token expiration behaves as configured (test with a short-lived dev token)
- Refresh token flow (if present) works correctly
- Password reset / email verification flows work with a local/mock mail service

---

## 8. File Uploads & External Services (Dev)

Check:

- File upload endpoints work with valid and invalid file types/sizes
- Uploaded files are stored in the correct dev location (not polluting shared/prod storage)
- Third-party service calls (payment, email, SMS) use sandbox/test credentials, never live keys, in dev
- Mocked/stubbed services are clearly labeled and easy to disable before production

---

## 9. Memory & Process Health (Dev)

Check using `node --inspect`, Chrome DevTools, or `clinic.js`:

- Repeated requests to the same endpoint don't cause steadily climbing memory usage
- Event emitters/listeners are removed when no longer needed
- Open file handles/DB connections are closed after use where applicable
- No runaway `setInterval`/`setTimeout` left running without clearing
- Process doesn't crash under moderate local load testing (e.g., basic autocannon/k6 run)

---

## 10. Development Mode Report

Summarize findings:

### Server/Runtime Issues Found
List all errors/warnings with location and fix.

### Endpoint Issues Found
List failing or misbehaving routes with reproduction steps.

### Memory/Leak Issues Found
List any leak sources identified during dev testing.

### Blocking Issues (must fix before moving to build/staging)


### Non-Blocking Issues (can be tracked for later)


### Dev-Mode Readiness Score
Rate out of 10 with justification — is this backend stable enough to proceed to a production audit?
