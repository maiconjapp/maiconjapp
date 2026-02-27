# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

---

## Repository Overview

**Project:** maiconjapp
**Status:** Newly initialized repository — no source code has been committed yet.

This document will be updated as the project evolves. When source code, tooling, and conventions are established, this file should reflect them accurately.

---

## Repository Structure

> _To be filled in as the project grows._

```
maiconjapp/
├── CLAUDE.md          # This file
└── ...                # Project files to be added
```

---

## Development Workflow

### Branching Strategy

- All AI-assisted development branches must follow the pattern: `claude/<description>-<session-id>`
- Feature branches: `feature/<short-description>`
- Bug fix branches: `fix/<short-description>`
- Never push directly to `main` or `master` without a pull request review.

### Git Commit Conventions

Use conventional commits format:

```
<type>(<scope>): <short summary>

<optional body>

<optional footer>
```

**Types:** `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `ci`

Examples:
```
feat(auth): add JWT token validation
fix(api): handle null response from upstream service
docs: update CLAUDE.md with development workflow
```

### Pull Requests

- Keep PRs focused and small — one concern per PR.
- Write a clear summary in the PR description explaining *what* and *why*.
- All checks must pass before merging.

---

## Git Operations

### Pushing Changes

Always push with upstream tracking:
```bash
git push -u origin <branch-name>
```

### Retry on Network Failures

If push/fetch fails due to network errors, retry with exponential backoff:
- Attempt 1 → wait 2s → Attempt 2 → wait 4s → Attempt 3 → wait 8s → Attempt 4 → wait 16s → give up and report error.

---

## Code Style & Conventions

> _To be filled in once a language/framework is chosen._

Key areas to document when the stack is defined:
- **Language:** (e.g., TypeScript, Python, Go)
- **Formatter:** (e.g., Prettier, Black, gofmt) — always run before committing
- **Linter:** (e.g., ESLint, Ruff, golangci-lint)
- **Naming conventions:** files, functions, variables, classes
- **Import ordering rules**

---

## Testing

> _To be filled in once a testing framework is chosen._

Key areas to document:
- Test runner command (e.g., `npm test`, `pytest`, `go test ./...`)
- Test file location and naming conventions
- Coverage requirements
- When to write unit vs integration vs e2e tests

**General rule:** always run tests before pushing changes.

---

## Build & Run

> _To be filled in once build tooling is established._

Expected sections:
- Install dependencies
- Development server / local run
- Production build
- Environment variable setup (`.env.example`)

---

## Environment Variables

> _To be filled in once environment configuration is needed._

- Never commit `.env` files containing real secrets.
- Always maintain an `.env.example` with all required keys and placeholder values.
- Document what each variable does.

---

## CI/CD

> _To be filled in once CI/CD pipelines are configured._

Expected pipeline stages:
1. Lint
2. Test
3. Build
4. Deploy (on merge to `main`)

---

## AI Assistant Guidelines

### Dos

- **Read before editing.** Always read a file before making changes.
- **Minimal changes.** Only modify what is directly necessary for the task.
- **Follow existing conventions.** Match the style, naming, and patterns already in the codebase.
- **Run tests** after making code changes (once a test suite exists).
- **Commit clearly.** Write descriptive commit messages following the conventional commits format above.
- **Use the correct branch.** Develop on the branch specified in the task context. Never push to `main` or `master` directly.

### Don'ts

- Do not add features, refactors, or "improvements" beyond what was asked.
- Do not add comments or docstrings to code you did not change.
- Do not introduce security vulnerabilities (SQL injection, XSS, command injection, etc.).
- Do not commit secrets, credentials, or `.env` files.
- Do not use `--no-verify` to skip git hooks.
- Do not force-push to shared branches.
- Do not create files unnecessarily — prefer editing existing ones.

### Security

- Validate all user input at system boundaries.
- Never store secrets in code — use environment variables.
- Follow OWASP Top 10 guidelines when writing web-facing code.
- When in doubt about a potentially destructive operation, ask the user for confirmation before proceeding.

---

## Updating This File

This CLAUDE.md should be kept up to date as the project matures. When you:

- Choose a language or framework → update **Code Style & Conventions**
- Add a test suite → update **Testing**
- Set up build tooling → update **Build & Run**
- Configure CI/CD → update **CI/CD**
- Define environment variables → update **Environment Variables**
- Establish the directory structure → update **Repository Structure**
