# The Master Review Prompt

The ticket: "archive a project, cancel its open tasks, email the members".
The agent's PR touches eleven files: a controller, a service, a migration, a
BullMQ job, a Redis helper and five tests. You are tempted to write "review
this PR for bugs, security, performance, async, transactions and caching".
It feels thorough. It is the prompt most likely to miss the bug, because a
long "check everything" prompt gets skimmed
([Why AI Reviewers Miss Things](../01-foundations/01-why-ai-reviewers-miss-things.md)).

So the master prompt reviews nothing. It **triages**: it reads the ticket and
the diff, maps where each risk lives, and tells you which focused passes to
run, in what order.

> **📌 In one line:** R-MASTER is a triage pass, not a mega-review: it maps
> each file and function to the concerns it touches, rates the risk, and picks
> the focused passes to run, in order, within a time budget.

## Table of Contents

1. [What Triage Produces](#what-triage-produces)
2. [Signals: From Diff to Concern](#signals-from-diff-to-concern)
3. [Risk Level](#risk-level)
4. [The Pass Order](#the-pass-order)
5. [Time Budget by Diff Size](#time-budget-by-diff-size)
6. [WEAK vs STRONG](#weak-vs-strong)
7. [The Triage Checklist](#the-triage-checklist)
8. [The Prompt](#the-prompt)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## What Triage Produces

Three things, and nothing else:

1. **A concern map.** For each changed file and function: which concerns it
   touches (DB, transactions, async, cache, auth/tenant, external calls, jobs,
   money/time), with `file:line`.
2. **A risk level** for the whole change: low, medium or high, with the reason.
3. **A pass plan.** Which focused prompts must run (R-CORRECT … R-PERF, plus
   the SQA prompts Q-*), in what order, and which are `N/A` and why.

Triage does **not** report bugs. If it notices one, it writes "check in R-TX:
`archive_service.ts:42`" and moves on; mixing finding with mapping turns it
back into the mega-review. It never edits code.

---

## Signals: From Diff to Concern

What the triage pass greps the diff for, and the pass each signal sends you to:

| Concern | Signals in a saas-api diff | Pass |
|---|---|---|
| Business logic | Any behaviour change, new branch, status field, validator | R-CORRECT (always) |
| Auth / tenant | Routes, controllers, policies, `company_id`, `auth.`, `request.all()` | R-SEC |
| Transactions | `db.transaction`, `trx`, `forUpdate()`, several writes in one action | R-TX |
| Database | `Model.query()`, `db.from`, `rawQuery`, `preload`, migrations | R-DB |
| Async | `Promise.all`, `await` in a loop, `.forEach(async`, missing `await` | R-ASYNC |
| External calls | `fetch`, SDK clients (Stripe, mail), webhooks | R-ASYNC, R-TX |
| Jobs | `queue.add`, `Worker`, retries, `jobId` | R-ASYNC, Q-FAILURE |
| Cache | `redis.`, `cache.get/set`, TTLs, key builders | R-CACHE |
| Money / time | `cents`, `amount`, `DateTime`, `timezone`, date maths | R-CORRECT |
| Hot path, logs | Code on every request, loops over user data, new logging | R-PERF |
| Tests / API | Changed test files; changed request or response shape | Q-TESTREVIEW, Q-API |

---

## Risk Level

| Level | When | What it changes |
|---|---|---|
| **High** | Money, auth or tenant scoping, deletes, a migration on a large table, external side effects (email, charges), anything hard to undo | All mapped passes, each in a fresh session; verify every finding |
| **Medium** | New queries or endpoints, a job, a cache, changed response shapes | Mapped passes; verify findings rated high |
| **Low** | Copy, internal refactor with good tests, config with no behaviour change | R-CORRECT plus Q-TESTREVIEW; read the rest yourself |

Risk follows **blast radius**, not diff size. A three-line change to the tenant
filter is high risk; a 400-line rename can be low.

---

## The Pass Order

The order is not arbitrary. Each pass is cheaper and more accurate when the one
before it has already ruled something out.

```mermaid
flowchart TD
    A[Ticket + diff] --> B[R-MASTER: triage map]
    B --> C[R-CORRECT: does it do the right thing?]
    C --> D[R-SEC: for the right tenant and user?]
    D --> E[R-TX, R-DB: is the data safe and fetched sanely?]
    E --> F[R-ASYNC, R-CACHE: concurrency and stale data]
    F --> G[R-PERF: fast, observable, maintainable?]
    G --> H[Q-TESTREVIEW / Q-CASES / Q-FAILURE / Q-API]
    H --> I[W-VERIFY: try to disprove each finding]
    I --> J[You: final review, explain every line]
```

- **Correctness first.** There is no point tuning a query that answers the
  wrong question.
- **Security next.** A tenant leak outranks everything below it.
- **Data integrity before speed.** Transactions and queries can corrupt or
  lose data; slowness only costs time.
- **Tests after code.** Once you know the risks, you can judge whether the
  tests cover them.
- **Verify, then decide.** A finding is a claim until W-VERIFY or a failing
  test confirms it ([Verifying Findings](../04-workflow-and-prompt-library/02-verifying-findings.md)).

---

## Time Budget by Diff Size

Rough guides for one reviewer, not measured figures. Adjust to your team.

| Diff | Typical shape | Triage | Passes | Total |
|---|---|---|---|---|
| Small | Under ~100 lines, 1–3 files, one concern | 2–3 min | R-CORRECT + 1 focused pass | ~20 min |
| Medium | 100–400 lines, a few concerns | 5 min | 3–4 passes | 45–60 min |
| Large | 400+ lines, migration + job + API | 10 min | 5–7 passes over two sittings | 2 h+ |

For a large diff, triage's best output is often **"split this PR"** (the
migration in one, the job in another). Run each pass in a fresh session or
subagent, so it does not inherit the previous pass's conclusions
([Subagents](../../agentic-coding/06-customising-your-agent/05-subagents.md)).

---

## WEAK vs STRONG

```text
❌ WEAK
Review this PR thoroughly for bugs, security, performance, async,
transactions and caching. Be detailed.
```

```text
✅ STRONG
Don't review for bugs yet. Map this diff: for each changed function,
which of DB / transaction / async / cache / auth-tenant / external call /
job / money-time it touches, with file:line. Rate the risk, then list
which focused review passes I must run, in order, and which are N/A and why.
```

The weak prompt asks for six reviews in one breath and gets the most salient
few. The strong one asks for a map, which the model can do completely.

---

## The Triage Checklist

1. **List every changed file** — so nothing is mapped by omission.
2. **Map each function to concerns** — the evidence a later pass starts from.
3. **Mark external side effects** (email, charge, webhook, job) — hardest to undo.
4. **Mark tenant boundaries** (queries, cache keys, jobs carrying `companyId`) — biggest blast radius.
5. **Flag migrations and their target tables** — locks and rewrites on large tables.
6. **Flag changed contracts** (response shape, status codes, job payloads) — breaks existing callers.
7. **Note what is missing** (no test for a mapped concern) — feeds the SQA passes.
8. **Rate risk with a reason** — decides how many passes and how much verification.
9. **Choose passes, order and N/A reasons** — silence must not hide a skipped pass.
10. **Suggest a split if the diff mixes unrelated concerns** — smaller diffs review better.

---

## The Prompt

### Prompt R-MASTER

```text
ROLE: You are a senior backend reviewer doing TRIAGE on a pull request.
GOAL: A complete map of where each risk lives, and the focused review passes to run, in order.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md)

SCOPE: Map and plan ONLY. Do not report bugs, do not suggest fixes. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Every changed file, with a one-line purpose.
2. For each changed function: concerns touched (DB, transaction, async, cache,
   auth/tenant, external call, job, money/time), with file:line.
3. External side effects (email, payment, webhook, job enqueue) and where they happen.
4. Tenant boundaries: every query, cache key and job payload that must be scoped by company.
5. Migrations: tables touched and whether they are large or hot.
6. Changed contracts: response shapes, status codes, job payloads, public functions.
7. Mapped concerns with no test in the diff.
8. Risk level (low / medium / high) and the reason.
9. Passes to run, in order, from: R-CORRECT, R-SEC, R-TX, R-DB, R-ASYNC,
   R-CACHE, R-PERF, Q-TESTREVIEW, Q-CASES, Q-FAILURE, Q-API.
10. Whether the PR should be split, and along which line.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- If something looks like a bug, write "check in <pass>: file:line" and nothing more.
- If you are not sure, say UNSURE and what would settle it.
- No style nits. Do not propose rewrites.

OUTPUT:
A table: file | function | concerns | file:line. Then risk level with reason.
Then the pass plan as a numbered list: pass ID, why, the file:lines it should start
from; every skipped pass with its N/A reason. End with the top 3 risk areas ranked.
```

In a chat tool, paste the ticket and the output of `git diff main...HEAD`
yourself. With repo access, the agent can run the diff command and open
related files; keep it read-only (plan mode, see
[Permissions and Modes](../../agentic-coding/02-setup-and-first-session/03-permissions-and-modes.md)).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Using the master prompt as the review | One prompt, many concerns: most get skimmed | Triage, then focused passes |
| Letting triage report bugs | It stops mapping and starts reviewing | "check in R-TX: file:line" only |
| Rating risk by diff size | A 3-line tenant change is high risk | Rate by blast radius |
| Skipping passes on a "simple" diff | Simple-looking code hides async and tenant bugs | Skip only what is mapped `N/A` |
| Running all passes in one session | Later passes inherit earlier conclusions | Fresh session or subagent per pass |
| Reviewing a 900-line PR as one unit | Nobody reviews 900 lines well | Ask triage where to split it |

---

## Questions to Test Yourself

1. Why does a "review everything" prompt miss more than five focused prompts?
2. The diff adds `cache.set(\`dashboard:${projectId}\`, data)`. Which concerns and passes does triage map it to?
3. Why does R-CORRECT run before R-PERF, and R-SEC before R-DB?
4. A 12-line change edits the tenant filter in a base query. What risk level, and why?
5. Triage spots an obvious bug. What does it write, and why not more?
6. Plan the passes and time for a 300-line PR adding an endpoint, a job and a cache.

---

## Related

- [Correctness and Business Logic](02-correctness-and-business-logic.md) — the first pass after triage.
- [Anatomy of a Review Prompt](../01-foundations/02-anatomy-of-a-review-prompt.md) — the skeleton every prompt here uses.
- [Giving the Reviewer Context](../01-foundations/03-giving-the-reviewer-context.md) — what goes into `{{ticket}}`, `{{files}}` and `{{schema}}`.
- [Running a Multi-Pass Review](../04-workflow-and-prompt-library/01-running-a-multi-pass-review.md) — the workflow this plan feeds.
- [Commits, PRs and Code Review](../../agentic-coding/04-everyday-workflows/06-commits-prs-and-code-review.md) — where review sits in the PR flow.
- [Career Roadmap — New Ticket Checklist](../../doc/career-roadmap.md#workflow-change-new-ticket-checklist) — the same questions, asked before the code exists.
