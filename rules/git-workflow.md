# Git Workflow

## Commit Message Format

```
<type>: <description>

<optional body>
```

Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`

Examples:
- `feat: add grouped cross-validation to model training`
- `fix: handle null scores in past-only features`
- `test: add schema tests for summary output`

## Pull Request Workflow

1. **Analyse full commit history** (not just the latest commit)
2. **Use `git diff [base-branch]...HEAD`** to see all changes
3. **Draft a PR summary** explaining the why
4. **Include a test plan** with verification steps
5. **Push with `-u`** if it is a new branch

## Branch Naming

```
feature/grouped-cv
fix/null-handling-features
refactor/cleanup-pipeline
docs/update-readme
```

## Python-Specific Git Practices

### Files to Commit

```
pyproject.toml
uv.lock               # Python-only projects
.python-version
pixi.toml
pixi.lock             # mixed-language projects
Makefile
src/  scripts/  tests/
```

### Files to Ignore

```
.venv/
.pixi/
__pycache__/
*.pyc
.pytest_cache/
.ruff_cache/
.coverage
htmlcov/
dist/
.env
data/raw/
*.parquet             # unless a small committed fixture
results/
```

## Before Committing Checklist

- [ ] `uv run --frozen ruff format --check .` passes
- [ ] `uv run --frozen ruff check .` passes
- [ ] `uv run --frozen pytest --cov=src` passes, coverage >= 80%
- [ ] No hardcoded secrets or sensitive data
- [ ] Lockfile committed if dependencies changed
- [ ] Commit message follows the format
