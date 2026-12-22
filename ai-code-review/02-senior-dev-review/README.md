# Part 2 — Senior Developer Review

The agent opens a pull request on `saas-api`: "archive a project and notify its
members". Eleven files, a migration, a BullMQ job, a cache key and a new
endpoint. You paste the diff into a fresh session with "review this
carefully". It sends back nine tidy comments about naming and one about a
missing `await`. It says nothing about the `Promise.all` that runs inside the
transaction, the `SELECT *` that returns password hashes, or the cache key with
no company id in it.

A senior developer does not read a diff that way. They decide what kinds of
risk the change carries, then look at each one on purpose, one at a time. This
part turns that habit into prompts: one triage pass that maps the diff, then
one focused pass per concern, each with a checklist the reviewer must answer
item by item.

> **📌 The whole part in one line:** triage the diff first, then run one
> focused pass per concern (correctness, async, database, transactions,
> caching, security, performance), each answering every checklist item with
> evidence and none of them fixing code.

## Files

1. [The Master Review Prompt](01-the-master-review-prompt.md) — R-MASTER: a
   triage pass that maps files and functions to concerns, rates risk, and
   picks which focused passes run, in what order and within what time budget.
2. [Correctness and Business Logic](02-correctness-and-business-logic.md) —
   R-CORRECT: acceptance criteria traced to code, edge inputs, state
   transitions, error paths, money, time, idempotency, existing callers.
3. [Async Code and Promise.all](03-async-and-promise-all.md) — R-ASYNC: when
   `Promise.all` helps and when it hurts (dependent steps, unbounded arrays,
   one transaction), floating promises, timeouts, work that belongs in a job.
4. Database Queries and SELECT — [Part 1](04-database-queries-and-select.md)
   and [Part 2](04-database-queries-and-select-part-2.md) — R-DB:
   over-fetching and leaked columns, N+1 with Lucid, missing pagination,
   unindexed filters, loops of writes, migrations that lock big tables.
5. [Transactions, Locks and Deadlocks](05-transactions-locks-and-deadlocks.md)
   — R-TX: transaction scope, no network calls inside, lock order, retrying
   deadlocks and serialization failures.
6. [Caching](06-caching.md) — R-CACHE: tenant-scoped keys, invalidation on
   every write path, TTL, stampedes, and what happens when Redis is down.
7. [Security and Tenant Context](07-security-and-tenant-context.md) — R-SEC:
   authorization, tenant id from the auth context, request context in jobs
   and logs, input handling.
8. [Performance, Observability and Maintainability](08-performance-observability-and-maintainability.md)
   — R-PERF: hot paths, logging and metrics, and code the next person can
   change safely.

## Read in this order

Read file 1 first: it decides which of the others you need for a given diff,
and in which order to run them. Then read 2 → 8 in order once, because the
order is the pass order R-MASTER uses: correctness first, then the concerns
that corrupt data or leak it, then speed. After that, use the files as a
toolbox: R-MASTER picks the passes, you open only those files.

Practise on a real diff: take your last agent-written PR, run R-MASTER, then
the two passes it ranks highest, each in a fresh session.

## What you should be able to do after this part

- Turn any diff into a triage map: which code touches which concern, the risk
  level, and the passes to run within a time budget.
- Trace each acceptance criterion to a line of code and name the edge cases,
  money and time bugs the tests did not cover.
- Say when `Promise.all` is right, and spot the three cases where it is wrong:
  dependent steps, unbounded arrays, and queries on one transaction.
- Find N+1 queries, missing pagination and unindexed filters in a diff, and
  ask for the `EXPLAIN` that settles a doubt.
- Review a transaction, a cache and an endpoint for the failures that lose or
  leak data, not just the ones that are slow.
- Run every pass so that each checklist item gets `FOUND`, `NOT FOUND` or
  `N/A` with evidence, and no pass edits code.

## Where this connects

- **Why focused passes and forced verdicts work:**
  [Part 1 — Foundations](../01-foundations/), especially
  [Why AI Reviewers Miss Things](../01-foundations/01-why-ai-reviewers-miss-things.md)
  and [Giving the Reviewer Context](../01-foundations/03-giving-the-reviewer-context.md).
- **Running the passes end to end, and checking the findings:**
  [Running a Multi-Pass Review](../04-workflow-and-prompt-library/01-running-a-multi-pass-review.md)
  and [Verifying Findings](../04-workflow-and-prompt-library/02-verifying-findings.md).
- **The review mindset and AI failure modes (not repeated here):**
  [Reviewing AI-Written Code](../../agentic-coding/05-reviewing-ai-code/).
- **The deep dives each pass links to:**
  [async-await-promise](../../typescript-fundamentals/async-await-promise/async-await-promise.md),
  [databases/](../../databases/),
  [10-database-integration/](../../backend-fundamentals/10-database-integration/),
  [caching-and-background-jobs/](../../caching-and-background-jobs/) and
  [06-authorization/](../../backend-fundamentals/06-authorization/).

## Next

Part 3 — [SQA and Test Review](../03-sqa-test-review/) reviews the same change
from the tester's side: which cases must exist, and whether the tests the
agent wrote would actually catch a bug.
