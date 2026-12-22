# Performance, Observability and Maintainability

The agent adds "per-company feature flags". It works, and the review passes
it. Then:

- the new middleware loads the company's flags from Postgres on **every**
  request, on every route, including the health check: 4,000 extra queries a
  minute;
- it logs the full request body at `info` "for debugging", so passwords from
  `/login` end up in the log store;
- when the flag service fails, it logs `"error"`, with no request id, no
  company and no stack, three times (once per layer it is re-thrown through);
- the flag check lives in a 280-line `resolveFlags()` with five boolean
  parameters, plus a new `FlagUtils` that duplicates an existing helper.

None of it is a bug a test would catch. It is code that is slow where speed
matters, blind when it breaks, and hard to change safely. This is the last
senior pass: it runs after correctness and safety, and only spends effort
where the code is hot or will be read again.

> **📌 In one line:** find the hot path first and review speed only there;
> make sure a failure in production can be found (structured logs with ids,
> metrics on new jobs and external calls, no secrets); and keep the code
> small, reused and readable enough to change without the agent that wrote it.

## Table of Contents

1. [Find the Hot Path First](#find-the-hot-path-first)
2. [Costs AI Code Adds to the Hot Path](#costs-ai-code-adds-to-the-hot-path)
3. [Logging That Helps at 3 a.m.](#logging-that-helps-at-3-am)
4. [Metrics, Tracing and Health Checks](#metrics-tracing-and-health-checks)
5. [Maintainability: Code the Next Person Can Change](#maintainability-code-the-next-person-can-change)
6. [The Checklist](#the-checklist)
7. [Prompt R-PERF](#prompt-r-perf)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Find the Hot Path First

Performance review is conditional: the same code is fine in a nightly admin
command and a problem in middleware. Before judging speed, ask the reviewer to
classify each changed function:

| Class | Examples in `saas-api` | Review speed? |
|---|---|---|
| **Every request** | Middleware, auth, global hooks, base serializers | Yes, strictly |
| **High-traffic endpoint** | Dashboard, task list, polling endpoints | Yes |
| **Per item in user data** | Loops over tasks, invoices, members | Yes: cost × N |
| **Rare** | Settings save, admin actions, nightly jobs | Only if it can time out or block others |

Skipping R-PERF is fine when R-MASTER finds no hot path, as long as it says so
in one line ("one endpoint, input capped at 100 ids").

---

## Costs AI Code Adds to the Hot Path

**❌ MISSED** by the general prompt:

```ts
// start/kernel.ts: runs on every request
export default class LoadFlagsMiddleware {
  async handle(ctx: HttpContext, next: NextFn) {
    const redis = new Redis(env.get('REDIS_URL'))            // new connection per request
    ctx.flags = await CompanyFlag.query().where('companyId', ctx.auth.user!.companyId)
    return next()
  }
}
```

**✅ CAUGHT** by items 1–3: "for every-request code, list each I/O call and
each client it creates". The usual offenders:

| Cost | Why it hurts | Fix |
|---|---|---|
| DB or Redis lookup in middleware | × every request, every route | Load lazily where needed; cache with a short TTL; skip for health/static routes |
| Client created per request (`new Redis`, `new S3Client`, HTTP agents) | Connection storms, socket exhaustion | One shared client from the container |
| Sync CPU work: `bcrypt.hashSync`, `pbkdf2Sync`, `readFileSync`, huge `JSON.parse` | Blocks **every** request on the process | Async versions; move heavy work to a job |
| `array.find` / `includes` inside a loop | O(n²) on real data | Build a `Map` or `Set` once |
| Regex or schema compiled inside the handler | Recompiled per call | Compile once at module level |
| Full objects returned where three fields are used | Bigger payloads, slower serialization | Select and return what's needed |

---

## Logging That Helps at 3 a.m.

**❌ MISSED:**

```ts
logger.info({ body: request.body() }, 'flags request')     // passwords, tokens, PII
try { ... } catch (e) {
  logger.error('error')                                     // which request? which company?
  throw e                                                   // and logged again by each caller
}
```

**✅ CAUGHT** by items 4–6. Review logs as an operator would:

- **Structured, with ids.** `request_id`, `company_id`, `user_id`, `job_id`
  on every line, ideally added once by the logger's context, not by hand
  ([Correlation IDs and Tracing](../../backend-fundamentals/08-logging-and-observability/03-correlation-ids-and-tracing.md)).
- **Logged once, where it is handled.** Log-and-rethrow at every layer turns
  one failure into five lines that look like five failures.
- **The error object, not a word.** `logger.error({ err }, 'flag load failed')`
  keeps the stack and the cause.
- **No secrets, no bodies, no PII.** Redact `password`, `token`,
  `authorization` in logger config, and don't log request bodies at all on
  auth routes.
- **Right level, right volume.** `info` for business events, `debug` for
  detail, no log line per item inside a 50,000-row loop. Leftover
  `console.log` is a finding.

---

## Metrics, Tracing and Health Checks

Ask of every new moving part: **"how would we know this is broken or slow?"**

| New in the diff | Must come with |
|---|---|
| Background job | Duration, failures and retries, queue depth; an alert on failures |
| External call (payment, mail, AI API) | Latency and error metric, a timeout, the provider name in logs |
| Cache | Hit rate, and errors counted rather than swallowed |
| Endpoint expected to be fast | Latency histogram (it's usually there by default; check the route label) |

Two traps the agent falls into. **Metric labels with high cardinality**
(user id, invoice id, raw URL with ids) explode the metrics store; label by
route pattern, status and company tier instead. And **health checks that do
real work** (query every table, call third parties) turn a slow dependency
into a restart loop. Liveness stays cheap; readiness checks only what the pod
needs ([Metrics and Health Checks](../../backend-fundamentals/08-logging-and-observability/04-metrics-and-health-checks-part-1.md)).

The request id must also reach jobs: put it in the job payload, so a log
search for one request shows the job that request started.

---

## Maintainability: Code the Next Person Can Change

AI code is easy to write and expensive to keep. Review it with one question:
**could a teammate change this in six months, without the agent and without
fear?** The usual problems:

- **A new helper that already exists.** `FlagUtils.isEnabled` next to the
  existing `features.enabled()`. Two versions drift apart. Ask the reviewer to
  search for existing helpers with the same purpose.
- **Speculative generality.** Options, strategies and config for cases nobody
  asked for ("supports multiple flag providers"). Every unused branch must be
  read and kept working.
- **Giant functions with flag parameters.** `resolveFlags(user, true, false,
  null, true)` hides five behaviours in one name. Split them by behaviour.
- **Comments that restate or lie.** `// increment i` adds nothing;
  `// cached for 5 min` above code with no cache is worse than nothing.
- **Inconsistent patterns.** A new error-handling or validation style in one
  file, different from the rest of the codebase, so the next reader learns two.
- **Dead code** left after the agent changed its approach: unused imports,
  functions, feature branches, commented-out blocks.

See [Over-engineering and duplicated helpers](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md#3-over-engineering)
for why agents produce these.

---

## The Checklist

1. **Each changed function is classified: every-request, high-traffic, per-item, or rare.** *Speed review only pays on the hot path.*
2. **No new I/O on every request without a reason; no client created per request.** *Small costs × every request = an outage.*
3. **No sync CPU-heavy work or O(n²) loops on hot paths.** *One slow request blocks the whole process.*
4. **Logs are structured and carry request/company/user/job ids.** *Otherwise one failure can't be traced.*
5. **Each error is logged once, with the error object, where it is handled.** *Duplicate or empty error logs mislead.*
6. **No secrets, tokens, bodies of auth routes or PII in logs; no per-item log lines in big loops.** *Leaks and log floods.*
7. **New jobs and external calls have metrics, timeouts and an alert path.** *Silent failure.*
8. **Metric labels have bounded cardinality; health checks are cheap.** *A broken metrics store, a restart loop.*
9. **No duplicated helpers; existing utilities are reused.** *Two versions drift apart.*
10. **No speculative options, giant flag-parameter functions, dead code or misleading comments.** *Every extra line must be maintained.*

---

## Prompt R-PERF

```text
ROLE: You are a senior backend reviewer reviewing performance, observability and
maintainability of an AI-written change in a Node/TypeScript API.
GOAL: Find hot-path costs, failures we could not see in production, and code that
will be hard to change safely.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (middleware stack, logger config, existing helpers)
- Traffic facts: {{e.g. 4,000 req/min; dashboard polled every 30 s}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md; logging and metrics rules)

SCOPE: Review ONLY performance, logging/metrics and maintainability. Ignore
correctness, security and SQL shape (other passes cover them). Do not edit any files.

CHECKLIST — answer EVERY item:
1. Classify each changed function: every-request / high-traffic / per-item / rare.
2. I/O added to every-request code; clients or connections created per request.
3. Sync CPU-heavy calls, O(n²) loops, or per-call compilation on hot paths.
4. Log lines without request/company/user/job ids, or unstructured.
5. Errors logged more than once, or without the error object.
6. Secrets, tokens, request bodies or PII in logs; logging inside large loops; console.log.
7. New jobs or external calls without metrics, timeouts or alerting.
8. High-cardinality metric labels; health checks that do expensive or external work.
9. New helpers that duplicate existing ones (name the existing one).
10. Speculative options, flag-parameter functions, dead code, misleading comments.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- Report a speed finding only on code you classified as hot in item 1, with its cost × frequency.
- For item 9, show the search you ran for existing helpers.

OUTPUT:
A table: # | verdict | file:line | evidence. Then the top 3 risks ranked by production
impact, and for each FOUND a test or measurement that would prove it.
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Micro-optimising rare code | Effort with no effect; riskier diffs | Classify first; review speed only on hot paths |
| "Add more logs" as the fix | Floods logs; may leak data | Structured, once, with ids, at the handler |
| Approving a job with no metrics | You learn it failed from a customer | Duration, failures, queue depth, an alert |
| Treating duplication as a style nit | Two helpers drift; bugs get fixed in one | Reuse; delete the copy |
| Letting R-PERF run first | Fast wrong code is still wrong | Run it last, after correctness and safety |

---

## Questions to Test Yourself

1. Why must every changed function be classified before any speed finding?
2. Name three costs AI code adds to every-request middleware.
3. Why is log-and-rethrow at every layer harmful?
4. What makes a metric label dangerous, and what should you label by instead?
5. Give two maintainability problems a test suite will never catch.

---

## Related

- [backend-fundamentals/08-logging-and-observability/](../../backend-fundamentals/08-logging-and-observability/) — logging, correlation ids, metrics in full.
- [Async Code and Promise.all](03-async-and-promise-all.md) — event-loop blocking and timeouts.
- [Database Queries and SELECT](04-database-queries-and-select.md) — query cost, the other half of speed.
- [How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md) — over-engineering and duplicated helpers.
- [The Master Review Prompt](01-the-master-review-prompt.md) — when R-PERF is skipped.
