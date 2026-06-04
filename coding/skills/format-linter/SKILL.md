---
name: format-linter
description: Run format and lint on git-changed files. Supports Python (ruff) and JS/TS (prettier + eslint). Use when asked to format or lint changed files, with optional language filter or --staged flag.
---

# Format & Lint (Changed Files Only)

Run formatting and linting only on files changed in git.

## Instructions

### 1. Get changed files

Collect the list of changed files (staged + unstaged + untracked) from git:

```bash
# Staged and unstaged modifications
git diff --name-only HEAD --diff-filter=d

# Untracked new files
git ls-files --others --exclude-standard
```

If there are no changed files, report "No changed files to format/lint" and stop.

### 2. Filter by language

Split the changed file list into groups:

- **Python**: files matching `*.py`
- **JavaScript/TypeScript**: files matching `*.js`, `*.ts`, `*.jsx`, `*.tsx`, `*.json`, `*.css`, `*.md` (for prettier); `*.js`, `*.ts`, `*.jsx`, `*.tsx` (for eslint)

Skip any language group with zero changed files.

### 3. Run tools on changed files only

Run formatter first, then linter. Pass the explicit file list — never run on the whole project.

#### Python (ruff)

```bash
# Format only changed .py files
ruff format file1.py file2.py ...

# Lint with auto-fix only changed .py files
ruff check --fix file1.py file2.py ...
```

If `ruff` is not installed, suggest: `pip install ruff` or `uv pip install ruff`.

#### JavaScript / TypeScript (prettier + eslint)

```bash
# Format only changed files
npx prettier --write file1.ts file2.tsx ...

# Lint with auto-fix only changed .js/.ts/.jsx/.tsx files
npx eslint --fix file1.ts file2.tsx ...
```

If packages are missing, suggest installing them as dev dependencies.

### 4. Fix remaining lint errors

If the linter exits with errors that `--fix` could not resolve automatically, **read the affected files and apply the fixes manually using the Edit tool**. Common patterns:

#### Python (ruff)

| Rule | Issue | Fix |
|------|-------|-----|
| `F841` | Unused variable in assignment (`x = expr`) | Remove the variable, keep just `expr` (e.g., `x = await foo()` → `await foo()`) |
| `F841` | Unused variable in `with ... as x:` | Remove the `as x` binding (e.g., `with ctx() as x:` → `with ctx():`) |
| `F811` | Redefinition of unused name | Remove or rename the earlier definition |
| `F401` | Imported but unused | Remove the unused import |
| `E711` | Comparison to `None` using `==`/`!=` | Use `is` / `is not` instead |
| `E712` | Comparison to `True`/`False` using `==`/`!=` | Use `if x:` / `if not x:` instead |

#### JavaScript / TypeScript (eslint)

| Rule | Issue | Fix |
|------|-------|-----|
| `no-unused-vars` | Declared but unused variable | Remove declaration or prefix with `_` |
| `@typescript-eslint/no-unused-vars` | Same, for TS | Same |
| `no-undef` | Undefined variable reference | Add missing import or declaration |

After applying manual fixes, **re-run the linter** to confirm all issues are resolved. Repeat until clean.

## Behavior

- **Only touch changed files** — never format or lint the entire project.
- Run formatter first, then linter (formatter output feeds into linter).
- **Fix all lint errors** — both auto-fixable and manual. Use the Edit tool for issues the linter cannot auto-fix.
- Re-run the linter after manual fixes to verify a clean result.
- Report a summary: which files were formatted, which lint issues were auto-fixed, which were manually fixed, and which issues remain (if any).
- If `$ARGUMENTS` specifies a language (e.g., `python` or `js`), only run tools for that language instead of auto-detecting.
- If `$ARGUMENTS` is `--staged`, only process `git diff --cached --name-only --diff-filter=d` (useful as a pre-commit check).
