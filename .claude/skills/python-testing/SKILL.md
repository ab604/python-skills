---
name: python-testing
description: pytest testing for scientific Python — fixtures, parametrization, mocking, polars dataframe assertions, float tolerances, seeded randomness, and coverage. Use when writing or reviewing pytest tests.
metadata:
  origin: adapted from ECC python-testing via claude-code-bioskills
---

# Python Testing

pytest mechanics for reproducible scientific code. Policy — the 80% coverage
floor, the 100% bar for statistical and validation code, the TDD cycle — lives
in `rules/testing.md`; this skill is the how-to.

Related: [python-patterns](../python-patterns/SKILL.md),
[project-environments](../project-environments/SKILL.md).

## When to Activate

- Writing tests for new Python code
- Reviewing an existing test suite
- Debugging a flaky or order-dependent test
- Setting up pytest in a new project

## Setup

```bash
uv add --dev pytest pytest-cov pytest-mock
uv run pytest
```

Always `uv run pytest`. Bare `pytest` picks up whatever is on `PATH`, which is
not necessarily the locked environment.

## The TDD Cycle

1. **RED** — write a failing test that states the behaviour you want
2. **GREEN** — write the least code that passes it
3. **REFACTOR** — improve the implementation, tests staying green

```python
# RED
def test_rescale01_maps_to_unit_interval() -> None:
    assert rescale01([0.0, 5.0, 10.0]) == pytest.approx([0.0, 0.5, 1.0])


# GREEN
def rescale01(x: Sequence[float]) -> list[float]:
    lo, hi = min(x), max(x)
    return [(v - lo) / (hi - lo) for v in x]


# Then the edge cases that GREEN ignored
def test_rescale01_constant_input_is_undefined() -> None:
    with pytest.raises(ZeroDivisionError):
        rescale01([5.0, 5.0, 5.0])
```

The edge-case test is the point. GREEN deliberately produces incomplete code;
the next RED is what makes it correct.

## Fixtures

### Scope

```python
@pytest.fixture                          # default: per test function
def frame() -> pl.DataFrame: ...

@pytest.fixture(scope="module")          # once per test module
def fitted_model(): ...

@pytest.fixture(scope="session")         # once per pytest run
def reference_index(tmp_path_factory): ...
```

Widen scope only for setup that is both expensive and read-only. A
session-scoped fixture that any test mutates couples every test in the suite
and produces failures that depend on `-k` and on ordering.

### Setup and Teardown

`yield` splits the fixture; everything after runs on teardown even if the test
fails:

```python
@pytest.fixture
def duckdb_conn(tmp_path: Path) -> Iterator[duckdb.DuckDBPyConnection]:
    conn = duckdb.connect(str(tmp_path / "test.duckdb"))
    conn.execute("CREATE TABLE peptides (seq VARCHAR, score DOUBLE)")
    yield conn
    conn.close()
```

### conftest.py

Fixtures used by more than one test module go in `tests/conftest.py`, where
pytest finds them without an import:

```python
# tests/conftest.py
import polars as pl
import pytest


@pytest.fixture
def psms() -> pl.DataFrame:
    """Three PSMs: one passing, one failing FDR, one null intensity."""
    return pl.DataFrame(
        {
            "peptide": ["SIINFEKL", "GILGFVFTL", "NLVPMVATV"],
            "q_value": [0.001, 0.05, 0.008],
            "intensity": [1.2e6, 3.4e5, None],
        }
    )
```

Give the fixture a docstring saying what edge cases it encodes. A fixture named
`psms` tells the next reader nothing about why it has three rows.

### Parametrized Fixtures

To run every dependent test against several inputs:

```python
@pytest.fixture(params=["mzML", "mzXML", "raw"])
def spectrum_file(request: pytest.FixtureRequest, tmp_path: Path) -> Path:
    return write_fixture(tmp_path, fmt=request.param)
```

### Autouse

```python
@pytest.fixture(autouse=True)
def deterministic_matplotlib() -> Iterator[None]:
    import matplotlib
    matplotlib.use("Agg")
    yield
    plt.close("all")
```

Use `autouse` sparingly — for environment hygiene, not for supplying data.
Invisible data makes tests hard to read.

## Parametrization

```python
@pytest.mark.parametrize(
    ("charge", "mz", "expected_mass"),
    [
        (1, 1000.5, 999.49),
        (2, 500.75, 999.49),
        (3, 334.17, 999.49),
    ],
    ids=["1+", "2+", "3+"],
)
def test_neutral_mass_from_mz(charge: int, mz: float, expected_mass: float) -> None:
    assert neutral_mass(mz, charge) == pytest.approx(expected_mass, abs=0.01)
```

Always give `ids=`. Stacked `parametrize` decorators produce the Cartesian
product:

```python
@pytest.mark.parametrize("allele", ["A0201", "B0702"])
@pytest.mark.parametrize("length", [9, 10])
def test_predictor_runs(allele: str, length: int) -> None:  # 4 cases
    ...
```

Mark an expected failure inline rather than excluding the case:

```python
@pytest.mark.parametrize(
    "peptide",
    [
        "SIINFEKL",
        pytest.param("SIINFEKLX", marks=pytest.mark.xfail(raises=ValidationError)),
    ],
)
def test_accepts_canonical_residues(peptide: str) -> None:
    assert validate(peptide) == peptide
```

## Assertions

### Exceptions

```python
def test_rejects_unknown_allele() -> None:
    with pytest.raises(ValidationError, match="unknown allele") as excinfo:
        predict(peptide="SIINFEKL", allele="Z9999")
    assert "Z9999" in str(excinfo.value)
```

`match=` is a regex against the message. Without it, the test passes on any
`ValidationError` — including one raised by a typo in the test's own setup.

Never `pytest.raises(Exception)`.

### Floats

```python
assert observed == pytest.approx(expected, abs=1e-4)
assert observed == pytest.approx(expected, rel=1e-6)

import numpy as np
np.testing.assert_allclose(observed_array, expected_array, rtol=1e-6)
```

Pick the tolerance from the measurement. A 10 ppm mass tolerance and a 1e-6
relative tolerance on a likelihood are claims about the instrument and the
solver; a tolerance chosen to make a red test go green is a claim about
nothing, and hides the regression it was introduced to silence.

### polars DataFrames

```python
from polars.testing import assert_frame_equal, assert_series_equal


def test_aggregation(psms: pl.DataFrame) -> None:
    result = summarise(psms)
    expected = pl.DataFrame(
        {"run": ["r1"], "n": [2], "median_q": [0.0045]},
        schema_overrides={"n": pl.UInt32},  # pl.len() gives UInt32, not Int64
    )
    assert_frame_equal(result, expected, check_row_order=False)
```

Useful arguments:

| Argument | Effect |
|----------|--------|
| `check_row_order=False` | order-insensitive (needed after `group_by`) |
| `check_column_order=False` | column-order-insensitive |
| `check_dtypes=False` | last resort — see below |
| `rtol` / `atol` | float tolerance |

Prefer fixing the dtype over passing `check_dtypes=False`. A silent
`UInt32`→`Int64` drift breaks the next join, and suppressing the assertion is
how it reaches production.

Assert the schema as its own test:

```python
def test_output_schema(psms: pl.DataFrame) -> None:
    assert summarise(psms).schema == {
        "run": pl.String,
        "n": pl.UInt32,
        "median_q": pl.Float64,
    }
```

For frames too large to write out literally, assert invariants:

```python
def test_annotation_preserves_rows(large_psms: pl.DataFrame) -> None:
    result = annotate(large_psms)
    assert result.height == large_psms.height          # no fan-out from the join
    assert result["protein"].null_count() == 0         # every PSM mapped
    assert result["q_value"].max() <= 0.01             # filter actually applied
```

## Seeded Randomness

Every test touching sampling, bootstrapping, CV splits or MCMC fixes its seed,
passed explicitly:

```python
def test_bootstrap_ci_is_reproducible() -> None:
    rng = np.random.default_rng(42)
    lo, hi = bootstrap_ci(DATA, n_boot=1000, rng=rng)
    assert (lo, hi) == pytest.approx((0.412, 0.588), abs=1e-3)


def test_same_seed_gives_same_answer() -> None:
    a = fit(DATA, rng=np.random.default_rng(0))
    b = fit(DATA, rng=np.random.default_rng(0))
    assert a.loss == pytest.approx(b.loss)
```

Functions take an `rng` parameter. A function calling `np.random.seed()`
internally cannot be tested independently of the rest of the session, and one
reading a module-level generator gives different answers depending on which
tests ran first.

## Files and Directories

```python
def test_writes_parquet(tmp_path: Path, psms: pl.DataFrame) -> None:
    out = tmp_path / "psms.parquet"
    write_results(psms, out)
    assert_frame_equal(pl.read_parquet(out), psms)


def test_creates_missing_parent(tmp_path: Path, psms: pl.DataFrame) -> None:
    out = tmp_path / "nested" / "deep" / "psms.parquet"
    write_results(psms, out)
    assert out.exists()
```

`tmp_path` is a fresh `Path` per test, cleaned up automatically.
`tmp_path_factory` is its session-scoped equivalent. Never write into the
repository, and never into a hardcoded `/tmp` path — parallel runs collide.

## Mocking

Mock at the process boundary: network, subprocesses, the clock, the filesystem
when it is genuinely inconvenient. Do not mock your own functions — if a test
needs to, the code needs decomposing.

```python
def test_env_var_is_read(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.setenv("PRIDE_API_KEY", "test-key")
    assert build_client().api_key == "test-key"


def test_missing_env_var_raises(monkeypatch: pytest.MonkeyPatch) -> None:
    monkeypatch.delenv("PRIDE_API_KEY", raising=False)
    with pytest.raises(ConfigError, match="PRIDE_API_KEY"):
        build_client()


def test_aligner_receives_thread_count(mocker) -> None:
    run = mocker.patch("myanalysis.align.subprocess.run", autospec=True)
    run.return_value.returncode = 0

    align(reads=Path("a.fastq"), threads=8)

    cmd = run.call_args.args[0]
    assert "-t" in cmd and "8" in cmd
```

Always `autospec=True`. Without it a mock accepts any signature, so the test
keeps passing after the real function's arguments change — the exact regression
the test existed to catch.

Patch where the name is *used*, not where it is defined:

```python
# myanalysis/align.py does: from subprocess import run
mocker.patch("myanalysis.align.run")          # correct
mocker.patch("subprocess.run")                # does nothing here
```

## Markers

```python
@pytest.mark.slow
def test_full_pipeline(reference_index: Path) -> None: ...


@pytest.mark.skipif(shutil.which("bwa") is None, reason="bwa not installed")
def test_alignment_step() -> None: ...
```

```bash
uv run pytest -m "not slow"        # fast inner loop
uv run pytest -m slow              # before committing
```

Declare every marker in `pyproject.toml` and set `--strict-markers`. An
undeclared marker is a typo that silently selects nothing.

## Testing Plots and Tables

Assert structure, not pixels:

```python
def test_plot_labels_and_series(psms: pl.DataFrame) -> None:
    ax = plot_uptake(psms)
    assert ax.get_ylabel() == "Deuteration (%)"
    assert len(ax.get_lines()) == 3


def test_table_reports_sample_size(summary: pl.DataFrame) -> None:
    html = build_summary_table(summary).as_raw_html()
    assert "n = 74" in html
    assert "Median uptake" in html
```

Image comparison (`pytest-mpl`, `--mpl-generate-path`) is worth it only where
the figure itself is the deliverable — and then the baselines are committed.

## Configuration

```toml
[tool.pytest.ini_options]
testpaths = ["tests"]
addopts = "--strict-markers --strict-config -ra"
markers = [
    "slow: long-running; deselect with -m 'not slow'",
    "requires_data: needs data/raw present",
]
filterwarnings = [
    "error",
    # raised inside seaborn 0.13 with pandas 3, not by your code
    "ignore:The copy keyword is deprecated:DeprecationWarning",
]

[tool.coverage.run]
source = ["src"]
branch = true

[tool.coverage.report]
fail_under = 80
show_missing = true
exclude_also = ["if TYPE_CHECKING:", "raise NotImplementedError"]
```

`-ra` prints a summary of everything that was not a plain pass, so skips and
xfails stay visible instead of quietly accumulating. `filterwarnings = ["error"]`
promotes polars and numpy deprecations to failures while they are still cheap.

## Running

```bash
uv run pytest                                   # everything
uv run pytest -m "not slow"                     # fast subset
uv run pytest tests/test_io.py::test_reads_mzml # one test
uv run pytest -k "polars and not slow"          # by name expression
uv run pytest -x --pdb                          # stop and debug at first failure
uv run pytest --lf                              # last-failed only
uv run pytest -n auto                           # parallel (uv add --dev pytest-xdist)
uv run pytest --cov=src --cov-report=term-missing
uv run pytest --cov=src --cov-report=html       # then open htmlcov/index.html
```

Never run the coverage plugin over sampling-heavy tests you are timing —
tracing distorts the runtime badly.

## When Tests Fail

1. **Do not edit the test to pass** unless the test itself is wrong
2. Fix the implementation to match the specified behaviour
3. If the failure revealed a gap, add the missing test
4. Update expected values only when the change is intentional, and say why in
   the commit message

A test changed to accommodate a result is no longer a test.

## Best Practices

### Do

- Annotate test signatures (`-> None` at minimum)
- One behaviour per test; name it after the behaviour
- `assert_frame_equal` for frames, `pytest.approx` for floats
- Explicit `rng`, explicit seeds
- `tmp_path` for all file output
- `autospec=True` on every patch, `ids=` on every parametrize
- Test the schema as well as the values
- Keep the default run fast enough to use as an inner loop

### Don't

- Don't test private helpers — test the public behaviour they support
- Don't share mutable state between tests
- Don't `except` inside a test; use `pytest.raises`
- Don't assert on exact floats
- Don't mock what you own
- Don't leave `print()` in tests; pytest captures and shows assertions
- Don't let a test depend on another test having run

## Anti-Patterns

```python
# Exact float equality
assert mass == 1234.56789

# Frame comparison by ==
assert (result == expected).all()

# Global random state
np.random.seed(42)

# Writes into the repo
df.write_parquet("tests/out.parquet")

# Catches the test's own bugs
with pytest.raises(Exception):
    ...

# Mock accepts any signature
mocker.patch("myanalysis.align.subprocess.run")

# Unreadable parametrize ids
@pytest.mark.parametrize("a,b", [(1, 2), (3, 4)])   # no ids=

# Order-dependent
def test_b_reads_what_test_a_wrote(): ...
```
