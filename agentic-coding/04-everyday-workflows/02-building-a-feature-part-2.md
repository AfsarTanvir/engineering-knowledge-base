# Building a Feature — Part 2

You have a reviewed plan for SAAS-412. "Implement the plan" would now produce
one large, working-looking diff across eight files. You would skim it, the
tests would pass, and the bug in it would reach production. This part does the
same work in small steps: each ends with something you ran and something you read.

> **⬅️ This continues [Part 1](02-building-a-feature-part-1.md).**

> **📌 In one line:** small steps, tests before code, run everything yourself,
> read every line — and expect at least one mistake the tests did not catch.

## Table of Contents

1. [Start Clean From the Plan File](#start-clean-from-the-plan-file)
2. [Step 1: The Migration](#step-1-the-migration)
3. [Step 2: Tests First](#step-2-tests-first)
4. [Step 3: Implement One Piece at a Time](#step-3-implement-one-piece-at-a-time)
5. [Catching the Agent's Mistake](#catching-the-agents-mistake)
6. [Run It, Review It, Commit It](#run-it-review-it-commit-it)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## Start Clean From the Plan File

Rejected planning ideas, like `last_reminded_at`, can creep back into code.
Start fresh with `/clear`
([Managing the Context Window](../03-prompting-and-context/02-managing-the-context-window.md)):

```text
✅ STRONG
Read @docs/plans/saas-412-invoice-reminders.md. We will implement it in steps
and stop after each one for my review. Step 1 only: the migration for
invoice_reminders. Follow the style of the existing migrations. Don't run it.
```

"Stop after each one" matters: otherwise it continues into step 2 while you
are still reading step 1.

---

## Step 1: The Migration

```ts
// database/migrations/1731_create_invoice_reminders_table.ts (agent's diff)
export default class extends BaseSchema {
  async up() {
    this.schema.createTable('invoice_reminders', (table) => {
      table.increments('id')
      table.integer('invoice_id').notNullable().references('invoices.id').onDelete('CASCADE')
      table.integer('reminder_number').notNullable()
      table.string('status').notNullable()          // 'sending' | 'sent'
      table.timestamp('sent_at', { useTz: true }).nullable()
      table.timestamp('created_at', { useTz: true }).notNullable()
      table.unique(['invoice_id', 'reminder_number'])
    })
  }
  async down() {
    this.schema.dropTable('invoice_reminders')
  }
}
```

What **you** check: the unique index exists (it is the whole idempotency
guarantee), every timestamp has `useTz: true`, and `down()` reverses `up()`.
Then run `node ace migration:run` yourself, against your local database only.

> **⚠️ Warning:** `/rewind` restores files, not your database: checkpoints do
> not track shell side effects such as migrations. Undo this step with
> `node ace migration:rollback`. See
> [Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md).

---

## Step 2: Tests First

Now the plan's tests, and only the tests. They are the **definition of done**
the agent works towards, so you review them before any implementation exists
(the loop from [Tests and TDD with an Agent](04-tests-and-tdd-with-an-agent.md)).

```text
Step 2: write the plan's tests, nothing else, in the style of
tests/integration/jobs/send_invoice_email.spec.ts. Run them; show me they fail.
```

```ts
test.group('reminderNumberFor', () => {
  const due = DateTime.fromISO('2026-11-01T00:00:00Z')
  test('no reminder before the due instant', ({ assert }) => {
    assert.isNull(reminderNumberFor(due, due))
  })
  test('reminder 1 as soon as overdue, reminder 2 at 72 hours', ({ assert }) => {
    assert.equal(reminderNumberFor(due, due.plus({ hours: 1 })), 1)
    assert.equal(reminderNumberFor(due, due.plus({ hours: 71 })), 1)
    assert.equal(reminderNumberFor(due, due.plus({ hours: 72 })), 2)
  })
})

test('a second run for the same reminder sends nothing', async ({ assert }) => {
  const invoice = await InvoiceFactory.merge({ status: 'open' }).create()
  await sendInvoiceReminder({ invoiceId: invoice.id, n: 1 })
  await sendInvoiceReminder({ invoiceId: invoice.id, n: 1 })
  assert.lengthOf(fakeMailer.sent, 1)
})
```

Read the tests as a specification. Are the 71/72-hour edges there? Do dates
carry a zone (`Z`)? Does any test only check that a mock was called? Then
commit the tests on their own, so any later change to them shows in `git diff`.

---

## Step 3: Implement One Piece at a Time

```text
Step 3a: implement reminderNumberFor only, in app/jobs/invoice_reminders.ts.
Run its tests. Do not modify the tests.
```

Then `3b` the per-invoice `sendInvoiceReminder` job, then `3c` the hourly scan
in `workers/scheduler.ts`: each a small diff and a test run. Passing tests prove
the code does what the tests check, not that it is correct.

> **💡 Tip:** after each step, ask "what did you change that I didn't ask
> for?". Unrelated tidy-ups in a feature commit are hard to review and revert.

---

## Catching the Agent's Mistake

All tests are green. Reading the diff of step 3b, you find this:

```ts
// ❌ BROKEN: agent's sendInvoiceReminder
try {
  const claim = await claimReminder(invoiceId, n)   // INSERT ... ON CONFLICT
  if (!claim) return
  const invoice = await Invoice.findOrFail(invoiceId)
  if (invoice.status !== 'open') return
  await mailService.sendReminder(invoice, n)
  await markSent(claim.id)
} catch (error) {
  logger.warn({ err: error, invoiceId }, 'reminder failed')
}
```

That `catch` swallows every error. If the email provider is down, the job
**reports success**, BullMQ never retries, and the claim row stays `sending`,
so later runs skip it: the reminder is lost without a trace. No test covered a
provider failure. This is the "swallowed errors" pattern in
[How AI Code Goes Wrong](../05-reviewing-ai-code/02-how-ai-code-goes-wrong.md).
Fix it in the right order: **test first**, then code.

```text
Add a test: when the mailer throws, sendInvoiceReminder throws, and a later
retry sends the reminder once. Run it and show me it fails. Then fix the job:
on a send error, delete the claim row and rethrow. Do not modify other tests.
```

```ts
// ✅ FIXED: release the claim, let BullMQ retry
try {
  await mailService.sendReminder(invoice, n)
} catch (error) {
  await releaseClaim(claim.id)
  throw error
}
await markSent(claim.id)
```

Releasing the claim means a timeout after the email *did* go out could cause
a duplicate. For a payment reminder, a rare duplicate is acceptable and a lost
reminder is not
([When a Small Duplicate Risk Is Acceptable](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-2.md#when-a-small-duplicate-risk-is-acceptable)).
**You** make that trade-off and write it in the PR, not the agent, silently.

The same review finds a smaller problem: `package.json` gained `date-fns`,
although the project already uses Luxon. Every new dependency needs a reason
([Security of AI-Generated Code](../05-reviewing-ai-code/03-security-of-ai-generated-code.md)).

---

## Run It, Review It, Commit It

Tests use a fake mailer. See the real behaviour once, locally: start the
worker (`npm run dev:worker`), create one overdue invoice, trigger the scan twice.

```text
$ npm run jobs:trigger invoice-reminder-scan  # saas-api's own helper script
$ npm run jobs:trigger invoice-reminder-scan
$ psql saas_api_dev -c "select invoice_id, reminder_number, status from invoice_reminders"
 invoice_id | reminder_number | status
------------+-----------------+--------
        812 |               1 | sent
```

One row and one email in the local mail catcher, after two scans: proved by
something you watched, not something you were told.

Then read everything together: `git diff --stat main` to spot unexpected files,
then the full diff in VS Code. Ask the roadmap's five questions about each
file (method in [Part 5](../05-reviewing-ai-code/01-the-review-mindset.md)).
Then commit in small pieces. The agent drafts each message; you read
`git diff --staged` and the message first, and you push yourself (PRs are in
[Commits, PRs and Code Review](06-commits-prs-and-code-review.md)):

```text
feat(invoices): add invoice_reminders table
test(invoices): specify reminder schedule and idempotency
feat(invoices): send overdue invoice reminders hourly (UTC)
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "Implement the plan" in one prompt | One huge diff nobody reads properly | One step, one review, one test run |
| Trusting green tests as "done" | Tests only cover what someone thought of | Read the diff; look for untested failure paths |
| Expecting `/rewind` to undo a migration | Checkpoints do not track shell side effects | Roll back with the migration tool |
| Letting the agent decide trade-offs silently | Duplicate-vs-lost is a business decision | Decide it yourself and record it in the PR |

---

## Questions to Test Yourself

1. Why commit the tests before the implementation exists?
2. The `catch` block logged a warning. Why is that worse than no `try` at all?
3. After the fix, what happens if the provider times out *after* delivering
   the email? Is that acceptable here? Would it be for a card charge?
4. You `/rewind` to before step 1. Which parts of your environment are now out
   of sync, and how do you fix them?
5. What exactly does running the scan twice locally prove that the unit tests
   cannot?

---

## Related

- [Building a Feature — Part 1](02-building-a-feature-part-1.md) — the ticket,
  checklist, exploration and plan review.
- [Tests and TDD with an Agent](04-tests-and-tdd-with-an-agent.md) — tests as
  the agent's feedback loop, and how agents cheat them.
- [How AI Code Goes Wrong](../05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)
  — swallowed errors and surprise dependencies, catalogued.
