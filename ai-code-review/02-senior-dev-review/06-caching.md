# Caching

The ticket says "the dashboard is slow". The agent adds Redis caching to
`GET /dashboard/summary` and a nightly job that closes stale tasks. Response
time drops from 900 ms to 20 ms, and a general review prompt calls it "a clean
cache-aside implementation". In production, a `member` opens the dashboard and
sees the company's revenue figure, which only admins should see. And for five
minutes after the nightly job, every project still shows yesterday's open tasks.

Speed is the easy part of a cache. This pass reviews **correctness first**: who
a key belongs to, every write that must clear it, and what happens when Redis is
slow or gone. The theory is in
[Caching in Practice](../../caching-and-background-jobs/01-caching-in-practice/);
this file is the review checklist on top of it.

> **📌 In one line:** review a cache for correctness before speed: the key
> names the tenant, user and everything else the answer varies by; every write
> path invalidates after commit; every key has a TTL; hot keys cannot stampede;
> and a Redis outage makes the app slower, not broken.

## Table of Contents

1. [Keys: Scope Is Security](#keys-scope-is-security)
2. [Invalidation: Every Write Path](#invalidation-every-write-path)
3. [Expiry, Stampedes and What Gets Stored](#expiry-stampedes-and-what-gets-stored)
4. [When Redis Is Slow or Down](#when-redis-is-slow-or-down)
5. [The Checklist](#the-checklist)
6. [Prompt R-CACHE](#prompt-r-cache)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## Keys: Scope Is Security

**❌ MISSED** by the general prompt:

```ts
async summary(user: User) {
  const key = `app:v1:company:${user.companyId}:dashboard`      // tenant is there...
  return remember({ key, ttlSeconds: 300 }, async () => ({
    openTasks: await this.countOpenTasks(user.companyId),
    myTasks: await this.countAssignedTo(user.id),                // ...but this is per user
    revenue: user.role === 'admin' ? await this.revenue(user.companyId) : null,
  }))
}
```

It *looks* right: the tenant is in the key. But the answer also varies by
**user** and **role**. The first caller fills the cache for the whole company:
everyone sees their `myTasks`, and if an admin was first, every member sees revenue.

**✅ CAUGHT** by item 1, "the key contains every input the answer varies by".
Fix by caching only the company-wide part (`openTasks`) under the company key,
and computing the per-user and per-role parts fresh, or keying them by user.
When only the *shape* differs by role, cache the raw data and serialise per
role after the read
([Everything the Answer Varies By](../../caching-and-background-jobs/01-caching-in-practice/02-implementing-cache-aside-part-1.md#everything-the-answer-varies-by)).

Two related checks. **The tenant is in every key**, in a fixed position, so a
key without `company:` is visibly wrong
([The Tenant Id Belongs in Every Key](../../caching-and-background-jobs/01-caching-in-practice/02-implementing-cache-aside-part-1.md#the-tenant-id-belongs-in-every-key)).
And **no authorization decision is cached**, nor does a hit return *before* the
permission check runs: "user 88 may edit project 12" cached for five minutes is
a revoked permission that keeps working
([What You Must Not Cache](../../caching-and-background-jobs/01-caching-in-practice/01-when-to-cache.md#what-you-must-not-cache)).

---

## Invalidation: Every Write Path

**❌ MISSED:**

```ts
// TasksController.update: invalidates, so the reviewer is satisfied
await task.merge(payload).save()
await invalidateProjectTasks(companyId, task.projectId)

// app/jobs/close_stale_tasks.ts: new in the same diff, never invalidates
await Task.query().where('status', 'open').where('due_at', '<', cutoff)
  .update({ status: 'closed' })
```

**✅ CAUGHT** by item 4, "list every code path that writes to the cached
tables". The reviewer has to search for writes, not read the controller.
Typical misses: query-builder bulk updates (Lucid model hooks such as
`afterSave` run on model instances, not on `Task.query().update()`), jobs,
admin actions, `node ace` commands, seeders and data migrations. A bulk write
across companies must clear every affected company's keys, or bump a version
segment
([Versioned Keys](../../caching-and-background-jobs/01-caching-in-practice/03-invalidation-in-practice-part-1.md#strategy-3-versioned-keys)).

Then the **order**:

- **Delete after commit, never inside the transaction**, and delete rather
  than overwrite. Inside the transaction, a concurrent reader re-caches the old
  row before you commit
  ([Never Invalidate Inside a Transaction](../../caching-and-background-jobs/01-caching-in-practice/03-invalidation-in-practice-part-1.md#never-invalidate-inside-a-transaction)).
- **The write-then-invalidate race still exists** after commit: a reader that
  loaded before your write can store its stale copy after your delete. A short
  TTL bounds it; a delayed second delete shrinks it
  ([The Write-Then-Invalidate Race](../../caching-and-background-jobs/01-caching-in-practice/03-invalidation-in-practice-part-1.md#the-write-then-invalidate-race)).
- **Pattern deletes use `SCAN` or versioned keys, never `KEYS`**, which blocks
  Redis while it walks every key.

---

## Expiry, Stampedes and What Gets Stored

- **TTL on every key.** A `SET` without `EX` lives until memory runs out or a
  delete you might forget. The TTL is the backstop for every missed
  invalidation, so it should match how stale the data may be, not a habit
  ([Choosing a TTL](../../caching-and-background-jobs/01-caching-in-practice/02-implementing-cache-aside-part-2.md#choosing-a-time-to-live-deliberately)).
- **Stampede on hot keys.** When a popular key expires, every concurrent request
  misses and runs the expensive query at once. For hot keys, look for request
  coalescing, a per-key lock or stale-while-revalidate, and jitter on TTLs set
  in bulk ([Stampede — Part 1](../../caching-and-background-jobs/01-caching-in-practice/04-stampede-and-failure-modes-part-1.md)).
- **Null and errors.** Caching "not found" with a short TTL is good. Caching an
  *error* is not: a loader that catches a failure and returns `[]` stores an
  empty list for the full TTL
  ([Caching Negative Results](../../caching-and-background-jobs/01-caching-in-practice/02-implementing-cache-aside-part-2.md#caching-negative-results)).
- **Serialization.** `JSON.stringify` turns a `Date` into a string that stays a
  string after `JSON.parse`, so `invoice.dueAt.getTime()` fails only on a hit.
  A `BigInt` throws `TypeError`, a `Map` becomes `{}`, `undefined` fields
  vanish, a Lucid model comes back as a plain object. Miss-path tests see none of it
  ([What JSON Quietly Destroys](../../caching-and-background-jobs/01-caching-in-practice/02-implementing-cache-aside-part-2.md#what-json-quietly-destroys)).
- **Key growth.** A raw search string or unbounded page number in the key makes
  a new key per request. Check cardinality, value size, and that the cache is not
  BullMQ's Redis: a cache wants eviction, a queue must never evict
  ([Never Share One Redis](../../caching-and-background-jobs/01-caching-in-practice/04-stampede-and-failure-modes-part-2.md#never-share-one-redis-between-a-cache-and-a-queue)).

---

## When Redis Is Slow or Down

Ask the reviewer: "if Redis stops answering, what does this endpoint do?"
Agent code usually has no `try` around `redis.get`, so an optional component
takes every cached endpoint down. A **hanging** Redis is worse than a refusing
one: clients often queue commands while they reconnect, so with no short
command timeout each request waits.

| Use of Redis | Failure behaviour to expect in the diff |
|---|---|
| Read cache | **Fail open**: short timeout (tens of ms), error = miss, best-effort write, a metric |
| Rate limiter, lock, idempotency key | Usually **fail closed**: failing open means no limit, no lock, duplicates |
| Cache the database cannot live without | Not optional any more: needs a circuit breaker or load shedding |

Details: [Failing Open, Properly](../../caching-and-background-jobs/01-caching-in-practice/04-stampede-and-failure-modes-part-2.md#failing-open-properly)
and [When Failing Open Is Wrong](../../caching-and-background-jobs/01-caching-in-practice/04-stampede-and-failure-modes-part-2.md#the-counter-case-when-failing-open-is-wrong).

> **⚠️ Warning:** swallowing a cache error is right *at the cache boundary* and
> wrong almost everywhere else; a catch-all near Redis is not automatically fine.

---

## The Checklist

1. **The key contains the tenant and every input the answer varies by** (user, role, locale, filters). *Otherwise one caller's data is served to another.*
2. **No per-user or per-role data under a shared key; a hit never skips a permission check.** *That is a leak, not a stale value.*
3. **No authorization decision is cached.** *A revoked permission keeps working until expiry.*
4. **Every write path invalidates**: controllers, bulk updates, jobs, admin, CLI, seeders, through one function. *The missed path is the bug.*
5. **Invalidation runs after commit and deletes rather than sets.** *Inside a transaction it re-caches old data.*
6. **Every key has a deliberate TTL.** *It is the backstop for every missed invalidation.*
7. **Hot keys are protected from a stampede.** *An expiry should not become a burst of identical queries.*
8. **Not-found is cached briefly on purpose; errors and fallback values never are.** *A cached failure outlives the outage.*
9. **Values round-trip**: dates revived, no BigInt/Map/model instances stored raw. *Hit-only bugs escape the tests.*
10. **Redis failure is handled**: short timeout, cache fails open, limits and locks fail closed. *An optional component must not cause 500s.*
11. **Key count and memory are bounded**, no `KEYS`, not the queue's Redis. *Unbounded keys evict the hot ones, or the queue.*

---

## Prompt R-CACHE

```text
ROLE: You are a senior backend reviewer reviewing caching code (Redis).
GOAL: Find every way the cache can serve wrong, stale or another user's data, or break the app.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (key builders, invalidate helpers, ALL code that
                                            writes the cached tables: jobs, admin, commands)
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md; key format, TTL policy)

SCOPE: Review ONLY caching. Ignore style, query tuning and unrelated code. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Key missing the tenant or any input the response varies by (user, role, locale, filters).
2. Per-user or per-role data under a shared key; a cache hit returning before a permission check.
3. Authorization decisions cached.
4. Write paths to the cached data that do not invalidate (list every path you searched).
5. Invalidation inside a transaction, before commit, or by overwriting instead of deleting.
6. Keys set without a TTL, or a TTL with no stated reason.
7. Hot keys with no stampede protection.
8. Errors, timeouts or fallback values cached; not-found cached without a short TTL.
9. Values that do not survive JSON (Date, BigInt, Map/Set, model instances).
10. Behaviour when Redis hangs or is down: timeout, catch, fail open vs fail closed.
11. Unbounded key cardinality, KEYS usage, large values, cache sharing the queue's Redis.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- For item 4, list the write paths you checked, so a missing one is visible.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | verdict | file:line | evidence. Then the top 3 risks ranked by severity
(any data leak first), and for each FOUND a test that would prove it.
```

> **💡 Tip:** item 4 is only as good as the search. In a chat tool, paste every
> write to the cached table yourself (each `Task.query()…update` and `.save()`).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Checking only that the tenant is in the key | The answer may also vary by user or role | Ask "what else does this response depend on?" |
| Reading only the controller for invalidation | Jobs and bulk updates write too | Search every write to the cached tables |
| Testing only the miss path | Serialization and stale bugs appear on a hit | Test the second call too |
| Wrapping every Redis call in fail-open | A rate limiter that fails open has no limit | Decide per use: cache open, limits closed |
| Caching to hide a slow query | The missing index is still there | Run the [DB pass](04-database-queries-and-select.md) first |

---

## Questions to Test Yourself

1. The key has the company id. Why can it still leak, and what question finds out?
2. A diff adds `Task.query().where(...).update(...)` in a job. Why does a model
   `afterSave` hook not protect the cache?
3. Why must invalidation happen after the commit, and what race remains after it?
4. A cached `dueAt` breaks only on the second request. What happened?
5. Redis hangs instead of refusing. What must the endpoint have to just get slower?
6. Which uses of Redis should fail closed, and why?

---

## Related

- [Caching in Practice](../../caching-and-background-jobs/01-caching-in-practice/) — keys, invalidation, stampedes, failure modes in full.
- [Distributed Locks — Part 1](../../caching-and-background-jobs/02-redis-in-practice/04-distributed-locks-part-1.md) — the per-key stampede lock and its TTL pitfalls.
- [Transactions, Locks and Deadlocks](05-transactions-locks-and-deadlocks.md) — the "outside world after commit" rule.
- [Security and Tenant Context](07-security-and-tenant-context.md) — tenant scope in queries, the other half of a leak.
- [Concurrency and Failure Testing](../03-sqa-test-review/04-concurrency-and-failure-testing.md) — testing Redis-down and stale reads.
