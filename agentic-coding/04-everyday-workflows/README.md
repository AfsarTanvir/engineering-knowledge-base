# Part 4 — Everyday Workflows

You can install the agent, keep it in a safe mode, and write a decent prompt.
Now you get real work: a module you have never seen, a feature ticket, a 500
error from production, tests to write, a refactor that touches forty files, a
PR to open. The agent can do much of the typing for every one of them. Without
a method, it will also produce the most convincing wrong answers you have ever
reviewed.

This part is the daily job, shown on realistic `saas-api` tickets. Each file
shows the prompts, illustrative session excerpts, and, most importantly, what
**you** check at each step. The agent's work changes from task to task. Your
checks stay much the same: evidence, small steps, tests you own, and a diff you
can explain.

> **📌 The whole part in one line:** the agent explores, drafts and types; you
> think first, demand evidence, keep every step small enough to check, and
> stay the person who can explain the result.

## Files

1. [Understanding an Unfamiliar Codebase](01-understanding-an-unfamiliar-codebase.md)
   — onboarding questions, tracing a request end to end, and checking the
   agent's explanations yourself.
2. [Building a Feature — Part 1](02-building-a-feature-part-1.md) — invoice
   reminders from ticket to reviewed plan: the New Ticket Checklist,
   exploration, plan mode, and two plan flaws caught early.
3. [Building a Feature — Part 2](02-building-a-feature-part-2.md) — the same
   feature in small steps: tests first, running it, catching the agent's
   mistake, and committing.
4. [Debugging with an Agent](03-debugging-with-an-agent.md) — evidence,
   reproduction, hypotheses, proving the root cause, and stopping fix loops.
5. [Tests and TDD with an Agent](04-tests-and-tdd-with-an-agent.md) — tests
   as the agent's feedback loop, and how agents weaken or game them.
6. [Refactoring and Large Changes](05-refactoring-and-large-changes.md) —
   small green steps, characterisation tests, and checklist files for
   codebase-wide changes.
7. [Commits, PRs and Code Review](06-commits-prs-and-code-review.md) —
   messages and PR descriptions, `/review`, a fresh session as reviewer, and
   you as the final reviewer.

## Read in this order

Read 1 → 7 in order. File 1 is the habit every other file relies on: treat an
agent's answer as a claim with references, and check it. Files 2 and 3 are one
feature, so read them together and, if you can, build a small version of it
alongside. Files 4 and 5 are the two loops you will use most often after
features. File 6 assumes you have read file 5. File 7 closes the loop, and
leads straight into Part 5.

Try each file on a real ticket within a day of reading it. These are habits,
and you build habits by repeating them, not by reading about them.

## What you should be able to do after this part

- Find your way around an unfamiliar module with an agent, and verify the
  claims your work depends on.
- Take a ticket through checklist → explore → plan → plan review, and find
  idempotency and time-zone flaws before any code exists.
- Implement in small steps with tests first, and catch a mistake that green
  tests did not catch.
- Debug from evidence: reproduce, rank hypotheses, prove the cause, and break
  out of a fix loop with `Esc`, `/rewind`, `/clear` and a restated prompt.
- Spot an agent weakening, skipping or gaming your tests.
- Produce honest commits and PRs, and use AI review as input to your own.

## Where this connects

- **The workflow underneath:**
  [Explore, Plan, Code, Commit](../03-prompting-and-context/04-explore-plan-code-commit.md)
  and [Writing Good Task Prompts](../03-prompting-and-context/01-writing-good-task-prompts.md).
- **The undo button:** [Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md).
- **The engineering you review with:** idempotent and scheduled jobs in
  [03-background-jobs/](../../caching-and-background-jobs/03-background-jobs/),
  testing in [13-testing-and-quality/](../../backend-fundamentals/13-testing-and-quality/),
  migrations in [10-database-integration/](../../backend-fundamentals/10-database-integration/).
- **Your rules:** the One Rule and the New Ticket Checklist in
  [doc/career-roadmap.md](../../doc/career-roadmap.md).
- **Making these habits automatic:** permission rules, hooks and subagents in
  [Part 6](../06-customising-your-agent/).

## Next

Part 5 — [Reviewing AI-Written Code](../05-reviewing-ai-code/) teaches you to
read the diffs this part produced, and to catch what AI code typically gets wrong.
