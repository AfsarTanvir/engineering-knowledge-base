# Refactoring and Large Changes

`InvoicesController` is 600 lines and holds half the billing logic. You ask the
agent to "refactor it into a service". The diff touches 14 files and renames a
few methods on the way. One behaviour changed somewhere in it, and nobody will
find it until a customer does. Large changes are where agents save the most
typing and do the most damage. The fix is not a better prompt. It is steps
small enough to check, with tests that stay green after every one.

> **📌 In one line:** steps that each leave tests green and fit one review, the
> step list in a file, and "finished" verified by a command, not the agent's word.

## Table of Contents

1. [Why Big Changes Go Wrong](#why-big-changes-go-wrong)
2. [Plan the Steps, Not the Change](#plan-the-steps-not-the-change)
3. [Tests as the Safety Net](#tests-as-the-safety-net)
4. [One Refactor Step, Done Right](#one-refactor-step-done-right)
5. [Codebase-Wide Changes With a Checklist File](#codebase-wide-changes-with-a-checklist-file)
6. [Database Renames Are Not Code Renames](#database-renames-are-not-code-renames)
7. [When an Agent Is the Wrong Tool](#when-an-agent-is-the-wrong-tool)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Why Big Changes Go Wrong

| Problem | What happens |
|---|---|
| The context fills up | Early instructions ("don't rename public methods") get summarised away |
| The diff is too big to review | You skim, and skimming is how behaviour changes slip through |
| Refactor and change get mixed | A "move" also "improves" logic, so the diff hides a real change |
| Partial states | It stops halfway, and half the callers use the old API |

The first is specific to agents: long tasks lead to **compaction** (summarising
older conversation to make room), and a rule you gave at the start may be gone
by file twelve ([Managing the Context Window](../03-prompting-and-context/02-managing-the-context-window.md)).

---

## Plan the Steps, Not the Change

Use plan mode (`Shift+Tab`, or `/plan`) and ask for **steps**, each one
independently safe:

```text
✅ STRONG
Plan how to move billing logic out of InvoicesController into a new
InvoiceService. Constraints:
- Pure refactor: no behaviour change, no public route or response changes.
- Each step must leave `npm test` green and be one commit.
- Each step should be reviewable in about 15 minutes.
- Move code first; improve nothing in the same step.
List the steps. Don't edit anything yet.
```

```text
(illustrative session excerpt)
1. Add characterisation tests for the 5 controller actions (no prod code).
2. Create InvoiceService with finalize(), moved verbatim; controller calls it.
3. Move send() the same way.
4. Move void() and its refund call.
5. Remove the now-unused private helpers from the controller.
6. (Separate PR) Simplify finalize() now that it is testable on its own.
```

Step 6 matters most: improvements come **after** the move, in their own diff.
Save the steps to `docs/plans/invoice-service-refactor.md` so you can `/clear`
between steps.

---

## Tests as the Safety Net

A refactor is only safe if something tells you behaviour did not change: step
1's tests pin today's behaviour before anything moves (how, without copying
bugs: [Tests and TDD](04-tests-and-tdd-with-an-agent.md#tests-for-code-that-already-exists)).

Then two rules for every later step, stated in the prompt every time:

1. **Behaviour must not change.** Same inputs, outputs, queries and errors.
2. **Tests must not change.** If one needs editing, either behaviour changed or
   the test checked internals. Either way, you want to know.

> **⚠️ Warning:** a refactor that "needed" a test change is no longer a pure
> refactor. Stop and look before you accept it.

---

## One Refactor Step, Done Right

```text
❌ WEAK
Move finalize into InvoiceService and clean it up.
```

```text
✅ STRONG
Step 2 of @docs/plans/invoice-service-refactor.md: create
app/services/invoice_service.ts and move finalize() into it verbatim.
The controller action becomes a call to the service. Use the existing
DI pattern from app/services/task_service.ts. Do not rename, reorder or
"improve" anything. Do not modify tests. Run `npm test` and stop.
```

"Clean it up" invites changes you did not ask for. "Verbatim" gives a diff of
red lines in one file and the same green lines in another:

```text
$ git diff --stat
 app/controllers/invoices_controller.ts | 84 +----------------
 app/services/invoice_service.ts        | 79 ++++++++++++++++
 2 files changed, 82 insertions(+), 81 deletions(-)
```

If the counts differ wildly, or a third file appears, something other than a
move happened: find it before you commit. Then commit, `/clear`, and start the
next step from the plan file.

---

## Codebase-Wide Changes With a Checklist File

Some changes are wide rather than deep: replace the old `mailer.send()` with
the new `MailService.sendTemplate()` in every caller. Do not ask the agent to
"find all of them". Its search may miss some, and it may lose track halfway.
Generate the list with a command, and put it in a markdown file it works through.

```text
$ grep -rln "mailer.send(" app/ workers/
```

```md
# Migration: mailer.send → MailService.sendTemplate

## Rules (read every session)
- One checkbox = one file. Do at most 5 files per session, then stop.
- Behaviour must not change. Do not modify tests.
- Run `npm test` after each file; tick the box only when it passes.
- If a file does not fit the pattern, do not improvise: add it under Questions.

## Files
- [x] app/jobs/send_invoice_email.ts
- [x] app/jobs/send_welcome_email.ts
- [ ] app/services/password_reset_service.ts
- [ ] app/jobs/notify_assignee.ts
- [ ] workers/digest_worker.ts

## Questions for the human
- app/jobs/notify_assignee.ts passes a raw HTML string; no template exists.
```

Each session is the same short prompt:

```text
Read @docs/migrations/mail-service.md; do the next unchecked files by its rules.
```

Review and commit each batch, then `/clear`: the file holds the state. When
every box is ticked, do not take the agent's word. Run the search again:

```text
$ grep -rn "mailer.send(" app/ workers/
$                                     # no output: actually finished
```

> **💡 Tip:** the "Questions for the human" section is the most valuable part.
> It turns "the agent improvised something odd" into "the agent asked me".

---

## Database Renames Are Not Code Renames

An agent will rename `invoices.customer_email` to `billing_email` in one
migration and update every query in the same commit. Tests pass, and the
deploy breaks: for a few minutes old code runs against the new column name.
Renames need **expand and contract**: add the new column, write both, backfill,
switch reads, then drop the old one, across several deploys.

Tell the agent this up front, because it will not infer it from the code:

```text
Rename invoices.customer_email to billing_email using expand/contract
as described in our CLAUDE.md. This PR is the "expand" step only.
```

The full method is in
[Migrations — Part 2](../../backend-fundamentals/10-database-integration/02-migrations-part-2.md#expand-and-contract-parallel-change).

---

## When an Agent Is the Wrong Tool

- **Renaming a symbol.** VS Code's *Rename Symbol* (F2) is exact and faster.
- **A mechanical pattern across hundreds of files.** A codemod script or a
  careful `sed` is deterministic. Ask the agent to *write* the script, review
  the script, then run it yourself.
- **Independent batches that could run at once.** Several sessions in separate
  git worktrees can work in parallel, but you still review every batch
  ([Parallel Agents and Worktrees](../07-advanced/01-parallel-agents-and-worktrees.md)).

> **📌 Remember:** the bottleneck in a large change is never typing. It is
> your ability to review. Size every step to that.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "Refactor X" as one prompt | One unreviewable diff that mixes moves and changes | Numbered steps, one commit each |
| Moving and improving in one step | Behaviour changes hide inside a move | Move verbatim; improve in a later change |
| Refactoring without tests first | Nothing tells you behaviour changed | Characterisation tests as step 1 |
| Trusting "all done" | The checklist can be ticked wrongly | Re-run the search; expect no results |
| Renaming a column in one migration | Old code breaks during the deploy | Expand and contract over several deploys |

---

## Questions to Test Yourself

1. Why might a rule from your first prompt be ignored by the twelfth file?
2. A "pure refactor" step changed one test assertion. What are the two
   possible explanations, and what do you do?
3. What does a healthy `git diff --stat` look like for a "move verbatim" step,
   and what would make you suspicious?
4. Why generate the call-site list with `grep` instead of asking the agent to
   find them?
5. The checklist is fully ticked. What single command proves the migration is
   complete?
6. Name two large changes where an agent is the wrong tool, and the right one.

---

## Related

- [Tests and TDD with an Agent](04-tests-and-tdd-with-an-agent.md) —
  characterisation tests and "do not modify the tests".
- [Building a Feature — Part 2](02-building-a-feature-part-2.md) — the same
  small-steps habit on new code.
- [Commits, PRs and Code Review](06-commits-prs-and-code-review.md) — one
  commit per step, and a PR a reviewer can follow.
- [Service Layer — Part 1](../../backend-fundamentals/09-application-architecture/02-service-layer-part-1.md)
  — what belongs in the service you are extracting.
- [Migrations — Part 2](../../backend-fundamentals/10-database-integration/02-migrations-part-2.md)
  — expand and contract, and backfilling in batches.
- [Parallel Agents and Worktrees](../07-advanced/01-parallel-agents-and-worktrees.md)
  — fanning out independent batches.
