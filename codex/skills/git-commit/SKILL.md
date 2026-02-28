---
name: git-commit
description: Review repository changes, generate a Conventional Commit message, and create a git commit. Use when asked to summarize current diffs into a commit message and commit the staged or unstaged changes.
---

## Workflow
1. Run `git status` and `git diff HEAD` to inspect all changes.
2. If unstaged changes exist, run `git add -A` to stage everything.
3. Analyze the staged diff and choose the best Conventional Commit type.
4. Write a concise commit title and run `git commit -m "<message>"`.

## Commit Message Rules
Use Conventional Commits:
- `feat:` - New features
- `fix:` - Bug fixes
- `refactor:` - Code refactoring
- `perf:` / `optimize:` - Performance improvements
- `chore:` - Build, version, or non-code changes
- `docs:` - Documentation only

Format: `type: short description`
- Use lowercase for the description
- Keep the first line under 72 characters
- Include an issue ID when relevant, for example: `fix: resolve login bug OK-12345`

Do not add AI attribution lines or co-author signatures unless explicitly requested.
