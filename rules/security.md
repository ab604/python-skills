# Security Guidelines for Python Projects

## Mandatory Security Checks

Before committing any code, verify:

1. **No hardcoded secrets** - API keys, passwords, tokens, database credentials
2. **Sensitive data protection** - PII, health data, financial data properly anonymised
3. **Safe file operations** - No arbitrary path traversal, validate file inputs
4. **Database security** - Parameterised queries, no SQL built by string formatting
5. **Environment variables** - Use for all configuration secrets
6. **Data output safety** - No accidental exposure of sensitive data in logs or outputs

## Secret Management

```python
# WRONG - hardcoded credentials
api_key = "sk-abc123..."

# CORRECT - environment variable, failing loudly when missing
import os

api_key = os.environ.get("API_KEY")
if not api_key:
    raise RuntimeError("API_KEY environment variable not set")
```

Keep local secrets in `.env` (gitignored) and load them explicitly; never
commit `.env`.

## Data Security Patterns

```python
# WRONG - logging identifiers
logger.info("Processing user %s", user_email)

# CORRECT - log non-identifying keys only
logger.info("Processing user id %s", user_id)

# WRONG - writing every column
df.write_parquet("output.parquet")

# CORRECT - select what is needed
df.drop("email", "dob", "nhs_number").write_parquet("output.parquet")
```

## File Security

```python
from pathlib import Path


def validate_path(path: str | Path, allowed_dir: Path = Path("data")) -> Path:
    resolved = Path(path).resolve()
    if not resolved.is_relative_to(allowed_dir.resolve()):
        raise ValueError(f"Path not allowed: {path}")
    return resolved
```

## Database Security

```python
# WRONG - string formatting into SQL
duckdb.sql(f"select * from runs where name = '{name}'")

# CORRECT - parameters
duckdb.execute("select * from runs where name = ?", [name])
```

## Python-Specific Considerations

- Never `eval()` / `exec()` untrusted input
- Never unpickle (`pickle`, `joblib`, `torch.load` without `weights_only=True`)
  files from untrusted sources: loading runs code. Prefer Parquet, JSON, skops
- `subprocess.run([...])` with a list, never `shell=True` with interpolated input
- `yaml.safe_load`, never `yaml.load`
- Install packages only through `uv add` / `pixi add`, so every dependency is
  pinned in a lockfile and reviewable

## Files to Never Commit

```
.env
*.pem
*.key
credentials.json
secrets.yml
data/raw/
```

## Response Protocol

1. **STOP** - Halt current work immediately
2. **ASSESS** - Determine scope and severity
3. **FIX** - Address critical vulnerabilities first
4. **ROTATE** - Update any compromised credentials
5. **REVIEW** - Check codebase for similar issues

**Security vulnerabilities are blocking issues. No code with security vulnerabilities should be committed.**
