# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Status

This repository is in its **initial state** — no source code, dependencies, or configuration files have been committed yet. This CLAUDE.md serves as a foundational conventions document to guide development from the start.

## Repository Information

- **Remote**: `http://local_proxy@127.0.0.1:35855/git/Alpha13echo/Alpha13echo`
- **Default development branch**: `claude/add-claude-documentation-Vf6ni`
- **Primary branch pattern**: Feature branches prefixed with `claude/`

## Git Workflow

### Branch Conventions

- All AI-assisted development branches must start with `claude/` and end with the session ID suffix (e.g., `claude/feature-name-<session-id>`)
- Never push to a branch that does not follow the `claude/` prefix convention without explicit user permission
- Always use `git push -u origin <branch-name>` when pushing

### Commit Messages

Write clear, descriptive commit messages in the imperative mood:

```
Add user authentication module
Fix null pointer dereference in parser
Update dependencies to latest stable versions
```

Do not use vague messages like "fix bug" or "update stuff".

### Push Retry Policy

If `git push` fails due to a network error, retry up to 4 times with exponential backoff:
- Wait 2s, then retry
- Wait 4s, then retry
- Wait 8s, then retry
- Wait 16s, then retry

Do **not** retry on 403 (permission denied) — this indicates a wrong branch name or missing authorization.

## Development Conventions (To Be Established)

As the codebase grows, update this file with:

### Project Structure

Document the top-level directory layout here once files are added. Example:

```
/
├── src/          # Application source code
├── tests/        # Test files
├── docs/         # Documentation
├── scripts/      # Utility scripts
└── CLAUDE.md     # This file
```

### Language & Tooling

Record here once chosen:
- **Language**: (e.g., TypeScript, Python, Go, Rust)
- **Runtime/Version**: (e.g., Node 20, Python 3.12)
- **Package manager**: (e.g., npm, pnpm, pip, cargo)
- **Test framework**: (e.g., Jest, pytest, go test)
- **Linter/Formatter**: (e.g., ESLint + Prettier, ruff, gofmt)

### Running Common Tasks

Update this section once scripts/tooling are defined:

```bash
# Install dependencies
# <command here>

# Run tests
# <command here>

# Build
# <command here>

# Lint
# <command here>

# Format
# <command here>
```

## AI Assistant Guidelines

### What to Do

- **Read before modifying**: Always read a file before editing it. Understand existing code before suggesting changes.
- **Prefer editing over creating**: Modify existing files rather than creating new ones when possible.
- **Keep changes minimal**: Only make changes that are directly requested or clearly necessary. Do not refactor, add comments, or "improve" code beyond the task.
- **Use dedicated tools**: Use Read/Write/Edit/Grep/Glob tools instead of raw shell commands like `cat`, `grep`, `find`.
- **Parallelize independent operations**: When multiple independent reads or searches are needed, run them in parallel.
- **Update this file**: When the codebase grows or conventions are established, keep CLAUDE.md up to date.

### What Not to Do

- Do not add features, error handling, or abstractions beyond what is asked.
- Do not add docstrings, comments, or type annotations to code you did not change.
- Do not introduce security vulnerabilities (SQL injection, XSS, command injection, etc.).
- Do not push to `main`/`master` or any branch not designated for the current session.
- Do not amend commits that have already been pushed — create new commits instead.
- Do not use `--no-verify` or other hook-bypass flags.
- Do not skip reading files before editing them.

### Security

- Validate all input at system boundaries (user input, external APIs).
- Trust internal code and framework guarantees — do not add redundant validation internally.
- Never commit secrets, credentials, or `.env` files.
- If security-sensitive code is written, flag it explicitly for user review.

## Updating This File

When the project gains real structure, update the following sections:

1. **Project Structure** — document the actual directory layout
2. **Language & Tooling** — fill in the chosen stack
3. **Running Common Tasks** — add real commands
4. **Architecture Notes** — describe key design decisions, data flow, module boundaries
5. **Testing Conventions** — describe test naming, organization, coverage expectations
6. **Code Style** — document formatting rules and naming conventions
