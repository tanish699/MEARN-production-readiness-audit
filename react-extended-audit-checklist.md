# React Extended / Stack-Specific Audit Checklist

A companion to the core [React Production Readiness Audit](./react-production-readiness-checklist.md). Use this for a deeper pass on internals, i18n, caching, environment compatibility, observability, and integrations that general checklists tend to miss.

For each item, identify:

- Why it is a problem
- Severity (Critical / High / Medium / Low)
- File location
- Recommended fix
- Example implementation if necessary

---

## 1. React-Specific Internals

Check:

- Custom hooks missing `use` prefix or violating hook naming conventions
- Custom hooks with inconsistent or unclear return values (array vs object)
- Custom hooks with incorrect dependency arrays
- Context API causing unnecessary re-render cascades in consumers
- Context not split between state and actions (causing wide re-renders)
- Unnecessary `forwardRef` usage
- Stale ref access (reading `.current` during render)
- `useImperativeHandle` misuse or overuse
- Portal cleanup on unmount
- Portal z-index / stacking context conflicts
- Missing use of `useTransition` / `useDeferredValue` where blocking UI updates exist
- Suspense boundaries too coarse (one giant boundary) or missing entirely
- Suspense boundaries too granular (excessive fallback flicker)
- Controlled vs uncontrolled component inconsistency (switching between the two)
- Unnecessary component re-mounting due to changing `key` props

---

## 2. Internationalization (i18n)

Check:

- Missing translation keys with no fallback text
- Hardcoded strings that bypass the i18n/translation layer
- Pluralization handling per locale
- Date and number formatting per locale
- Currency formatting per locale
- RTL (right-to-left) layout support if applicable
- Language switch not persisting across sessions
- Language switch not updating `<html lang>` attribute
- Fallback language behavior when a translation is missing
- Translation file bloat (unused keys) or duplication across files

---

## 3. Data & Caching Layer (RTK Query / React Query specific)

Check:

- Stale-while-revalidate correctness
- Incomplete tag invalidation (`providesTags` / `invalidatesTags` mismatches)
- Mock endpoints (`fakeBaseQuery` or similar) left active in production
- Duplicate cache entries caused by inconsistent query argument shapes
- Polling intervals left running for unmounted or unused subscriptions
- Cache never invalidated after mutations (stale UI)
- Missing `skip` conditions causing unnecessary fetches
- Selectors not memoized, causing redundant re-renders on cache updates

---

## 4. Browser & Environment Compatibility

Check:

- Safari-specific CSS bugs (flexbox gaps, position sticky, date parsing)
- LocalStorage/SessionStorage quota handling and behavior when storage is disabled (private browsing)
- Feature detection used instead of browser sniffing
- Polyfills present for target browser matrix
- Mobile viewport / safe-area handling (notches, virtual keyboard resize)
- Touch vs mouse event handling parity

---

## 5. Monitoring & Observability

Check:

- Error tracking integration (e.g., Sentry) properly initialized and wired to error boundaries
- Source maps uploaded for error tracking but not publicly exposed on the deployed site
- Analytics events firing correctly and consistently
- Analytics events free of PII leakage
- Performance monitoring (Web Vitals: LCP, FID/INP, CLS) tracked in production
- Alerting thresholds configured for critical errors

---

## 6. Git / CI Hygiene

Check:

- Branch protection rules enabled on main/production branches
- Required CI checks before merge (lint, type-check, tests, build)
- No secrets present in git history (not just current files)
- Lockfile committed (package-lock.json / yarn.lock / pnpm-lock.yaml)
- No dependencies pinned to `latest` or unbounded version ranges
- CI build reproducibility (clean install passes, no reliance on local cache)
- Conventional commit / PR description consistency (if enforced)

---

## 7. Third-Party Integrations

Check:

- Rate limit handling for external APIs
- Retry/backoff strategy for third-party service failures
- Webhook signature verification (if applicable)
- Third-party script loading strategy (`async`/`defer`, not blocking render)
- Content Security Policy (CSP) compliance for injected third-party scripts
- Fallback behavior when a third-party service is down

---

## 8. Extended Risk Report Addendum

Append these to the core audit's Final Production Risk Report:

### Internationalization Readiness
Rate i18n completeness out of 10 with justification.

### Observability Readiness
Rate monitoring/error-tracking coverage out of 10 with justification.

### Cross-Browser Compatibility Score
Rate out of 10 with justification, noting any browser-specific blockers.

### CI/CD Hygiene Score
Rate out of 10 with justification.
