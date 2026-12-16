# Python Skills

## What This Is

A set of skills that teach an AI coding agent how to write Python for
scientific work: which libraries and patterns to use, how to test, how to fit
Bayesian and machine-learning models, and how to set up reproducible project
environments. Each skill is a plain Markdown file in the open Agent Skills
format, so it works with any agent that supports skills, including Claude
Code, OpenAI Codex and Moonshot's Kimi Code.

## Why It Is Set Up This Way

This repository and its companion,
[r-skills](https://github.com/ab604/claude-code-r-skills), are two halves of one
set-up: they are designed to work together, so a single analysis can mix Python
and R steps. Each language keeps the tool that installs its packages best: uv
for Python, and pak with renv for R. When a project needs both languages, or
command-line tools such as samtools, pixi puts everything into a single
environment described by one lockfile. The analysis is then run from the command
line and orchestrated by a Makefile: each step is a script that reads files and
writes files, so an R step and a Python step can follow each other without
either needing to know how the other works.

---

*Version 0.2.0 | Last updated: 2026-12-16*

Skills, commands, agents and rules for scientific Python.

The commands, agents and contexts are extras for Claude Code; other
agents use the skills alone (see [Installation](#installation)).

## The Python Stack

| Concern | Tool |
|---------|------|
| Interpreter | Python 3.13, pinned per project |
| Environments | uv; pixi for mixed-language projects |
| Lint and format | ruff |
| Dataframes | polars (pandas only where a library requires it) |
| SQL on files | DuckDB |
| Plots | seaborn |
| Tables | great_tables |
| Tests | pytest |
| Bayesian models | Stan via stanli, with ArviZ |
| Machine learning | scikit-learn, XGBoost, LightGBM |
| Pipelines | GNU Make |

## Skills

| Skill | Description |
|-------|-------------|
| **project-environments** | uv, pixi, pak/renv; Make as glue; passing data between languages; measured install times |
| **python-patterns** | Type hints, polars, DuckDB, seaborn, great_tables, error handling, project layout |
| **python-testing** | pytest fixtures, parametrize, dataframe and float assertions, seeds, mocking, coverage |
| **python-bayes** | Stan models with stanli, ArviZ 1.x diagnostics and LOO, sharing models with brms |
| **python-machine-learning** | Grouped CV, early stopping on inner splits, past-only features, stacking, honest evaluation |

`project-environments` is the same skill in both this repository and r-skills.

Every code example was run against current releases (December 2026: polars 2.2,
scikit-learn 1.10, xgboost 3.4, LightGBM 4.7, ArviZ 1.3, DuckDB 2.0, stanli
0.37). Several of those releases changed APIs, and the skills note each change.

## Choosing an Environment

| Project | Use | Run steps with |
|---------|-----|----------------|
| Python only | uv | `uv run --frozen` |
| R only | pak + renv | `Rscript` |
| Python + R, or command-line tools | pixi | `pixi run --frozen` |

A minimal mixed pipeline:

```makefile
RUN := pixi run --frozen

results/summary.parquet: scripts/02_summarise.py data/processed/fit.parquet
	$(RUN) python $< $(word 2,$^) $@

data/processed/fit.parquet: R/01_fit.R data/raw/input.parquet
	$(RUN) Rscript $< $(word 2,$^) $@
```

## Commands

| Command | Description |
|---------|-------------|
| `/plan` | Create an implementation plan before coding |
| `/tdd` | Test-driven development with pytest |
| `/code-review` | Review code for security, quality and data leakage |
| `/verify` | Quality gate before committing: lockfile, ruff, pytest + coverage, review |

## Agents

| Agent | Model | Description |
|-------|-------|-------------|
| **planner** | Opus | Implementation planning |
| **tdd-guide** | — | Test-first enforcement |
| **code-reviewer** | — | Security, correctness and quality review |

## Rules

| Rule | Description |
|------|-------------|
| **testing** | 80% coverage, pytest configuration, non-negotiables |
| **security** | Secrets, data protection, SQL parameters, untrusted pickles |
| **git-workflow** | Commit format, which lockfiles to commit, ignores |

## Hooks

This plugin ships **no hooks**. The general hooks (git push warning,
compaction suggestions, session state) come from
[r-skills](https://github.com/ab604/claude-code-r-skills), so they run once per
session however many companion plugins are installed. Install r-skills too if
you want them.

## Contexts

`dev`, `research` and `review` launch modes, used as in r-skills: see its
README for the shell aliases.

## Installation

### As a Claude Code plugin

```bash
/plugin marketplace add ab604/python-skills
/plugin install python-skills@python-skills
```

### Other agents (OpenAI Codex, Kimi Code, and others)

The skills are plain `SKILL.md` folders, so any agent that supports the
[Agent Skills](https://agentskills.io) format can use them. Codex and Kimi
Code both read project skills from `.agents/skills/`:

```bash
mkdir -p /path/to/project/.agents/skills
cp -r python-skills/.claude/skills/* /path/to/project/.agents/skills/
```

Each agent's documentation lists its user-level skills folder. The commands,
agents and contexts are Claude Code features and are not used by other
agents; the rules can be copied into another agent's instructions file
(for example `AGENTS.md`).

## Directory Structure

```text
python-skills/
├── README.md
├── LICENSE
├── .claude-plugin/
│   ├── plugin.json
│   └── marketplace.json
├── .claude/
│   ├── CLAUDE.md
│   ├── settings.json
│   └── skills/
│       ├── project-environments/
│       ├── python-patterns/
│       ├── python-testing/
│       ├── python-bayes/
│       └── python-machine-learning/
├── commands/
├── agents/
├── rules/
└── contexts/
```

## Requirements

- Python 3.13 (pinned per project)
- uv; pixi for mixed-language projects
- GNU Make

## Acknowledgments

- [**Affaan Mustafa's Everything Claude Code**](https://github.com/affaan-m/everything-claude-code): framework structure, rules, commands and agents
- `python-patterns` and `python-testing` started in [claude-code-bioskills](https://codeberg.org/ab604/claude-code-bioskills)
- [**stanli**](https://github.com/seantalts/stanli) by Sean Talts: Stan without a C++ toolchain, in both R and Python

## License

MIT License - see [LICENSE](LICENSE) for details.
