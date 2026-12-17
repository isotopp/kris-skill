# kris-skills

[Agent Skills](https://agentskills.io/specification) I use with
coding and writing agents. Each skill is a directory containing a `SKILL.md` —
frontmatter with a `name` and a routing `description`, then direct instructions —
which is the portable form of the Agent Skills specification. Agents advertise
each skill by name and description, then load its full body only when a task
matches, so adding skills here costs almost nothing in context until one is
actually needed. The larger skills link out from `SKILL.md` to `references/`
procedure files and `assets/` templates, which the agent reads only when the
task needs them.

## Installing

`~/.agents/skills/` is the shared, user-level skills location that conforming
agents read, so a single install serves every agent on the machine rather than
one config per tool. Symlink each skill so `git pull` is the only upgrade step:

```bash
mkdir -p ~/.agents/skills
for s in ansible git-commit orwell python-projects specialization-workflow story-project; do
  ln -s ~/Source/kris-skills/$s ~/.agents/skills/$s
done
```

Directories containing `SKILL.md` are discovered recursively, so
`ln -s ~/Source/kris-skills ~/.agents/skills/kris-skills` also works if you
prefer one link. For a single repository, drop the same symlinks in that
project's `.agents/skills/` instead; project skills are discovered from the
working directory up through its ancestors, stopping at the repository root.

## Using

Describe the task in plain language. Examples include "commit these changes",
"give this chapter an Orwell pass", "plan this epic as tickets", "extract the
beats from chapter 3", and "draft chapter 4 from its beats". The agent selects
the skill from its description. If routing misses, invoke it explicitly, for
example `/skill:orwell draft/final-chapter.md` in
[pi](https://github.com/earendil-works/pi); other hosts have equivalent
explicit invocations. `AGENTS.md` is the project-level hook: it tells agents
that epic planning sessions with `grill-me` or `grill-with-docs` in this
repository also apply `specialization-workflow`.

## The skills

### ansible

`ansible` keeps configuration management simple, boring, and obvious. It follows
the argument of [a 2016 talk](https://blog.koehntopp.info/2016/09/01/be-simple-be-boring-be-obvious/):
infrastructure code should make decisions instead of delaying them. Config files
are written literally in their own syntax, and a value becomes a variable only
when it varies today, is secret, or must agree across files. When Ansible gets
awkward, the agent stops and narrows the requirement, writes the result down, or
moves the logic into a tested single-file `uv` script. The skill also covers one
documented vault per project, the line between Ansible-owned and user-owned files,
and a change procedure that starts from a clean `--check --diff`. It hands scripts
that outgrow a single file to `python-projects`, so install the two together.

### git-commit

`git-commit` turns a working tree into a set of focused commits, each carrying
one purpose plus the tests and docs needed to support it. It reads the diff,
groups changes by the issue they serve, splits unrelated changes into separate
commits even inside one file or ticket, and stages only the files or hunks that
belong to each topic. Messages state the intended outcome in a title of at most
78 characters — `epic-slug: ticket-number - outcome` for epic tickets — over a
short body that explains why the change is needed and any tradeoff behind the
chosen approach, with every claim grounded in the diff or task context.

### orwell

`orwell` edits a prose file against Orwell's six rules of good writing: no tired
figures of speech, shorter words where they will do, cut what can be cut, active
voice, everyday English, and the sixth rule that outranks the other five — break
any of them sooner than write something outright barbarous. It reads the whole
target and its context first, optionally using `story-project` for story bibles
and beat plans, and identifies the narrator's voice, point of view, tense,
rhythm, and each speaker's manner before touching anything. Changes are made
only where they buy clarity or economy without costing voice, cadence, nuance,
or story meaning; sound prose is left alone, suspected factual errors are
flagged rather than guessed at, and the revision is reread against the original
with stiff or bland edits reverted.

### python-projects

`python-projects` is the convention layer for Python work: every project is
`uv` managed with the `--package` src layout and one toolchain — pytest, ruff
for lint and format, and ty for types. It states the gate those tools form
(`uv run pytest`, `ruff check .`, `ruff format --check .`, `ty check`, plus
`uv lock --check` whenever `pyproject.toml` changed), the layout they guard
(`src/<package>/` with a `cli.py` entry point, flat `tests/` importing the
installed package, `pyproject.toml` as the only config file, `uv.lock`
committed), and the steps that scaffold a new project to a green gate. An
invocation may swap a slot's tool, pyrefly for ty for example. `AGENTS.md` is
templated in two halves, shared instructions for humans and agents first and
agent-only notes after, carrying this repo's facts and its own instantiation of
the gate while the conventions stay in the skill. Converting an existing repo —
`setup.py`, `requirements.txt`, poetry, black, mypy, isort, flake8, a flat
layout — is a separate sequence in `references/converting-to-uv.md`: inventory,
recorded baseline, uv, `src` layout, config translation with the old files
deleted, infrastructure rewrite, then a residue report grouped by rule so the
human decides which rules survive on legacy code. CI, release automation, and
loose single-file scripts are outside it.

### specialization-workflow

`specialization-workflow` is the orchestration layer for repository epic
planning: it owns artifact locations under `developer/<YYYY-MM-DD>-<epic-slug>/`
— user stories, tickets, ADRs, reviews, and the shared `developer/GLOSSARY.md` —
along with the approval gates, while the grilling skills keep their own
interview process. Its output becomes `user-stories.md` with a problem
statement, an out-of-scope section, and stable IDs like `US-01`, approved and
committed as a whole set, then derived into `tickets.md` where each ticket has
one coherent outcome, acceptance criteria, explicit prerequisites, separately
tracked shared-code conflicts, and a definition of done with concrete
verification. Ready tickets are then dispatched to parallel agents in their own
git worktrees, committed with `git-commit`, merged into an epic integration
branch one at a time and re-verified, and closed by an epic-wide code review,
with a resume path that reconciles recorded ticket status against git history,
branches, and live worktrees.

### story-project

`story-project` works fiction at the level of scene and beat. It plans new
chapters, condenses existing chapters into beat plans, drafts prose from those
plans, and revises prose against them, and it keeps the character, world, and
style bibles current; each mode has its own steps and completion check in
`references/chapter-workflows.md`. A scene is an action followed through
conflict until something at stake changes, so each one records the POV
character's objective, opposition, stakes, turning point, and the value change
from entry to exit, and a beat is one action and reaction inside it. A beat
plan is finished when the reconstruction test passes: a drafter could rebuild
the scene's entry state, causal links, turning point, and exit state from the
file alone, without inventing connective logic.

Its diagnostics adapt Robert McKee's *Story*: complications that build through
stronger opposition or fewer options, character revealed by choices under
pressure, the genre promise and where to fulfill, defer, invert, or subvert it,
and a controlling idea expressed through outcome. Bibles separate established
canon from inference, proposals, and open questions, and consequential entries
cite the chapter, scene, or user decision behind them. Starter bibles and a
chapter beat template live in `assets/story/`. Planning, condensation, and
revision commit only on request, one beat file or scene at a time; drafting
commits each verified scene by default. Message bodies and repository
conventions come from `git-commit`.

## Related skills not included here

`specialization-workflow` expects `grill-me` or `grill-with-docs` as entry
points and references `domain-modeling`, `code-review`, and whatever TDD skill
the environment provides. Install those alongside these skills if you want the
full workflow. Each skill also carries an `agents/openai.yaml` of optional
interface metadata (display name, short description, default prompt) for hosts
that read it; `SKILL.md` is the only file required for a skill to work.

## License

GPL-3.0. See `LICENSE`.
