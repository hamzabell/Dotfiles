---
name: ralph
description: Autonomous issue worker. Reads open issues from issues/ and recent git commits, picks the next AFK task, implements it with TDD, commits, and marks the issue done. Use when the user wants to work through their issue backlog hands-off.
---

# Ralph — Autonomous Issue Worker

## Setup

### 1. Receive the assigned issue

The user must pass the issue file path as an argument (e.g. `/ralph issues/my-feature.md`).

If no argument is provided, list all open issue files in `issues/` (excluding `issues/done/`) and ask the user to pick one. Do not auto-select.

If the specified file does not exist or is marked HITL, say so and stop — do not proceed to a different issue.

### 2. Load context

Read the assigned issue file in full.

Run `git log -n 5 --format="%H%n%ad%n%B---" --date=short` to understand what work has already been done.

### 3. Explore the repo

Explore the codebase to understand the current state before implementing.

### 4. Implement with TDD

Use `/tdd` to complete the task.

### 5. Run feedback loops

Before committing, verify:

- Run the project's test command (e.g. `npm run test`, `rspec`, etc.)
- Run the project's type-check command if applicable (e.g. `npm run typecheck`)

### 6. Commit

Make a git commit. The message must include:

1. Key decisions made
2. Files changed
3. Any blockers or notes for the next iteration

### 7. Close or update the assigned issue

- If the task is **complete**: move the issue file to `issues/done/`
- If the task is **not complete**: add a note to the issue file describing what was done and what remains
