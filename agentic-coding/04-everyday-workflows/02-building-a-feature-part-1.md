# Building a Feature — Part 1

A three-sentence ticket lands on Monday. It touches a queue, the database and
email, and the agent could implement it in five minutes. That is exactly why
you should not ask it to.

This file and the next follow one `saas-api` feature from ticket to commit.
This part is everything **before** code: your own thinking, exploration, a plan
and a review of it. Most of this feature's bugs are caught here, while fixing
them costs one sentence instead of one rewrite.

> **➡️ Continued in [Part 2](02-building-a-feature-part-2.md).**

> **📌 In one line:** think through the ticket yourself, let the agent read the
> code and propose a plan, then attack the plan until it survives — before a
> single file changes.

## Table of Contents

1. [The Ticket](#the-ticket)
2. [Before the Agent: The New Ticket Checklist](#before-the-agent-the-new-ticket-checklist)
3. [Explore: Let It Read First](#explore-let-it-read-first)
4. [Plan in Plan Mode](#plan-in-plan-mode)
5. [Flaw 1: It Would Email Twice](#flaw-1-it-would-email-twice)
6. [Flaw 2: Whose "Today"?](#flaw-2-whose-today)
7. [The Revised Plan, Saved to a File](#the-revised-plan-saved-to-a-file)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## The Ticket

```text
SAAS-412  Invoice reminders
Customers with overdue invoices should get an email reminder. Send at most
one reminder per invoice every 3 days. Stop when the invoice is paid or voided.
```

It looks complete. But what counts as "overdue", in which time zone, and what
if the email provider times out? Those answers decide whether it works.

---

## Before the Agent: The New Ticket Checklist

Fill in your roadmap's
[New Ticket Checklist](../../doc/career-roadmap.md#workflow-change-new-ticket-checklist)
**by hand, before you open the agent**. If the agent answers first, you review
its answers instead of forming your own, and you miss what it missed.

| Checklist question | Your first answer |
|---|---|
| What is the requirement? | Email open, overdue invoices; max one per invoice per 3 days |
| What data is involved? | `invoices` (status, `due_at`, customer email); a record of reminders sent |
| Which API is needed? | None. No endpoint, it is a scheduled background job |
| What validation is needed? | Skip invoices without a customer email; skip draft, paid, void |
| What happens on failure? | Email provider down → retry, **without** re-sending ones already sent |
| Transaction? Caching? Async? | Async (BullMQ). A unique constraint, not a transaction, stops duplicates |
| Security concerns? | Correct customer per company; no other company's data in the email |
| How will I test it? | Unit test the "is a reminder due?" rule; integration test the job |

Two rows hide a "don't know yet": how reminders are recorded, and how the
existing scheduler works. Those become your exploration questions. The whole
table becomes your yardstick: a plan that misses a row is incomplete.

---

## Explore: Let It Read First

Create a branch (`git switch -c feat/invoice-reminders`, see
[Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md))
and start in plan mode (`claude --permission-mode plan`) so nothing can change.
The ❌ weak first prompt is "add invoice reminders, every 3 days". Instead:

```text
✅ STRONG
I'm about to implement SAAS-412 (overdue invoice reminders, max one per
invoice per 3 days, stop when paid/void). Don't plan or edit yet.
First, read and tell me, with file:line:
1. How scheduled jobs are registered (I think workers/scheduler.ts).
2. How the existing invoice email job avoids double sends.
3. The invoice model: status values and the type of due_at.
4. How jobs are tested here. Show me one existing job test.
```

```text
(illustrative session excerpt)
1. workers/scheduler.ts:14 — registers repeatable jobs with a stable jobId; enqueues only.
2. app/jobs/send_invoice_email.ts:22 — INSERT INTO email_sends ... ON CONFLICT
   DO NOTHING before sending, then marks the row 'sent'.
3. app/models/invoice.ts:9 — status 'draft' | 'open' | 'paid' | 'void'; due_at timestamptz.
4. tests/integration/jobs/send_invoice_email.spec.ts — fake mailer, real test database.
```

Now **open those four files yourself**. Point 2 matters most: the repo already
has a pattern for "send an email exactly once". A good plan reuses it.

---

## Plan in Plan Mode

Ask for a plan that answers your checklist, and ask it to ask *you* questions.

```text
✅ STRONG
Now propose a plan for SAAS-412. Constraints:
- Follow the existing scheduler and email_sends patterns you found.
- Retries must never send a second email for the same reminder.
- Answer every point of my checklist below.
- List open questions for me before the plan, don't assume.
<pasted checklist table>
```

```text
(illustrative session excerpt: the agent's first plan)
1. Migration: add last_reminded_at (timestamp) to invoices.
2. New job app/jobs/send_invoice_reminders.ts:
   - load invoices where status = 'open'
       and due_at < DateTime.local().startOf('day')
       and (last_reminded_at is null or last_reminded_at < now - 3 days)
   - for each invoice: await mailService.sendReminder(invoice)
   - afterwards: update last_reminded_at = now() for all sent invoices
3. Register in workers/scheduler.ts with repeat pattern '0 9 * * *'.
4. Add a test for the job.
Open questions: none.
```

It is short, readable and fits the repo's layout. It also has two serious
bugs, and "Open questions: none" for a ticket this vague is a warning sign.
Read it against your checklist, row by row, asking:

- **What happens on failure?** Walk through a crash at every step.
- **What happens if it runs twice?** Retries, two scheduler pods, a manual run.
- **Which clock and which zone?** Every "now", "today" and "9 AM".
- **What existing pattern did it ignore?** You found one in exploration.
- **How will it be tested?** "Add a test" is not a test plan.

---

## Flaw 1: It Would Email Twice

The plan sends every email and **then** updates `last_reminded_at` for the
whole batch at the end. Walk through a failure:

```text
09:00  job starts, finds 120 overdue invoices
09:01  emails 1–79 sent
09:01  email 80: provider timeout → job throws
       last_reminded_at was never written for 1–79
09:02  BullMQ retries the job → emails 1–79 sent AGAIN
```

During a deploy, two scheduler pods can both enqueue the 09:00 run and read
the same invoices
([the multi-instance problem](../../caching-and-background-jobs/03-background-jobs/06-scheduled-and-recurring-jobs-part-1.md#the-multi-instance-problem)).

The fix is the repo's own pattern,
[record before you act](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-2.md#record-before-you-act),
with a unique constraint as the guard: "send reminder N if not yet sent".

- The scan only **finds** due invoices and enqueues one job per invoice, with
  a stable `jobId` such as `reminder-${invoiceId}-${n}`.
- A new `invoice_reminders` table has a unique `(invoice_id, reminder_number)`.
  The job inserts the row first and only sends if the insert succeeded.
- The job re-checks `status = 'open'`: it may have been paid since the scan.

---

## Flaw 2: Whose "Today"?

`DateTime.local()` means "the server's time zone", and `'0 9 * * *'` with no
zone uses the process's zone. Your laptop, CI and production can all disagree,
and daylight saving time makes it worse
([Time Zones and Daylight Saving](../../caching-and-background-jobs/03-background-jobs/06-scheduled-and-recurring-jobs-part-2.md#time-zones-and-daylight-saving)).
The migration also uses `timestamp` where the schema uses `timestamptz`.
Decide it explicitly:

- "Overdue" means `due_at < now`, comparing instants. No "start of day".
- "Every 3 days" means 72 hours: `reminder_number = floor(hoursOverdue / 72) + 1`.
- The scan runs hourly, in UTC: `{ repeat: { pattern: '0 * * * *', tz: 'UTC' } }`.
- "9 AM in the customer's zone" is a product decision: ask, and if wanted,
  make it a follow-up ticket.

> **⚠️ Warning:** an agent picks a time zone silently. Search every plan and
> diff for `local()`, `new Date()`, `startOf('day')` and cron patterns, and ask
> "in which zone?" for each.

---

## The Revised Plan, Saved to a File

Send the corrections as one clear message, not a stream of small ones:

```text
Revise the plan:
1. Fan out: the hourly scan (UTC) enqueues one job per invoice, jobId
   reminder-<invoiceId>-<n>, where n = floor(hoursOverdue / 72) + 1.
2. New table invoice_reminders, unique (invoice_id, reminder_number),
   timestamptz columns. Record before sending, like send_invoice_email.ts.
3. Re-check status = 'open' inside the per-invoice job.
4. Tests: list the test cases by name, including "retry does not resend".
Then write the final plan to docs/plans/saas-412-invoice-reminders.md.
```

Read the revised plan once more against your checklist, and check the test
list names real edges (71 hours → reminder 1, 72 hours → reminder 2). Then
switch out of plan mode (`Shift+Tab`) and approve the one file write. Keep that
file: Part 2 starts a clean session from it instead of this long conversation.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Pasting the ticket and saying "build it" | The agent fills every gap with guesses you never see | Checklist → explore → plan → review |
| Accepting "Open questions: none" | A vague ticket always has open questions | Ask it to list assumptions it made |
| Reviewing only the happy path | Duplicates and data loss live in failure paths | Walk through a crash at every step |
| Ignoring "now" and "today" in a plan | Server zone, DST and CI zone all differ | Compare instants; schedule in UTC |
| Keeping the plan only in the chat | `/clear` or compaction loses it | Write it to a file in the repo |

---

## Questions to Test Yourself

1. Why fill in the New Ticket Checklist before opening the agent, rather than
   asking the agent to fill it in?
2. Walk through what the first plan does if the email provider fails on
   invoice 80 of 120. How many customers get two emails?
3. Explain why `reminder-${invoiceId}-${n}` as a `jobId` and a unique
   `(invoice_id, reminder_number)` index are both needed.
4. An invoice is paid at 10:00:30 and the scan ran at 10:00:00. What in the
   revised plan stops the reminder?
5. The agent writes `DateTime.local().startOf('day')`. What question do you ask
   and what do you replace it with?

---

## Related

- [Building a Feature — Part 2](02-building-a-feature-part-2.md) — tests,
  implementation, catching the agent's mistake, and the commit.
- [Explore, Plan, Code, Commit](../03-prompting-and-context/04-explore-plan-code-commit.md)
  — the workflow this file applies to a real ticket.
- [Idempotent Jobs — Part 2](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-2.md)
  — record before you act, in full.
- [How AI Code Goes Wrong](../05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)
  — plausible but wrong business logic, catalogued.
