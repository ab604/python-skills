# Testing Requirements (Python)

## Coverage Requirements

- **Minimum 80% test coverage** for all code
- **100% coverage required** for:
  - Statistical calculations and models
  - Data validation functions
  - Critical business logic
  - Security-related functions

## Test-Driven Development Workflow

1. **RED** - Write a failing test first
2. **GREEN** - Write minimal code to pass the test
3. **REFACTOR** - Improve code while keeping tests green
4. **COVERAGE** - Verify 80%+ coverage maintained

## Running Tests

```bash
uv run --frozen pytest                                   # all tests
uv run --frozen pytest --cov=src --cov-report=term-missing
uv run --frozen pytest -m "not slow"                     # inner loop
pixi run --frozen pytest                                 # in a pixi project
```

Never invoke bare `pytest` or `python`: always through `uv run` or `pixi run`,
so the environment matches the lockfile.

## Non-negotiables

- `assert_frame_equal` for dataframes, never `==`
- `pytest.approx` / `np.testing.assert_allclose` for every float, with a
  tolerance justified by the measurement
- Explicit `rng` / `seed=` arguments; never global random state
- `tmp_path` for all file output; never write into the repository
- `pytest.raises(SpecificError, match=...)`, never `pytest.raises(Exception)`
- `autospec=True` on every patch; `ids=` on every parametrize
- Assert the schema (dtypes) separately from the values

The how-to for each of these is in the
[python-testing](../.claude/skills/python-testing/SKILL.md) skill.

## pytest Configuration

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers --strict-config -ra"
markers = ["slow: long-running tests, deselect with -m 'not slow'"]
filterwarnings = ["error"]

[tool.coverage.report]
fail_under = 80
show_missing = true
exclude_also = ["if TYPE_CHECKING:", "raise NotImplementedError"]
```

`filterwarnings = ["error"]` turns library deprecations into failures while
they are cheap to fix. Recent examples: scikit-learn 1.10 deprecating `C`,
LightGBM 4.7 deprecating `eval_set=`.

## When Tests Fail

1. **Do NOT modify tests** to make them pass (unless the test is wrong)
2. **Fix the implementation** to match expected behaviour
3. **Add more tests** if the failure reveals missing coverage

**Tests are not optional. They enable confident refactoring and ensure code reliability.**
