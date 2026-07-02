# Full MERN Stack — Production / Pre-Production Readiness Audit

This is the **complete, end-to-end audit** for a MongoDB + Express + React + Node.js application before a production or pre-production release. It covers the frontend, backend, database, and the integration points between them as a single system — not just each piece in isolation.

Run this as the **final gate** after:

1. [React Development Mode Audit](./react-development-mode-audit.md)
2. [Express/Node.js Development Mode Audit](./express-nodejs-development-mode-audit.md)
3. [React Production Ready Audit](./react-production-ready-audit.md)
4. [Express/Node.js Production Readiness Checklist](./express-nodejs-production-readiness-checklist.md)

For every item found, record:

- What the issue is
- Why it's a problem
- Severity (Critical / High / Medium / Low)
- File / layer location (frontend, backend, database, infra)
- Recommended fix
- Example implementation if necessary

---

## 1. Cross-Stack Integration

- Frontend API base URL matches the correct backend environment (no dev/staging URLs baked into a prod build)
- CORS policy on the backend allows exactly the production frontend origin(s) — no wildcards
- Request/response contracts match between frontend expectations and backend actual responses (no silent shape drift)
- Auth token flow works end-to-end: login → token issued → token attached to requests → token refreshed → token expired/logout handled
- File upload flow verified end-to-end (frontend → backend → storage → retrieval)
- WebSocket/real-time connections (if used) authenticate correctly and reconnect gracefully across the full stack
- Error responses from the backend are correctly parsed and displayed by the frontend (not shown as generic/broken UI)

## 2. Database (MongoDB) Production Readiness

- Indexes created for all frequently queried/filtered fields
- No unbounded queries returning entire collections without pagination
- Connection string uses production credentials via secrets manager, not hardcoded
- Connection pool size tuned for expected production load
- Replica set / cluster configured for high availability (not a single dev-mode instance)
- Automated backups configured and a restore has been tested at least once
- Schema validation rules in place (Mongoose schemas or native validators) matching business rules
- Soft-delete vs hard-delete strategy consistent across all collections
- No PII stored unencrypted where encryption is required by policy
- Migration/seed scripts don't run automatically against production on deploy

## 3. Full-Stack Security

- HTTPS enforced end-to-end (frontend, backend, and any CDN)
- All secrets (DB URI, JWT secret, API keys) stored in a secrets manager or CI/CD secret store, not in the repo
- JWT/session secret is strong, unique per environment, and rotated on a defined schedule
- Rate limiting active on all public-facing API endpoints, tuned for real traffic patterns
- Helmet (or equivalent) security headers active on the API
- CSP configured on the frontend and doesn't block legitimate backend/API calls
- File upload validation enforced on both frontend (UX) and backend (source of truth)
- Dependency vulnerability scan run across both frontend and backend (`npm audit`, Snyk, etc.) with no unresolved criticals
- Admin/privileged routes require explicit role checks on the backend, not just hidden UI on the frontend
- No sensitive data (passwords, tokens, full card numbers) present in logs on either layer

## 4. Memory Leaks & Resource Stability (Full Stack)

- Frontend: verified stable memory profile across extended session simulation (per React audit)
- Backend: verified stable memory profile under sustained load testing (per Express audit)
- Database connections properly released; no connection pool exhaustion under load
- No file handle leaks from upload/download endpoints under repeated use
- Long-running processes (queues, schedulers) monitored for gradual memory growth over 24h+ soak test if feasible

## 5. Performance (Full Stack)

- End-to-end page load time measured for key user journeys (not just isolated component load)
- API response times measured under realistic load (p50/p95/p99 latency documented)
- Database query performance profiled for the top N most-used queries (explain plans reviewed)
- CDN/caching strategy confirmed for static assets
- API-level caching (Redis or equivalent) in place for expensive/frequent reads
- Load testing performed for expected peak traffic (e.g., k6, Artillery) with results documented

## 6. Error Handling & Observability (Full Stack)

- Centralized error tracking (e.g., Sentry) active on both frontend and backend, linked to the same release/version tag
- Structured logging in place on the backend with correlation IDs traceable from a frontend request to backend logs
- Health check endpoint (`/health`) exists and is monitored by uptime tooling
- Alerting configured for error rate spikes, downtime, and elevated latency
- Rollback procedure tested — team can revert both frontend and backend to the last known-good release within a defined time target

## 7. Authentication & Authorization (Full Stack)

- Full auth lifecycle tested end-to-end: signup, email verification (if applicable), login, logout, password reset, token refresh, token expiration, account lockout
- Role-based access enforced consistently — frontend hides UI, backend independently rejects unauthorized requests
- Session/token invalidation on logout verified on both layers (token can't be reused after logout if design intends that)
- Multi-tab/multi-device session behavior verified (e.g., logging out in one tab doesn't leave stale state in another without handling)

## 8. Deployment & Infrastructure

- CI/CD pipeline runs lint, type-check, tests, and build for both frontend and backend before deploy
- Environment variables verified correct and complete for the target environment (staging vs production)
- Zero-downtime deployment strategy in place (rolling deploy, blue-green, or equivalent)
- Frontend and backend versions are compatible and deployed in the correct order if there are breaking API changes
- Graceful shutdown implemented on the backend (drains in-flight requests, closes DB connections on SIGTERM)
- Domain, SSL certificates, and DNS verified and not expiring soon
- Staging environment mirrors production configuration closely enough to be a valid pre-prod gate

## 9. Testing Coverage (Full Stack)

- Critical user journeys covered by end-to-end tests (e.g., Cypress/Playwright) spanning frontend + backend + database
- Backend integration tests cover the primary API contract the frontend depends on
- Smoke test suite defined to run immediately after deployment
- Manual QA pass completed on staging using production-equivalent data volume where feasible

## 10. Business Logic Integrity (Full Stack)

- Critical calculations (pricing, totals, inventory, scheduling) verified consistent between frontend display and backend source of truth
- Race conditions tested for concurrent-sensitive operations (payments, bookings, inventory decrements)
- Timezone handling verified consistent from database storage → API response → frontend display
- Duplicate submission prevention verified end-to-end (idempotency keys reach the backend correctly)

---

## 11. Final Full-Stack Production Risk Report

### Critical Issues
List all production-blocking issues across any layer.

### High Priority Issues
Issues that should be fixed before release.

### Medium Priority Issues
Recommended improvements.

### Low Priority Issues
Code quality and maintainability improvements.

### Frontend Score
Rate out of 10 with justification.

### Backend Score
Rate out of 10 with justification.

### Database Score
Rate out of 10 with justification.

### Security Score (Full Stack)
Rate out of 10 with justification.

### Performance Score (Full Stack)
Rate out of 10 with justification.

### Observability & Resilience Score
Rate out of 10 with justification.

### Overall Production Readiness Score
Rate out of 10 with justification.

### Deployment Decision

Choose one:

- ✅ Ready for Production
- ⚠️ Ready with Minor Fixes
- 🚫 Not Ready for Production

### Action Plan
Prioritized, step-by-step remediation plan covering frontend, backend, and database issues, in the order they should be resolved before deployment.
