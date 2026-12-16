# Python for Scientific Work

*Current practice for Python analysis code. Detailed guidance is in the skill files below.*

## Core Principles

1. **Reproducible environments** - Every dependency in a lockfile: uv for Python-only projects, pixi when a project mixes languages or needs command-line tools
2. **Make is the glue** - Each analysis step is a Make target running one script; steps pass files (Parquet), not in-memory objects
3. **polars first** - Expressions over loops; pandas only at the boundary of a library that needs it
4. **Test first** - pytest, 80% coverage minimum, 100% for statistical and validation code
5. **Bayesian inference** - Stan models sampled with stanli; summaries computed from draws
6. **Scientific reasoning** - We test hypotheses; we never prove them. Always reason from evidence, maintain healthy scepticism, quantify both certainty and uncertainty explicitly (Bayesian), and never tell the user what you think they want to hear at the expense of accuracy.

## Environment Management

Python only: `uv`. Python with R or command-line tools: `pixi`. Run everything
through `uv run --frozen` or `pixi run --frozen`; never bare `python` or `pip`.

## Skills

| Topic | Skill File | Description |
|------------------|--------------------------|----------------------------|
| **Environments** | [project-environments](skills/project-environments/SKILL.md) | uv, pixi, pak/renv, Make glue, cross-language data |
| **Python Patterns** | [python-patterns](skills/python-patterns/SKILL.md) | Types, polars, DuckDB, seaborn, great_tables, errors, layout |
| **Testing** | [python-testing](skills/python-testing/SKILL.md) | pytest fixtures, parametrize, frames, floats, seeds, mocking |
| **Bayesian Inference** | [python-bayes](skills/python-bayes/SKILL.md) | Stan via stanli, ArviZ 1.x, LOO, models shared with brms |
| **Machine Learning** | [python-machine-learning](skills/python-machine-learning/SKILL.md) | Grouped CV, inner early stopping, past-only features, stacking |

## Quick Reference

```python
# Expressions, not loops
df.filter(pl.col("q") <= 0.01).group_by("run").agg(n=pl.len())

# Per-group windows need .over()
df.sort("id", "time").with_columns(lag1=pl.col("x").shift(1).over("id"))

# Joins: name the strategy, validate the cardinality
df.join(lookup, on="id", how="left", validate="m:1")

# Explicit randomness
rng = np.random.default_rng(42)
```

## Anti-Patterns

```python
pip install x                 # uv add x / pixi add x
import pandas as pd           # polars, unless a dependency forces pandas
np.random.seed(42)            # explicit rng
except Exception: pass        # catch specific exceptions
KFold(5).split(X)             # GroupKFold/StratifiedGroupKFold for repeated measures
```
