# Transactions, Locks and Deadlocks

The agent adds `POST /invoices/:id/transfer-credit` to `saas-api`: move credit
between two invoices, then email a receipt. It is in `db.transaction`, tests
pass, and a general review prompt says "transaction used correctly". Two weeks
later the logs show `deadlock detected` twice a day, and one customer got a
receipt for a transfer that rolled back. These bugs live in the *interleaving*
of two requests, which one read of the code never shows.

Run this pass when the [master triage](01-the-master-review-prompt.md) sees
`db.transaction`, `forUpdate`, a counter or balance changing, an upsert or a
lock. It **can** find the patterns that make deadlocks and lost updates likely;
it **cannot** prove there are none, because a path not in the diff may lock the
same rows in another order. So it also checks the **handling**. Mechanics:
[Locks — Part 1](../../databases/transactions-and-concurrency/04-locks-part-1.md),
[Deadlocks — Part 1](../../databases/transactions-and-concurrency/05-deadlocks-part-1.md).

> **📌 In one line:** review cannot prove a change will never deadlock; the goal
> is that deadlocks are **rare and handled**: consistent lock order, short
> transactions, nothing external inside them, and a retry of the whole
> transaction on `40P01` and `40001`.

## Table of Contents

1. [Races Outside the Transaction](#races-outside-the-transaction)
2. [Lock Order: The Transfer Case](#lock-order-the-transfer-case)
3. [Side Effects Inside a Transaction](#side-effects-inside-a-transaction)
4. [Isolation, Retries, Upserts and Other Locks](#isolation-retries-upserts-and-other-locks)
5. [The Checklist](#the-checklist)
6. [Prompt R-TX](#prompt-r-tx)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## Races Outside the Transaction

The most common AI concurrency bug has no lock at all: **check, then act**.

```ts
// ❌ two requests both read seatsUsed = 9 of 10, both add a member: 11 of 10
const company = await Company.findOrFail(companyId)
if (company.seatsUsed >= company.seatLimit) throw new SeatLimitError()
company.seatsUsed += 1
await company.save()
```

Wrapping it in `db.transaction` alone does **not** fix it: under PostgreSQL's
default `READ COMMITTED` both transactions still read 9. The fixes, cheapest first:

| Fix | When it fits |
|---|---|
| One guarded `UPDATE … SET seats_used = seats_used + 1 WHERE id = ? AND seats_used < seat_limit`, then check the affected row count | A counter or balance with a simple rule |
| A unique constraint (catch `23505`) | "Only one of these may exist" |
| `SELECT … FOR UPDATE` in a transaction, then the check | A rule over several reads of one row |
| A `version` column checked in the `UPDATE` | Rare conflicts, e.g. two people editing a project |

Trade-offs: [Optimistic vs Pessimistic — Part 1](../../databases/transactions-and-concurrency/06-optimistic-vs-pessimistic-locking-part-1.md)
and [atomic in-place updates](../../databases/transactions-and-concurrency/06-optimistic-vs-pessimistic-locking-part-3.md#the-middle-ground-atomic-in-place-updates).

A second escape: a query in the callback without the handle (`Invoice.query()`,
not `Invoice.query({ client: trx })`) runs on another connection, outside the
transaction. If it touches a row the transaction locked, it waits on your own
lock; PostgreSQL cannot see a cycle that runs through your code, so it just hangs
([The Query That Escaped](../../backend-fundamentals/10-database-integration/03-transactions-part-1.md#broken-vs-fixed-the-query-that-escaped)).

---

## Lock Order: The Transfer Case

**❌ MISSED** by the general prompt:

```ts
await db.transaction(async (trx) => {
  const from = await Invoice.query({ client: trx })
    .where('id', fromId).where('company_id', companyId).forUpdate().firstOrFail()
  const to = await Invoice.query({ client: trx })
    .where('id', toId).where('company_id', companyId).forUpdate().firstOrFail()
  if (from.creditCents < cents) throw new InsufficientCreditError()
  from.creditCents -= cents; to.creditCents += cents
  await from.save(); await to.save()
})
```

It looks careful, but the lock order is whatever the caller sent. Transfers
4021 → 4022 and 4022 → 4021 at once each lock their first row and wait for the
other's. PostgreSQL aborts one with `40P01`; with no retry, the user gets a 500.

**✅ CAUGHT** by item 3, "multi-row locks in one order":

```ts
const rows = await Invoice.query({ client: trx })
  .whereIn('id', [fromId, toId]).where('company_id', companyId)
  .orderBy('id').forUpdate()          // every caller locks in ascending id order
// then pick from/to out of rows (404 if either is missing) and run the same logic
```

It cannot stop *another* path locking invoices in another order; the retry
(item 7) covers that. Bulk updates need sorted ids too ([Cause 2](../../databases/transactions-and-concurrency/05-deadlocks-part-2.md#cause-2-batch-updates-in-arbitrary-order)).

---

## Side Effects Inside a Transaction

**❌ MISSED:**

```ts
await db.transaction(async (trx) => {
  await invoice.useTransaction(trx).merge({ status: 'paid' }).save()
  await Payment.create({ invoiceId: invoice.id, amountCents }, { client: trx })
  await mail.send(new ReceiptEmail(invoice))                     // HTTP call
  await notificationsQueue.add('invoice-paid', { invoiceId: invoice.id })
})
```

**✅ CAUGHT** by item 4, which finds three bugs:

1. **Locks held while waiting.** The row and a pooled connection stay held as
   long as the mail provider takes; a slow provider becomes DB contention.
2. **No rollback for the outside world.** If the commit fails, the customer has
   a receipt for a payment that does not exist (five, under a retry loop).
3. **The job can run before the commit.** `queue.add` writes to Redis at once;
   a worker can read the invoice while it is still `sent`.

The fix: commit, then send and enqueue. If losing the email when the process
dies between commit and send is not acceptable, insert an **outbox** row in the
same transaction and let a worker deliver it ([The Outbox Pattern](../../backend-fundamentals/10-database-integration/03-transactions-part-2.md#advanced-the-outbox-pattern),
[No External Side Effects](../../databases/transactions-and-concurrency/01-transactions-and-acid-part-3.md#never-put-external-side-effects-inside-a-transaction)).
Cache deletes follow the same rule ([Caching](06-caching.md)).

---

## Isolation, Retries, Upserts and Other Locks

- **Isolation.** A transaction does not mean "no one else can change this".
  `REPEATABLE READ`/`SERIALIZABLE` turn silent anomalies into `40001`s to retry
  ([Isolation Levels — Part 4](../../databases/transactions-and-concurrency/02-isolation-levels-and-anomalies-part-4.md#serializable-in-practice-it-aborts-it-does-not-block)).
- **Retries.** Only on `40P01` and `40001`, bounded, with jitter, wrapping the
  **whole** `db.transaction` call; a retried statement in an aborted transaction
  just fails again. The body must be safe to repeat: no emails, no un-keyed
  inserts ([Retrying Correctly](../../databases/transactions-and-concurrency/05-deadlocks-part-3.md#retrying-correctly)).
- **Upserts.** `firstOrCreate`/`updateOrCreate` read, then write: two requests
  both miss and both insert. Use a unique constraint plus
  [`INSERT … ON CONFLICT`](../../databases/transactions-and-concurrency/06-optimistic-vs-pessimistic-locking-part-3.md#insert--on-conflict-for-idempotent-upserts)
  (batch upserts still need sorted input).
- **Advisory locks.** Prefer `pg_advisory_xact_lock`, released at commit. A
  session lock taken through a pool can be unlocked on another connection, or
  leak on an exception ([Advisory Locks](../../databases/transactions-and-concurrency/04-locks-part-3.md#advisory-locks)).
- **Redis locks.** A TTL shorter than the work means two holders; release without
  a token check frees someone else's lock; no TTL holds forever after a crash.
  Never a substitute for a constraint
  ([work outlives the lock](../../caching-and-background-jobs/02-redis-in-practice/04-distributed-locks-part-1.md#when-the-work-outlives-the-lock),
  [fencing tokens](../../caching-and-background-jobs/02-redis-in-practice/04-distributed-locks-part-2.md#fencing-tokens-what-actually-fixes-it)).

> **⚠️ Warning:** `Promise.all` over queries on one `trx` runs them one at a time,
> and one failure aborts them all: the [async pass](03-async-and-promise-all.md)'s job.

---

## The Checklist

1. **Check-then-act is atomic** (guarded `UPDATE`, constraint, `FOR UPDATE`, version). *Otherwise two requests both pass the check.*
2. **Every query in the callback uses the transaction handle.** *An escaped query runs outside it and can wait on its own lock.*
3. **Multi-row locks are taken in one order** (ascending id, sorted batches). *Caller-dependent order is the classic deadlock.*
4. **No network calls inside; jobs enqueued after commit or via an outbox.** *Locks are held while waiting, nothing rolls back, a worker reads old data.*
5. **The transaction is short**: no unbounded loops, file work or slow computation. *Lock and pool time grow with it.*
6. **The isolation level is deliberate**, and a raised level has a retry. *A transaction alone does not stop lost updates.*
7. **`40P01`/`40001` retry the whole transaction**, bounded, with jitter, and the body is safe to repeat. *Deadlocks will happen; this makes them harmless.*
8. **Upserts use a unique constraint and `ON CONFLICT`**, not find-then-create. *Find-then-create races into duplicates.*
9. **`FOR UPDATE` only where a decision depends on the row; waits bounded** by `lock_timeout`. *Over-locking serialises work; an unbounded wait is a hang.*
10. **Advisory and Redis locks**: transaction-scoped, or TTL longer than the work, token on release, constraint behind. *Lock bugs fail silently.*

---

## Prompt R-TX

```text
ROLE: You are a senior backend reviewer reviewing transaction and locking code.
GOAL: Find every way two concurrent requests or jobs can corrupt data, deadlock, or hang.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (other code that writes the same tables)
- Schema / data model: {{schema}}          (unique constraints, indexes, version columns)
- Project conventions: {{conventions}}      (e.g. CLAUDE.md; our retry helper, outbox)

SCOPE: Review ONLY transactions, locks and concurrency. Ignore style, performance, caching.
Do not edit any files.

CHECKLIST — answer EVERY item:
1. Check-then-act on shared state that is not atomic.
2. Queries inside a transaction callback that do not use the transaction handle.
3. Multiple rows locked or updated in a caller-dependent or unsorted order.
4. Network calls (HTTP, email, Redis, storage) or job enqueues inside a transaction.
5. Long transactions: loops over unbounded rows, file work, slow computation.
6. Isolation level assumptions; a raised level without a retry.
7. Missing or wrong retry on 40P01/40001 (whole transaction, bounded, jitter, safe body).
8. Find-then-create or find-then-update where a unique constraint + ON CONFLICT is needed.
9. FOR UPDATE missing where a decision depends on a row, or used where not needed;
   lock waits with no lock_timeout on user-facing paths.
10. Advisory or Redis locks: session scope, TTL vs work time, release without token.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- For each FOUND, name the two concurrent actors and the interleaving, step by step.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | verdict | file:line | evidence | interleaving. Then the top 3 risks ranked
by severity, and for each FOUND a test that would prove it (two concurrent calls).
```

> **💡 Tip:** in a chat tool, paste the diff **and** other code writing the same tables; item 3 needs it.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "It's in a transaction, so it's safe" | `READ COMMITTED` still allows lost updates | Guarded update, lock or version column |
| Expecting review to rule out deadlocks | Another path may lock in another order | Consistent order **and** a retry |
| Retrying the failed statement | The transaction is already aborted | Retry the whole `db.transaction` call |
| Email or enqueue inside the transaction | Holds locks; no rollback; job runs early | Commit first, or an outbox row |
| Acting on a FOUND with no interleaving | It may be a false positive | A concurrent test first ([Verifying Findings](../04-workflow-and-prompt-library/02-verifying-findings.md)) |

---

## Questions to Test Yourself

1. Why does `db.transaction` around a seat-limit check not stop overselling? Two fixes?
2. Walk through the transfer deadlock. What does the fix remove, and what does
   it still not protect against?
3. Name three separate problems with `mail.send` inside a transaction.
4. What must be true of a transaction body before you wrap it in a retry?
5. Why can a query that forgot `{ client: trx }` hang with no deadlock reported?

---

## Related

- [Deadlocks — Part 3](../../databases/transactions-and-concurrency/05-deadlocks-part-3.md) and [Part 4](../../databases/transactions-and-concurrency/05-deadlocks-part-4.md#diagnosing-after-the-fact-a-runbook) — the retry loop, making it safe, the runbook.
- [Transactions — Part 2](../../backend-fundamentals/10-database-integration/03-transactions-part-2.md) — retries, isolation from code, the outbox.
- [Idempotent Jobs — Part 1](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-1.md) — making work safe to run twice.
- [Concurrency and Failure Testing](../03-sqa-test-review/04-concurrency-and-failure-testing.md) — turning a FOUND into a concurrent test.
- [Database Queries and SELECT](04-database-queries-and-select.md) and [Caching](06-caching.md) — the neighbouring passes.
