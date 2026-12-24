# Sizes and risk

Every loop skill reads this. It matches how much process a change gets to how big and how risky it is.

## Pick the size

**mt-discovery** picks the size once it has read the code and heard the problem. It states it in one line ("This looks **medium**: one feature in the bookings area") and the user can override it with one word. **Medium is the default.** Pick small when the change clearly fits it, and large only when something in its row is true. When in doubt between two sizes, pick the smaller one and say so; it's cheap to grow.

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
| **small** | **mt-discovery**, which builds it itself (its Small changes section) with a self-check → **mt-ship** | None. Each step reports in chat | Push and open the PR |
| **medium** | **mt-discovery** in chat, one round of questions and a play-back the user approves → **mt-build** in the same session, which writes the short spec, builds with a test for every rule and checks its own work (see Review depth) → **mt-ship** | `03-spec.md` only (about 300 words) | The play-back in chat, then push and open the PR |
| **large** | The full loop: **mt-discovery** → optional **mt-prototype** → **mt-spec** → **mt-plan** → **mt-build** → **mt-verify** → **mt-review** → **mt-ship** | All of them | Spec, plan, then push and open the PR |

The steps every size keeps are the ones a capable model won't do unprompted: asking what the user hasn't said, a second pair of eyes that didn't write the code, and the gates before anything is pushed. Specs, plans and verification reports are for work big enough to need them.

Skipping a step that the size leaves out is the process, not a shortcut. Skipping one it includes needs the user to ask.

## Review depth

| | risk: normal | risk: high |
| --- | --- | --- |
| **small** | The self-check | The self-check, with a test for every group the changed rule applies to |
| **medium** | The self-check in mt-build | The self-check and the risk pass in mt-build |
| **large** | Spec and Quality reviewers | Spec and Quality reviewers; run the second opinion whenever a CLI works |

A medium change gets **mt-review** with one fresh-context reviewer only when the user asks for a review, when the change is over about 400 changed lines outside tests, or when the self-check found a fault that took more than one attempt to fix. A reviewer starts cold and costs about as much as building a small feature, so it has to be likely to find something.

## Where the size is recorded

- **medium** and **large**: `size` and `risk` in the front matter of `03-spec.md`, and of `01-discovery.md` for large. Later steps read them from `03-spec.md`.
- **small**: in chat only, since nothing is written. In auto mode, in `auto.md`.
- **No `size` field** (a feature started before sizes existed): treat it as **large**.

## Fresh context

Long sessions get expensive: each turn re-reads the whole conversation. But a subagent is not free either: it starts cold, and loads the host's instructions and the project again before it does anything. That only pays off when the work is long. So this applies to **large** changes only; small and medium changes stay in one session and start no subagents, apart from the one reviewer in the cases under Review depth.

- **In the main session:** mt-discovery, mt-prototype, mt-spec and mt-plan, which talk to the user, and mt-review, which spawns its own reviewers and only needs the docs and the diff.
- **In a fresh subagent (large only):** mt-build and mt-verify, when the host can spawn subagents. Send the prompt below, then relay its result to the user in a few lines.
- **Hand over a summary, not a search.** Whenever you start a subagent, put what it needs in the prompt: the rules table, the list of changed files, and the exact diff and test commands. It shouldn't have to explore the project to find them.
- **If it returns a question,** ask the user, then start a new subagent with the answer added to the prompt.
- **Without subagents,** say in one line at the handoff into mt-build that the docs hold everything, so the user can start a new session and run mt-build there. Then carry on in this session unless they'd rather do that.

```text
Run the <skill> skill for the feature in molten-docs/loop/<slug>/.
Load and follow <skill>'s SKILL.md. The docs in that folder hold everything agreed so far.
You can't ask the user anything. If something needs a decision only they can make,
stop and return the question, with lettered options and your recommendation.
<answers to earlier questions, if any>
When done, reply in five lines or fewer: what you did, the doc or tasks you updated,
its status or verdict, and anything the user needs to know.
```

## Change of size

If a step finds the change is bigger than its size (a small fix that needs a migration, a medium feature that spreads across several areas), stop, tell the user in one line, and move it up a size. Moving up keeps everything already done. A medium feature moving to large gets an `04-plan.md` built from the tasks in its spec.

## Docs, at every size

- Leave out any section with nothing to say. Don't write "none" or "n/a" under a heading.
- Don't repeat what an earlier doc already says. Link to it.
- Keep planning IDs (AC-3, FR-4, task 1.2) out of the code. Comments and test names give the reason itself.
