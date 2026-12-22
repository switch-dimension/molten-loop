# Sizes and risk

Every loop skill reads this. It matches how much process a change gets to how big and how risky it is.

## Pick the size

**mt-discovery** picks the size once it has read the code and heard the problem. It states it in one line ("This looks **medium**: one feature in the bookings area") and the user can override it with one word. When in doubt between two sizes, pick the smaller one and say so; it's cheap to grow.

| Size | Fits | Examples |
| --- | --- | --- |
| **small** | A change in one place that needs no design | Change a value, a limit or some wording; change one rule; fix a bug with a known cause |
| **medium** | One feature in one area of the code | A new screen with its logic; a new rule set; a new endpoint and its tests |
| **large** | Several areas, or something hard to undo | Work across several modules or services; a data migration; new infrastructure, a new dependency at the core, or a public API change |

## Set the risk

`risk: high` when the change touches **money, login or permissions, personal data, or a data migration**. Otherwise `risk: normal`. Risk raises the depth of review. It never adds documents.

## What each size runs

| Size | Steps | Docs in `molten-docs/loop/<slug>/` | Approvals |
| --- | --- | --- | --- |
| **small** | **mt-discovery** in chat, including the group check for the rule that changes → **mt-build** with a one-line plan and a self-check → **mt-ship** | None. Each step reports in chat | Push and open the PR |
| **medium** | **mt-discovery** in chat → **mt-spec**, which writes one combined file with the tasks → **mt-build** → **mt-verify** → **mt-review** → **mt-ship** | `03-spec.md` (about 600 words), `05-verify.md` (one table), `06-review.md`, `07-ship.md` | The rules in `03-spec.md`, then push and open the PR |
| **large** | The full loop: **mt-discovery** → optional **mt-prototype** → **mt-spec** → **mt-plan** → **mt-build** → **mt-verify** → **mt-review** → **mt-ship** | All of them | Spec, plan, then push and open the PR |

Skipping a step that the size leaves out is the process, not a shortcut. Skipping one it includes needs the user to ask.

## Review depth

| | risk: normal | risk: high |
| --- | --- | --- |
| **small** | The self-check in mt-build | **mt-review** with one reviewer given both briefs |
| **medium** | **mt-review** with one reviewer given both briefs | Spec and Quality reviewers; offer the second opinion |
| **large** | Spec and Quality reviewers | Spec and Quality reviewers; run the second opinion whenever a CLI works |

## Where the size is recorded

- **medium** and **large**: `size` and `risk` in the front matter of `03-spec.md`, and of `01-discovery.md` for large. Later steps read them from `03-spec.md`.
- **small**: in chat only, since nothing is written. In auto mode, in `auto.md`.
- **No `size` field** (a feature started before sizes existed): treat it as **large**.

## Change of size

If a step finds the change is bigger than its size (a small fix that needs a migration, a medium feature that spreads across several areas), stop, tell the user in one line, and move it up a size. Moving up keeps everything already done. A medium feature moving to large gets an `04-plan.md` built from the tasks in its spec.

## Docs, at every size

- Leave out any section with nothing to say. Don't write "none" or "n/a" under a heading.
- Don't repeat what an earlier doc already says. Link to it.
- Keep planning IDs (AC-3, FR-4, task 1.2) out of the code. Comments and test names give the reason itself.
