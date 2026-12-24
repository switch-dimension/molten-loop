---
name: mt-build
description: "Molten Loop — Agent Development Loop step 4. Builds the agreed tasks on a feature branch with tests, then proves each acceptance criterion against the real app. Updates the task source (spec, plan or tracker). Use to build, implement or start coding. Not for spikes (use mt-prototype)."
metadata:
  author: switch-dimension
  version: "0.7.0"
  molten-version: "3.5.0"
  molten-suite: molten-os
  molten-category: dev-loop
  molten-tier: core
  molten-order: "4"
---

# Build

Turn what was agreed into working, tested code, then prove it does what was agreed.

You already know how to write code and tests. This skill adds what's easy to skip: working on a branch, keeping to what was agreed, never bending a test to get green, and showing evidence instead of saying "done".

**Input, by size** (`mt-discovery/references/sizes.md`):

- **Small:** nothing written. Give a one-line plan in chat and build it.
- **Medium:** the play-back the user approved in this session. Your first step is to write it down as `molten-docs/loop/<slug>/03-spec.md` (template below), with `status: approved`; don't load **mt-spec** and don't ask for another approval. If the spec already exists with status `approved`, use it.
- **Large:** `molten-docs/loop/<slug>/04-plan.md`, status `approved`, and the spec it points to. With a tracker as the task source, the plan links to issues: read each issue for the task's details (see `mt-plan/references/trackers.md` → Task source).

**Output:** working code and tests on a feature branch, and task status updated in the task source. No separate doc.

**Next skill:** small and medium → **mt-ship**, after the self-check (and the risk pass, for `risk: high`). Large → **mt-verify**.

## Rules

- **Auto mode.** When `molten-docs/loop/<slug>/auto.md` has `status: running` (see **mt-auto**), follow `mt-auto/references/auto-mode.md`: commit each green task on the feature branch, work one task at a time without parallel worktrees, and log results in `auto.md` instead of pausing. A task still red after `max_fix_attempts` tries, or a spec or plan that's wrong in a way that changes an acceptance criterion, is a hard stop.
- **Never build on the default branch.** If you're on it, create `feat/<slug>` (with the issue key when there's a tracker) and tell the user the name.
- **Commit only if the user has asked for commits in this project.** Otherwise leave each finished task staged and say so.
- **Never skip, delete or weaken a test to get green.** If a test fails unexpectedly, stop and find the cause.
- **Every rule gets a test.** Write one test per row of the rules table (the spec's for medium, the play-back's for small), using the row's own numbers. Where a rule applies differently to different kinds of people, products or moments, that is one test for each, not only the common case. Write the tests with the code and run the suite once both are there; a separate run to watch them fail is only for bug fixes.
- **A bug fix starts with a test that fails.** If it doesn't fail first, you haven't found the bug.
- **Keep to what was agreed.** Don't fix unrelated things: note them (the plan's Noticed list, or a new issue under the tracker parent). Don't add a dependency that wasn't agreed. If the spec or plan turns out to be wrong, stop, tell the user, and fix the document first.
- **Comments give the reason, not a reference.** No planning IDs (AC-3, FR-4, task 1.2) in code comments or test names. Someone reading the code later has no spec.
- **One task source.** Update task status in one place only: the spec's Tasks (medium), the plan's checkboxes (large, no tracker), or the tracker's issues (start, then finish with the commit link). Never two. If the tracker is unreachable, carry on and list the pending updates in your summary.
- **Database branch only when the plan says so** (large). Create it before the first migration, name it after the feature branch, and never commit the connection string. If the plan didn't decide and the task changes schema, stop and ask.
- **Several agents on one wave?** Read [references/parallel.md](references/parallel.md). A single agent working down the list doesn't need it.
- Ask every question as plain numbered text in chat; for finite choices, list lettered options under the question (1a, 1b, 1c). Do not use agent question tools (`AskUserQuestion`, `AskQuestion`, `request_user_input`). If the answer wouldn't change what a user sees, pays or can do, don't ask: decide, note it, and move on. Still ask about anything hard to undo, such as a data migration, a public API or deleting data.
- **Carry on.** When this step is done, say in one line which step comes next and start it. Stop instead when the user asked to stop or skip, or when the next step needs a decision only they can make. Before **mt-ship**, ask once, since it pushes and opens a pull request. For large changes, run this skill in a fresh context (see `mt-discovery/references/sizes.md` → Fresh context); small and medium stay in this session.

## Workflow

For each task, in order (with a tracker: lowest wave first, skipping tasks someone else has claimed):

1. **Build it**, test first where a test makes sense. For visual or config work, say what you'll check instead and check it.
2. **Run** the task's own verify step and the wider suite.
3. **Save.** Mark the task done in the task source and commit (or stage).

At the end of each phase, run the full suite and give a one-line update. If it's green, carry straight on. Pause only for a decision: a failure you can't fix within the task, or a spec or plan that's wrong.

## The medium spec

About 300 words, written once, before the code. The rules table is the play-back the user approved, copied, not rewritten.

```markdown
---
feature: <name>
slug: <slug>
created: <YYYY-MM-DD>
size: medium
risk: normal | high
status: approved | done
approved_by: user | auto
---

# Spec — <name>

<two or three sentences: the problem and the outcome>

## Rules
| Rule | Group | Worked example | Result |
| --- | --- | --- | --- |

## Also agreed
<errors, messages and anything else the table doesn't cover; one line each>

## Assumptions
```

## Self-check (small and medium)

Run the full suite, lint, type-check and build. Check that every row of the rules table has a test that uses its numbers. Read your own diff once as a reviewer would: does it do what was agreed, for every group the rule applies to, and nothing else? Never weaken this to reading code: a row counts only when its test ran and passed.

Report in chat in a few lines: what was built, the test count, and anything the user should know. For medium, set the spec's `status: done`. Then:

**Risk pass (`risk: high`).** Before reporting, attack your own change once, as someone who wants it to fail, and add what you find as tests in the project's suite, not as a separate script:

- **Nothing is created or lost.** For money or stock, what goes out never exceeds what came in, for each source separately and in total.
- **Twice, and out of order.** The same action repeated, or done after another action that changes the same record.
- **Exact boundaries**, on both sides.
- **Mixed cases:** one request that spans two groups.

Fix what fails. Then go to **mt-ship**. Run **mt-review** with one reviewer first only in the cases listed under Review depth in `mt-discovery/references/sizes.md`.

## Done checklist

- [ ] On a feature branch; every task done in the one task source
- [ ] Full suite, lint, type-check and build pass; no test skipped or weakened
- [ ] Small and medium: a test per row of the rules table; self-check reported in chat; risk pass done and its tests added for `risk: high`; medium spec written and `status: done`
- [ ] Large: plan `status: done`; database branch only if the plan required one
- [ ] No planning IDs in code; nothing unrelated mixed in

## Extending

Common additions: a UI variant (component, accessibility and responsive checks), an API-design pass before coding endpoints, or an orchestrator that starts one agent per task in the current wave.
