---
name: mt-discovery
description: "Molten Loop — Agent Development Loop step 1. Interviews you about a feature before any code: goals, users, constraints, codebase context and the riskiest unknown. Writes `molten-docs/loop/<slug>/01-discovery.md`. Use to start a new feature, \"figure out what we're building\" or \"interview me\". Not for idea validation (use mt-validate)."
metadata:
  author: switch-dimension
  version: "0.6.0"
  molten-version: "3.2.0"
  molten-suite: molten-os
  molten-category: dev-loop
  molten-tier: core
  molten-order: "1"
---

# Discovery

Interview the user until you understand what they actually want. Discovery comes before any prototype, spec, or plan. A vague request that goes straight to code produces the wrong thing quickly — this skill spends a few minutes of questions to avoid that.

**Size first.** Discovery picks the change's size (small, medium or large) and risk, which decide every later step. See `mt-discovery/references/sizes.md`.

**Output path (canonical):** for a **large** change, `molten-docs/loop/<slug>/01-discovery.md` at the repository root, where `<slug>` is a short kebab-case name for the work (a feature, fix or refactor). Create the folder if it does not exist. This folder holds every doc for this run of the loop, numbered in loop order: `01-discovery`, `02-prototype`, `03-spec`, `04-plan`, `05-verify`, `06-review`, `07-ship`, `08-retro`. Steps keep their number even when skipped. A **small** or **medium** change writes no discovery doc: the play-back in chat goes straight into the next step in the same session.

**Next skill:** by size: **small** → **mt-build**; **medium** → **mt-spec**; **large** → **mt-spec** by default. Optionally run **mt-prototype** first, to click through the UX as a mockup with fake data or to test a risky technical question. Or hand the rest of the loop to **mt-auto**, which runs spec through to an open PR without asking you again.

## Operating Rules

- At the start of interactive runs, advise the user: "The best way to interact with this skill is to use voice mode to dictate your feedback."
- **Auto mode.** When `molten-docs/loop/<slug>/auto.md` has `status: running` (see **mt-auto**), follow `mt-auto/references/auto-mode.md` and don't interview. Write the doc from the brief in `auto.md`, existing docs and the code, and put anything the brief leaves open under Assumptions with your default. Still list the groups (Workflow step 1) and check each rule in the brief against them: a rule about money, eligibility or timing that the brief doesn't settle for a group is a hard stop, not an assumption. Set `molten_next_skill: mt-prototype` only when the riskiest unknown is technical feasibility.
- This is an **interview**, not a form. Ask **one numbered question at a time**, wait for the answer, and let each answer shape the next question. Number questions continuously (1, 2, 3 …) so the user can refer back.
- For finite choices, list lettered options under the question (1a, 1b, 1c) and mark your recommended option. Do not use agent question tools (`AskUserQuestion`, `AskQuestion`, `request_user_input`).
- Never ask what the code or existing `molten-docs/` artifacts already answer — read first, then ask about what is genuinely unknown.
- Probe vague answers ("it should be easy", "like Notion") by asking for a concrete example or observable outcome.
- Separate **facts**, **assumptions**, and **open questions**. Do not silently turn a guess into a fact.
- Do not propose solutions or write application code while this skill is active. Reflecting back understanding is fine.
- **Carry on.** When this step is done, and approved where it needs approval, say in one line which step comes next and start it, so the user doesn't have to type its command. Stop instead when the user asked to stop or skip, or when the next step needs a decision only they can make. Before **mt-ship**, ask once, since it pushes and opens a pull request. For medium and large changes, run **mt-build** and **mt-verify** in a fresh context (see `mt-discovery/references/sizes.md` → Fresh context).

## Workflow

1. **Gather context first.** Read what already exists before asking:
   - `molten-docs/validate/`, `molten-docs/brand/brand.md`, `molten-docs/design/design.md` if present
   - `README`, agent config (`CLAUDE.md`, `AGENTS.md`), and the parts of the codebase the feature will touch
   - **List the groups.** Note every attribute in the code and docs that splits people, products, orders or time into kinds: types, flags, roles, tiers, statuses, quantities, dates and times. Rules often differ between these groups, and users rarely say so unless asked. Keep the list for step 4.
2. **Open with the problem.** Ask for the one-sentence problem and who feels it. If the user arrives with a solution ("add a dashboard"), ask what problem it solves.
   Then **pick the size and risk** (`mt-discovery/references/sizes.md`) and state them in one line; the user can override with one word. For a **small** change, keep the interview to the change itself and the group check for any rule it touches (step 4), then play it back and carry on.
3. **Interview through these themes**, in whatever order the conversation calls for, skipping what is already clear:
   - Outcome — what changes for the user, and how success will be observed
   - Users and the trigger — who, when, and what they do today instead
   - Key flows — happy path first, then the most likely failure
   - Constraints — stack, integrations, data, performance, security, deadline
   - Existing code, patterns, or services to reuse
   - Out of scope — what this explicitly is *not*
4. **Check each rule against the groups.** A rule is anything about money, limits, eligibility, timing or who can do what. For each one the user gives, ask one combined question naming the groups from step 1 that could matter: "Is this the same for A, B and C, or do any of them work differently?" Ask about moments too, where they apply: before or after a date, first time or repeat, before or after something else has happened. When the rules are covered, ask once: "Is there any case where you'd do something different from this?"
5. **Surface risks.** Ask what would make this fail or what the user is least sure about. Name the **riskiest unknown** (UX, technical feasibility, data, third-party dependency).
6. **Play it back.** Summarise your understanding in 5–8 lines. Then show the rules **in chat** as a small table of worked examples with real numbers, one row per group (for example: who, what, when, and the result). People spot a wrong or missing rule much faster in a worked figure than in a sentence or a file. Ask the user to correct either. Stop interviewing when corrections stop — do not pad.
7. **Recommend the next step.** Small → **mt-build**. Medium → **mt-spec**. Large: default to **mt-spec**. Recommend an optional detour only when it earns its cost: **mt-prototype** if the user needs to see and iterate on the UX before committing (mockup path), or if the riskiest unknown is technical feasibility (prototype path). In interactive runs, also mention that **mt-auto** can take it from here, unattended, up to an open PR.
8. **Large only: write the discovery doc** and point the user to the file. Then start the recommended step (see Carry on). For small and medium, write nothing: the play-back in chat is the record the next step builds on.

## Output template

```markdown
---
feature: <name>
slug: <slug>
created: <YYYY-MM-DD>
size: large
risk: normal | high
molten_next_skill: mt-spec | mt-prototype
---

# Discovery — <name>

## Problem
## Users & context
## Desired outcome / success signals
## Key flows
## Rules
| Rule | Group | Worked example | Result |
| --- | --- | --- | --- |
## Constraints
## Out of scope
## Codebase context (files, patterns, services to reuse)
## Facts / Assumptions / Open questions
## Riskiest unknown
## Recommended next step
```

## Done checklist

- [ ] Existing docs and relevant code read before asking questions
- [ ] Size and risk picked and stated; the user had the chance to override
- [ ] Interview played back to the user and corrected
- [ ] Groups listed from the code and docs before the interview
- [ ] Every rule checked against the groups that could change it, and the closing "any case you'd do differently?" asked
- [ ] Rules played back in chat as worked examples with real numbers, one row per group
- [ ] Problem, users, outcome, constraints, and scope captured
- [ ] Facts, assumptions, and open questions kept separate
- [ ] Riskiest unknown named
- [ ] `molten-docs/loop/<slug>/01-discovery.md` written with `molten_next_skill` set

## Extending

Common additions: a research step that calls **mt-search** for competitors or prior art, a stakeholder-interview variant, or an idea-refinement pass (diverge on options, then converge) before the playback.
