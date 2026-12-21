# Async Code and Promise.all

You ask the agent to "make the archive endpoint faster". It wraps everything
in `Promise.all`: the dashboard counts, the e-mails to every member, and the
updates inside the archive transaction. One change is a real win. One takes
the API down the first time a big company archives a project. One gains
nothing, and in a slightly different form can save nothing while reporting
success. `Promise.all` is not "the fast version of await"; it has conditions.

> **📌 In one line:** use `Promise.all` for a small, fixed set of *independent*
> operations on separate connections; never for dependent steps, never over
> an unbounded array, never as a speed-up inside one transaction, and know
> that a rejection does not stop the others.

## Table of Contents

1. [The Rule, Stated Conditionally](#the-rule-stated-conditionally)
2. [Independent Awaits Run One After Another](#independent-awaits-run-one-after-another)
3. [Unbounded Fan-Out](#unbounded-fan-out)
4. [Promise.all Inside a Transaction](#promiseall-inside-a-transaction)
5. [Fail-Fast and allSettled](#fail-fast-and-allsettled)
6. [Floating Promises and await in Loops](#floating-promises-and-await-in-loops)
7. [Timeouts and Fire-and-Forget](#timeouts-and-fire-and-forget)
8. [The Checklist](#the-checklist)
9. [The Prompt](#the-prompt)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## The Rule, Stated Conditionally

| Situation | `Promise.all`? | Instead |
|---|---|---|
| 2–5 independent reads on the pool (no transaction) | Yes | — |
| Step B needs step A's result | No | Sequential `await` |
| `.map()` over users, rows, files (size set by data) | No | A queue, or bounded concurrency |
| Several queries on one `trx` or one client | No speed-up | Sequential `await` on `trx` |
| Some may fail and the rest should still finish | Not alone | `allSettled`, then read the results |
| Work the user need not wait for (e-mail, webhooks) | No | A BullMQ job |

Basics: [Promises and async/await](../../typescript-fundamentals/async-await-promise/async-await-promise.md).

---

## Independent Awaits Run One After Another

```ts
// ❌ MISSED — four independent reads; latency is the SUM of all four
const projects = await countProjects(companyId)
const openTasks = await countOpenTasks(companyId)
const overdue = await sumOverdueInvoices(companyId)
const unread = await countUnread(user.id)
```

```ts
// ✅ CAUGHT — item 1: no call uses another's result and none shares a transaction,
// so latency becomes roughly the slowest one. Cost: up to 4 pool connections per request.
const [projects, openTasks, overdue, unread] = await Promise.all([
  countProjects(companyId), countOpenTasks(companyId),
  sumOverdueInvoices(companyId), countUnread(user.id),
])
```

The reviewer states the conditions with the suggestion: really independent,
each on the pool (not a shared `trx`), a fixed count, and a pool that can
afford four connections per request at peak. If `unread` is optional for the
page, `allSettled` lets the dashboard render without it.

---

## Unbounded Fan-Out

```ts
// ❌ MISSED — "remind every member"; a big company has 10,000 users
const users = await User.query().where('companyId', companyId)
await Promise.all(users.map((u) => sendReminderEmail(u, invoice)))
return response.ok({ sent: users.length })
```

With 10,000 promises started at once: the mail provider rate-limits and
hundreds of calls fail; if `sendReminderEmail` touches the database, 10,000
callers queue for a pool of about ten connections and *other* requests time
out in the same queue ([Recognising an Exhausted Pool](../../databases/operations/01-connection-pooling-part-3.md#recognising-an-exhausted-pool));
the first rejection returns a `500` while the rest keep sending, so the
client's retry e-mails members twice; and the request lives as long as the
slowest send.

```ts
// ✅ CAUGHT — items 3 and 12: user-sized fan-out inside a request. Move it to jobs:
await notificationQueue.addBulk(users.map((u) => ({
  name: 'invoice-reminder',
  data: { userId: u.id, invoiceId: invoice.id },
  opts: { jobId: `reminder-${invoice.id}-${u.id}` },  // same id is not queued twice while kept
})))
// worker: new Worker('notifications', processor, { connection, concurrency: 10 })
```

If the work must stay in-process (a script, a small admin action), bound it:
chunks of N with `allSettled`, or a small limiter that keeps N calls in
flight. Choose N from the pool size and the provider's rate limit.

---

## Promise.all Inside a Transaction

```ts
// ❌ MISSED — "run the archive updates in parallel"
await db.transaction(async (trx) => {
  await Promise.all([
    Project.query({ client: trx }).where('id', projectId).update({ archivedAt: now }),
    Task.query({ client: trx }).where({ projectId, status: 'open' }).update({ status: 'cancelled' }),
    ActivityLog.create({ projectId, action: 'archived' }, { client: trx }),
  ])
})
```

```text
✅ CAUGHT — item 4: FOUND archive_service.ts:3-7
- No speed-up. A transaction lives on ONE connection. A node-postgres client sends one
  query, waits for the result, then sends the next from its queue. (Recent pg versions
  have an opt-in pipeline mode that saves round trips; the server still executes one
  statement at a time per connection.) The three updates run one after another anyway.
- Failure: after one statement fails, PostgreSQL rejects every later statement in the
  transaction ("current transaction is aborted") until ROLLBACK. Promise.all rejects
  with the first error, the callback throws, Lucid/Knex roll back: correct, but no
  better than sequential awaits, and the step order is now hidden.
- Worse variant: allSettled, or a .catch() per item, swallows the error; the callback
  returns normally and COMMIT goes to an aborted transaction, which PostgreSQL rolls
  back. Nothing is saved, and the code may never see an error.
Test: make the task update fail (e.g. a CHECK constraint) → request fails, project not archived.
```

One more trap: an item that forgot `{ client: trx }` runs on a *second* pool
connection. If it needs a row the transaction has locked, it waits for a commit
that is waiting for it, until a timeout fires. See
[Transactions, Locks and Deadlocks](05-transactions-locks-and-deadlocks.md) and
[The Query That Escaped](../../backend-fundamentals/10-database-integration/03-transactions-part-1.md#broken-vs-fixed-the-query-that-escaped).

---

## Fail-Fast and allSettled

`Promise.all` rejects as soon as one promise rejects. It cannot cancel the
others: they keep running, and their later rejections are absorbed, not
reported. Verified on Node 24:

```text
a rejects at 50 ms, b resolves at 100 ms, c rejects at 150 ms
settled a
all rejected with a after 54 ms
settled b            ← still ran: its side effects happened
settled c            ← still ran: its error is reported nowhere
```

So "it threw, so nothing happened" is false for side effects. Where partial
success is fine, `Promise.allSettled` waits for all and returns each outcome;
review that the code **reads** the `rejected` entries (log, retry, report).

---

## Floating Promises and await in Loops

A **floating promise** is one nobody awaits or catches:

```ts
invoice.save()                                     // ❌ response sent before the write; errors vanish
users.forEach(async (u) => { await notify(u) })    // ❌ forEach ignores the returned promises
```

When a floating promise rejects, the rejection is unhandled, and since Node 15
the default is to **crash the process** (verified: Node 24 exits with code 1).
`@typescript-eslint/no-floating-promises` and `no-misused-promises` catch most
of these before review ([The Event Loop](../../typescript-fundamentals/event-loop/event-loop.md)).

`await` inside a loop is a flag **only when the items are independent and the
work is slow**. It is correct when each step needs the previous one, when
order matters (applying ledger entries), or when sequential is the deliberate
throttle. Ask which case it is; do not "fix" it blindly.

---

## Timeouts and Fire-and-Forget

**Every external call needs a deadline.** `fetch` has none by default: pass
`signal: AbortSignal.timeout(3000)` or the SDK's timeout option. A
`Promise.race` with a timer stops the *waiting*, not the work
([Timeouts Are Error Handling](../../backend-fundamentals/07-error-handling/02-centralized-error-handling-part-2.md#timeouts-are-error-handling),
[Cancellation with AbortController](../../typescript-fundamentals/async-await-promise/advanced.md#cancellation-with-abortcontroller)).

**Fire-and-forget** (`void sendWelcomeEmail(user)` before returning) is lost
on a crash or deploy, never retried, and invisible when it fails. Must-happen
work belongs in a job with retries
([Why setTimeout Is Not Background Processing](../../caching-and-background-jobs/03-background-jobs/01-why-background-jobs.md#why-settimeout-is-not-background-processing));
best-effort work (a metric) may stay, with a `.catch` that logs.

---

## The Checklist

1. **Independent awaits in sequence** — `Promise.all` candidate if few and on the pool.
2. **Dependent steps** — nothing parallelised that needs a prior result.
3. **Fan-out over data-sized arrays** — queue or bounded concurrency, never unbounded.
4. **`Promise.all` on one `trx`/client** — no speed-up; abort semantics; escaped queries.
5. **Fail-fast side effects** — what the others already did when one rejected.
6. **`allSettled` results** — rejected entries are read and handled.
7. **Floating promises** — every promise awaited, returned or explicitly caught.
8. **Async callbacks in `forEach`/`map`** — results awaited, or the loop rewritten.
9. **`await` in loops** — flagged only when items are independent and slow.
10. **Unhandled rejections** — no path where a rejection reaches nothing.
11. **Timeouts** — every external call has a deadline and an abort signal.
12. **Fire-and-forget** — must-happen work in a job; best-effort work caught.

---

## The Prompt

### Prompt R-ASYNC

```text
ROLE: You are a senior backend reviewer reviewing async code in a Node/TypeScript change.
GOAL: Every async decision fits its conditions: no lost work, no pool or rate-limit blowups.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (DB pool config, queue setup, callers)
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md)

SCOPE: Review ONLY async behaviour. Ignore SQL shape, caching and style. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Sequential awaits that are independent (say why: no shared result, no shared trx).
2. Parallelised steps that are actually dependent.
3. Promise.all / map over arrays sized by data or users. What is the max size?
4. Promise.all (or concurrent queries) on one transaction or one client.
5. When a Promise.all rejects: which side effects from the others still happen?
6. allSettled: are rejected results read and handled?
7. Floating promises: missing await, un-returned promise, .then without .catch.
8. Async callbacks passed to forEach/map/filter without awaiting the results.
9. await inside loops: independent and slow (flag) or ordered/dependent (fine)?
10. Paths where a rejection is unhandled.
11. External calls (HTTP, SDK, mail) without a timeout or abort signal.
12. Fire-and-forget work that must happen and should be a queued job.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- Never recommend Promise.all without stating the conditions that make it safe here.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | item | verdict | file:line | evidence. Then the top 3 risks ranked by
severity, and for each FOUND a test that would prove it (e.g. 10k users, a failing call).
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "Always use `Promise.all` for speed" | Dependent, unbounded and same-`trx` cases break or gain nothing | Check the conditions first |
| `Promise.all(users.map(...))` in a request | Pool and rate limits collapse at real sizes | Queue jobs, or bound concurrency |
| Parallel queries on a `trx` | One connection runs one statement at a time | Sequential `await` |
| Assuming a rejection stopped the rest | They keep running; side effects happen | Design for partial completion |
| `allSettled` and ignoring `rejected` | Failures disappear silently | Log, retry or report each one |

---

## Questions to Test Yourself

1. Four reads share one `trx`. Will `Promise.all` make them faster? Explain the mechanism.
2. `Promise.all` over 10,000 sends rejects on item 17. What happens to items 18–10,000?
3. Why can `allSettled` inside a transaction be worse than `Promise.all` there?
4. When is `await` inside a `for` loop the correct choice?
5. Why does `Promise.race` with a timer not stop a slow `fetch`?
6. What happens in Node 24 when a floating promise rejects, and which lint rule catches it?

---

## Related

- [Promises and async/await — Advanced](../../typescript-fundamentals/async-await-promise/advanced.md) — combinators, AbortController, backpressure.
- [Transactions Pin a Connection](../../databases/operations/01-connection-pooling-part-4.md#transactions-pin-a-connection) — why a transaction is a pool reservation.
- [Errors Inside Database Transactions](../../backend-fundamentals/07-error-handling/02-centralized-error-handling-part-2.md#errors-inside-database-transactions) — aborted transactions and caught errors.
- [Idempotent Jobs — Part 1](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-1.md) — making queued reminders safe to retry.
- [Concurrency and Failure Testing](../03-sqa-test-review/04-concurrency-and-failure-testing.md) — turning these findings into tests.
