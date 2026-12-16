---
name: tdd
description: Test-driven development workflow for Python with pytest. Write tests first, then implement. Use for new features, bug fixes, and refactoring.
---

# /tdd - Test-Driven Development for Python

**RED → GREEN → REFACTOR**

1. **RED** - Write a failing test
2. **GREEN** - Write minimal code to pass
3. **REFACTOR** - Improve while keeping tests green

## When to Use

- New functions or features
- Bug fixes (first write a test that reproduces the bug)
- Refactoring
- New models or pipeline steps

## Workflow

### Step 1: Define Expected Behaviour

```python
# rescale01: rescale values to [0, 1]
# - minimum maps to 0, maximum to 1
# - nulls stay null
# - constant input gives NaN
```

### Step 2: Write Failing Tests

```python
# tests/test_rescale.py
import math

import polars as pl
import pytest
from polars.testing import assert_series_equal

from myanalysis.processing import rescale01


@pytest.mark.parametrize(
    ("values", "expected"),
    [([0.0, 5.0, 10.0], [0.0, 0.5, 1.0]), ([-10.0, 0.0, 10.0], [0.0, 0.5, 1.0])],
    ids=["positive", "spans-zero"],
)
def test_rescale01_maps_to_unit_interval(values: list[float], expected: list[float]) -> None:
    assert_series_equal(rescale01(pl.Series(values)), pl.Series(expected))


def test_rescale01_keeps_nulls() -> None:
    assert rescale01(pl.Series([0.0, None, 10.0])).to_list() == [0.0, None, 1.0]


def test_rescale01_constant_input_is_nan() -> None:
    assert all(math.isnan(v) for v in rescale01(pl.Series([5.0, 5.0])).to_list())
```

### Step 3: Run Them (They Must Fail)

```bash
uv run --frozen pytest tests/test_rescale.py
```

### Step 4: Implement the Minimum

```python
# src/myanalysis/processing.py
import polars as pl


def rescale01(x: pl.Series) -> pl.Series:
    return (x - x.min()) / (x.max() - x.min())
```

### Step 5: Run Again (They Must Pass), Then Refactor

### Step 6: Coverage

```bash
uv run --frozen pytest --cov=src --cov-report=term-missing
```

## Coverage Standards

| Code Type | Minimum |
|-----------|---------|
| General code | 80% |
| Statistical calculations | 100% |
| Data validation | 100% |
| Security functions | 100% |

## Common Mistakes

**DON'T:** write the implementation first; edit tests to make them pass;
test private helpers; assert exact floats.

**DO:** start with the simplest test; run tests after every change; test
behaviour, schema and error paths; keep tests independent and fast.

## Related Commands

- `/plan` - Plan implementation before starting
- `/code-review` - Review code after implementation
