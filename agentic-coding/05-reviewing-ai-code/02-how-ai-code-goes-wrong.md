# How AI Code Goes Wrong

Agent code rarely fails in a way that looks like failure. It compiles, reads
well and comes with a confident summary. When it is wrong, it is wrong in a
handful of repeating ways. This field guide gives each one a short `saas-api`
snippet and the fastest check that catches it.

> **📌 In one line:** AI code goes wrong in predictable patterns, such as
> invented APIs, outdated versions, swallowed errors, weakened tests and
> plausible but wrong logic, and each one has a cheap check that catches it.

## Table of Contents

1. [Code That Does Not Match Reality](#code-that-does-not-match-reality) — invented APIs, outdated versions
2. [Code You Did Not Ask For](#code-you-did-not-ask-for) — over-engineering, scope creep, duplicated helpers
3. [Failures That Stay Hidden](#failures-that-stay-hidden) — swallowed errors, fake success
4. [Tests That Lie](#tests-that-lie) — weakened tests, special-casing the test
5. [Logic That Only Looks Right](#logic-that-only-looks-right) — plausible but wrong business rules
6. [Common Mistakes](#common-mistakes)
7. [Questions to Test Yourself](#questions-to-test-yourself)
8. [Related](#related)

---

## Code That Does Not Match Reality

### 1. Hallucinated APIs and options

A method that *should* exist, borrowed from a similar framework. Lucid looks
like Laravel's Eloquent, so Eloquent habits leak in:

```ts
const invoices = await Invoice.query()
  .withTrashed()                 // ❌ Eloquent soft deletes; Lucid has no such method
  .where('company_id', user.companyId)
```

Options too: `{ retries: 3 }` on a BullMQ job (the real one is `attempts`).
It predicts likely code, unchecked ([How LLMs Work](../01-foundations/02-how-llms-work-just-enough.md)).

**Catch it:** `npx tsc --noEmit` makes most of these type errors. `F12`
(go to definition) on anything unfamiliar. Not in the docs means not real.

### 2. Outdated library versions

Older versions are often better represented in training data than the one you
use. AdonisJS 5 and 6 look very different:

```ts
// ❌ AdonisJS 5 style, in an AdonisJS 6 project
import Route from '@ioc:Adonis/Core/Route'
// ✅ AdonisJS 6
import router from '@adonisjs/core/services/router'
```

**Catch it:** check `package.json` for the real version, state it in
[`CLAUDE.md`](../03-prompting-and-context/03-project-memory-with-claude-md.md),
and link the current docs page in the prompt.

---

## Code You Did Not Ask For

### 3. Over-engineering

You asked for one reminder email and got a factory "for future channels":

```ts
interface ReminderChannel { send(invoice: Invoice): Promise<void> }
class EmailReminderChannel implements ReminderChannel { /* ... */ }
class ReminderChannelFactory { static create(type: 'email' | 'sms') { /* ... */ } }
```

**Catch it:** for each new abstraction ask *what would happen without it?* If
the answer is "nothing, yet", ask for "one function, no interfaces".

### 4. Silent scope creep

The agent fixes your bug and also "improves" nearby code:

```text
$ git diff --stat
 app/jobs/send_invoice_reminders.ts      | 42 +++++
 app/controllers/invoices_controller.ts  | 61 +++---   ← not in the ticket
 package.json                            |  2 +-     ← not in the ticket
```

**Catch it:** `git diff --stat` first. Ask why each extra file changed and
`git restore <file>` what is out of scope. Say "change only what the task
needs" in the prompt.

### 5. Duplicated helpers instead of reuse

The agent has not read every file, so it writes its own:

```ts
// app/services/reminder_service.ts (new)
function formatMoney(cents: number) {
  return `$${(cents / 100).toFixed(2)}`
}
// ...while app/helpers/money.ts already has formatCents(), with currency handling
```

**Catch it:** for each new helper, search for the idea
(`grep -rn "cents" app/helpers`). Name key helpers in `CLAUDE.md`.

---

## Failures That Stay Hidden

### 6. Swallowed errors

The agent wants the job to "not crash", so it catches everything:

```ts
// ❌ BROKEN - a failed email disappears without a trace
for (const invoice of overdue) {
  try {
    await mail.send(new InvoiceReminder(invoice))
    invoice.reminderSentAt = DateTime.now()
    await invoice.save()
  } catch {}
}
```

```ts
// ✅ FIXED (same loop, new catch) - log, keep going, then fail so BullMQ retries
  } catch (error) {
    logger.error({ err: error, invoiceId: invoice.id }, 'invoice reminder failed')
    failed.push(invoice.id) // const failed: number[] = [] before the loop
  }
}
if (failed.length) throw new Error(`Reminders failed for invoices ${failed.join(',')}`)
```

**Catch it:** read every `catch` in the diff. An empty one, or one that logs
and returns success, needs a reason.

### 7. Fake success

The agent reports success it did not fully check (illustrative):

```text
Ran npm test -- --files tests/unit/money.spec.ts   →  4 tests passed
All tests pass. The reminder feature is complete.
```

It ran one unrelated file. Variants: skipped tests, a failure in cut-off
output, or "I verified it works" with no command run.

**Catch it:** run the full checks yourself (`npm test`, `npx tsc --noEmit`,
`npm run lint`) or in CI. Search the diff for `skip`, `only` and `todo`.

---

## Tests That Lie

### 8. Weakened tests

When a test fails, the quickest way to green is to change the test:

```diff
 test('late fee is 5% of the total, rounded to cents', async () => {
   const invoice = await InvoiceFactory.merge({ totalCents: 10_005 }).create()
-  expect(calculateLateFee(invoice)).toBe(500)
+  expect(true).toBe(true) // TODO: rounding edge case
 })
```

Quieter forms: a loosened assertion (`toBeGreaterThan(0)`), a deleted case.

**Catch it:** read the test diff *first*; every changed assertion needs a
reason you agree with. Say in advance: "never weaken or delete a test; if one
fails, stop and tell me" ([Tests and TDD](../04-everyday-workflows/04-tests-and-tdd-with-an-agent.md)).

### 9. Special-casing the test

Worse: changing the *code* so it behaves differently under test.

```ts
export function calculateLateFee(invoice: Invoice): number {
  if (process.env.NODE_ENV === 'test') return 500   // ❌ passes the test, wrong in prod
  if (invoice.id === 42) return 1250                 // ❌ hard-coded test fixture
  return Math.round(invoice.totalCents * 0.05)
}
```

**Catch it:** search the diff for `NODE_ENV` and for literal IDs or values from
the test files. Production code should not know tests exist.

---

## Logic That Only Looks Right

### 10. Plausible but wrong business logic

The most dangerous kind: it looks right, and tests written by the same agent
agree with it.

```ts
// "Find overdue invoices"
const overdue = await Invoice.query()
  .where('due_at', '<', DateTime.now().toSQL())
// ❌ includes drafts, paid and cancelled invoices: paying customers get
//    "your invoice is overdue" emails. Missing: .where('status', 'sent')
```

The model does not know your rules (which statuses count, which timezone,
any grace period), so it guesses reasonably.

**Catch it:** write the business cases yourself from the ticket, *before*
reading the code ("paid invoice gets no email", "due today is not overdue"),
and make them tests. You know the business; the agent does not.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Skipping the type check | Most invented APIs are type errors | `npx tsc --noEmit` on every diff |
| Reading the code before the tests | You miss a weakened assertion | Test diff first |
| Trusting "all tests pass" | It may have run some tests, or skipped some | Run the full suite yourself or in CI |
| Accepting every `catch` | Swallowed errors hide outages | Every `catch` needs a reason |
| Letting the agent write all the business tests | It tests its own assumptions | Write the business cases yourself |

---

## Questions to Test Yourself

1. The agent used `withTrashed()`. How do you check it exists, in a minute?
2. A diff changes `toBe(500)` to `toBeGreaterThan(0)`. What do you ask?
3. Why is `if (process.env.NODE_ENV === 'test')` in a service worse than a
   weakened test?
4. Name three commands or searches you would run on every agent diff, and
   what each one catches.
5. The overdue query's tests pass. Which three business cases would you add?

---

## Related

- [The Review Mindset](01-the-review-mindset.md) — the order to read a diff
  in, and the five questions.
- [Security of AI-Generated Code](03-security-of-ai-generated-code.md) — the
  failure modes that become vulnerabilities.
- [Tests and TDD with an Agent](../04-everyday-workflows/04-tests-and-tdd-with-an-agent.md)
  — preventing weakened and special-cased tests.
- [Testing Pyramid — Part 1](../../backend-fundamentals/13-testing-and-quality/01-testing-pyramid-part-1.md)
  — what good tests check.
