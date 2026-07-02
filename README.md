# React Production Readiness Audit

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange)

A comprehensive, no-nonsense checklist for auditing a React application before it goes to production. Covers 25 categories — build config, performance, security, accessibility, state management, error handling, testing, and more — and ends with a structured risk report format so you can make a clear go/no-go call.

Built for freelancers and teams shipping real client work who need a repeatable way to catch issues before deployment, not after.

---

## Why this exists

Most "pre-launch checklists" are a handful of vague bullet points. This one goes deeper — for every category it pushes you to identify:

- **What** the issue is
- **Why** it's a problem
- **Severity** (Critical / High / Medium / Low)
- **Where** it lives (file location)
- **How** to fix it
- An **example implementation**, if useful

It ends with a **Final Production Risk Report**: critical/high/medium/low issue lists, scores out of 10 for performance/security/maintainability/readiness, a clear deployment decision (✅ / ⚠️ / 🚫), and a prioritized action plan.

---

## Table of Contents

1. Build & Compilation
2. React Best Practices
3. Performance Audit
4. Memory Leak Detection
5. API Layer Review
6. Security Audit
7. Routing Audit
8. State Management
9. Forms
10. UI/UX Review
11. Accessibility (A11Y)
12. Code Quality
13. Styling
14. Error Handling
15. Authentication
16. Data Integrity
17. Environment Configuration
18. Logging
19. Dependency Audit
20. Bundle Analysis
21. SEO (if applicable)
22. Testing Coverage
23. Production Deployment Checklist
24. Business Logic Review
25. Final Production Risk Report

Full checklist: [`react-production-readiness-checklist.md`](./react-production-readiness-checklist.md)

---

## Usage

### As a manual checklist
Copy `react-production-readiness-checklist.md` into your project, work through each section, and fill in findings as you go.

### As an AI audit prompt
Paste the checklist into Claude (or another LLM with codebase access) along with your repo, and ask it to perform the audit end-to-end, producing the Final Production Risk Report at the end.

### As a team standard
Drop this into a shared repo or wiki and require sign-off against the Final Production Risk Report before any production release.

---

## Contributing

Found a category that's missing, or a check that should be more specific to your stack (Next.js, Remix, React Native, etc.)? PRs and issues welcome.

---

## License

MIT
