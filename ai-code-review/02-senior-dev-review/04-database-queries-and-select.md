# Database Queries and SELECT — Part 1: Reading Data

The agent adds `GET /projects/:id/members`: each member with their open-task
count. In development, with five members, it returns in 30 ms and a general
review calls it "clean and readable". In production, a customer has 2,000
members. The endpoint runs 2,001 queries, returns every member's
`password_hash` and `mfa_secret`, and takes 9 seconds. A week later a
migration from the same agent adds an index to `tasks` (40 million rows) and
blocks every write to it for four minutes.

Nothing here is a wrong *result*. Each query is correct; there are just too
many of them, they fetch too much, and nobody asked what they do to a big
table. This pass reviews the database side of a diff: what is selected, how
many queries run, how many rows come back, whether an index can serve them,
and what a migration does to a hot table.

> **📌 In one line:** select only the columns you need (and never secrets),
> load relations in bulk instead of per row, cap every list, back every new
> filter and sort with an index you have checked, batch writes, and make
> migrations safe on big tables. Settle doubts with an `EXPLAIN`, not a guess.

## Table of Contents

1. [SELECT: Over-Fetching and Leaked Columns](#select-over-fetching-and-leaked-columns)
2. [N+1 With Lucid](#n1-with-lucid)
3. [Unbounded Lists and Pagination](#unbounded-lists-and-pagination)
4. [Filters, Sorts and Indexes](#filters-sorts-and-indexes)
5. [Related](#related)

[Part 2](04-database-queries-and-select-part-2.md) covers writes, migrations, `EXPLAIN`,
and **prompt R-DB**. The "item N" references below are to
[its checklist](04-database-queries-and-select-part-2.md#the-checklist).

---

## SELECT: Over-Fetching and Leaked Columns

**❌ MISSED** by the general prompt:

```ts
// Query builder: plain rows, so the model's serializeAs: null rules do NOT apply
const members = await db.from('users').where('company_id', companyId).select('*')
return members                      // password_hash, mfa_secret, reset_token...
```

**✅ CAUGHT** by items 1–2, "list the columns each query returns, and say
which ones reach the response". `db.from()` and `rawQuery` return plain
objects, so column hiding on the Lucid model (`serializeAs: null`) never runs.
Even through the model, a new sensitive column is exposed until someone
remembers to hide it.

```ts
// ✅ Ask for exactly what the response needs
const members = await User.query()
  .where('companyId', companyId)
  .select('id', 'name', 'email', 'role')
```

The rule is conditional, not "never `SELECT *`". A single row loaded through a
model with its serialisation rules is fine. It matters on **lists**, **raw
queries**, tables with **wide columns** (`jsonb` settings, text bodies,
blobs), and when the result feeds a **response** or a **cache**
([The SELECT * Anti-Pattern](../../databases/query-patterns/select-star-anti-pattern.md)).

---

## N+1 With Lucid

**❌ MISSED:**

```ts
const members = await project.related('members').query()
for (const m of members) {
  const [row] = await Task.query().where('assigneeId', m.id).where('status', 'open').count('* as total')
  m.$extras.openTasks = Number(row.$extras.total)
}
```

One query for the list, then one per member. `Promise.all(members.map(...))`
does not fix it: it is still N queries, just at the same time, against the
same connection pool.

**✅ CAUGHT** by item 3, "every query inside a loop, `map` or per-row helper,
with the loop it is in". Lucid can do the count in one query, and preloads
load each relation once for the whole list:

```ts
const members = await project.related('members').query()
  .select('id', 'name')
  .withCount('assignedTasks', (q) => q.where('status', 'open').as('openTasks'))
  .preload('team', (q) => q.select('id', 'name'))
```

Two warnings. A preload over 50,000 parents becomes `WHERE id IN (50,000
ids)`, so paginate first. And N+1 hides in places a reviewer doesn't read as
loops: serializers, model getters, `afterFind` hooks and per-row policy checks
that query ([N+1 Queries](../../databases/query-optimization/n-plus-one-queries.md)).

---

## Unbounded Lists and Pagination

**❌ MISSED:**

```ts
async index({ params }: HttpContext) {
  return Task.query().where('projectId', params.id)       // all 80,000 rows
}
```

**✅ CAUGHT** by item 4, "every list query has a limit, and the limit has a
maximum the client cannot raise":

```ts
const { page = 1, perPage = 25 } = await request.validateUsing(listValidator) // perPage max 100
return Task.query().where('projectId', projectId)
  .orderBy('createdAt', 'desc').orderBy('id', 'desc')   // stable: tie-breaker
  .paginate(page, perPage)
```

Also check: the order is **stable** (without the `id` tie-breaker, rows with
the same timestamp move between pages), deep `OFFSET` pages on large tables
(use keyset pagination for feeds and infinite scroll), and exports that load
everything into memory instead of streaming in chunks from a job
([Pagination Performance](../../databases/query-optimization/pagination-performance.md)).

---

## Filters, Sorts and Indexes

**❌ MISSED:**

```ts
Task.query()
  .where('companyId', companyId)
  .whereRaw('lower(title) like ?', [`%${q}%`])
  .where('dueAt', '<', now)
  .orderBy(request.input('sort', 'createdAt'))
```

Four questions a general prompt doesn't ask:

- **Is there an index for this filter combination?** An index on `company_id`
  alone serves the first filter. On a 40M-row table, a composite
  `(company_id, due_at)` may be the difference between 5 ms and 5 s. Column
  order matters ([Composite Index Ordering](../../databases/query-optimization/composite-index-ordering.md)).
- **Can the index be used at all?** `lower(title)` needs an expression index;
  a leading `%` in `LIKE` can't use a B-tree at all (full-text search or a
  trigram index can)
  ([Expression and Functional Indexes](../../databases/indexing/02-expression-and-functional-indexes-part-3.md#other-ways-an-index-is-silently-skipped)).
- **Is the sort column allow-listed?** `orderBy(request.input('sort'))` is
  both a slow-query risk and an injection risk. Map input to known columns.
- **Was the index added in this diff checked against the existing ones?**
  Duplicate and unused indexes slow every write
  ([When Not to Index](../../databases/indexing/03-when-not-to-index-part-3.md#finding-duplicate-and-redundant-indexes)).

**✅ CAUGHT** by items 5–6: "for each new `where` / `orderBy` on a large
table, name the index that serves it, or say none exists".

---

## Related

- [Database Queries and SELECT — Part 2](04-database-queries-and-select-part-2.md) — writes, migrations, EXPLAIN, the checklist and R-DB.
- [databases/query-optimization/](../../databases/query-optimization/) — N+1, pagination, index design in full.
- [databases/indexing/](../../databases/indexing/) — how indexes work, and when not to add one.
- [Security and Tenant Context](07-security-and-tenant-context.md) — the tenant scope on every query.
