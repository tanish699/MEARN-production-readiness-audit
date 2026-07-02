# Express / Node.js Application Production Readiness Audit

Perform a complete audit of the entire Express/Node.js backend before production deployment.

Analyze every route, middleware, controller, service, model, utility, database query, configuration file, and dependency.

Do not only identify issues — also explain:

- Why it is a problem
- Severity (Critical / High / Medium / Low)
- File location
- Recommended fix
- Example implementation if necessary

---

## 1. Project Structure & Code Quality

Check for:

- Inconsistent folder structure (routes/controllers/services/models separation)
- Business logic leaking into route handlers
- Duplicate utility functions
- Circular dependencies between modules
- Inconsistent naming conventions
- Dead code / unused files
- Magic numbers and hardcoded strings
- Large, unfocused files (God files)
- Missing or inconsistent module boundaries (monolith vs modular)
- TODO/FIXME markers left in code

---

## 2. Server & Middleware Configuration

Check:

- Middleware order correctness (e.g., body parser before routes, error handler last)
- Missing `helmet` or equivalent security headers middleware
- CORS misconfiguration (wildcard origins in production, missing credentials handling)
- Missing compression middleware (gzip/brotli)
- Missing request size limits (body-parser limits)
- Trust proxy setting correctness (`app.set('trust proxy', ...)`) when behind a load balancer
- Missing rate limiting middleware
- Missing request timeout handling
- Unnecessary middleware running on every route (performance cost)

---

## 3. Routing

Check:

- Route naming consistency (REST conventions)
- Duplicate or conflicting routes
- Missing route-level validation
- Missing versioning strategy (`/api/v1/...`)
- Overly nested or unclear route structures
- Missing 404 handler
- Missing centralized error-handling route fallback
- Inconsistent response shape across endpoints

---

## 4. Authentication & Authorization

Check:

- Password hashing algorithm and cost factor (bcrypt/argon2, appropriate rounds)
- JWT secret strength and storage (not hardcoded)
- JWT expiration and refresh token strategy
- Token revocation / blacklist strategy on logout
- Missing authentication middleware on protected routes
- Missing role-based / permission-based authorization checks
- Session fixation vulnerabilities
- Insecure cookie flags (missing `httpOnly`, `secure`, `sameSite`)
- Brute-force protection on login endpoints
- Missing account lockout / throttling on repeated auth failures

---

## 5. Input Validation & Sanitization

Check:

- Missing request body/query/param validation (e.g., Joi, Zod, express-validator)
- Missing type coercion checks
- SQL/NoSQL injection vulnerabilities
- Missing sanitization of user input rendered elsewhere
- File upload validation (type, size, extension spoofing)
- Missing validation on nested/array payloads
- Inconsistent validation error response format

---

## 6. Database Layer

Check:

- N+1 query problems
- Missing indexes on frequently queried fields
- Missing pagination on list endpoints
- Unbounded queries (no limit clause)
- Raw query usage without parameterization (injection risk)
- Missing transactions for multi-step writes
- Connection pool sizing and leak detection
- Missing retry logic for transient database errors
- Schema validation vs application-level validation mismatches
- Soft-delete vs hard-delete consistency
- Migration files: reversibility, naming, and ordering
- ORM/ODM query performance (over-fetching, missing `select`/`lean`)

---

## 7. API Design & Response Handling

Check:

- Consistent HTTP status code usage
- Consistent error response shape (code, message, details)
- Missing API documentation (OpenAPI/Swagger)
- Breaking changes without versioning
- Missing idempotency handling for retried requests (POST/PUT)
- Missing ETag/caching headers where applicable
- Over-fetching or under-fetching data in responses
- Sensitive fields not excluded from serialized responses (e.g., password hashes)

---

## 8. Error Handling

Check:

- Centralized error-handling middleware present and correctly ordered last
- Unhandled promise rejections
- Uncaught exceptions not crashing the process gracefully
- Generic error messages leaking stack traces in production
- Custom error classes for different error types (validation, auth, not found, etc.)
- Async route handlers wrapped or using a catch-all (no unhandled async errors)
- Proper logging of errors with context (request ID, user ID)

---

## 9. Security Audit

Check:

- Environment variable exposure (secrets in code, `.env` committed to git)
- Dependency vulnerabilities (`npm audit`, Snyk, etc.)
- Missing HTTPS enforcement / HSTS
- Missing CSRF protection where session-based auth is used
- Directory traversal vulnerabilities in file-serving routes
- Command injection risks (`exec`, `spawn` with unsanitized input)
- Prototype pollution risks
- Insecure deserialization
- Missing security headers (CSP, X-Frame-Options, X-Content-Type-Options)
- Sensitive data logged (passwords, tokens, PII)
- Hardcoded credentials or API keys
- Open redirect vulnerabilities

---

## 10. Performance

Check:

- Blocking synchronous operations on the event loop
- Missing caching layer (Redis or in-memory) for expensive/frequent queries
- Missing response compression
- Large payloads not paginated or streamed
- CPU-intensive tasks not offloaded (worker threads, queues)
- Missing connection keep-alive tuning
- Inefficient JSON serialization for large objects
- Missing clustering / load balancing configuration for multi-core usage

---

## 11. Async & Concurrency

Check:

- Race conditions in concurrent writes
- Missing locks or atomic operations for critical sections
- Unhandled promise chains (missing `await`, floating promises)
- Improper use of `Promise.all` vs `Promise.allSettled` (one failure killing all)
- Event loop blocking from heavy loops or synchronous file I/O
- Missing debounce/throttle on high-frequency triggered jobs

---

## 12. Background Jobs & Queues

Check:

- Missing retry/backoff strategy for failed jobs
- Missing dead-letter queue handling
- Job idempotency (safe to run twice)
- Long-running jobs blocking worker availability
- Missing job monitoring/alerting
- Scheduled jobs (cron) overlapping if previous run hasn't finished

---

## 13. Logging & Monitoring

Check:

- Missing structured logging (JSON logs with levels)
- `console.log` used instead of a proper logger in production
- Missing request logging (method, path, status, duration)
- Missing correlation/request IDs across logs
- No centralized log aggregation (e.g., ELK, Datadog, CloudWatch)
- Missing health check endpoint (`/health`, `/ready`)
- Missing uptime/APM monitoring
- No alerting on error rate spikes or downtime

---

## 14. Environment & Configuration

Check:

- Missing `.env.example` for required variables
- Config not separated by environment (dev/staging/production)
- Secrets management (not stored in plain `.env` in production; use a secrets manager)
- Feature flags implementation and cleanup of stale flags
- Missing validation of required env vars at startup (fail fast)
- Hardcoded URLs/ports instead of config-driven values

---

## 15. Testing

Check:

- Unit test coverage for services/utilities
- Integration test coverage for API endpoints
- Missing tests for error paths and edge cases
- Mock quality for external services (payment, email, etc.)
- Missing load/stress testing for critical endpoints
- Contract testing if consumed by other services

---

## 16. Dependency Audit

Check:

- Outdated packages
- Deprecated packages
- Known vulnerable packages (`npm audit`)
- Unused dependencies
- Duplicate dependencies (multiple versions of the same package)
- Peer dependency conflicts
- Native module build issues across environments

---

## 17. Deployment & Infrastructure Readiness

Check:

- Graceful shutdown handling (SIGTERM/SIGINT closing DB connections, draining requests)
- Zero-downtime deployment strategy support
- Correct `NODE_ENV=production` setting
- Process manager configuration (PM2/systemd) or containerization (Docker) correctness
- Dockerfile best practices (multi-stage build, non-root user, minimal base image)
- Missing readiness/liveness probes for orchestration (Kubernetes, etc.)
- Correct memory/CPU limits configured
- Log rotation configured
- Missing horizontal scaling considerations (sticky sessions, shared state)

---

## 18. File Handling & Uploads

Check:

- Missing file type/size validation
- Files stored insecurely (predictable paths, public write access)
- Missing virus/malware scanning for uploads if applicable
- Direct-to-cloud upload signing (S3 presigned URLs) implemented securely
- Temporary file cleanup after processing

---

## 19. Third-Party & External Service Integration

Check:

- Missing timeout on outbound HTTP requests
- Missing retry/circuit breaker for flaky external services
- API keys for third-party services scoped with least privilege
- Webhook endpoint signature verification
- Missing fallback behavior when a dependency is unavailable

---

## 20. Business Logic Review

Check:

- Incorrect calculations (pricing, totals, taxes)
- Missing validation on state transitions (order status, workflow steps)
- Race conditions on concurrent critical operations (payments, inventory)
- Duplicate submission prevention (idempotency keys)
- Timezone handling consistency (UTC storage, local display)
- Currency and number formatting consistency

---

## 21. Final Production Risk Report

Generate a final report containing:

### Critical Issues
List all production-blocking issues.

### High Priority Issues
Issues that should be fixed before release.

### Medium Priority Issues
Recommended improvements.

### Low Priority Issues
Code quality and maintainability improvements.

### Performance Score
Rate performance out of 10 with justification.

### Security Score
Rate security out of 10 with justification.

### Scalability Score
Rate horizontal/vertical scalability readiness out of 10 with justification.

### Maintainability Score
Rate maintainability out of 10 with justification.

### Production Readiness Score
Rate overall readiness out of 10 with justification.

### Deployment Decision

Choose one of:

- ✅ Ready for Production
- ⚠️ Ready with Minor Fixes
- 🚫 Not Ready for Production

### Action Plan

Provide a prioritized, step-by-step remediation plan to resolve all identified issues before deployment.
