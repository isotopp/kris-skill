---
name: git-commit
description: Split changes into focused commits and write messages that explain why. Use when asked to commit changes or draft commit messages.
---

# Focused commits

Read the diff and relevant task context. Group changes by the issue or purpose
they serve. Split unrelated changes into separate commits, even within one file
or ticket. Keep each fix or feature with the tests and docs needed to support it.
When committing, stage only the files or hunks for that topic within the requested
scope. When drafting messages, provide one message per proposed commit.

# Messages

Use a title of at most 78 characters, a blank line, and a short body.

- State the intended outcome in the title. For an epic ticket, use
  `epic-slug: ticket-number - outcome`; shorten the slug or wording as needed
  while keeping the ticket identifiable. Otherwise, use a plain outcome title.
- Explain why the change is needed and how it improves behavior. Include a
  tradeoff or constraint when it explains the chosen approach. Ground claims in
  the diff and task context; if the reason is unclear, ask rather than invent it.
- Use plain words and active voice. Include implementation details, file paths,
  or line references only when they help explain the reason. Use bullets only
  for distinct supporting points.

Example:

```text
Keep users signed in through brief network outages

A failed refresh request cleared the session even when credentials were still
valid. Retain the session on network errors so a brief outage does not force
users to sign in again.
```

