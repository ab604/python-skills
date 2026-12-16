---
name: verify
description: Run the full Python verification loop before committing. Checks format, lint, tests, coverage, and code quality.
---

# /verify - Python Verification Loop

Run all quality gates before committing code. Produces a READY or NOT READY verdict.

Use `uv run --frozen` in Python-only projects and `pixi run --frozen` in
mixed-language projects; the commands below show uv.

## Verification Phases

Run each phase in order. A failure in any phase blocks the verdict.

### Phase 1: Environment Check

```bash
uv lock --check          # or: pixi lock --check
```

Pass criteria: the lockfile matches `pyproject.toml` (or `pixi.toml`).

### Phase 2: Format

```bash
uv run --frozen ruff format --check .
```

If it fails, run `uv run --frozen ruff format .` and re-check.

### Phase 3: Lint

```bash
uv run --frozen ruff check .
```

Pass criteria: 0 errors. Use `--fix` for autofixable issues; fix the rest by hand.

### Phase 4: Tests and Coverage

```bash
uv run --frozen pytest --cov=src --cov-report=term-missing
```

Pass criteria: all tests pass, with `filterwarnings = ["error"]` in force;
coverage at least 80% overall and 100% for statistical, validation and
security code.

### Phase 5: Pipeline Dry Run (if there is a Makefile)

```bash
make -n
```

Pass criteria: the planned commands are the ones you expect; nothing rebuilds
that should not.

### Phase 6: Code Review

```
/code-review
```

Pass criteria: no CRITICAL or HIGH issues.

### Phase 7: Diff Review

```bash
git diff --stat HEAD
git diff HEAD
```

Confirm: no unintended files, no debug `print()`, no hardcoded paths or
credentials, lockfile included if dependencies changed.

## Verdict Format

```
## Verification Report

| Phase         | Status  | Notes                    |
|---------------|---------|--------------------------|
| Environment   | ✅ PASS | uv.lock up to date        |
| Format        | ✅ PASS |                          |
| Lint          | ✅ PASS | 0 errors                 |
| Tests         | ✅ PASS | 142 passed, 91% coverage |
| Pipeline      | ✅ PASS | make -n as expected      |
| Code review   | ✅ PASS | No CRITICAL/HIGH issues  |
| Diff review   | ✅ PASS |                          |

## Verdict: ✅ READY TO COMMIT
```

Or:

```
## Verdict: ❌ NOT READY

**Blocking issues:**
1. [Phase] - [specific issue]
```

## Related Commands

- `/plan` - Plan before implementing
- `/tdd` - Write tests first
- `/code-review` - Standalone code review
