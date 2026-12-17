---
name: ansible
description: Simple, boring, obvious Ansible with literal config files and few variables. Use when writing, changing, reviewing, or simplifying playbooks, roles, templates, inventory, or vaults, or when a task needs a script on a managed host.
---

# Be simple. Be boring. Be obvious.

Feature development generalises, avoids limits, and delays decisions.
Infrastructure development is **concrete**: it makes decisions, sets limits, and
is **obvious**. A role describes the hosts this repository manages today.

The measure is the diff: a reviewer who knows the service, and little Ansible,
can predict what changes on the host from the diff alone.

> If it needs tests because it's not obvious, you are holding it wrong.

The background is [Be simple. Be boring. Be obvious.](https://blog.koehntopp.info/2016/09/01/be-simple-be-boring-be-obvious/)

## Write the config file

Write the service's config in its own syntax, as a file in the role, and install
it whole with `copy`. Use `template` once a value has earned a variable, and keep
the result readable as that service's config: a few substitutions in literal text.

Config expressed as YAML data that a template turns back into config is a **YAML
shovel**. Replace it with the file it generates. Where a project deliberately uses
a higher-level tool to own some config, feed that tool its native input, use its
own features first, and keep hand-written config as the escape hatch.

## Make a value earn its variable

Write the literal. A value earns a variable when one of these is true today:

- it differs between hosts or instances in this inventory;
- it is secret;
- several files must agree on it, and a mismatch would break something.

When a literal has to change later, editing it is the change. Paths, package
names, service names, and ports used in one place stay literal.

A decision already made is plain tasks, without an `enabled` switch. Retired
features and finished migrations leave the repository; Git keeps them.

Keep a switch that guards live data, credentials, or certificates against
replacement, even though its value never varies. It is a safety catch. Comment
what it protects.

## Keep tasks plain

Package, file, service, with a handler for the restart, is the usual shape of a
role. It is a default to judge against, and some services honestly need more.

Use the module that does the job. Where only a command will do, make it
idempotent with `creates`, or with a read-only probe that sets
`changed_when: false` and `check_mode: false`, so that `--check` still works.

Repeat yourself before you abstract. Two similar roles that each read top to
bottom are easier to operate than one parameterised role. Merge them when history
shows that they change together and the merged form is still obvious.

## When Ansible gets awkward, stop

Awkward looks like `register` feeding `set_fact` feeding `when`, filter chains,
Jinja control flow in tasks, marker files that record state, or output parsing.
It is a sign that the problem is in the wrong place. Stop, say what is awkward,
and take the first of these that works:

1. Drop or narrow the requirement.
2. Write the result down literally.
3. Move the logic into a small script and let Ansible install and call it.

Choosing 1 changes what the host does, so it is the human's call.

## Scripts

Keep a short linear shell script as shell. Write Python once there is branching,
parsing, or state to get right.

Python scripts are single files with inline metadata, run by `uv`:

```python
#!/usr/bin/env -S /usr/local/bin/uv run --script
# /// script
# requires-python = ">=3.9"
# dependencies = []
# ///
"""One line saying what this does."""
```

- Point the shebang at `uv`'s absolute path on the host, because cron and systemd
  run with a minimal `PATH`.
- Set `requires-python` to a version the host's own Python satisfies, and prefer
  the standard library. The script then runs without downloading anything.
- Install the script with `copy` and pass settings as arguments. A script
  containing Jinja is neither runnable nor testable as it stands.
- Offer `--dry-run` when it deletes or replaces something.
- Test it. Logic that is complicated by nature lives here because here it can be
  tested.
- Document its purpose, trigger and user, inputs and outputs, manual use, and
  what to do when it fails, where the project keeps its operating docs.

A script large enough to want several modules is a project with its own
repository; `python-projects` covers it.

## Secrets

Keep secrets in one Ansible Vault file per project, grouped by service. Encryption
hides the structure, so document each key's purpose, consumer, and rotation beside
the operating docs. Config that contains secrets is a readable template with vault
references, so everything else in it stays reviewable.

Set `no_log: true` on tasks that handle secrets. When checking your work, report
key names and hashes rather than values.

## Who owns a file

Decide whether Ansible or a user owns each file. Ansible-owned files are
overwritten on every run. User-owned files, typically in home directories, are
seeded once with `force: false` and then belong to the user; differences there are
expected.

Removing a task leaves its result on the host. List the files, units, packages,
and ports that a change orphans, and give the human the cleanup commands.
One-off actions like these stay out of the playbook.

## Changing existing Ansible

1. Run `--check --diff` first and settle existing drift, so that later
   differences are yours. Check mode skips `command` tasks and sees only what
   Ansible manages; say what it could not cover.
2. Make the change. Keep simplification separate from behaviour changes: after a
   simplification, the files rendered for the host are byte-identical.
3. Reread the diff for anything that anticipates a problem nobody has, and delete
   it. Everyone fails at this on the first pass.
4. Validate with the service's own checker, through `validate:` where the module
   has it, and run `--syntax-check` and `--check --diff`. Obvious config can still
   contain typos.
5. Apply to a live host only with the human's approval.

**Done when** every variable and condition you added or kept has a reason from this
skill, the remaining `--check --diff` output is explained line by line, and
orphans are listed.

When asked to review rather than change, report findings with file and line, the
concrete simpler form, and its effect on the host. The human decides which to take.
