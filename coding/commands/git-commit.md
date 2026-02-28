---
description: Generates clear commit messages from git diffs. Then create a git commit.
allowed-tools: Bash(git add:*), Bash(git status:*), Bash(git commit:*)
---

## Instructions
1. Run `git status` and `git diff HEAD` to inspect all changes.
2. If there are unstaged changes, run `git add -A` to stage them.
3. Analyze the combined diff and generate a Conventional Commit message.
4. After generating the commit message, run the `git commit` command to create the commit.

## Commit Message Format
Use Conventional Commits format:
- `feat:` - New features
- `fix:` - Bug fixes
- `refactor:` - Code refactoring
- `perf:` / `optimize:` - Performance improvements
- `chore:` - Build, version, or non-code changes
- `docs:` - Documentation only

**Format**: `type: short description`
- Use lowercase
- Keep first line under 72 characters
- Include issue number if applicable: `fix: resolve login bug OK-12345`

**IMPORTANT - Claude Code commits**:
- Do NOT include "Generated with Claude Code" link
- Do NOT include "Co-Authored-By: Claude" signature
- Commit message should be indistinguishable from human-written commits