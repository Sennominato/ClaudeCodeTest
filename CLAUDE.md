# CLAUDE.md

This file provides guidance for AI assistants (Claude and others) working in this repository.

## Repository Overview

**ClaudeCodeTest** is a test/demonstration repository owned by Sennominato. At present it contains no application source code — it serves as a sandbox for validating Git workflows, Claude Code integrations, and development conventions.

- **Remote**: `http://local_proxy@127.0.0.1:56901/git/Sennominato/ClaudeCodeTest`
- **Default branch**: `master`
- **Created**: 2026-03-04

## Repository Structure

```
ClaudeCodeTest/
├── CLAUDE.md     # This file — AI assistant guidelines
└── README.md     # Project summary
```

As the project grows, source code, tests, configuration, and CI/CD files will be added here. Update this file whenever the structure changes significantly.

## Git Workflow

### Branch Naming

Claude-generated feature branches follow this convention:

```
claude/<short-description>-<session-id>
```

Example: `claude/claude-md-mmbl2pncvgdd0hfi-nmBhV`

Never push to `master` directly. All changes go through a feature branch and should be reviewed via a pull request.

### Commit Messages

Use concise, imperative-mood messages:

```
Add CLAUDE.md with repository conventions
Fix typo in README
Update git workflow documentation
```

- First line: 50 characters or fewer, imperative mood, no trailing period.
- Body (optional): wrap at 72 characters, explain *why* not *what*.

### Push Commands

Always set the upstream tracking branch on first push:

```bash
git push -u origin <branch-name>
```

If a push fails due to a transient network error, retry up to 4 times with exponential backoff (2 s, 4 s, 8 s, 16 s). Do not retry on 403 (permission denied) — investigate the branch name or credentials instead.

### Merging

- Prefer squash-merges for small features to keep `master` history clean.
- Rebase long-lived branches on `master` before opening a pull request.
- Never force-push to `master`.

## Development Setup

There are currently no build tools or runtime dependencies. When a language/framework is added, document the setup here, for example:

```bash
# Example (not yet applicable)
npm install      # install dependencies
npm test         # run tests
npm run build    # compile
```

## Coding Conventions

These apply once source code is introduced:

### General

- Prefer clarity over cleverness.
- Keep functions small and single-purpose.
- Avoid premature abstractions — don't create helpers until a pattern repeats three or more times.
- Delete dead code rather than commenting it out.

### Naming

| Construct | Style | Example |
|-----------|-------|---------|
| Variables / functions | `camelCase` (JS/TS) or `snake_case` (Python) | `getUserById` / `get_user_by_id` |
| Classes / types | `PascalCase` | `UserProfile` |
| Constants | `UPPER_SNAKE_CASE` | `MAX_RETRIES` |
| Files | `kebab-case` (JS/TS) or `snake_case` (Python) | `user-profile.ts` / `user_profile.py` |

### Error Handling

- Validate at system boundaries (user input, external APIs) and trust internal code.
- Do not add fallbacks for scenarios that cannot happen.
- Bubble errors up with meaningful context; avoid swallowing exceptions silently.

### Security

- Never commit secrets, tokens, or credentials. Use environment variables or a secrets manager.
- Sanitize all user-supplied input before use in queries, shell commands, or HTML output.
- Follow OWASP Top 10 guidance (SQL injection, XSS, CSRF, etc.).

## Testing

When tests are added:

- Co-locate unit tests with source files **or** place them under a top-level `tests/` / `__tests__/` directory — choose one and be consistent.
- Aim for tests that cover behaviour, not implementation details.
- All tests must pass before opening a pull request.

Run tests with (update when applicable):

```bash
# placeholder — fill in once a test framework is chosen
```

## CI/CD

No CI/CD pipelines exist yet. When added (e.g. GitHub Actions under `.github/workflows/`), document the key workflows here:

- **lint** — runs on every push
- **test** — runs on every push and pull request
- **deploy** — runs on merge to `master`

## AI Assistant Guidelines

When working in this repository:

1. **Read before writing** — understand existing code and conventions before making changes.
2. **Minimal changes** — only change what is necessary; do not refactor surrounding code unless asked.
3. **No unnecessary files** — do not create documentation files, READMEs, or config files unless explicitly requested.
4. **Keep CLAUDE.md current** — update this file if the project structure, tooling, or conventions change materially.
5. **Respect the branch model** — develop on the designated `claude/` branch and push only there.
6. **Confirm before destructive actions** — ask the user before deleting files, dropping tables, force-pushing, or any other hard-to-reverse operation.
7. **No secrets in code** — never hardcode credentials, tokens, or API keys.
