---
name: python-projects
description: uv-managed Python projects with the --package src layout. Use when starting a Python project, adding dependencies or tests to one, or converting a pip, poetry, black, or mypy project to uv.
---

# uv-managed Python projects

Every Python project is `uv` managed, `--package` src layout, one toolchain: **pytest** for tests, **ruff** for lint and format, **ty** for types. This file is the conventions and the scaffold steps.

An invocation may name a different tool for a slot (pyrefly or pyright for ty, for example). The named tool takes the slot in the gate and gets its own config table in `pyproject.toml`; the rest of the conventions are unchanged.

A request that genuinely wants a loose script — `uv init --script`, a PEP 723 header — sits outside these conventions, which cover packages.

## The gate

Four commands, green before work is called done, and run before any commit that touches Python:

```bash
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run ty check
```

`uv lock --check` joins the gate whenever `pyproject.toml` changed. The gate is local; CI is a per-repo decision.

Every command goes through `uv run`, which resolves the project environment per command, so the virtualenv stays unactivated and a stale environment cannot pass for a working one. Dependencies arrive with `uv add` and leave with `uv remove`, which is what keeps `pyproject.toml` and `uv.lock` the only dependency record.

## Layout

- `src/<package>/` — the package. A flat package directory at the repo root is a conversion target, never the destination.
- `tests/` — flat `tests/test_<module>.py`, no `tests/__init__.py`. The package is installed, so tests import it directly; `pythonpath = ["."]` in pytest config is the tell of a project that is not a package.
- `src/<package>/cli.py` holding `main()`, wired as `[project.scripts] <name> = "<package>.cli:main"`, for apps and CLIs. A pure library ships no entry point.
- `README.md` — end-user instructions: what it does, `uv sync`, `uv run <name> …` examples, configuration and env vars.
- `AGENTS.md` — from [assets/AGENTS.md](assets/AGENTS.md): shared instructions for humans and agents first, agent-only notes after.
- `.gitignore` — `uv init` writes the Python entries; add the three tool caches it does not know about (`.pytest_cache/`, `.ruff_cache/`, `.ty_cache/`) and `.env`.

## Config

`pyproject.toml` is the one config file: project metadata, dependency groups, build backend, and the pytest, ruff and ty tables all live there. The house text is [assets/pyproject.toml](assets/pyproject.toml).

- **Python**: latest stable, pinned twice — `.python-version` exact, `requires-python = ">=<minor>"` matching it. Never a question to the human.
- **Dev tools**: one `dev` group holding the toolchain, unpinned names. Split groups only when CI genuinely runs disjoint subsets.
- **Runtime deps**: unpinned unless an API boundary needs a floor (`kazoo>=2.10.0`), and then the floor states why.
- **Lockfile**: `uv.lock` is committed, libraries included.
- **ruff**: `select = ["E4", "E7", "E9", "F", "I", "UP", "B", "SIM"]`, `src = ["src", "tests"]`, line-length at ruff's default.
- **ty**: `[tool.ty.src] include = ["src", "tests"]`, suppressions at the strict defaults.
- **pytest**: `testpaths = ["tests"]`. `conftest.py` when fixtures are genuinely shared.
- **Env-backed config**: `python-dotenv` as a dependency, `.env.example` committed with the variable names, `.env` ignored.
- **Licensing**: `LICENSE` plus `[project.license]` (GPL-3.0-or-later) belongs to a public repo — flag it to the human rather than deciding it.

## Scaffolding a new project

Read the request for the project name, what it does, whether it is an app or a library, and the dependencies it will need. Ask only what the request leaves out — the name, and the app-or-library shape. Then:

1. `uv init --package --vcs git <name>`
2. Check `.python-version` and `requires-python` both name the latest stable minor — `uv init` pins both when it is current — and `uv python pin <latest stable>` if either lags.
3. Apply the house sections from [assets/pyproject.toml](assets/pyproject.toml), repointing `uv init`'s `<name> = "<name>:main"` entry point at `<package>.cli:main`.
4. `uv add <runtime deps>`, `uv add --dev pytest ruff ty`.
5. Write the layout: `src/<package>/`, `cli.py` and its entry point when it is an app, and the first test in `tests/` covering something real about the entry point.
6. Write `.gitignore`, `README.md`, `AGENTS.md` from its template, and `.env.example` when the project reads env config.
7. `uv sync`, then run the gate and take it to green.

**Done when**: the four gate commands pass from `uv sync` in a clean checkout, and the human can name the entry point and its first command from the README alone. Hand it over uncommitted — scaffolding is a change the human reviews before it enters history — and report the entry point, the gate, and whether `LICENSE` is worth adding.

## Converting an existing project

A repo with `requirements.txt`, `setup.py`, `setup.cfg`, `poetry.lock`, `Pipfile`, black, mypy, isort, flake8, or a flat layout arrives here as a migration: baseline, uv, src layout, config translation, infrastructure rewrite, residue report. Read [references/converting-to-uv.md](references/converting-to-uv.md) and follow it in order — its steps are sequenced so a red suite always names its own cause.

## Guardrails

- A second tool of a kind — another formatter, type checker, task runner, test runner — splits the gate, so adding one is the human's call.
- Behavior changes carry tests, at the seam agreed with the human, which is where the `tdd` skill's rules apply.
- Mechanical findings go through `ruff check --fix` and `ruff format`. A finding that needs judgement is reported with a proposed rule decision, since suppressing it hides a real question.
- Legacy build logic, C extensions, private index auth, workspace shape, and any packaging mechanism the migration list does not cover are named and stopped at, because improvising them silently rewrites packaging you cannot verify.

## Related skills

This skill covers the uv project and its toolchain, and hands off the rest: `tdd` for what a good test is and the red → green loop, `git-commit` for commit slicing and messages, `code-review` for the review stage, `domain-modeling` for `GLOSSARY.md` and ADRs, and `specialization-workflow` for epic planning, which is where a project's `developer/` directory comes from.
