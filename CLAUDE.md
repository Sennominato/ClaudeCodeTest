# CLAUDE.md

This file provides guidance for AI assistants (Claude Code and others) working in this repository.

## Repository Overview

**ClaudeCodeTest** is a starter/test repository owned by Sennominato. As of the current state, it contains only a README and this CLAUDE.md — it is a blank slate intended for future development.

- **Remote**: `http://local_proxy@127.0.0.1:43921/git/Sennominato/ClaudeCodeTest`
- **Default branch**: `master`
- **Single commit history**: repository was initialized with a README

## Repository Structure

```
ClaudeCodeTest/
├── README.md       # Project title only — to be expanded as the project grows
└── CLAUDE.md       # This file
```

## Git Workflow

### Branch Naming
- Feature branches created by Claude must follow the pattern: `claude/<task-description>-<session-id>`
- Example: `claude/claude-md-mmbki3hmtk0y746v-LNyUd`

### Pushing Changes
Always push with the upstream flag:
```bash
git push -u origin <branch-name>
```

On network failures, retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s).

### Commit Messages
- Use clear, descriptive commit messages in the imperative mood
- Example: `Add authentication module`, `Fix null pointer in user service`

## Development Conventions (Defaults)

Since no language or framework has been established yet, these are the defaults to follow until the project defines its own:

- **Keep changes minimal and focused** — only modify what is required for the task
- **No unnecessary files** — do not create boilerplate or scaffolding unless explicitly requested
- **No premature abstractions** — favor simple, direct implementations over over-engineered ones
- **Security first** — avoid introducing OWASP Top 10 vulnerabilities (XSS, SQL injection, command injection, etc.)
- **No commented-out code** — delete unused code rather than leaving it commented out

## Working With This Repository

### Before Making Changes
1. Check which branch you should be working on (task instructions will specify)
2. Ensure you are on the correct branch before making commits
3. Read existing files before proposing or making changes to them

### When Adding New Code
As the project grows, update this file to document:
- The language/runtime and version
- Build commands (e.g., `npm run build`, `make`, `cargo build`)
- Test commands and how to run them
- Lint/format commands
- Any environment setup required (`.env` files, secrets, etc.)

## Notes for AI Assistants

- This repository has **no build system, tests, or dependencies** yet — do not assume any tooling is present
- Do not create `package.json`, `Makefile`, or similar files unless explicitly requested
- If asked to implement a feature, ask for clarification on the target language/framework if not specified
- Always commit and push changes to the designated branch specified in task instructions
