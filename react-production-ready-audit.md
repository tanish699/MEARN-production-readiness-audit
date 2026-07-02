# React — Production / Pre-Production Readiness Audit

This is the **single, all-in-one audit** to run against a React application immediately before a production (or pre-production/staging) release. It consolidates build, performance, security, memory, accessibility, and deployment checks into one pass-fail gate.

Run this **after** the [Development Mode Audit](./react-development-mode-audit.md) has been cleared. This checklist assumes the code is feature-complete and only production-blocking issues remain to be found.

For every item found, record:

- What the issue is
- Why it's a problem
- Severity (Critical / High / Medium / Low)
- File location
- Recommended fix
- Example implementation if necessary

---

## 1. Build & Compilation

- Production build completes with zero errors
- Zero TypeScript errors (if applicable)
- Zero ESLint errors/warnings on production lint run
- No dead imports, unused variables, or unreachable code
- No circular dependencies
- No broken/misconfigured path aliases
- Correct, pinned dependency versions (no unresolved `latest`/`^` surprises)
- Vite/Webpack production config verified (minification, tree-shaking enabled)
- Source maps generated but not publicly served (or served only to error-tracking tools)

## 2. Code Leaks & Dev Leftovers

- No `console.log` / `console.debug` statements left in production code
- No `debugger;` statements
- No commented-out dead code blocks
- No mock APIs, fake data, or test fixtures wired into production paths
- No hidden/debug-only routes or admin backdoors accessible in production
- No TODO/FIXME markers on anything blocking
- No hardcoded test credentials, tokens, or bypass flags
- No feature flags left permanently "on" for dev/testing that shouldn't ship

## 3. Memory Leak Verification

- Event listeners removed on unmount (window, document, custom emitters)
- All `setTimeout`/`setInterval` cleared on unmount
- WebSocket/SSE connections closed on unmount
- Subscriptions (Redux, RxJS, React Query, observers) cleaned up on unmount
- No "setState on unmounted component" warnings under production build
- Repeated navigation across the app (profiled) shows stable, non-climbing memory
- No detached DOM node accumulation after extended session simulation

## 4. Performance

- Lighthouse Performance score recorded (target: 90+ for key pages)
- Core Web Vitals measured: LCP, INP/FID, CLS
- Code splitting applied to routes/heavy components
- Lazy loading + Suspense used for below-the-fold or rarely-used components
- Images optimized (correct format, compression, responsive `srcset`)
- No render-blocking large synchronous computations on the main thread
- Expensive computations memoized (`useMemo`) where justified by profiling
- Unnecessary re-renders eliminated (verified via React DevTools Profiler, not assumption)
- Bundle analyzed (e.g., `rollup-plugin-visualizer`) — no unexpectedly large chunks
- Duplicate libraries in bundle resolved (e.g., two versions of the same package)

## 5. Security

- No `dangerouslySetInnerHTML` without sanitization
- No sensitive tokens stored in `localStorage`/`sessionStorage` without a documented risk acceptance
- No API keys or secrets present in client-side bundle (verify via built bundle grep)
- All environment variables intended for build-time are correctly prefixed/exposed (and nothing else is)
- CSP headers configured (via hosting/CDN layer) and don't block required scripts
- All external links using `target="_blank"` include `rel="noopener noreferrer"`
- No open redirect vulnerabilities in any redirect logic
- Input rendered from user/API data is properly escaped

## 6. Error Handling & Resilience

- Top-level Error Boundary present and tested (forces a component to throw, confirms fallback UI)
- API failure states show user-friendly messaging, not raw errors
- Network failure (offline) handled gracefully where relevant
- Retry logic in place for transient API failures where appropriate
- 404 page exists and is reachable for unmatched routes
- Global unhandled promise rejection logged to monitoring (not silently dropped)

## 7. Routing & Navigation

- All routes verified reachable, no dead links
- Protected routes correctly redirect unauthenticated users
- Deep links work on full page reload (not just client-side navigation)
- Browser back/forward behaves correctly across the app
- Scroll position resets/restores appropriately on navigation

## 8. Responsive & Cross-Browser Verification

- Full responsive pass repeated on production build (not just dev server) across mobile/tablet/desktop breakpoints
- Verified on real devices or BrowserStack/equivalent for at least: Chrome, Safari, Firefox, and one mobile browser
- No console errors on any tested browser
- Layout, fonts, and forms consistent across tested browsers

## 9. Accessibility (Final Pass)

- Automated audit run (axe, Lighthouse Accessibility) with no critical violations
- Keyboard-only walkthrough of all critical user flows (signup, checkout, core feature)
- Screen reader spot-check on primary flows
- Color contrast passes WCAG AA at minimum

## 10. SEO & Metadata (if applicable)

- Title tags and meta descriptions set per page
- Open Graph / Twitter Card tags present for shareable pages
- Canonical URLs set correctly
- `robots.txt` and sitemap configured correctly for production domain
- No `noindex` accidentally left from staging config

## 11. Environment & Configuration

- Production environment variables verified against `.env.example` — nothing missing
- Production API base URL correctly set, not pointing to staging/dev
- Feature flags reviewed for correct production state
- Analytics/monitoring keys are production keys, not dev/test keys

## 12. Deployment Readiness

- Production build tested by serving the actual build output locally before deploying
- Caching headers/asset fingerprinting confirmed on hosting platform
- Compression (gzip/brotli) enabled on hosting/CDN
- Rollback plan documented (previous deployable build/tag identified)
- Error tracking (Sentry or equivalent) confirmed receiving events from a production-like build
- Post-deploy smoke test plan defined (which pages/flows to manually verify immediately after go-live)

---

## 13. Final Production Risk Report

### Critical Issues
List all production-blocking issues.

### High Priority Issues
Issues that should be fixed before release.

### Medium Priority Issues
Recommended improvements.

### Low Priority Issues
Code quality and maintainability improvements.

### Performance Score
Rate out of 10 with justification (cite Lighthouse/Web Vitals numbers).

### Security Score
Rate out of 10 with justification.

### Memory & Stability Score
Rate out of 10 with justification.

### Accessibility Score
Rate out of 10 with justification.

### Production Readiness Score
Rate overall readiness out of 10 with justification.

### Deployment Decision

Choose one:

- ✅ Ready for Production
- ⚠️ Ready with Minor Fixes
- 🚫 Not Ready for Production

### Action Plan
Prioritized, step-by-step remediation plan to resolve all identified issues before deployment.
