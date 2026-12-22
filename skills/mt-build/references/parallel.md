# Building a wave in parallel

Optional. A single agent working down the plan does not need any of this: stay on the feature branch. Use it only when several agents or people take tasks from the same wave at once.

- **One worktree per task.** Each parallel task gets its own git worktree and task branch, cut from the feature branch (e.g. `feat/<slug>--1.2`). If the agent host already creates worktrees per session (Claude Code, Codex, Orca, Conductor and others do), use what it provides instead of running `git worktree` yourself.
- **Set each worktree up to run.** Install dependencies, copy any `.env` files the app needs (never commit them), and use a different port if a dev server is needed, so worktrees do not clash.
- **Give writers their own database.** A worktree that runs migrations or writes data gets its own database branch, or its own local database file, with the URL only in that worktree's `.env`. Worktrees that only read can share the feature's database branch.
- **Merge back when green.** When a task is green and committed, merge its task branch into the feature branch, re-run the suite on the feature branch, then remove the worktree. Tasks in the same wave touch different files, so merges should be clean; a conflict means the plan's waves were wrong. Stop and tell the user.
- **Who records status.** Each worktree has its own copy of `molten-docs/`.
  - With the tracker as task source, each agent updates its own issue, and nobody edits task status in the plan.
  - With the plan as task source, only the main session (on the feature branch) ticks the plan, after each task branch merges back; agents in worktrees don't edit the plan file.
- **Checkpoints still gate the merge.** Do not start the next wave across a checkpoint until every task branch in the current phase has merged and the full suite passes on the feature branch.
