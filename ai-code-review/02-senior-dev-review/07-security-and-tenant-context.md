# Security and Tenant Context

The agent adds "export my tasks as CSV" to `saas-api`: the controller enqueues a
BullMQ job, and the worker calls the existing `exportTasks()`, which reads the
company id from request context. The HTTP tests are scoped. In the worker the
context is empty, the `if (companyId)` filter is skipped, and the first customer
to click "export" gets every company's tasks by email. The general security
prompt saw `auth` and a tenant filter in the controller, and passed it.

The costliest multi-tenant bug is a query without the right `company_id`. AI
code produces it in ways a quick read misses: the id comes from the body, the
scope is optional, or the context it relies on does not exist where it runs.

> **📌 In one line:** the tenant id comes only from the authenticated context,
> every query is scoped by it, and anything that leaves the request (a job, a
> log line, a cache key) carries it explicitly instead of hoping a context
> object follows.

## Table of Contents

1. [The Generic Security Pass, Briefly](#the-generic-security-pass-briefly)
2. [Where the Tenant Comes From](#where-the-tenant-comes-from)
3. [Every Query Scoped](#every-query-scoped)
4. [Tenant Context Outside the Request](#tenant-context-outside-the-request)
5. [Authz, Validation and Secrets on New Endpoints](#authz-validation-and-secrets-on-new-endpoints)
6. [The Checklist](#the-checklist)
7. [Prompt R-SEC](#prompt-r-sec)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## The Generic Security Pass, Briefly

[Security of AI-Generated Code](../../agentic-coding/05-reviewing-ai-code/03-security-of-ai-generated-code.md)
covers IDOR, injection, secrets, insecure defaults and invented packages, with
a six-point pass for every diff. Run it too. This pass goes deeper on
**tenant context**: where it comes from and where it gets lost.

---

## Where the Tenant Comes From

**❌ MISSED** by the general prompt:

```ts
async store({ request, auth }: HttpContext) {
  auth.getUserOrFail()                                  // authenticated: tick
  return Task.create(request.all())                     // companyId, projectId, status...
}                                                       // all chosen by the client
```

Three bugs in one line. The client chooses `companyId`, so it can write into
another tenant. **Mass assignment** lets it set `status`, `createdBy` or any
column. And `projectId` is never checked: a task in *my* company can point at
*another* company's project, and then appears in queries that join through it.

**✅ CAUGHT** by items 1, 2 and 3:

```ts
async store({ request, auth }: HttpContext) {
  const user = auth.getUserOrFail()
  const data = await request.validateUsing(createTaskValidator) // allowed fields only
  const project = await Project.query()
    .where('id', data.projectId).where('company_id', user.companyId).firstOrFail() // 404
  return Task.create({ ...data, projectId: project.id, companyId: user.companyId, createdBy: user.id })
}
```

A client value may **select** among tenants the user belongs to (a header
checked against a membership row), never **establish** one, and every foreign id
in the body is cross-tenant until proven otherwise ([Where the Tenant Comes From](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md#where-the-tenant-comes-from),
[API3 — Object Property Level Authorization](../../backend-fundamentals/11-api-security/01-owasp-top-10-for-apis.md#api3--broken-object-property-level-authorization)).

---

## Every Query Scoped

IDOR / BOLA is the classic: `Invoice.findOrFail(params.id)` behind `auth`. The
reviewer must check **every** query in the diff, not just `show`:

| Where AI code drops the scope | What to look for |
|---|---|
| Updates and deletes | `Task.query().where('id', id).update(...)` with no `company_id` |
| Bulk endpoints | `whereIn('id', body.ids)`: ids from another tenant are modified |
| Lists, counts, exports, search | A new filter replaced the tenant filter instead of adding to it |
| Optional scope | `if (companyId) query.where(...)`: a missing tenant means *all* tenants |
| Fetch then check | `findOrFail(id)` then `if (task.companyId !== ...)`: easy to forget on the next endpoint; scope in the query and return 404 |
| Raw SQL and reports | `db.rawQuery` with no `company_id = ?` |
| Unique checks | "Name already taken" checked across all companies leaks that a name exists |

A missing scope should **fail closed**: a repository or base query that throws
without a company id, plus row-level security if the team uses it ([Defence in Depth](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md#defence-in-depth-three-layers),
[Authorize in the Query](../../backend-fundamentals/06-authorization/01-authn-vs-authz.md#advanced-authorize-in-the-query-not-after-the-fetch)).

---

## Tenant Context Outside the Request

`AsyncLocalStorage` makes the request id, and often the tenant, available deep
in services without passing it around
([Correlation IDs](../../backend-fundamentals/08-logging-and-observability/03-correlation-ids-and-tracing.md#implementation-middleware-asynclocalstorage-child-logger)).
It follows `await`s and timers *inside the same request*, and nowhere else.

**❌ MISSED** (the export from the opening):

```ts
// service: relies on ambient context, and the scope is optional
const companyId = requestContext.getStore()?.companyId
const query = Task.query()
if (companyId) query.where('company_id', companyId)

// controller
await exportQueue.add('export-tasks', { requestedBy: user.id })
```

A BullMQ job is serialised into Redis and run by a worker, usually another
process. Nothing from the request survives except `job.data`. The store is
empty, the `if` skips the filter, and the export contains every tenant.

**✅ CAUGHT** by items 6 and 7:

```ts
await exportQueue.add('export-tasks', {
  companyId: user.companyId, requestedBy: user.id, requestId: currentRequestId(),
})
// worker: the tenant comes from the payload, and the service requires it
await requestContext.run({ requestId: job.data.requestId, companyId: job.data.companyId }, () =>
  exportTasks(job.data.companyId, job.data.requestedBy))   // exportTasks(companyId: number, ...)
```

Review points for anything that leaves the request:

- **Jobs carry `companyId` explicitly**; the worker scopes every query with it
  and re-checks that payload ids belong to that company.
- **Scheduled jobs have no tenant at all**: a cron job loops over companies on
  purpose, scoping each iteration.
- **No module-level "current tenant".** `let currentCompanyId` set by middleware
  is shared by all concurrent requests: B overwrites it while A awaits a query.
- **Logs carry the context, not the data**: `request_id`, `company_id`,
  `user_id` on every line (a child logger), never bodies, tokens, passwords,
  `Authorization` headers or personal data such as emails
  ([What Must Never Be Logged](../../backend-fundamentals/08-logging-and-observability/01-logging-basics.md#what-must-never-be-logged)).
- **Cache keys carry the tenant too** ([Caching](06-caching.md)).

---

## Authz, Validation and Secrets on New Endpoints

- **Authentication and function-level authorization**: the route is in the
  `auth` group, and a `member` cannot call a new admin action just by knowing the
  URL; the check is a permission or policy, not a hidden button ([API5](../../backend-fundamentals/11-api-security/01-owasp-top-10-for-apis.md#api5--broken-function-level-authorization),
  [RBAC](../../backend-fundamentals/06-authorization/02-rbac.md)).
- **Validation**: types, lengths, enums, a `perPage` maximum, file size and
  type. It is not authorization: a valid `projectId` can be someone else's.
- **Secrets**: none in code, tests or fixtures; new env vars validated at
  startup; nothing secret in error responses
  ([Secrets and Configuration](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md)).

---

## The Checklist

1. **The tenant id comes from the authenticated user or a verified membership**, never body, query or header alone. *A client-set tenant is a cross-tenant write.*
2. **Input passes through a validator that picks allowed fields** (no `request.all()` into a model). *Mass assignment sets `companyId`, `status`, `role`.*
3. **Every foreign id in the input is checked to belong to the tenant.** *A task can point at another company's project.*
4. **Every query (read, update, delete, bulk, count, export, raw SQL) is scoped by tenant.** *One unscoped query is IDOR.*
5. **A missing tenant fails closed**: no optional `if (companyId)` scope. *Missing scope means all tenants.*
6. **Jobs carry `companyId` (and `requestId`) in the payload; workers re-scope and re-check.** *Request context does not cross into a worker.*
7. **No module-level or global "current tenant" or "current user".** *Concurrent requests overwrite it.*
8. **New code logs `request_id`, `company_id`, `user_id`, and no secrets or PII.** *Logs are for debugging, not a second database of personal data.*
9. **Every new route has authentication and a permission or policy check.** *Logged in is not allowed.*
10. **Inputs are validated for type, size and range.** *Unbounded input is a resource and injection risk.*
11. **No secrets in code, tests, fixtures or error responses; new config is validated at startup.** *Leaks live forever in git.*
12. **A test proves the denied case**: another tenant's user gets 404 on read, update and delete. *Agent tests cover only the owner.*

---

## Prompt R-SEC

```text
ROLE: You are a senior backend reviewer reviewing security in a multi-tenant SaaS API.
GOAL: Find every way a user can read or change another company's data, or act beyond their role.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (auth middleware, tenant resolver, policies, workers)
- Schema / data model: {{schema}}          (which tables have company_id)
- Project conventions: {{conventions}}      (e.g. CLAUDE.md; how the tenant is resolved)

SCOPE: Review ONLY security and tenant isolation. Ignore style and performance. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Tenant id taken from body, query or header instead of the authenticated context.
2. request.all() or unvalidated input passed to create/update/merge (mass assignment).
3. Foreign ids in input (projectId, assigneeId...) not checked to belong to the tenant.
4. Any query (read, update, delete, bulk, count, export, raw SQL) without a tenant scope.
5. Optional tenant scope (if (companyId) ...) or any path where a missing tenant means all.
6. Jobs enqueued without companyId in the payload; workers relying on request context.
7. Module-level or global mutable state holding the current tenant or user.
8. Logs missing request_id/company_id, or containing bodies, tokens, passwords or PII.
9. New routes without authentication or without a permission/policy check.
10. Missing input validation (types, lengths, enums, page size, file size/type).
11. Secrets in code, tests or responses; new config not validated at startup.
12. No test where another company's user is denied (404) on each new endpoint.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- For items 4 and 6, list every query and every enqueue you checked.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | verdict | file:line | evidence. Then the top 3 risks ranked by severity
(cross-tenant first), and for each FOUND a test that would prove it.
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Seeing `auth` and a tenant filter in `show` and stopping | Updates, bulk, exports and jobs have their own queries | Check every query in the diff |
| Trusting `companyId` because the front end sends the right one | Anyone can edit a request | Derive it from the session or membership |
| Assuming request context reaches the worker | The job runs from serialised data, often in another process | Put `companyId` in the payload |
| Validating the shape of `projectId` only | A valid id can belong to another tenant | Look it up scoped by tenant |
| Testing only the owner's happy path | The leak is in the denied case | A cross-tenant test per endpoint ([Testing for Tenant Leaks](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md#testing-for-tenant-leaks)) |

---

## Questions to Test Yourself

1. `Task.create(request.all())` sits behind `auth`. Name three things a client can do with it.
2. Why is `if (companyId) query.where('company_id', companyId)` worse than no filter at all?
3. A service reads the tenant from `AsyncLocalStorage`. Why does only the worker leak?
4. What must a job payload contain, and what must the worker still re-check?
5. Why is `let currentCompanyId` in a module a cross-tenant bug even with perfect queries?
6. Which test proves item 4, and which user should it log in as?

---

## Related

- [Security of AI-Generated Code](../../agentic-coding/05-reviewing-ai-code/03-security-of-ai-generated-code.md) — the generic pass this file builds on.
- [Multi-Tenancy — Part 2](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md) — isolation models, defence in depth, tenant leak tests.
- [OWASP Top 10 for APIs](../../backend-fundamentals/11-api-security/01-owasp-top-10-for-apis.md) — BOLA, property-level and function-level authorization.
- [Writing Reliable Workers — Part 1](../../caching-and-background-jobs/03-background-jobs/03-writing-reliable-workers-part-1.md#carrying-the-request-id-end-to-end) — carrying ids into jobs.
- [Security Logging — Part 1](../../cybersecurity/06-detection-and-response/01-security-logging-and-monitoring-part-1.md) — what to log for security, and what not to.
- [API and Regression Checklists](../03-sqa-test-review/05-api-and-regression-checklists.md) — the auth matrix from the testing side.
