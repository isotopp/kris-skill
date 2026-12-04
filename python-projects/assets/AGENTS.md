<!-- Template for a project's AGENTS.md. Two audiences in two halves: the top
half is read by human contributors and agents alike, the bottom half is
agent-only. Fill every placeholder with this repo's real names and commands,
and keep the top half about *this* project — the Python conventions live in
the python-projects skill, so restate them only where this file needs this
project's own instantiation of them. -->

# <project name>

<One paragraph: what it produces and who runs it.>

## Running it

```bash
uv sync
uv run <name> --help
uv run <name> <first real command>
```

<Configuration: env vars and where `.env.example` fits, data directories,
credentials or services needed to run it.>

## Tests

`uv run pytest`. Tests are `tests/test_<module>.py` and import the installed
package.

<Repo-specific test facts: fixtures in `conftest.py` that need a live service,
tests that take minutes and how to skip them, sample data that is not in git.>

## Verification

Run before committing a change that touches Python:

```bash
uv run pytest
uv run ruff check .
uv run ruff format --check .
uv run ty check
```

<This project's entry point for each command when it differs, e.g. a second
group: `uv run --group test pytest`.>

---

# Agent notes

Python conventions come from the `python-projects` skill. This section holds
what only this repo knows:

- <Generated or vendored paths, and where the upstream source of each lives.>
- <Files whose format is contractual — wire formats, on-disk archives, outputs
  a downstream tool parses.>
- <Commands that mutate real state: deploys, queue producers, live-service
  migrations — and the local stand-in for each.>
- <Places where this repo deliberately departs from the skill's defaults, with
  the reason, so the next agent repairs the departure instead of "fixing" it.>
