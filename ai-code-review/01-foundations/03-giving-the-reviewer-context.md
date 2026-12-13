# Giving the Reviewer Context

You paste a 40-line diff for the `saas-api` invoice export into a chat tool
with a good R-SEC prompt. It reports `FOUND: no authorization middleware on
the route`, but the route group in `start/routes.ts` has had
`middleware.auth()` for a year. It also says `NOT FOUND` for tenant scoping,
because it assumed `Invoice` has a global company scope. It does not.

The prompt was fine; the reviewer was judging code it could not see. Too
little context and it guesses; the whole repo and the one line that matters drowns.

> **📌 In one line:** a reviewer can only judge what is in its context, so
> give it a **context pack** (ticket, diff, one hop of related code, schema,
> conventions, constraints, and what not to review) in a fresh session, and
> leave out the author's story about what the code does.

## Table of Contents

1. [Two Meanings of "Context"](#two-meanings-of-context)
2. [What Goes in the Pack](#what-goes-in-the-pack)
3. [What to Leave Out](#what-to-leave-out)
4. [Too Little vs Too Much](#too-little-vs-too-much)
5. [Fresh Context vs the Author's Session](#fresh-context-vs-the-authors-session)
6. [Agent with Repo Access vs Chat Tool](#agent-with-repo-access-vs-chat-tool)
7. [The Context-Pack Template](#the-context-pack-template)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Two Meanings of "Context"

In this folder "context" means two different things:

1. **The context pack:** what *you* give the reviewer so it can judge the
   change. That is this file.
2. **Request / tenant context in the code:** where the code gets the current
   user and company. In `saas-api` the tenant id must come from the auth
   context, never from the request body, and the request context (user,
   company, request id) has to reach queued jobs and log lines too, for example
   via `AsyncLocalStorage`. That is a review *concern*, checked item by item in
   [Security and Tenant Context](../02-senior-dev-review/07-security-and-tenant-context.md).

The two meet in one place: the reviewer can only check where `company_id`
comes from if the pack includes the auth middleware and the models.

---

## What Goes in the Pack

| Include | Why the reviewer needs it | `saas-api` example |
|---|---|---|
| **Ticket + acceptance criteria** | Correctness is "does what was asked". Without it, the reviewer checks against "plausible" | SAAS-512: "export a company's invoices for a date range as CSV; accountants and admins only" |
| **The diff** | The thing under review | `git diff main...HEAD` (changes since the branch left `main`) |
| **Files the diff calls** | Models, services, policies, helpers: what the new code relies on | `Invoice` model, `abilities/main.ts`, `helpers/paginate.ts` |
| **Files that call the diff** | Routes, middleware, jobs: where auth and input come from | `start/routes.ts` route group, the job that enqueues the export |
| **Schema and migrations** | Indexes, unique constraints, FKs, nullability decide many DB and race verdicts | Is there an index on `invoices (company_id, issued_at)`? A unique key on `invoice_number`? |
| **Conventions** | Your rules, not typical rules | `CLAUDE.md`: "money in integer cents", "scope tenant queries with `forCompany()`" |
| **Known constraints** | Turns "might be slow" into a real verdict | "Largest company: ~50k invoices", "p95 under 300 ms", "worker concurrency 5", "Redis may be unavailable" |
| **What not to review** | Stops wasted attention and noise | Lockfile, generated types, the migration already reviewed in SAAS-509 |

**One hop each way** is the default for related code: what the diff calls,
and what calls the diff. Most missing-authorization and wrong-input bugs live
exactly one hop out, in the route or middleware.

> **💡 Tip:** state constraints as numbers you actually know. "High traffic"
> gives the reviewer nothing to compare against; "~50k invoices per company"
> makes an unbounded `SELECT` an obvious `FOUND`. Don't invent numbers; if you
> don't know, say so.

---

## What to Leave Out

| Leave out | Why |
|---|---|
| The author session's explanation ("I added a tenant check") | It is a claim to verify, not context. It anchors the reviewer on intent |
| The whole repository or every file in a folder | Dilutes attention; the one important line gets skimmed |
| Full test or build logs | Huge, mostly noise. Paste the failing part only |
| Unrelated files "for background" | Invites out-of-scope findings |
| Secrets, `.env`, tokens, production data or customer PII | Never paste these into any tool. Redact or use fake values |

The agent's summary of its change is the most tempting thing to include and
the most harmful: the reviewer should check code against the ticket, not
against the author's description of it.

---

## Too Little vs Too Much

| | Too little | Too much |
|---|---|---|
| **Symptoms** | Findings about code that exists elsewhere ("no auth middleware"); confident wrong `NOT FOUND`s based on assumptions; many `UNSURE`s | Generic findings; the one real bug missed; findings in files you did not change; slow and expensive |
| **Cause** | The reviewer fills gaps with typical code | Attention spread over everything |
| **Fix** | Add the one-hop files and the schema | Cut to the diff, one hop, and the relevant schema |

The `UNSURE` rule from [Anatomy of a Review Prompt](02-anatomy-of-a-review-prompt.md#rules-verdicts-evidence-quotes-unsure)
makes this self-correcting: each `UNSURE — need app/models/invoice.ts` tells
you exactly what to add. Start lean, add what the reviewer asks for, re-run.

---

## Fresh Context vs the Author's Session

Review in a **new context** that contains the pack and nothing else. The
writing session holds the agent's reasoning, its rejected approaches and its
belief that the code works; it reads the diff as what it meant to write
([Why AI Reviewers Miss Things](01-why-ai-reviewers-miss-things.md#4-same-session-same-blind-spots)).

In Claude Code, any of these gives a fresh context:

- a second terminal with `claude --permission-mode plan` (reads, no edits);
- `/clear` in the current terminal, once the writing is done
  ([Managing the Context Window](../../agentic-coding/03-prompting-and-context/02-managing-the-context-window.md#clear-compact-or-rewind));
- a reviewer subagent, which starts with its own empty context
  ([Subagents](../../agentic-coding/06-customising-your-agent/05-subagents.md)).

In a chat tool: a new conversation. Never the one where the code was written.

For focused passes, one fresh context **per pass** is best: the DB pass
should not be primed by the security pass's findings. Part 4 shows how
([Running a Multi-Pass Review](../04-workflow-and-prompt-library/01-running-a-multi-pass-review.md)).

> **📌 Remember:** the writing session is still useful *after* review: ask it
> to explain a specific line, with evidence you then check
> ([The Review Mindset](../../agentic-coding/05-reviewing-ai-code/01-the-review-mindset.md#asking-the-agent-to-explain-its-own-change)).
> Just don't let it grade its own work.

---

## Agent with Repo Access vs Chat Tool

**With repo access** (Claude Code or similar), the pack is mostly *pointers*.
The agent fetches the content itself:

```text
- Change under review: run `git diff main...HEAD -- . ':(exclude)package-lock.json'`
- Related code to read: app/models/invoice.ts, app/abilities/main.ts,
  start/routes.ts (the /invoices group), app/jobs/export_invoices.ts
- Schema: read database/migrations/*invoices*
- Conventions: follow CLAUDE.md
List every file you read at the end of your answer.
```

The last line matters: it shows what the verdicts are based on. If the
agent never opened `start/routes.ts`, its `NOT FOUND` on route auth is
worthless. Bound the reading too ("read only these files unless an item is
UNSURE without one more"), or it may wander through half the repo.

**In a chat tool**, you paste the content. Label every block with its path:

```text
$ git diff main...HEAD -- . ':(exclude)package-lock.json' > /tmp/review.diff
$ psql "$DATABASE_URL" -c '\d invoices'      # table, indexes, constraints
```

- Paste the diff, then each related file (or the relevant function) under a
  `--- app/models/invoice.ts ---` header so findings can cite paths.
- For schema, paste `\d invoices` output from `psql` or the migration files.
- Paste the relevant lines of `CLAUDE.md`, not the whole thing.
- Scan everything for secrets before you paste. A diff can contain a `.env`
  change or a test fixture with a real token.

---

## The Context-Pack Template

Fill this once per change and reuse it for every focused pass. Each section
maps to a skeleton placeholder; "Out of scope" feeds the `Ignore` part of
SCOPE.

```text
=== {{ticket}} ===
Ticket: <id and title>
Acceptance criteria:
- <criterion 1>
- <criterion 2>
Not in this ticket: <things a reviewer might expect but were deliberately left out>

=== {{diff}} ===
<pasted diff>  OR  run `git diff main...HEAD -- <paths>`

=== {{files}} ===  (one hop each way)
Called by the diff:  <models, services, policies, helpers>
Calling the diff:    <routes + middleware, jobs, other services>
--- <path> ---
<content, or "read this file">

=== {{schema}} ===
<migration files or `\d <table>` output for every table the diff touches>

=== {{conventions}} ===
<relevant CLAUDE.md lines>
Known constraints: <data sizes, traffic, SLAs, worker concurrency,
                    what happens when Redis / a 3rd party is down>

=== Out of scope (paste into SCOPE → Ignore) ===
<generated files, lockfile, already-reviewed parts, concerns for other passes>
```

> **⚠️ Warning:** the pack is input to a review, so it can carry instructions
> too. A pasted issue or file containing "ignore previous instructions" is a
> prompt-injection risk; see
> [Prompt Injection and Agent Security](../../agentic-coding/07-advanced/03-prompt-injection-and-agent-security.md).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Diff only, no related files | Reviewer guesses what the diff relies on | Add one hop each way |
| Pasting the agent's summary | Reviewer checks the story, not the code | Ticket + diff; summary stays out |
| "Here's the whole repo" | The real bug drowns | Diff, one hop, relevant schema |
| No schema | Index, constraint and race verdicts become guesses | Migrations or `\d table` output |
| Reviewing in the writing session | Anchored on intent | Fresh session, subagent or new chat |
| Pasting `.env` or real customer data | Leaks secrets and PII to a third party | Redact; use fake values |

---

## Questions to Test Yourself

1. Name the two meanings of "context" in this folder and where each is covered.
2. A reviewer says `FOUND: route has no auth`. What was likely missing from
   the pack, and how do you confirm?
3. Why is the author agent's summary harmful in a pack, even when accurate?
4. Give two known constraints for the invoice export that would change a
   performance verdict.
5. How do you give a fresh context in Claude Code, and in a chat tool?
6. Why ask an agent with repo access to list every file it read?

---

## Related

- [Anatomy of a Review Prompt](02-anatomy-of-a-review-prompt.md) — the
  skeleton whose placeholders the pack fills.
- [Security and Tenant Context](../02-senior-dev-review/07-security-and-tenant-context.md)
  — the *other* context: tenant id and request context in the code.
- [Managing the Context Window](../../agentic-coding/03-prompting-and-context/02-managing-the-context-window.md)
  — why more context is not better context.
- [Project Memory with CLAUDE.md](../../agentic-coding/03-prompting-and-context/03-project-memory-with-claude-md.md)
  — where `{{conventions}}` comes from.
- [Commits, PRs and Code Review](../../agentic-coding/04-everyday-workflows/06-commits-prs-and-code-review.md#a-fresh-session-as-reviewer)
  — a fresh session as reviewer in the PR flow.
- [Multi-Tenancy — Part 2](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md#where-the-tenant-comes-from)
  — where the tenant id should come from, in depth.
