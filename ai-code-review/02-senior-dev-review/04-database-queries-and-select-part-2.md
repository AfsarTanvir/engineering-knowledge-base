# Database Queries and SELECT — Part 2: Writes, Migrations and R-DB

Part 1 reviewed how a diff **reads**: what it selects, how many queries it
runs, how many rows come back, and whether an index can serve them. This part
reviews how it **writes** and **changes the schema** (where one careless line
blocks a 40-million-row table for minutes), shows how to settle a "might be
slow" argument with a real plan, and ends with the full checklist and prompt
**R-DB**.

> **📌 In one line:** batch writes and handle the hooks bulk updates skip,
> make migrations safe on big tables and during rolling deploys, settle speed
> doubts with `EXPLAIN ANALYZE` on real-sized data, and run R-DB with the
> schema's indexes and row counts in its context.

## Table of Contents

1. [Writes in Loops](#writes-in-loops)
2. [Migrations on Big Tables](#migrations-on-big-tables)
3. [Settling It With EXPLAIN](#settling-it-with-explain)
4. [The Checklist](#the-checklist)
5. [Prompt R-DB](#prompt-r-db)
6. [Common Mistakes](#common-mistakes)
7. [Questions to Test Yourself](#questions-to-test-yourself)
8. [Related](#related)

---

## Writes in Loops

**❌ MISSED:**

```ts
for (const id of taskIds) {
  await Task.query().where('id', id).where('companyId', companyId).update({ status: 'archived' })
}
```

**✅ CAUGHT** by item 7. One statement does the same work:

```ts
await Task.query().whereIn('id', taskIds).where('companyId', companyId).update({ status: 'archived' })
```

The trade-off to state in review: query-builder updates skip model hooks
(`beforeSave`, `afterSave`), so any audit log or cache invalidation in those
hooks must be done explicitly. Cap or chunk very large `whereIn` lists (a few
thousand ids per statement), and use `createMany` or an upsert
(`ON CONFLICT`) instead of find-then-create per row
([Bulk Write Performance](../../databases/query-patterns/bulk-write-performance.md)).

---

## Migrations on Big Tables

**❌ MISSED:**

```ts
export default class extends BaseSchema {
  async up() {
    this.schema.alterTable('tasks', (t) => {
      t.index(['company_id', 'due_at'])                     // locks writes while it builds
      t.string('priority').notNullable().defaultTo('normal')
    })
  }
}
```

**✅ CAUGHT** by item 8, "for each migration: table size, lock taken, and
whether old code still works during deploy". What to look for on PostgreSQL:

| Change | Risk on a big, hot table | Safer shape |
|---|---|---|
| `CREATE INDEX` | Blocks writes for the whole build | `CREATE INDEX CONCURRENTLY` in a migration with `static disableTransactions = true` |
| Add column with a constant default | Fast on PG 11+ | Fine; a volatile default (`now()`, `gen_random_uuid()`) rewrites the table |
| `SET NOT NULL` on an existing column | Full scan under a heavy lock | `CHECK (...) NOT VALID`, then `VALIDATE`, then `SET NOT NULL` |
| Rename or drop a column | Old pods still read it during a rolling deploy | Expand → migrate → contract over several deploys |
| Backfill inside the migration | Long transaction, timeouts | A batched, resumable job |

Details: [Migrations — Part 2](../../backend-fundamentals/10-database-integration/02-migrations-part-2.md).

---

## Settling It With EXPLAIN

When a finding is "this might be slow", don't argue: get the plan.

1. Ask the agent for the exact SQL: Lucid's `.toQuery()` prints it with
   bindings.
2. Run `EXPLAIN (ANALYZE, BUFFERS)` yourself, on a database with production-
   sized data. A plan on a 200-row dev table tells you nothing.
3. Look for a `Seq Scan` on a big table, estimated rows far from actual rows,
   and a `Sort` that spills to disk
   ([Reading Query Plans](../../databases/query-planner/reading-query-plans-part-2.md)).

Never accept a plan the AI describes without running it. It has not seen your
data or your statistics. And remember that `ANALYZE` **executes** the
statement, so wrap `UPDATE` and `DELETE` in a transaction you roll back.

---

## The Checklist

1. **Every query selects only the columns it needs.** *Wide rows cost memory, network and cache space.*
2. **No secret column reaches a response, log or cache** (raw queries skip model hiding). *A leak that no test asserts against.*
3. **No query runs per row** (loops, `map`, serializers, hooks, per-row policies). *Query count grows with the data.*
4. **Every list is paginated or capped, with a server-side maximum and a stable order.** *Unbounded memory and time.*
5. **Every new filter/sort on a large table has an index that can serve it.** *Fast in dev, a full scan in prod.*
6. **Sort and filter columns from input are allow-listed; no functions on indexed columns without a matching index.** *Injection and lost indexes.*
7. **Writes are batched; skipped model hooks are handled explicitly.** *N round trips, or a silent missing side effect.*
8. **Migrations are safe on big tables and during a rolling deploy.** *A four-minute write outage.*
9. **Counts and aggregates are done in SQL, not by loading rows.** *`(await Task.all()).length` loads the table.*
10. **Doubts about speed are settled with `EXPLAIN ANALYZE` on real-sized data.** *Guesses about plans are usually wrong.*

---

## Prompt R-DB

```text
ROLE: You are a senior backend reviewer reviewing database access (Lucid ORM, PostgreSQL).
GOAL: Find every query that leaks columns, runs per row, returns unbounded rows,
cannot use an index, or locks a large table.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (models with serializeAs rules, serializers, hooks)
- Schema / data model: {{schema}}          (WITH indexes and approximate row counts)
- Project conventions: {{conventions}}      (e.g. CLAUDE.md; pagination limits)

SCOPE: Review ONLY database access and migrations. Ignore naming, error messages,
caching and style. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Columns each query returns vs the columns actually used.
2. Secret or internal columns that can reach a response, log or cache (note raw queries).
3. Queries executed per row: loops, map/Promise.all, serializers, hooks, per-row policies.
4. List queries without a limit, without a server-side max, or without a stable order.
5. New where/orderBy/join on large tables: the index that serves it, or NONE.
6. Sort/filter columns taken from input without an allow-list; functions on indexed columns.
7. Writes in loops that could be one statement; model hooks skipped by bulk updates.
8. Migrations: table size, lock taken, CONCURRENTLY, NOT NULL, rename/drop, backfills.
9. Counts, sums or existence checks done by loading rows into JS.
10. For each risky query: the SQL (via .toQuery()) I should run EXPLAIN ANALYZE on.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- Do not claim a query plan you have not seen; for speed doubts, use item 10.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | verdict | file:line | evidence. Then the top 3 risks ranked by severity
(leaks first), and for each FOUND a test that would prove it (e.g. assert query count,
assert a column is absent from the response).
```

> **💡 Tip:** a query-count assertion is the cheapest N+1 test. Listen to
> `db:query` events in the test and assert the count does not grow with the
> number of rows.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "Never use `SELECT *`" everywhere | Single-row model loads are fine | Apply it to lists, raw queries, wide tables, responses |
| Fixing N+1 with `Promise.all` | Still N queries, now competing for the pool | `preload`, `withCount`, one `whereIn` |
| Trusting `serializeAs: null` | Raw queries and `db.from` bypass it | Select columns explicitly |
| Judging speed on dev data | Plans change with table size | `EXPLAIN ANALYZE` on production-sized data |
| Approving an index without asking how it is built | `CREATE INDEX` blocks writes | `CONCURRENTLY`, outside a transaction |

---

## Questions to Test Yourself

1. Why can `db.from('users').select('*')` leak a column that `User.query()` would hide?
2. Why doesn't `Promise.all` fix an N+1, and what does?
3. A list is paginated. What two things can still be wrong with it?
4. Name two reasons an index on `title` cannot serve `lower(title) LIKE '%x%'`.
5. What does `CREATE INDEX` without `CONCURRENTLY` do to a hot table?
6. Why must you never trust a query plan the AI describes?

---

## Related

- [databases/query-optimization/](../../databases/query-optimization/) — N+1, pagination, index design in full.
- [databases/query-planner/](../../databases/query-planner/) — reading plans and estimates.
- [Migrations — Part 1](../../backend-fundamentals/10-database-integration/02-migrations-part-1.md) and [Part 2](../../backend-fundamentals/10-database-integration/02-migrations-part-2.md).
- [Database Queries and SELECT — Part 1](04-database-queries-and-select.md) — SELECT, N+1, pagination and indexes.
- [Transactions, Locks and Deadlocks](05-transactions-locks-and-deadlocks.md) and [Caching](06-caching.md) — the neighbouring passes.
- [Security and Tenant Context](07-security-and-tenant-context.md) — the tenant scope on every query.
