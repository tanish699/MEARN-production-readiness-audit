# Code Handoff Generator — AI Prompt

Use this prompt with an AI coding assistant (Claude Code, Cursor, Copilot Chat, etc.) that has access to your project folder. It instructs the AI to produce a **single self-contained Markdown file** that lets another AI/LLM understand and continue the project with zero prior context.

---

## The Prompt

```
You are generating a CODE HANDOFF DOCUMENT for this project. The output must be a single Markdown file that another AI/LLM (with no prior knowledge of this codebase) can read and immediately understand the project well enough to make changes, debug issues, or continue development.

Create a file named `HANDOFF.md` in the project root with the following structure:

## 1. Project Overview
Write a clear explanation of the project for an AI reader, covering:
- What the project does (purpose, target users, core value)
- Tech stack (languages, frameworks, libraries, key versions)
- Architecture pattern used (e.g. MVVM, feature-based, layered, monorepo)
- Key third-party services/APIs it depends on (auth providers, databases, payment gateways, etc.)
- Current state of the project (what's done, what's in progress, known issues/TODOs)
- Any important conventions or rules the codebase follows (naming, folder structure rules, state management patterns, styling approach)

## 2. Folder Structure
Generate a full directory tree of the project (respect .gitignore — exclude node_modules, build/, dist/, .git, and other generated/dependency folders).
Use standard tree formatting, e.g.:
project-root/
├── src/
│   ├── components/
│   │   └── Button.tsx
│   └── App.tsx
├── package.json
└── README.md

Annotate non-obvious folders/files with a short one-line comment on what they're for.

## 3. File Contents
For EVERY source file in the project (excluding generated/dependency folders, lock files, and binary assets), include:
- The full relative file path as a heading
- The complete, unmodified file content in a fenced code block with the correct language identifier

Order files logically (config files first, then entry points, then by feature/module, matching the folder tree order above).

Do not truncate, summarize, or omit any code file content — reproduce it in full so another AI can reconstruct the entire codebase from this document alone.

## 4. How to Resume Work
Add a final section written directly to the next AI, explaining:
- What the likely next task(s) are, based on current TODOs/incomplete code
- Any setup steps needed to run the project locally (env vars, install commands, build/run commands)
- Gotchas or context that isn't obvious from the code alone (e.g. "the auth flow relies on a stubbed API — replace before production")

---

Output everything into ONE file: HANDOFF.md. Do not split it across multiple files. Do not ask me questions — infer everything you can directly from the codebase. If something is genuinely ambiguous (e.g. intended purpose of an unclear file), note it as an open question in Section 1 rather than guessing silently.
```

---

## Usage Notes

- Paste this prompt into an AI tool that has **direct file access** to your project (Claude Code, Cursor, an agentic CLI, etc.) — an AI without file access can't read every file's contents.
- For large projects, you may want to run this per top-level module/feature folder instead of the whole repo at once, to avoid context limits — just adjust "this project" to "this folder" and change the output filename accordingly (e.g. `HANDOFF-auth-module.md`).
- The resulting `HANDOFF.md` can be pasted into a fresh AI chat session (or attached as a file) to instantly onboard it to your codebase.
