# CLAUDE.md

This file provides guidance for AI assistants working in this repository.

## Repository Overview

- **Name:** aaa
- **Status:** Newly initialized repository (no application code yet)
- **Remote:** `benzhemin/aaa`

## Project Structure

```
/
├── CLAUDE.md          # AI assistant guidance (this file)
└── .git/              # Git metadata
```

This repository is in its initial state. As files and directories are added, update this section to reflect the current structure.

## Development Workflow

### Branching

- Feature branches should follow the pattern `claude/<description>-<id>`.
- Always push with `git push -u origin <branch-name>`.

### Commits

- Write clear, descriptive commit messages.
- Keep commits focused on a single logical change.

### Code Style

No language or framework has been chosen yet. When code is added, document the following here:

- Language(s) and runtime versions
- Formatter and linter configuration
- Naming conventions
- File organization patterns

### Testing

No test framework is configured yet. When tests are added, document:

- How to run tests
- Test file naming and location conventions
- Coverage requirements

### Building & Running

No build system is configured yet. When one is added, document:

- Build commands
- Run commands
- Environment variables and configuration

## Conventions for AI Assistants

1. **Read before editing** — Always read a file before proposing changes.
2. **Minimal changes** — Only modify what is necessary to fulfill the request.
3. **No over-engineering** — Avoid adding features, abstractions, or error handling beyond what is asked.
4. **Security** — Do not introduce command injection, XSS, SQL injection, or other vulnerabilities. Do not commit secrets or credentials.
5. **Update this file** — When significant structural or workflow changes are made to the repo, update CLAUDE.md to reflect them.
