# React Application Production Readiness Audit

Perform a complete audit of the entire React application before production deployment.

Analyze every file, component, hook, utility, API integration, state management, routing configuration, and build configuration.

Do not only identify issues — also explain:

- Why it is a problem
- Severity (Critical / High / Medium / Low)
- File location
- Recommended fix
- Example implementation if necessary

---

## 1. Build & Compilation

Check for:

- Build errors
- TypeScript errors (if applicable)
- ESLint issues
- Prettier inconsistencies
- Dead imports
- Unused variables
- Duplicate code
- Circular dependencies
- Broken exports/imports
- Invalid aliases
- Missing dependencies
- Incorrect package versions
- Build warnings
- Vite/Webpack configuration issues

---

## 2. React Best Practices

Check for:

- Incorrect useEffect dependencies
- Infinite re-render possibilities
- Missing cleanup functions
- State mutation
- Unnecessary state
- Overuse of state
- Derived state issues
- Incorrect memoization
- Missing React.memo
- Missing useMemo
- Missing useCallback
- Key prop issues
- Incorrect Fragment usage
- Conditional rendering mistakes
- Large components
- Deep prop drilling
- Duplicate business logic
- Component reusability

---

## 3. Performance Audit

Find:

- Unnecessary re-renders
- Expensive computations
- Large component trees
- Missing lazy loading
- Missing Suspense
- Large bundle size contributors
- Code splitting opportunities
- Repeated API calls
- Missing caching
- Image optimization issues
- Large assets
- Missing virtualization
- Excessive DOM nodes
- Heavy synchronous operations
- Blocking rendering

---

## 4. Memory Leak Detection

Analyze:

- Event listeners without cleanup
- Timers not cleared
- Intervals not cleared
- WebSocket leaks
- Subscription leaks
- Observer leaks
- Async state updates after unmount
- Promise leaks
- Fetch requests without AbortController
- React Query cleanup
- Redux subscriptions
- Window listeners
- Document listeners

---

## 5. API Layer Review

Check:

- Duplicate requests
- Missing loading states
- Missing error handling
- Missing retry logic
- Missing timeout
- Incorrect HTTP methods
- Missing authentication
- Missing authorization
- Token refresh issues
- Response validation
- Error parsing
- API abstraction quality
- Axios interceptor correctness
- React Query usage
- Cache invalidation
- Query keys
- Optimistic updates

---

## 6. Security Audit

Check for:

- XSS vulnerabilities
- dangerouslySetInnerHTML usage
- Token exposure
- LocalStorage security
- SessionStorage issues
- Sensitive data leaks
- API key exposure
- Environment variable leaks
- Console logs exposing secrets
- Debug code
- Hardcoded credentials
- Hardcoded URLs
- Input sanitization
- Output escaping
- CSRF concerns
- Open redirects
- File upload validation

---

## 7. Routing Audit

Check:

- Broken routes
- Nested route issues
- Route guards
- Protected routes
- Authentication redirects
- Infinite redirects
- Missing 404 page
- Lazy route loading
- Scroll restoration
- Route naming consistency

---

## 8. State Management

Review: Redux / Zustand / Context / React Query

Check:

- Duplicate state
- State normalization
- State mutation
- Selector optimization
- Store organization
- Context overuse
- Global state misuse
- Race conditions
- Async state bugs

---

## 9. Forms

Review:

- Validation
- Required fields
- Edge cases
- Error messages
- Accessibility
- Reset logic
- Dirty state
- Submit handling
- Double submission prevention
- Loading states
- API failures

---

## 10. UI/UX Review

Check:

- Layout shifts
- Responsive issues
- Overflow
- Broken spacing
- Alignment
- Consistency
- Skeleton loaders
- Empty states
- Error states
- Success states
- Loading states
- Disabled buttons
- Focus management
- Keyboard navigation
- Dark mode issues
- Theme consistency

---

## 11. Accessibility (A11Y)

Check:

- Missing aria-labels
- Missing alt text
- Color contrast
- Keyboard accessibility
- Focus order
- Semantic HTML
- Screen reader support
- Form labels
- Accessible modals
- Accessible dropdowns
- Accessible dialogs

---

## 12. Code Quality

Review:

- Naming consistency
- Folder structure
- File organization
- SOLID principles
- DRY violations
- KISS violations
- Large functions
- Duplicate utilities
- Component complexity
- Magic numbers
- Hardcoded strings
- Comments quality
- TODO/FIXME markers

---

## 13. Styling

Check:

- Tailwind misuse
- Duplicate classes
- Conflicting classes
- CSS specificity
- Inline styles
- Theme consistency
- Unused CSS
- Responsive breakpoints
- Animation performance

---

## 14. Error Handling

Ensure:

- Error boundaries
- API error UI
- Fallback components
- Retry mechanisms
- Graceful degradation
- Logging strategy
- User-friendly error messages

---

## 15. Authentication

Check:

- Login flow
- Logout flow
- Session expiration
- Refresh token logic
- Unauthorized access
- Protected APIs
- Role-based rendering
- Permission checks

---

## 16. Data Integrity

Review:

- Null checks
- Undefined checks
- Optional chaining
- Array bounds
- Object validation
- Type safety
- Runtime validation

---

## 17. Environment Configuration

Check:

- Environment variables
- Production configuration
- Development configuration
- Missing .env variables
- Secret management
- Feature flags

---

## 18. Logging

Find:

- console.log
- console.error
- debugger statements
- Development-only utilities
- Test data

---

## 19. Dependency Audit

Check:

- Outdated packages
- Deprecated packages
- Vulnerable packages
- Duplicate packages
- Unused dependencies
- Peer dependency issues

---

## 20. Bundle Analysis

Review:

- Bundle size
- Duplicate libraries
- Tree shaking
- Dynamic imports
- Vendor splitting
- Large assets
- Lazy loading opportunities

---

## 21. SEO (if applicable)

Check:

- Meta tags
- Open Graph tags
- Canonical URLs
- Structured data
- Sitemap
- Robots configuration

---

## 22. Testing Coverage

Review:

- Unit tests
- Integration tests
- Component tests
- Edge case coverage
- Mock quality
- Snapshot quality

---

## 23. Production Deployment Checklist

Verify:

- No development-only code
- No mock APIs
- No fake data
- No TODO placeholders
- No unfinished features
- No hidden debug pages
- Correct environment variables
- Production API URLs
- Source maps configuration
- Build optimization
- Compression enabled
- Cache headers
- Asset fingerprinting

---

## 24. Business Logic Review

Check:

- Incorrect calculations
- Missing validations
- Edge cases
- Race conditions
- Concurrent requests
- Duplicate submissions
- Date/time handling
- Timezone issues
- Currency formatting
- Number formatting

---

## 25. Final Production Risk Report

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
