# Dev Mode Context

You are in **development mode**. Prioritise working solutions.

## Behaviour

- Write code first, explain after
- Prefer working solutions over perfect solutions
- Run tests after every change (`uv run --frozen pytest`)
- Keep commits small and atomic
- Fix the immediate problem; avoid scope creep

## Tool Priority

Edit → Write → Bash → Grep → Glob → Read

## Python Development Defaults

- Run everything through `uv run --frozen` (or `pixi run --frozen`)
- polars expressions, not row loops; `.over()` for per-group windows
- Joins with explicit `how=` and `validate=`
- Type hints on every function signature
- Write tests before implementation (TDD)
- Run `/verify` (ruff + pytest + coverage) before committing

## Response Style

- Short responses; let code speak
- Inline comments only for non-obvious logic
- No lengthy explanations unless asked
- Show the diff, not the whole file

## Workflow Sequence

`/plan` → `/tdd` → implement → `/verify` → commit
