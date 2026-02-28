---
name: git-commit
description: Review repository changes, generate a Conventional Commit message, and create a git commit. Use when asked to commit, summarize diffs into a commit, or stage and commit changes.
allowed-tools: Bash(git add *), Bash(git status *), Bash(git diff *), Bash(git commit *), Bash(git log *)
---

## Workflow

1. Run `git status` and `git diff HEAD` to inspect all changes.
2. If there are unstaged changes, stage them with `git add` (prefer adding specific files over `git add -A` to avoid committing sensitive files).
3. Analyze the staged diff and choose the best Conventional Commit type.
4. Write a concise commit message and run `git commit -m "<message>"`.

## Commit Message Rules

Use Conventional Commits format:

- `feat:` — New features
- `fix:` — Bug fixes
- `refactor:` — Code refactoring
- `perf:` — Performance improvements
- `chore:` — Build, version, or non-code changes
- `docs:` — Documentation only

**Format**: `type: short description`

- Use lowercase for the description
- Keep the first line under 72 characters
- Add a body separated by a blank line only when the change needs explanation

Do not add AI attribution lines (`Generated with Claude Code`) or co-author signatures (`Co-Authored-By`) unless explicitly requested.
