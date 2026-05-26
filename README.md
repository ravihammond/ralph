# Ralph

An autonomous engineer relay skill for Claude Code and Codex. Ralph picks the next `status: todo` change file off a stack, completes it, marks it done, and exits — so the next engineer (human or AI) can take over.

Inspired by ["Ralph Wiggum as a 'software engineer'"](https://ghuntley.com/ralph/) by Geoffrey Huntley.

## What's in here

- `SKILL.md` — the skill definition (invoked as `/ralph`). Describes the change-file format, pickup/claim/verify/commit/push loop, recovery from a stuck `doing` change, CI discipline, and when to escalate to `/spec` instead.
- `ralph.sh` — shell driver that runs the relay in a loop.
- `references/ci-workflow.md` — `gh` commands for watching builds, the dirty-tree gotcha, and red-build recovery.

## How it works

Changes live as markdown files in `docs/tickets/` or `docs/changes/` with YAML frontmatter:

```markdown
---
status: todo
title: Add search box to skills dashboard
created: 2026-04-06
---

# What
One paragraph describing what the user should see when this is done.

# Acceptance
- Bullet list of concrete acceptance criteria
```

Each `/ralph` invocation does **exactly one** change: claim → implement → verify → commit → push → watch CI → mark done → exit. Run it in a loop (`ralph.sh`) to drain the queue.

## When to use

Tactical, repo-internal changes that don't need human review before shipping — small features, fixes, refactors that can land on `main` directly. See `SKILL.md` for the full "when NOT to use" list and the escalation path to `/spec` for larger work.

## Installing as a Claude Code skill

Drop this folder into your skills directory (e.g. `~/.claude/skills/ralph/`), then invoke with `/ralph` in Claude Code.
