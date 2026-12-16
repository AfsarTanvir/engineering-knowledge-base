# Understanding an Unfamiliar Codebase

Your lead assigns you a bug in the notifications module of `saas-api`, a
folder you have never opened. An agent can read every file in it in a minute
and give you a tidy summary.

The summary will be fluent and mostly right. The danger is the part that is
wrong, because it sounds exactly as confident as the rest. This file is about
using the agent as a fast guide while you check the claims that matter.

> **📌 In one line:** let the agent read and summarise, make it cite `file:line`
> for every claim, and open those lines yourself before you build on them.

## Table of Contents

1. [Start Read-Only](#start-read-only)
2. [The Onboarding Questions](#the-onboarding-questions)
3. [Tracing a Request End to End](#tracing-a-request-end-to-end)
4. [Agent Explanations Can Be Wrong](#agent-explanations-can-be-wrong)
5. [Verifying an Answer Yourself](#verifying-an-answer-yourself)
6. [Keep What You Learned](#keep-what-you-learned)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## Start Read-Only

Understanding code needs no edits, so start in **plan mode**: a permission mode
in which Claude Code can read and search but not change files. Press
`Shift+Tab` until the mode indicator shows it, or start the session with
`claude --permission-mode plan`, on a clean `git status`. You cannot approve
an edit by accident while you are still learning what the code does (see
[Permissions and Modes](../02-setup-and-first-session/03-permissions-and-modes.md)).

For broad searches, Claude Code has a built-in read-only **subagent** (a
helper with its own separate context) called `Explore`. Ask for it in plain
English: "use the Explore subagent to find every place we send email". Only
its summary comes back, so your context stays clean
([Subagents](../06-customising-your-agent/05-subagents.md)).

---

## The Onboarding Questions

Ask in roughly this order: big picture first, details later. Each answer
gives you the words you need for the next question.

| Question | Why ask it |
|---|---|
| "What does this project do, and what are its main folders?" | Gives you a map |
| "How do I run it, its tests, and the worker locally?" | You need a check to run |
| "What happens between an HTTP request arriving and a response leaving?" | The skeleton every feature hangs on |
| "Where are auth and tenant scoping enforced?" | The rules you must not break |
| "Which conventions does this code follow that a newcomer would break?" | Naming, layering, error style |
| "What does `git log` say changed in `app/notifications/` recently?" | Context for your bug |

```text
❌ WEAK
explain the notifications module
```

```text
✅ STRONG
I am new to this repo and must fix a bug in app/notifications/.
Explain how a notification is created, queued and delivered.
- Cite file:line for every claim.
- Separate "I read this in the code" from "I am inferring this".
- List anything you could not find instead of guessing.
Do not edit anything.
```

The strong prompt asks for **evidence**. A model produces likely-sounding text,
not looked-up facts (see
[How LLMs Work](../01-foundations/02-how-llms-work-just-enough.md)). A
`file:line` reference turns a claim into something you can check in seconds.

> **💡 Tip:** type `@` to mention a file or folder, such as `@app/notifications/`,
> so the agent reads the place you meant instead of searching for it.

---

## Tracing a Request End to End

The most useful single question about a backend is "what happens to one
request, step by step?". Pick a real endpoint and ask for the full path.

```text
✅ STRONG
Trace POST /projects/:id/tasks from the route definition to the database
write and any job it enqueues. For each step give the file:line, what it
does, and what happens if it fails. Then draw it as a Mermaid sequence diagram.
```

```text
(illustrative session excerpt, shortened)
1. start/routes.ts:88 — TasksController.store; group uses auth() + tenant()
2. app/middleware/tenant_middleware.ts:12 — loads the company, sets ctx.tenant
3. app/controllers/tasks_controller.ts:41 — validates with createTaskValidator
4. app/services/task_service.ts:23 — checks the project is in ctx.tenant,
   inserts the task inside a transaction
5. app/services/task_service.ts:37 — enqueues 'notify-assignee'
6. workers/notifications_worker.ts:19 — sends the email; BullMQ retries 3 times
Not found: I could not see where a failed notification is logged.
```

```mermaid
sequenceDiagram
    participant C as Client
    participant A as Routes + TasksController
    participant S as TaskService
    participant DB as PostgreSQL
    participant Q as BullMQ
    participant W as Worker
    C->>A: POST /projects/:id/tasks (auth, tenant)
    A->>S: validated payload
    S->>DB: INSERT task (transaction)
    S->>Q: add notify-assignee
    A-->>C: 201 Created
    Q->>W: job
    W->>W: send email, retry on failure
```

That is a map you can verify one step at a time. The "Not found" line is a
real gap or a place the agent did not look, and both are worth knowing.

---

## Agent Explanations Can Be Wrong

Here is a realistic failure. You ask where tenant scoping is enforced:

```text
(illustrative session excerpt)
Tenant scoping is enforced by middleware.tenant(), which is applied to all
authenticated routes in start/routes.ts.
```

It sounds right, and most of it is. You open `start/routes.ts` and find this:

```ts
router.group(() => {
  router.get('/projects/:id/tasks', [TasksController, 'index'])
  router.post('/projects/:id/tasks', [TasksController, 'store'])
}).use([middleware.auth(), middleware.tenant()])

// Added later for the mobile app — auth, but no tenant middleware
router.group(() => {
  router.get('/mobile/tasks/:id', [MobileTasksController, 'show'])
}).use(middleware.auth())
```

"All authenticated routes" was a generalisation from the first group. The
second group has no tenant middleware, which may be a bug in itself (see
[ownership and multi-tenancy](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-1.md)).
If you had built your fix on "tenant scoping is everywhere", you could have
shipped a data leak.

Why this happens: the agent reads some of the code, finds a strong pattern and
assumes the rest follows it. Words like "all", "always", "never" and "every"
in an answer are claims about code it may not have read.

> **⚠️ Warning:** be most suspicious of explanations about security, money and
> data deletion. That is where a confident generalisation costs the most.

---

## Verifying an Answer Yourself

You do not need to verify everything. Verify the claims your work depends on.

| Way to check | Example | Strength |
|---|---|---|
| Open the cited line | Click `tenant_middleware.ts:12` in VS Code | Quick, catches most errors |
| Search for the exceptions | `grep -n "middleware.auth()" start/routes.ts` | Catches "all/every" claims |
| Ask for the counter-case | "List every route that does NOT use tenant()" | Makes the agent look again |
| Run it | Send the request with `curl`, watch the log | Proves runtime behaviour |
| Read the test | Find the test that covers it, if any | Shows intended behaviour |

Use the `!` prefix to run a shell command inside the session. The output goes
into the conversation, so you and the agent look at the same evidence:

```text
> !grep -n "middleware.auth()" start/routes.ts
```

> **📌 Remember:** an agent's explanation, even a corrected one, is a
> hypothesis with references. It becomes knowledge when you have read the
> referenced code and it matches.

---

## Keep What You Learned

The understanding now lives in a context window that `/clear` will empty.
Keep it in two places:

1. **Your own notes**, written by you, in the roadmap's
   [knowledge base template](../../doc/career-roadmap.md#knowledge-base-entry-template).
2. **Project memory**: a gotcha every session should know ("the mobile routes
   skip tenant middleware") belongs in `CLAUDE.md`. See
   [Project Memory with CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md).

Then explain the request flow out loud, without the agent. If you cannot, read
the files again. The One Rule, "never merge code you cannot explain", starts
with the code you are about to change.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Asking "explain this repo" in one go | You get a vague tour of everything | Ask big picture, then one flow at a time |
| Accepting answers without `file:line` | Nothing to check, so nothing gets checked | Require a reference for every claim |
| Trusting "all", "every", "always" | Often a generalisation from a few files | Ask for the exceptions and grep for them |
| Leaving the understanding in the session | `/clear` throws it away | Write your own notes; add gotchas to CLAUDE.md |
| Letting the agent replace your reading | You can't review code you never understood | Read the key files yourself after the tour |

---

## Questions to Test Yourself

1. You are new to a repo. Write the first three prompts you would send, in
   order, and say why that order.
2. The agent says "every job in this repo is idempotent". How do you check
   that claim in under five minutes?
3. Why does asking the agent to separate "read in the code" from "inferring"
   change the quality of its answer?
4. A traced flow has a step with no `file:line`. What are the two possible
   reasons, and what do you do?
5. You found that one route group lacks tenant middleware. List the three
   things you do next, and which one involves the agent.

---

## Related

- [Building a Feature — Part 1](02-building-a-feature-part-1.md) — exploring
  before planning, on a real ticket.
- [Debugging with an Agent](03-debugging-with-an-agent.md) — the same
  "prove it with evidence" habit, applied to a bug.
- [The Agent Loop and Tools](../01-foundations/03-the-agent-loop-and-tools.md)
  — what the agent can and cannot see while it reads your repo.
- [Request Lifecycle](../../backend-fundamentals/03-request-lifecycle/) — the
  route → middleware → controller path you are tracing.
- [The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md) —
  explanations and code get the same scepticism.
