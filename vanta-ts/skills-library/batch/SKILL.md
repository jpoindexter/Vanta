---
name: batch
description: "Run a large, parallelizable code change across many worker agents in isolated git worktrees, opening one PR per completed task."
---

# Batch — parallel multi-agent implementation

Use when a change splits into many independent edits that can be done in parallel
(e.g. "add the same guard to all 12 route handlers", "migrate every adapter to
the new interface"). Each task runs as its own worker in an isolated git
worktree; completed workers open a PR; the coordinator reports the PR URLs.

## When to use

- The work is **parallelizable** — tasks don't depend on each other's output.
- Each task is **self-contained** enough for one worker to finish + test it.
- The user authorized parallel workers and wants separate pull requests. If only local work is authorized, keep the results local.

If tasks are sequential or share state, do them in one session instead.

## How to run

1. Identify the base revision, allowed files and acceptance check for each task. For example, separate validation changes in independent route handlers.
2. Use the host’s approved batch tool or isolated Git worktrees. Give each worker one branch and one task. Preserve uncommitted changes and follow the project’s branch conventions.
3. Require a reviewed diff and real test results for each change. Keep failing tasks blocked and report the evidence.
4. Check for conflicts and run combined checks when tasks affect shared behavior. Push and open a PR only when authorized and the destination is confirmed. Use the repository’s configured Git provider.
5. Report each task, branch, checks, any blockers and confirmed PR URL. Preserve worktrees with outstanding edits.
