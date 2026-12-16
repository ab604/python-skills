---
name: code-review
description: Review code for security, quality, and best practices. Use after writing code and before committing.
---

# /code-review - Code Quality Review

Review uncommitted changes for security, quality and Python best practice.
Delegates to the code-reviewer agent.

## Process

1. **Identify changes** - `git diff --name-only HEAD`
2. **Review each file** against the criteria below
3. **Report** severity-rated findings with file:line
4. **Verdict** - APPROVED / NEEDS CHANGES / BLOCKED

## Criteria

### Security

- [ ] No hardcoded credentials
- [ ] No sensitive data in logs or outputs
- [ ] Safe path handling; parameterised SQL
- [ ] No `eval`/`exec`, no `shell=True` with input, no untrusted pickle

### Quality

- [ ] Functions under 50 lines; files under 400
- [ ] Nesting at most 4 levels
- [ ] Type hints on every signature
- [ ] Specific exceptions, chained with `from`
- [ ] Logic in `src/`, thin scripts in `scripts/`

### Python Best Practice

```python
# Flag
import pandas as pd              # polars unless a dependency forces pandas
def f(items=[]): ...             # mutable default
except Exception: pass           # swallowed errors
os.path.join(...)                # pathlib
print(...)                       # logging in library code
np.random.seed(...)              # explicit rng
pip install ...                  # uv add / pixi add

# Approve
pl.col("x").over("id")           # per-group window
df.join(other, on="id", how="left", validate="m:1")
StratifiedGroupKFold(...)        # grouped CV for repeated measures
```

### Testing

- [ ] New behaviour has tests; edge and error paths covered
- [ ] Coverage at or above 80%

## Severity

| Level | Action | Examples |
|-------|--------|----------|
| **CRITICAL** | Block commit | Hardcoded secrets, SQL injection, untrusted pickle |
| **HIGH** | Should fix | Missing tests, swallowed exceptions, data leakage in CV |
| **MEDIUM** | Fix when possible | Style, pandas by reflex |
| **LOW** | Consider | Naming, docs |

**Block if:** any CRITICAL, more than 2 HIGH, or any security vulnerability.
