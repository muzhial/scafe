---
name: git-commit
description: Create well-scoped git commits with concise Conventional Commit messages. Use whenever asked to commit repository changes, whether the intended changes are staged, unstaged, or untracked.
---

## Workflow
1. Run `git status --short`, `git diff`, and `git diff --cached` to distinguish
   untracked, unstaged, and staged changes. Inspect relevant untracked files before
   adding them.
2. Determine the intended commit scope from the user's request and the existing
   staged selection. Treat already-staged changes as deliberate unless the user asks
   to change that selection.
3. Stage only in-scope paths. Do not add unrelated changes; ask the user if the scope
   cannot be determined safely.
4. Re-run `git diff --cached` and generate the commit message from that exact diff.
   Stop and report if there are no staged changes.
5. Create the commit with the chosen message, then verify and report the resulting
   commit.

## Commit Message Rules
Follow repository-specific commit conventions when present. Otherwise, use
Conventional Commits. Common types include:
- `feat:` - New features
- `fix:` - Bug fixes
- `refactor:` - Code refactoring
- `perf:` - Performance improvements
- `chore:` - Build, version, or non-code changes
- `docs:` - Documentation only
- `test:` - Test changes
- `build:` / `ci:` - Build system or CI changes

Format: `type: short description` or `type(scope): short description`
- Use lowercase for the description
- Keep the first line under 73 characters
- If a body is included, keep it to 2–5 concise, clear, self-contained lines.
- Cover only the main intent and impact; do not enumerate minor implementation details.
- Make the body understandable without source documents or plans. Do not use their
  sections, headings, numbered items, or location pointers as a substitute for
  describing the actual change.
