# Commits, PRs and Code Review

The invoice reminders feature from
[Building a Feature](02-building-a-feature-part-2.md) is done: three commits,
tests green. The agent can write a better PR description in ten seconds than
you would in ten minutes. The risk is that it describes what it *thinks* the
branch does, including a "tested manually" line nobody actually did. This file
is the last mile: messages, PRs, AI reviewers, and you as the final reviewer.

> **📌 In one line:** let the agent draft and do a first review, verify every
> claim, and never let AI review replace yours — you must explain the merge.

## Table of Contents

1. [Commit Messages](#commit-messages)
2. [Who Runs Commit and Push](#who-runs-commit-and-push)
3. [PR Descriptions](#pr-descriptions)
4. [The Agent as First Reviewer](#the-agent-as-first-reviewer)
5. [A Fresh Session as Reviewer](#a-fresh-session-as-reviewer)
6. [Triaging Review Findings](#triaging-review-findings)
7. [You Are the Final Reviewer](#you-are-the-final-reviewer)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Commit Messages

A commit message should say **why**; the diff already shows what. Agents lean
towards "what", so ask for the "why" and give it the context it cannot see:

```text
❌ WEAK
commit this
```

```text
✅ STRONG
Draft a commit message for the staged changes. Conventional Commits style,
subject under 72 characters. Body: why, the idempotency approach, and the
duplicate-vs-lost trade-off we chose. Reference SAAS-412. Don't commit yet.
```

```text
feat(invoices): send overdue invoice reminders hourly (UTC)

An hourly scan enqueues one send-invoice-reminder job per open, overdue
invoice. Reminder n = floor(hoursOverdue / 72) + 1, so an invoice gets at
most one reminder per 72 hours.

The job claims (invoice_id, reminder_number) in invoice_reminders before
sending. On a send error the claim is released and BullMQ retries: we
accept a rare duplicate after a provider timeout over a lost reminder.

Refs: SAAS-412
```

Check every sentence against the diff. Agents sometimes describe the plan, not
the code ("adds tests for X" when that test was dropped). Use your team's style;
Conventional Commits is only an example. Before any commit, run `git status` and
`git diff --staged --stat`, looking for files that should not be there: `.env`,
a debug script, a log file, the agent's scratch notes, an unrelated tidy-up.

---

## Who Runs Commit and Push

Letting the agent run `git commit` locally is reasonable **after** you have
read the staged diff and the message: a local commit is easy to undo. Pushing
publishes your work, can trigger CI and deploys, and is hard to take back:
[Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md)
keeps `git push` with you. A deny rule can enforce that
([Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md)).

> **⚠️ Warning:** an agent running `git add -A` stages everything, including
> files you did not mean to share. Never approve a commit you have not seen.

---

## PR Descriptions

A good PR description lets a reviewer understand the change without asking you:

```md
## What and why
## How it works
## Decisions and trade-offs
## How it was tested
## Risks and rollout
```

Give the agent the material, and tell it what it must not invent:

```text
✅ STRONG
Write a PR description for this branch using the template in
.github/pull_request_template.md. Sources: `git log main..HEAD`,
`git diff main...HEAD`, and @docs/plans/saas-412-invoice-reminders.md.
For "How it was tested", list only the automated tests in the diff and
leave a TODO for manual testing, which I'll fill in myself.
Save it to pr-body.md. Don't create the PR.
```

An agent will happily write "verified locally that reminders are sent once",
true only because **you** ran it. A reviewer trusts that line, so it must be
yours. Then, after reading `pr-body.md` end to end, open the PR yourself:

```text
$ git push -u origin feat/invoice-reminders
$ gh pr create --title "feat(invoices): overdue invoice reminders" --body-file pr-body.md
```

If your team labels AI-assisted PRs, follow that convention
([Working with Agents on a Team](../07-advanced/06-working-with-agents-on-a-team.md)).

---

## The Agent as First Reviewer

Claude Code has built-in review commands: `/review` (an alias of
`/code-review`) and `/security-review`. They ask the model to review your
changes and report problems. At the time of writing (2026), what they review
and the options they accept vary between versions. Check `/help` or the
[commands docs](https://code.claude.com/docs/en/commands).

Run them before asking a human: a reviewer's time is better spent on design
than on a missing `await` a tool could spot.

---

## A Fresh Session as Reviewer

The session that wrote the code reads the diff as "what I meant to do", like
proofreading your own essay. A **fresh session** sees only the code. Open a
second terminal, run `claude --permission-mode plan` so it cannot edit, and
give it the ticket and the diff, **not** the writing session's explanations:

```text
✅ STRONG
Review the changes on this branch as a strict senior reviewer. You did not
write them. Ticket: <pasted SAAS-412 text>. Read `git diff main...HEAD`
and any files you need. Report:
- bugs and unhandled failure paths
- authorization / tenant-scoping problems
- missing or weak tests
- anything that does not match the ticket
For each: file:line, severity, and why. If a category has nothing, say
"none found" rather than inventing something. Do not edit files.
```

```text
(illustrative session excerpt)
1. HIGH   app/jobs/invoice_reminders.ts:41 — the scan does not exclude
          companies with a cancelled subscription.
2. MEDIUM app/jobs/invoice_reminders.ts:77 — if the invoice is no longer
          open, the job returns but leaves the claim row in 'sending'.
3. LOW    app/jobs/invoice_reminders.ts:80 — logs customer_email (PII).
4. LOW    workers/scheduler.ts — consider retries with exponential backoff.
Tests: no test for a cancelled company.
```

To make this a habit, Part 6 shows how to save the reviewer as a **subagent**
([Subagents](../06-customising-your-agent/05-subagents.md)), and Part 7 covers
writer/reviewer pairs and `@claude` reviews in GitHub
([Parallel Agents](../07-advanced/01-parallel-agents-and-worktrees.md),
[Headless Mode and CI](../07-advanced/02-headless-mode-and-ci.md)).

---

## Triaging Review Findings

AI review findings are claims, just like AI explanations
([Understanding an Unfamiliar Codebase](01-understanding-an-unfamiliar-codebase.md#agent-explanations-can-be-wrong)).
Check each one before acting on it:

| Finding | Check | Verdict |
|---|---|---|
| 1. Cancelled companies | Ask product; read `subscriptions` | Real gap the ticket did not mention |
| 2. Stale `sending` row | Read line 77 | Real: mark the row `skipped` instead |
| 3. PII in logs | Read line 80 | Real: log `invoiceId` only |
| 4. Backoff | `workers/queues.ts:12` already sets it | False positive |

False positives are normal, and "found 4 issues" says nothing about what was
missed. Fix real findings in new commits, test first, then re-run the review.

---

## You Are the Final Reviewer

Neither the agent, `/review`, nor a second session can approve this PR. You
can, because you are the one who has to explain it. Before asking for a merge:

- **The One Rule.** Can you explain every line? For each file, answer the
  roadmap's [five questions](../../doc/career-roadmap.md#the-one-rule).
- **The ticket.** Does it do what was asked, and nothing more?
- **Failure paths.** What happens on a crash, a retry, a duplicate run?
- **Security.** Authorization, tenant scoping, secrets, new dependencies.
- **Deployability.** Is the migration safe while old code is still running?
- **Tests.** Do they check behaviour, and did any test change that should not have?

How to do that review efficiently, and what AI code typically gets wrong, is
all of [Part 5](../05-reviewing-ai-code/).

> **📌 Remember:** "the AI reviewed it" is not a review. It is input to yours.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Accepting a message without reading it | It may describe the plan, not the code | Check every sentence against the diff |
| Letting the agent write "tested manually" | A reviewer trusts a claim nobody made | Write the manual-testing line yourself |
| Committing without `git diff --staged` | Secrets and junk files get committed | Look at the staged file list every time |
| Asking the writing session to review itself | It reads its own intent, not the code | Fresh session, plan mode, ticket + diff |
| Fixing every AI finding blindly | Some are false positives | Verify each; record the verdict |
| Treating AI review as approval | Nobody who can explain it has reviewed it | You review last, with the One Rule |

---

## Questions to Test Yourself

1. The agent's commit message says "adds tests for paid invoices". How do you
   check that in under a minute?
2. Why give a fresh reviewer session the ticket and the diff, but not the
   writing session's explanation?
3. A PR description says "verified locally". Who should have written that
   line, and why?
4. `/review` reports nothing. What can you conclude, and what can you not?
5. A reviewer session suggests adding retry backoff. How do you decide whether
   to act on it?
6. Name four things you check as final reviewer that no AI review settles.

---

## Related

- [Building a Feature — Part 2](02-building-a-feature-part-2.md) — the
  commits this PR is built from.
- [Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md)
  — staging, undoing, and why the agent does not push.
- [The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md) —
  reading a diff efficiently, and keeping your skills sharp.
- [Security of AI-Generated Code](../05-reviewing-ai-code/03-security-of-ai-generated-code.md)
  — the authorization and dependency checks above, in depth.
- [Working with Agents on a Team](../07-advanced/06-working-with-agents-on-a-team.md)
  — team rules for who reviews AI-assisted PRs.
