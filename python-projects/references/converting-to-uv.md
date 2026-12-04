# Converting an existing project to uv

The destination is the layout, toolchain and gate in `SKILL.md`: uv-managed, `src/<package>/`, `uv_build`, pytest + ruff + ty, one `pyproject.toml`, gate green. Work the steps in order — each one's failures are attributable to that step alone, which is the whole reason for the sequence.

Repo-local text and config only. Branch protection, hosted CI state, secrets, and runner configuration are outside this migration.

## 1. Inventory

Record before changing anything:

- Packaging: `setup.py`, `setup.cfg`, `pyproject.toml`, `requirements*.txt`, `requirements.in` + pip-tools, `Pipfile`, `poetry.lock`, `tox.ini`, `noxfile.py`, `Makefile`, `justfile`.
- Tool config: `.flake8`, `.isort.cfg`, `mypy.ini`, `.style.yapf`, `.pre-commit-config.yaml`, `[tool.black]`, `[tool.isort]`, `[tool.mypy]`, `[tool.poetry…]`, `[tool.hatch…]`, `[tool.setuptools…]`.
- Layout: flat package at the root, `src/` already, namespace packages, modules imported by path from outside the repo.
- Python floor: `requires-python`, `python_requires`, CI matrices, `.python-version`.
- Tests: framework (`unittest`, `nose`, `pytest`), config location, suites that need services.
- Every file naming the old toolchain, by grep across tracked files:

```bash
git grep -lI -E 'black|mypy|isort|flake8|autopep8|yapf|pip install|pip3 install|poetry|pipenv|pip-compile|python setup\.py|tox'
```

That grep's output is the work list for step 5, and its emptiness is a later completion criterion.

## 2. Baseline

Install with the repo's own mechanism (`pip install -e .`, `poetry install`, `pip-sync`) and run its suite. Record the command and the result — pass counts included.

A red baseline is a stop-and-report: the failure predates the migration and conversion would wear it. Proceed only when the human explicitly asks to convert on top of a broken suite, and then record which tests were already failing, so the residue report separates them.

## 3. uv

- Write `[project]` metadata, keeping `requires-python` at the repo's existing floor.
- Add `[build-system]` with `uv_build`, `[dependency-groups] dev` with pytest, ruff, ty, and the entry points from `[project.scripts]` or console_scripts.
- Move runtime dependencies into `dependencies`, floors preserved. Extras and optional groups keep their names.
- `uv lock`, `uv sync`, then re-run the suite. Same failures as the baseline, or this step is not finished.
- `uv add` / `uv remove` from here on; `uv.lock` is committed.

## 4. Layout

`src/<package>/` is the destination. Move it with `git mv` as its own commit so rename detection and `git blame` survive, then fix the imports the move breaks and re-run the suite. Delete any `pythonpath` entry pytest no longer needs, and any `module-root` override that `src` makes redundant.

Where the repo is imported by path from outside itself — deploy scripts, a sibling project on `sys.path`, a notebook — stop and report it: the fix is a coordination decision, not a rewrite.

## 5. Config and infrastructure translation

Translate, consolidate into `pyproject.toml`, delete the original, in one change:

| From | To |
| --- | --- |
| black, autopep8, yapf | `ruff format` — translate `line-length`, `target-version`, exclude |
| isort | `[tool.ruff.lint]` `I` — translate `known_first_party`, sections, order-by-type |
| flake8, `.flake8` | `E`/`F` codes plus `B`, `SIM`, `UP` — map `ignore`/`per-file-ignores`, translate `select` codes with a ruff equivalent |
| mypy, `mypy.ini`, `[tool.mypy]` | `[tool.ty.src] include = ["src", "tests"]` — translate `files`, `exclude`, `python_version`; report `# type: ignore[<code>]` categories and per-module overrides that have no ty equivalent instead of dropping them silently |
| `pytest.ini`, `setup.cfg` `[tool:pytest]`, `tox.ini` envs | `[tool.pytest.ini_options]` — translate `addopts`, markers, paths |
| `setup.cfg`, `setup.py`, `MANIFEST.in` | the `[project]` table and `uv_build` defaults |
| `requirements*.txt`, `Pipfile`, `poetry.lock` | `dependencies` plus `uv.lock` |
| `[tool.poetry.dependencies]` | `dependencies`, with poetry version syntax translated to PEP 440 |
| `.pre-commit-config.yaml` | the two ruff commands, or drop the file when ruff and pytest are all it ran |

Then rewrite the files the step 1 grep listed, replacing each old invocation with its `uv run` equivalent: CI steps, `Makefile` targets, Dockerfile and compose, `readthedocs.yml`, docs and README quick-starts. Keep job names, triggers, and matrices as they were — the migration changes the toolchain named in them, nothing else.

`nose` is the one test-style requirement: it does not run on modern Python, so port those tests to pytest. `unittest.TestCase` suites stay as they are — pytest runs them, and restyling them would bury the migration diff. Port opportunistically when a file needs other edits.

## 6. Commits

Slice with the `git-commit` skill, one concern each, format-only and layout-move isolated:

1. uv metadata, `uv_build`, dev group, `uv.lock`
2. layout move (rename-only in the diff)
3. `ruff format` applied across the tree
4. config translation and infrastructure rewrite

## 7. Green, then report the residue

`ruff check --fix`, then `ruff format`, then the gate. Where the gate still fails on findings that predate the migration, stop and put the decision in front of the human — never widen an ignore list to manufacture a green run.

Report findings **grouped by rule with counts**, then:

- the mechanical fixes already applied, as a separate list
- for each rule still failing: what it flags in this code, and a proposal — fix it, or drop it from `select`
- the mypy directives and codes with no ty equivalent, listed as dropped or carried

The human picks, and the resulting `select` list is what lands in `pyproject.toml`.

## 8. Python version bump

Separate step, only on explicit request, and only after the gate is green on the old floor. `uv python pin <latest stable>`, raise `requires-python` to match, re-run the gate, and report anything the interpreter change surfaces. Converting and bumping at once makes every red test ambiguous about which change caused it.

## Escalate instead of guessing

- C extensions, Cython, `maturin`, scikit-build, or a compiled dependency built from source
- `setup.py` with custom build logic: `cmdclass`, data files assembled at build time, generated sources
- poetry plugins, private index auth (keyring, tokens in `[[tool.uv.index]]`), or a multi-index resolution
- namespace packages, or packages imported by path from outside the repo
- a monorepo where `[tool.uv.workspace]` is the real decision
- no test suite at all, so step 2 has nothing to compare against
- a bump that needs code changes beyond the interpreter pin

Name the blocker, say what you found, and stop.

## AGENTS.md and host files

Create `AGENTS.md` from `assets/AGENTS.md` when the repo has none. When it exists, append the agent-notes section and leave the existing prose alone. Point `CLAUDE.md` at `AGENTS.md` with a symlink when both exist; `CONTRIBUTING.md` keeps its human-facing job untouched.

## Done

- The four gate commands pass, and `uv lock --check` is clean.
- `git grep -lI -E 'black|mypy|isort|flake8|pip install|poetry|python setup\.py'` returns nothing across tracked files, and the old config files are gone.
- `src/<package>/` holds the package, `uv.lock` is committed, no `pythonpath` in pytest config.
- The residue report has been answered by the human, and the chosen ruleset is in `pyproject.toml`.
- The baseline result is quoted beside the final suite result, so any remaining failure is attributable.
