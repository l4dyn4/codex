# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and similar tools) working in this repository.

## Repository Overview

**Repository:** `l4dyn4/codex`
**Status:** Newly initialized — no source code has been added yet.

This is a blank repository created with a single initialization commit. The only committed file is `.gitkeep`. Future development should populate this repository with source code, configuration, and documentation.

---

## Git Workflow

### Branch Naming

All Claude Code feature branches must follow this pattern:

```
claude/<slug>-<session-id>
```

Never push to `master`/`main` without an explicit request. Always develop on a dedicated feature branch.

### Standard Git Operations

```bash
# Create and switch to a feature branch
git checkout -b claude/<feature>-<session-id>

# Stage specific files (never use git add -A blindly)
git add <file1> <file2>

# Commit with a descriptive message
git commit -m "short imperative summary

Longer explanation if needed."

# Push to remote
git push -u origin <branch-name>
```

### Push Rules

- Always use `git push -u origin <branch-name>`.
- Branch names **must** start with `claude/` — pushes to other branch names will be rejected (HTTP 403).
- If a push fails due to a network error, retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s).

### Commits

- Write commit messages in the imperative mood ("Add feature" not "Added feature").
- Keep the subject line under 72 characters.
- Do not amend published commits; create new ones instead.
- Never use `--no-verify` to skip hooks.

---

## Project Structure (Anticipated)

Because the repository is empty, the structure below is a recommended baseline to follow when code is added. Update this section to reflect reality as the project evolves.

```
codex/
├── CLAUDE.md          # This file — AI assistant guidance
├── README.md          # Human-facing project description (create when ready)
├── src/               # Primary source code
├── tests/             # Test suites
├── docs/              # Documentation
└── .gitignore         # Ignored files
```

---

## Development Conventions

### General

- Prefer editing existing files over creating new ones.
- Do not add unnecessary abstraction for single-use code.
- Do not add comments unless the logic is non-obvious.
- Do not introduce backwards-compatibility shims for code that does not yet exist.
- Do not add error handling for impossible states.

### Security

- Never commit secrets, credentials, `.env` files, or API keys.
- Validate input at system boundaries (user input, external APIs); trust internal code.
- Avoid OWASP Top 10 vulnerabilities: SQL injection, XSS, command injection, etc.

### Code Quality

- Keep solutions simple and focused — only implement what is asked.
- Do not add features, refactor code, or make "improvements" beyond what was requested.
- Three similar lines of code is better than a premature abstraction.

---

## Working with an Empty Repository

When this repository receives its first source code, update the following sections in this file:

1. **Language / Runtime** — Document the primary language and version (e.g., Python 3.12, Node 20, Go 1.22).
2. **Dependencies** — List the package manager and how to install dependencies.
3. **Build & Run** — Describe how to build and run the project locally.
4. **Testing** — Describe how to run the test suite and interpret results.
5. **Linting & Formatting** — List the tools used and how to invoke them.
6. **Environment Variables** — Document required environment variables and point to `.env.example`.
7. **Project Structure** — Replace the placeholder structure above with the real one.

---

## AI Assistant Guidelines

- Read files before modifying them.
- Confirm with the user before taking irreversible or wide-blast-radius actions (deleting files, force-pushing, dropping data, etc.).
- Do not run destructive git operations (`reset --hard`, `push --force`, `clean -f`) unless explicitly requested.
- Do not create documentation files (README, changelogs) unless explicitly asked.
- When in doubt about scope, ask the user rather than over-engineering.
