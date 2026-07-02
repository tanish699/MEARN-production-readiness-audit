# MEARN Production Readiness Audit

![Status](https://img.shields.io/badge/status-active-brightgreen)
![License](https://img.shields.io/badge/license-MIT-blue)
![PRs Welcome](https://img.shields.io/badge/PRs-welcome-orange)

My go-to pre-deployment audit checklists for React / Express / Node.js / MongoDB (MEARN) projects — a structured framework for catching build, security, performance, memory leak, and UX issues before shipping to production.

Built for freelancers and teams shipping real client work who need a repeatable way to catch issues **before** deployment, not after.

---

## Why this exists

Most "pre-launch checklists" are a handful of vague bullet points. These go deeper — for every category they push you to identify:

- **What** the issue is
- **Why** it's a problem
- **Severity** (Critical / High / Medium / Low)
- **Where** it lives (file/layer location)
- **How** to fix it
- An **example implementation**, if useful

Every checklist ends with a structured **Risk Report**: critical/high/medium/low issue lists, scores out of 10, a clear deployment decision (✅ / ⚠️ / 🚫), and a prioritized action plan.

---

## Index — Which File Do I Use?

| # | File | Stack | Stage | Use When |
|---|------|-------|-------|----------|
| 1 | [`react-development-mode-audit.md`](./react-development-mode-audit.md) | React (Frontend) | Development | App is running locally (`npm run dev`). Catches console errors, responsive/layout bugs, dev-mode memory leaks, before you build. |
| 2 | [`express-nodejs-development-mode-audit.md`](./express-nodejs-development-mode-audit.md) | Express / Node.js (Backend) | Development | API is running locally (`nodemon`). Catches route bugs, bad config, unhandled errors, dev-mode leaks. |
| 3 | [`react-production-ready-audit.md`](./react-production-ready-audit.md) | React (Frontend) | Pre-Production / Production | Final, all-in-one gate for the frontend only — build, security, performance, memory, accessibility, deployment. |
| 4 | [`express-nodejs-production-readiness-checklist.md`](./express-nodejs-production-readiness-checklist.md) | Express / Node.js (Backend) | Production | Full 21-category backend audit — middleware, auth, database, security, async/concurrency, jobs, logging, deployment. |
| 5 | [`mearn-full-production-readiness-audit.md`](./mearn-full-production-readiness-audit.md) | Full Stack (Mongo + Express + React + Node) | Pre-Production / Production | **Final go/no-go gate.** Covers integration points, database production readiness, full-stack security, and end-to-end testing across the whole system. |
| — | [`react-production-readiness-checklist.md`](./react-production-readiness-checklist.md) | React (Frontend) | Production | Original 25-category deep-dive checklist (build, React best practices, performance, security, a11y, testing, etc.) |
| — | [`react-extended-audit-checklist.md`](./react-extended-audit-checklist.md) | React (Frontend) | Production | Companion checks for hooks internals, i18n, RTK/React Query caching, browser compatibility, observability, CI hygiene. |

### Recommended order for a full release cycle

```
1. react-development-mode-audit.md              (while coding, frontend)
2. express-nodejs-development-mode-audit.md      (while coding, backend)
        ↓
3. react-production-ready-audit.md               (frontend feature-complete)
   + react-production-readiness-checklist.md
   + react-extended-audit-checklist.md
        ↓
4. express-nodejs-production-readiness-checklist.md   (backend feature-complete)
        ↓
5. mearn-full-production-readiness-audit.md      (final full-stack go/no-go)
```

You don't have to run every file every time — pick the one matching your current stage from the table above.

---

## How to Use These Checklists (with AI tools)

These files are designed to be handed to an AI coding assistant **alongside your actual codebase** so it performs the audit for you and returns a structured report.

### Step 1 — Prepare your codebase for handoff
- If using **Cursor / Claude Code / an IDE-integrated AI**: just open your project folder directly — no export needed.
- If using **ChatGPT / Claude.ai / Gemini (web)**: export your project as a `.zip`, or paste the relevant source files/folders directly into the chat, or use a repo-to-text tool if the codebase is large.

### Step 2 — Pick the right checklist
Use the [Index table](#index--which-file-do-i-use) above to pick the file matching your current stage (dev mode vs production, frontend vs backend vs full stack).

### Step 3 — Hand off to the AI
Paste or attach **both**:
1. Your project folder / codebase (or the relevant files)
2. The chosen checklist `.md` file

Example prompt:

> "Here is my project codebase and an audit checklist (`react-production-ready-audit.md`). Go through every section of the checklist against my actual code. For each item, tell me: is it a pass or a fail, why, the exact file/line if it fails, severity, and a recommended fix. At the end, generate the Final Production Risk Report exactly in the format defined at the bottom of the checklist."

### Step 4 — Review the report
The AI should return a structured report per section plus a Final Risk Report with:
- Critical / High / Medium / Low issues
- Category scores out of 10
- A clear deployment decision (✅ Ready / ⚠️ Minor Fixes / 🚫 Not Ready)
- A prioritized action plan

### Step 5 — Fix and re-run
Address Critical and High issues first. Re-run the same checklist against the updated code before moving to the next stage (e.g., don't move from dev-mode audit to production audit until Critical issues are cleared).

### Step 6 — Final gate
Before deploying, always run `mearn-full-production-readiness-audit.md` as the last check — it's the only file that verifies frontend, backend, and database work correctly *together*, not just in isolation.

---

## Works With

These checklists are plain Markdown and work with any AI assistant that can read a codebase and follow instructions:

- ChatGPT (with file upload / Code Interpreter)
- Claude (claude.ai, Claude Code, Claude in Cursor)
- Gemini
- Cursor
- GitHub Copilot Chat
- Any other LLM-based coding assistant

---

## Testing Criteria Summary

Every checklist in this repo checks for, at minimum:

- Build/compilation correctness
- Dev-mode console/runtime health
- Responsive & cross-device behavior (frontend)
- Memory leaks (event listeners, timers, subscriptions, DB connections)
- Security (secrets exposure, injection, auth, headers, dependency vulnerabilities)
- Performance (bundle size, query performance, load testing, Core Web Vitals)
- Error handling & observability (error boundaries, logging, monitoring, alerting)
- Code leaks / dev leftovers (console logs, debug routes, mock data, TODOs)
- Deployment readiness (env config, CI/CD, rollback plan, zero-downtime deploy)
- Accessibility (keyboard nav, screen reader, contrast)
- Business logic integrity (calculations, race conditions, timezone handling)

---

## Contributing

Found a category that's missing, or a check that should be more specific to your stack (Next.js, Remix, React Native, NestJS, etc.)? PRs and issues welcome.

---

## License

MIT
