# CLAUDE.md

This file provides guidance to AI assistants (Claude and others) working in this repository.

## Repository Overview

**Repository:** `vnder666/japan`
**Status:** Newly initialized — no source code has been committed yet.

This document will evolve as the project takes shape. Update it whenever the project structure, conventions, or workflows change significantly.

---

## Development Branch

Always develop on feature branches. The default development branch for automated tasks is prefixed with `claude/`. Never push directly to `main` without explicit permission.

```bash
git checkout -b claude/<short-description>
git push -u origin claude/<short-description>
```

---

## General Conventions

### Commit Messages
- Use the imperative mood: `Add feature`, `Fix bug`, `Update docs`
- Keep the subject line under 72 characters
- Reference issue numbers where relevant: `Fix login bug (#42)`

### Code Style
- Follow the conventions of whatever language/framework is adopted
- Prefer explicit over implicit
- Keep functions small and focused on a single responsibility
- Avoid over-engineering — solve the actual problem, not hypothetical future ones

### File Organization
- Document the directory layout here once source code is added
- Keep configuration files at the project root
- Source code should live under `src/` or a language-conventional directory

---

## Workflows

### Starting Work
1. Pull the latest changes from the base branch
2. Create a feature branch
3. Make focused, atomic commits
4. Push and open a pull request

### Before Committing
- Run the test suite (document the command here once tests exist)
- Run the linter/formatter (document the command here once configured)
- Ensure no secrets or credentials are staged

### Pull Request Guidelines
- Title should be concise and descriptive (under 70 characters)
- Include a summary of what changed and why
- Link related issues

---

## AI Assistant Instructions

- **Read before editing:** Always read a file before modifying it
- **Minimal changes:** Only change what is necessary for the task; avoid refactoring unrelated code
- **No speculative features:** Do not add features, error handling, or abstractions beyond what is explicitly requested
- **No secrets:** Never commit API keys, passwords, or tokens
- **Ask when uncertain:** If the task is ambiguous, ask for clarification rather than guessing
- **Update this file:** When project structure, tooling, or conventions change, update CLAUDE.md accordingly

---

## Getting Started (to be filled in)

Once the project stack is chosen, document:

```
# Install dependencies
<command>

# Run development server
<command>

# Run tests
<command>

# Build for production
<command>
```

---

## Project Structure (to be filled in)

Document the directory layout once source files are added:

```
/
├── src/          # Application source code
├── tests/        # Test files
├── docs/         # Documentation
└── CLAUDE.md     # This file
```
