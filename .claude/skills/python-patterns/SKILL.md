---
name: python-patterns
description: Idiomatic Python for scientific work — ruff, type hints, polars dataframes, DuckDB, seaborn plots, great_tables output, error handling, and project layout. Use when writing or reviewing Python code.
metadata:
  origin: adapted from ECC python-patterns via claude-code-bioskills
---

# Python Patterns

Idiomatic Python for reproducible scientific analysis. For testing, see
[python-testing](../python-testing/SKILL.md).

## When to Activate

- Writing or reviewing Python code
- Setting up a new Python project or environment
- Choosing a dataframe, plotting or table library
- Refactoring analysis scripts

## The Default Stack

| Concern | Tool | Never |
|---------|------|-------|
| Interpreter | **Python 3.13**, pinned per project | unpinned / system python |
| Environment | **uv**; **pixi** for mixed-language projects | pip, bare conda, virtualenv, poetry |
| Lint + format | **ruff** | black, isort, flake8, pylint |
| Dataframes | **polars** | pandas (unless a dependency forces it) |
| Plots | **seaborn** (on matplotlib) | plotnine, plotly, bare matplotlib |
| Tables | **great_tables** | manual HTML, tabulate, `df.to_html()` |
| Tests | **pytest** | unittest, nose |
| Arrays / numerics | numpy, scipy | — |
| Arrow interop | **pyarrow** (required by seaborn, see below) | — |
| SQL on files | **DuckDB** | sqlite for analytics, pandas.read_sql |
| Bayesian models | **stanli** (Stan) | see [python-bayes](../python-bayes/SKILL.md) |

Deviating from this list is a decision to justify in the commit message, not a
default to drift into.

## Environment Management

Python-only projects use **uv**; projects that mix Python with R or need
command-line tools use **pixi** (which resolves PyPI packages with uv's engine).
Setup, lockfiles and Make integration are in
[project-environments](../project-environments/SKILL.md).

```bash
uv init --python 3.13 myanalysis && cd myanalysis
uv python pin 3.13                  # writes .python-version: commit it
uv add polars seaborn great-tables pyarrow numpy scipy
uv add --dev pytest pytest-cov ruff
uv run --frozen python scripts/analyse.py
```

Commit `pyproject.toml`, `uv.lock` **and** `.python-version`.

### Working Around an Ambient venv

If a `VIRTUAL_ENV` is already active, it will shadow uv's project environment.
Clear it explicitly rather than deactivating interactively:

```bash
env -u VIRTUAL_ENV uv run --project . python scripts/analyse.py
```

## Core Principles

### 1. Readability Counts

```python
# Good
def get_high_confidence_peptides(psms: pl.DataFrame, fdr: float = 0.01) -> pl.DataFrame:
    """Return PSMs passing the FDR threshold."""
    return psms.filter(pl.col("q_value") <= fdr)


# Bad
def ghcp(p, f=0.01):
    return p.filter(pl.col("q") <= f)
```

### 2. Explicit Is Better Than Implicit

```python
# Good — the caller can see and change every knob
result = fit_model(data, n_chains=4, seed=42, max_iter=2000)

# Bad — hidden global state
configure()
result = fit_model(data)
```

### 3. EAFP — Easier to Ask Forgiveness Than Permission

```python
# Good
try:
    value = config["threads"]
except KeyError:
    value = DEFAULT_THREADS

# Bad — races, and duplicates the lookup
if "threads" in config:
    value = config["threads"]
else:
    value = DEFAULT_THREADS
```

## Type Hints

Annotate every function signature. Use built-in generics — `typing.List` and
friends have been unnecessary since 3.9:

```python
from collections.abc import Iterable, Iterator, Sequence
from pathlib import Path

import polars as pl


def load_peptides(path: Path, min_length: int = 8) -> pl.DataFrame:
    ...


def summarise(values: Sequence[float]) -> dict[str, float]:
    ...


def stream_records(paths: Iterable[Path]) -> Iterator[Record]:
    ...
```

Import abstract containers from `collections.abc`, not `typing`. Accept the
widest type you can use (`Sequence`, `Iterable`) and return the narrowest type
you can promise (`list`, `pl.DataFrame`).

### Type Aliases

```python
type PeptideId = str
type ScoreMatrix = dict[PeptideId, list[float]]
```

The `type` statement (3.12+) is preferred over bare assignment aliases.

### Protocols Over Inheritance

```python
from typing import Protocol


class Scorer(Protocol):
    def score(self, peptide: str) -> float: ...


def rank(peptides: list[str], scorer: Scorer) -> list[str]:
    return sorted(peptides, key=scorer.score, reverse=True)
```

A Protocol lets `MixMHCpredScorer` and `NetMHCpanScorer` be interchangeable
without a shared base class.

## polars Patterns

polars is the default dataframe library. It is faster, has a real type system,
and its expression API composes in a way pandas' does not.

### Expressions, Not Loops

```python
# Good — one query, parallelised, lazily optimisable
result = (
    psms
    .filter(pl.col("q_value") <= 0.01)
    .with_columns(
        length=pl.col("peptide").str.len_chars(),
        log_intensity=pl.col("intensity").log10(),
    )
    .group_by("run")
    .agg(
        n=pl.len(),
        median_length=pl.col("length").median(),
    )
)

# Bad — row-wise Python, orders of magnitude slower
rows = []
for row in psms.iter_rows(named=True):
    if row["q_value"] <= 0.01:
        rows.append({...})
```

### Lazy Frames for Large Data

```python
# Scans without reading; the optimiser pushes the filter into the scan
result = (
    pl.scan_parquet("data/processed/*.parquet")
    .filter(pl.col("run").is_in(runs_of_interest))
    .select("peptide", "protein", "intensity")
    .collect()
)
```

Use `scan_*` over `read_*` whenever the file is larger than comfortable in
memory, and `.collect()` once at the end.

### Explicit Schemas

```python
schema = {
    "peptide": pl.String,
    "protein": pl.String,
    "q_value": pl.Float64,
    "charge": pl.UInt8,
}
psms = pl.read_csv("psm.tsv", separator="\t", schema_overrides=schema)
```

Never rely on dtype inference for data that feeds a join. An inferred `Int64`
on one side and `String` on the other fails at join time, far from the cause.

### Joins

```python
# Always name the strategy; never rely on the default
annotated = psms.join(proteins, on="protein", how="left")

# Validate the cardinality you believe holds
annotated = psms.join(proteins, on="protein", how="left", validate="m:1")
```

`validate="m:1"` turns a silently duplicated result into an immediate error.
Use it on every join where you believe the right side is unique.

### Null Handling

polars distinguishes null from NaN; pandas does not. Be explicit about which
you mean:

```python
df.filter(pl.col("intensity").is_not_null())    # missing
df.filter(pl.col("ratio").is_not_nan())         # 0/0
df.with_columns(pl.col("intensity").fill_null(strategy="zero"))
```

### DuckDB on Parquet

DuckDB queries Parquet files and polars frames in place, from Python, R or the
shell, so it is the natural bridge between languages.

```python
import duckdb

top = duckdb.sql(
    "select run, count(*) as n from 'data/processed/*.parquet' group by run"
).pl()                                    # result as a polars frame

n_rows = duckdb.sql("select count(*) from psms").fetchall()[0][0]  # psms: a polars frame in scope
```

DuckDB 2.0 removed `.fetchone()` from query results (relations no longer keep
a result between calls). Use `.fetchall()`, `.pl()` or `.limit(1).fetchall()`.

### When pandas Is Unavoidable

Some libraries (statsmodels, older bio packages) only accept pandas. Convert at
the boundary and convert straight back:

```python
result = pl.from_pandas(statsmodels_thing(df.to_pandas()))
```

Do not let pandas leak into the rest of the pipeline.

Note that pandas will be installed regardless — seaborn depends on it. The rule
is not "pandas must be absent from the lock file", which is unachievable; it is
"no pandas in code you write".

seaborn accepts polars frames directly, so no conversion is needed for
plotting — but **install `pyarrow>=14`**. Without it seaborn falls back to the
deprecated pandas interchange protocol and emits a `UserWarning` on every plot,
which under the recommended `filterwarnings = ["error"]` turns every plotting
test into a failure.

## Plotting with seaborn

Use the objects interface (`seaborn.objects`) for new work; it composes like
ggplot2 and works directly from polars via the dataframe interchange protocol.

```python
import seaborn.objects as so

(
    so.Plot(df, x="retention_time", y="deuteration", color="state")
    .add(so.Line(), so.Agg())
    .add(so.Band(), so.Est(errorbar="ci"))
    .facet(col="peptide", wrap=4)
    .label(x="Time (s)", y="Deuteration (%)")
    .save("results/figures/uptake.png", dpi=300, bbox_inches="tight")
)
```

For the classic interface, always pass an explicit `ax` rather than relying on
matplotlib's global current-figure state:

```python
fig, ax = plt.subplots(figsize=(6, 4))
sns.scatterplot(data=df, x="observed", y="predicted", ax=ax)
ax.set(xlabel="Observed", ylabel="Predicted")
fig.savefig("results/figures/calibration.png", dpi=300, bbox_inches="tight")
plt.close(fig)
```

Always `plt.close(fig)` in a loop. Matplotlib keeps every unclosed figure alive
and a per-sample plotting loop will exhaust memory.

Set the theme once, at module level:

```python
sns.set_theme(style="whitegrid", context="paper")
```

## Tables with great_tables

Rendered tables are output, not intermediate data. Build them from a polars
frame at the very end of the pipeline:

```python
from great_tables import GT, md, style, loc

(
    GT(summary_df)
    .tab_header(
        title="Deuterium uptake by peptide",
        subtitle=md("Excluding `ex1_flag` peptides"),
    )
    .fmt_number(columns=["mean", "sd"], decimals=2)
    .fmt_percent(columns="coverage", decimals=1)
    .tab_style(
        style=style.fill(color="#f0f0f0"),
        locations=loc.body(rows=pl.col("q_value") <= 0.01),
    )
    .cols_label(mean="Mean (%)", sd="SD (%)", n="n")
    .save("results/tables/uptake.png")
)
```

`.save()` writes PNG or PDF; `.as_raw_html()` gives HTML for embedding in a
Quarto document.

## Error Handling

### Catch Specific Exceptions

```python
# Good
try:
    df = pl.read_parquet(path)
except FileNotFoundError:
    logger.warning("Missing %s, skipping", path.name)
    return None

# Bad — swallows KeyboardInterrupt, typos, everything
try:
    df = pl.read_parquet(path)
except Exception:
    pass
```

A bare `except: pass` in a data pipeline turns a failed run into a silently
truncated result, which is worse than a crash.

### Chain Exceptions

```python
try:
    allele = parse_allele(raw)
except ValueError as exc:
    raise ConfigError(f"Bad allele in {path}: {raw!r}") from exc
```

`from exc` preserves the original traceback. Without it the root cause is lost.

### A Project Exception Hierarchy

```python
class PipelineError(Exception):
    """Base for all errors raised by this package."""


class ValidationError(PipelineError):
    """Input data failed a validation check."""


class ConfigError(PipelineError):
    """Configuration is missing or malformed."""
```

One base class lets callers catch everything this package raises without
catching everything.

### Fail Loudly on Missing Configuration

```python
api_key = os.environ.get("PRIDE_API_KEY")
if not api_key:
    raise ConfigError("PRIDE_API_KEY is not set")
```

Never hardcode credentials, and never default them to a placeholder that
produces a plausible-looking wrong answer.

## Paths

Use `pathlib`, never `os.path` or string concatenation:

```python
from pathlib import Path

RESULTS = Path("results")
out = RESULTS / "figures" / f"{sample}.png"
out.parent.mkdir(parents=True, exist_ok=True)

for path in Path("data/raw").glob("*.mzML"):
    process(path)
```

`Path.stem`, `.suffix`, `.with_suffix()` and `.relative_to()` replace most
string manipulation of filenames.

## Data Classes

```python
from dataclasses import dataclass, field


@dataclass(frozen=True, slots=True)
class ExtractionParams:
    mz_tolerance_ppm: float = 10.0
    rt_window_s: float = 30.0
    min_peak_intensity: int = 500
    min_ms1_r_squared: float = 0.5

    def __post_init__(self) -> None:
        if not 0 < self.mz_tolerance_ppm < 1000:
            raise ValidationError(f"Implausible tolerance: {self.mz_tolerance_ppm}")
```

`frozen=True` for parameter objects — a config that mutates mid-run is a
reproducibility bug. `slots=True` for anything created in bulk.

## Generators for Large Data

```python
# Good — constant memory
def iter_spectra(path: Path) -> Iterator[Spectrum]:
    with path.open() as handle:
        for block in split_blocks(handle):
            yield parse_spectrum(block)


# Bad — reads a 74 GB file into a list
def read_spectra(path: Path) -> list[Spectrum]:
    return [parse_spectrum(b) for b in split_blocks(path.read_text())]
```

## Logging, Not print

```python
import logging

logger = logging.getLogger(__name__)

logger.info("Processed %d spectra from %s", n, path.name)
```

Use `%s` placeholders rather than f-strings in log calls, so the formatting cost
is only paid when the message is actually emitted. Never log sensitive data.

## Project Layout

```text
myanalysis/
├── .python-version          # pinned interpreter — commit
├── pyproject.toml
├── uv.lock                  # commit
├── Makefile                 # pipeline entry point
├── README.md
├── config/
│   └── params.yaml
├── src/
│   └── myanalysis/
│       ├── __init__.py
│       ├── io.py
│       ├── processing.py
│       └── models.py
├── scripts/                 # thin CLI wrappers over src/
│   ├── 01_extract.py
│   └── 02_summarise.py
├── tests/
│   ├── conftest.py
│   └── test_processing.py
├── data/
│   ├── raw/                 # read-only, gitignored
│   └── processed/
└── results/
```

Logic lives in `src/`, where it can be imported and tested. `scripts/` holds
thin argument-parsing wrappers. A 900-line script with no importable functions
cannot be tested.

### Import Order

ruff's isort rules (`select = ["I"]`) enforce this automatically:

```python
# Standard library
import logging
from pathlib import Path

# Third party
import numpy as np
import polars as pl
import seaborn.objects as so

# Local
from myanalysis.io import load_peptides
```

## Integrating with Makefiles

Python steps are Make targets like any other; each script takes its input and
output paths as arguments. The full pattern, including mixed R/Python
pipelines under pixi, is in [project-environments](../project-environments/SKILL.md).

```makefile
PY := env -u VIRTUAL_ENV uv run --frozen --project . python

results/processed/peptides.parquet: scripts/01_extract.py data/raw/psm.tsv
	$(PY) $< --input $(word 2,$^) --output $@
```

## Tooling Commands

```bash
uv run ruff format .          # format (replaces black)
uv run ruff check .           # lint (replaces flake8, isort, pylint)
uv run ruff check --fix .     # lint and autofix
uv run pytest --cov=src       # test with coverage
uv lock --upgrade             # refresh the lock file
uv tree                       # inspect the dependency graph
```

## pyproject.toml

```toml
[project]
name = "myanalysis"
version = "0.1.0"
requires-python = ">=3.13"
dependencies = [
    "polars>=2.0",
    "seaborn>=0.13",
    "great-tables>=1.0",
    "pyarrow>=14",          # seaborn's fast path for polars frames
    "numpy>=2.0",
]

[dependency-groups]
dev = ["pytest>=9.0", "pytest-cov>=7.0", "ruff>=0.17"]

[tool.ruff]
line-length = 88
target-version = "py313"

[tool.ruff.lint]
select = ["E", "F", "I", "N", "W", "UP", "B", "SIM", "PTH", "RUF"]

[tool.ruff.lint.per-file-ignores]
"tests/*" = ["S101"]          # assert is expected in tests
```

Rule selection, briefly: `E`/`W`/`F` pycodestyle and pyflakes, `I` import
sorting, `N` naming, `UP` modern-syntax upgrades, `B` bugbear (mutable
defaults, loop-variable capture), `SIM` simplifications, `PTH` pathlib over
`os.path`, `RUF` ruff's own checks.

## Quick Reference

| Idiom | Use |
|-------|-----|
| `pathlib.Path` | all path handling |
| f-strings | string formatting (but `%s` in log calls) |
| `enumerate` / `zip` | index and paired iteration |
| Generators | streaming large files |
| `dataclass(frozen=True)` | parameter and config objects |
| `Protocol` | duck-typed interfaces |
| `pl.scan_parquet` | out-of-core dataframes |
| `validate="m:1"` | every join you believe is unique |
| `logging` | all diagnostic output |
| `type X = ...` | type aliases |

## Anti-Patterns to Avoid

```python
# Mutable default argument
def f(items: list = []): ...            # use: items: list | None = None

# Legacy typing generics
def g(x: List[int]) -> Dict[str, int]:  # use: list[int], dict[str, int]
    ...

# type() instead of isinstance()
if type(x) == list:                     # use: isinstance(x, list)
    ...

# == against None
if x == None:                           # use: x is None
    ...

# Star imports
from polars import *                    # use: import polars as pl

# Bare except
try:
    ...
except:                                 # name the exception
    ...

# os.path string surgery
out = dir + "/" + name + ".png"         # use: Path(dir) / f"{name}.png"

# print in library code
print(f"Processed {n}")                 # use: logger.info(...)

# pandas by reflex
import pandas as pd                     # use: import polars as pl

# and in the shell: pip install polars  # use: uv add polars (or pixi add polars)
```
