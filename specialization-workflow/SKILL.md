---
name: specialization-workflow
description: Orchestrate repository epic planning, including sessions using grill-me or grill-with-docs, through approved user stories and dependency-mapped tickets, then implement in parallel git worktrees. Use when asked to follow the specialization workflow, plan an epic, turn an epic into tickets, or implement an epic under this workflow. Excludes unrelated grilling, scoped experiments, debugging tasks, and ad-hoc fixes.
---

# Specialization workflow

This workflow owns artifact locations, user stories, and approval when composing
with grilling skills. It governs the selected repository epic; unrelated
grilling, scoped debugging, ad-hoc fixes, and experiments bypass it.

## Epic and artifacts

All paths are relative to the repository root. Reuse the epic identified by the
conversation or existing work. For a new initiative, create
`developer/<YYYY-MM-DD>-<epic-slug>/`. If several epics are plausible, ask which
one; the newest directory alone does not identify the current epic.

```text
developer/
├── GLOSSARY.md
└── YYYY-MM-DD-epic-slug/
    ├── user-stories.md
    ├── tickets.md
    ├── demo.md (when operator-visible behavior changes)
    ├── adr/
    │   └── 0001-decision-title.md
    └── …reviews…
```

Keep planning artifacts within the selected epic, except the shared project
glossary at `developer/GLOSSARY.md` and the top-level `CHANGELOG.md`. These
paths override `domain-modeling`'s default output paths during this workflow.
Discover and reference existing glossaries and ADRs rather than duplicating or
moving them. Later epics reference earlier ADRs when relevant.

## Grilling entry points

When `grill-me` or `grill-with-docs` is used for repository epic planning, apply
this workflow alongside it. Select the epic before generating artifacts.
Preserve the selected skill's interview process. Both entry points lead to
`user-stories.md`; `grill-with-docs` also maintains the glossary and records ADRs
in the locations above as decisions warrant them.

Once the interview reaches shared understanding and the user confirms it,
turn the agreed results into the complete user-story draft described below.
Reference relevant glossary terms and ADRs. Present the draft for whole-set
approval: confirming shared understanding does not approve an unseen document.

## Planning and approval

Approve user stories and tickets as whole sets, never one item at a time. If the
user requests reconsideration, revise and present the whole set again. Obtain
approval before committing each set.

Give stories and tickets stable IDs unique within the epic, such as `US-01` and
`T-01`. Qualify IDs with the epic slug outside its directory. Keep IDs when
reordering; retire removed IDs rather than reuse them.

Acceptance criteria state each item's required outcomes. The definition of done
states completion requirements: evidence that those criteria hold, passing
verification, and successful integration. State shared requirements once and
add item-specific evidence where needed.

Assume a TDD skill is available. Use the environment's chosen skill during story
planning, ticket planning, and code implementation; require no particular provider.
Documentation, research, and configuration work requires no tests; define
appropriate non-test verification instead.

In both `user-stories.md` and `tickets.md`, include these sections only when
non-empty:

- **Open questions:** Unresolved decisions and requests for missing context or
  better tooling. Propose an answer with a short reason for each question so the
  user can approve or correct it. If evidence is insufficient, state what is
  missing. Resolve questions that affect scope, acceptance criteria, or
  dependencies before approval.
- **Notes:** Assumptions, concerns, and suggestions. Challenge faulty premises,
  recommend better practices, and propose changes to tooling or project context.
  Suggestions become scope only through approval.

## 1. User stories

Create the epic directory. Begin `user-stories.md` with a **Problem statement**
describing the user's need and an **Out of scope** section defining the epic's
boundaries. Add stories with IDs, clear outcomes, and acceptance criteria.
Use the available TDD skill to suggest
behavior-level acceptance tests as completion evidence for code stories. Leave
detailed test cases for ticket planning. Put relevant reviews there too, such as
`security-review.md` or `refactoring-review.md`. Obtain approval of the whole story
set, then commit the stories and supporting artifacts from this planning session
before creating tickets.

## 2. Tickets

Derive `tickets.md` from the approved stories and reviews. Give each ticket a
stable ID, one coherent outcome, acceptance criteria, and explicit prerequisite
ticket IDs or `none`. Reference stories by ID and order prerequisites first.
Keep each ticket small enough to implement and review on its own, but complete
enough to deliver its stated outcome. Identify shared-code conflicts separately
from dependencies so independent tickets can run safely in parallel.

Start `tickets.md` with a Mermaid dependency graph, then a ticket table, then the
ticket sections. Include every ticket in all three, and update them together
whenever the ticket list or prerequisites change. Draw arrows from each direct
prerequisite to its dependent ticket. Follow this template, keeping its styles
and legend:

````markdown
```mermaid
flowchart TB
  T01["T-01: Parse config"] --> T02["T-02: Validate config"]
  T01 --> T03["T-03: Document config"]

  classDef done fill:#2da44e,stroke:#116329,color:#ffffff,stroke-width:1px
  classDef inflight fill:#f5b942,stroke:#7d4e00,color:#000000,stroke-width:4px
  classDef todo fill:#cf222e,stroke:#82071e,color:#ffffff,stroke-width:2px,stroke-dasharray:6 4
  class T01 done
  class T02 inflight
  class T03 todo
```

🟢 done · 🔶 in flight · 🟥 not done

| Ticket | Prerequisites | Merge commit |
|---|---|---|
| 🟢 [T-01: Parse config](#t-01) | none | `abc1234` |
| 🔶 [T-02: Validate config](#t-02) | [T-01](#t-01) | |
| 🟥 [T-03: Document config](#t-03) | [T-01](#t-01) | |

<a id="t-01"></a>

### T-01: Parse config
````

Give every ticket section an explicit anchor from its ID, so links survive title
changes. Ticket status is one of:

- **Not done:** not yet dispatched, whether ready or blocked.
- **In flight:** from dispatch until the merged result passes its checks,
  including while a failed integration is under repair.
- **Done:** merged and verified.

The table is the record of status; the graph's `class` lines mirror it. List
several tickets as `class T01,T02 done`, and omit the line for a status no ticket
has.

For broad refactors, use expand–migrate–contract: add the new form alongside the
old, migrate callers in bounded tickets, then remove the old form after every
migration has merged. Keep each ticket and merged result green. If no safe split
exists, propose one coherent refactor ticket and explain its size for approval.

For code tickets, use the available TDD skill to define observable behavior,
the public interface to cover, and concrete completion evidence: the behaviors
tests must establish and the relevant checks. Saying only "follow TDD" is
insufficient. Each ticket's definition of done includes verification of the
merged result, following the integration steps below.

Obtain approval of the whole ticket and verification plan, then commit
`tickets.md` before implementation.

## 3. Implementation

Use an epic integration branch and record its starting commit in `tickets.md`.
Dispatch independent, ready tickets to parallel
agents, each in its own git worktree and branch based on the current integration
branch. A ticket is ready when its prerequisites have merged and passed checks.
Serialize tickets with shared-code conflicts. Give each agent its approved
ticket, relevant context, acceptance criteria, and verification requirements.

The coordinator alone edits `tickets.md`, on the integration branch, so parallel
ticket branches do not conflict over it. Mark a ticket in flight when dispatching
it, and done with its merge commit once the merged result is verified. Update the
table and graph together and commit each status change.

For code tickets, follow the available TDD skill. Run the required project
checks; for documentation, research, and configuration tickets, perform the
planned non-test verification without adding or running tests for those tickets.
Commit each completed ticket using the `git-commit` skill.

Merge green tickets into the integration branch one at a time. Resolve conflicts
and verify the merged result with the relevant checks before treating a ticket
as complete or releasing its dependents. If integration fails, repair it before
merging more work; retain the ticket's worktree and branch until checks pass.
Require each ticket to deliver its report as a committed file in the epic
directory on its own branch, and merge that commit with the work.

After a successful merge and verification, delete that ticket's worktree and
branch without archiving either. Check first that everything worth keeping from
the worktree is committed on its branch: a report, a note or a fixture that
exists only there is gone with the directory, and cleanup will not warn. Limit
cleanup to worktrees and branches created for this workflow, and preserve any
unmerged work.

If scope, acceptance criteria, or dependencies change, pause affected work,
revise the whole ticket plan, obtain approval of that plan, and commit it before
resuming. Progress updates alone do not require renewed approval.

## 4. Final review, demo, and changelog

After all tickets have merged, use the `code-review` skill to review the whole
epic from its recorded starting commit against the approved stories and ticket
plan. Save the findings and their resolution in the epic's `code-review.md`.
Address actionable findings through the same worktree, merge, verification, and
cleanup process. Scope changes require the plan approval above.

After findings are resolved and the final relevant checks pass, write `demo.md`
in the epic directory if the epic changes operator-visible behavior. Use the
approved stories and acceptance criteria to cover every new or changed feature
an operator can exercise. Combine related features into realistic end-to-end
scenarios where practical. Include:

- The integration revision to start from, prerequisites, and required test data
  or accounts.
- Pasteable command blocks, with environment-specific values defined once up
  front, and precise UI steps where applicable.
- Expected outputs or state changes at each checkpoint, including failure or
  recovery paths covered by the acceptance criteria.
- Cleanup or reset steps so the operator can repeat the demo.

Run the guide from its documented starting conditions and record the revision
tested and results. Mark steps that require unavailable credentials, hardware,
or access as awaiting operator verification and state what they require.

Then add the epic's entry to `CHANGELOG.md` at the repository root, newest
first; create the file with a one-line introduction if it is missing. Head the
entry with the release version if the project has one, else the epic's date and
title. Below the heading, link the epic directory and, if the epic has one, its
`demo.md`. Write for the project's users and operators, not its developers: one
short item per change, not per ticket, with no ticket IDs, linking documentation
for details. Use these sections in this order, and omit empty ones:

1. **Security:** fixed vulnerabilities and new protections.
2. **⚠️ Action required:** breaking changes, migrations, and steps operators
   must take. Number the steps when their order matters.
3. **Features:** new or changed behavior that users can see.
4. **Infrastructure and cleanup:** refactors, tooling, tests, and internal
   changes.

Put an item that fits several sections in the first one, and name any operator
step it requires. Commit the entry on the integration branch.

Complete the epic once findings are resolved, final checks pass, the changelog
entry is committed, and the demo guide is written and verified as far as
available access allows, when applicable.
Require operator sign-off only if the approved epic explicitly calls for it.

## 5. Resume

Reuse the existing epic directory. Read its stories, reviews, ticket plan, and
approval history. Inspect Git history, active agents, worktrees, branches, and
available check results. Reconcile recorded status with that evidence: completed
tickets must be merged and verified. Correct the table and graph in `tickets.md`
where they disagree. Identify active, ready, and blocked tickets before
dispatching work; reuse existing worktrees and avoid duplicate assignments.
If approval or verification cannot be established, recover that evidence or
obtain the missing approval or verification before proceeding with affected work.
For an epic with all tickets merged, apply the final review, demo, and changelog
completion criteria before declaring completion.
