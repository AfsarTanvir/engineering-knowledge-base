# Debugging with an Agent

Since yesterday's deploy, opening some tasks shows "Something went wrong". You
tell the agent "tasks are broken, fix it". Thirty seconds later it has added a
`?.` somewhere, the error is gone from the log, and you cannot tell whether the
bug is fixed or hidden.

An agent debugs well when it gets what a good engineer needs: the error, the
logs, a reproduction and what changed. It debugs badly when it may change code
before it knows the cause. This file is about forcing the right order.

> **📌 In one line:** give it the evidence, make it list hypotheses and prove
> one, only then fix — and stop the moment it starts guessing in a loop.

## Table of Contents

1. [Give It the Evidence](#give-it-the-evidence)
2. [Reproduce Before Anything Else](#reproduce-before-anything-else)
3. [Hypotheses Before Fixes](#hypotheses-before-fixes)
4. [Proving the Root Cause](#proving-the-root-cause)
5. [The Fix That Hides the Symptom](#the-fix-that-hides-the-symptom)
6. [Recognising a Fix Loop](#recognising-a-fix-loop)
7. [Breaking Out of the Loop](#breaking-out-of-the-loop)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Give It the Evidence

The agent cannot see your log dashboard, the tickets or yesterday's deploy.
Collect four things before you start:

| Evidence | For this bug |
|---|---|
| The exact error and stack trace | `TypeError: Cannot read properties of null (reading 'companyId')` |
| Logs around it, with a request id | One structured log line, below |
| Steps to reproduce | `GET /projects/41/tasks/9001` as a user of company 7 → 500 |
| What changed | Yesterday's deploy: commit range `3f1d0aa..a41c9e2` |

```json
{"level":50,"time":"2026-11-03T09:14:22.481Z","requestId":"req-8f2c","userId":233,"msg":"Unhandled error",
 "err":{"type":"TypeError","message":"Cannot read properties of null (reading 'companyId')",
 "stack":"TypeError: ...\n    at TaskPolicy.view (app/policies/task_policy.ts:14:31)\n    at ..."}}
```

```text
❌ WEAK
tasks page is broken for some users, fix it
```

```text
✅ STRONG
Bug: some users get a 500 opening a task since yesterday's deploy.
Error and log line below. Repro: GET /projects/41/tasks/9001 as user 233
(company 7). Deployed range: 3f1d0aa..a41c9e2.
Do NOT change code yet. Explain the stack trace, then list possible causes,
ranked, with the evidence that would confirm or rule out each.
<pasted log line>
```

For a quick one-off read, pipe a log export in:
`grep req-8f2c exported-logs.json | claude -p "Explain this error"`.

> **⚠️ Warning:** production logs can contain emails, tokens and customer
> data. Redact before you paste or pipe them into the conversation.

---

## Reproduce Before Anything Else

A bug you cannot reproduce, you cannot prove fixed. The best reproduction is
a **failing automated test**: a check the agent can rerun after every change.

```text
Write an integration test reproducing this: a company-7 user requests task
9001 and must not get a 500. Run it; it should fail with the same TypeError.
```

If the test passes, you have not reproduced the bug: the test data differs
from production in some way that matters. Find out how before going further.

---

## Hypotheses Before Fixes

Left alone, an agent latches onto its first idea. Ask for several, each with
the evidence that would rule it in or out:

```text
(illustrative session excerpt)
1. The project row is missing or filtered out, so the policy gets null.
   Check: does project 41 exist? Did the deploy change how projects load?
2. Task 9001 has project_id NULL (CSV import?). Check: select it.
3. A race: the project is deleted mid-request. Check: is it reproducible
   every time? (Your repro says yes, which argues against.)
```

Check each with **read-only** evidence against your local copy of the data:

```text
> !psql saas_api_dev -c "select id, project_id from tasks where id = 9001"
   id  | project_id
 ------+------------
  9001 |         41
> !psql saas_api_dev -c "select id, company_id, deleted_at from projects where id = 41"
  id | company_id |       deleted_at
 ----+------------+------------------------
  41 |          7 | 2026-10-28 16:02:11+00
```

Hypothesis 2 is out. Project 41 is soft-deleted (archived), and `git log
3f1d0aa..a41c9e2` shows "feat(projects): soft-delete projects": hypothesis 1.

---

## Proving the Root Cause

A strong lead is still a guess. Make the agent show you the exact line of
code and the exact path:

```text
(illustrative session excerpt)
Root cause: a41c9e2 added whereNull('deleted_at') to ProjectRepository.find()
(app/repositories/project_repository.ts:22). TaskPolicy.view (task_policy.ts:12)
calls find(task.projectId) and reads .companyId with no null check, so every
task in an archived project throws. Users reach them from old email links.
```

Verify it by reading those two lines, and by a prediction that could have
failed: the same test with a project that is *not* archived should pass. It
does. The cause is proved, and only now does anyone change code.

> **📌 Remember:** a root cause is proved when you can say which line, why it
> fails, and you made a prediction from that explanation that came true.

---

## The Fix That Hides the Symptom

The fastest change that makes the error disappear is usually wrong:

```ts
// ❌ BROKEN: the crash is gone, the bug is not
const project = await this.projects.find(task.projectId)
return project?.companyId === user.companyId
```

Users now get a 403 for their own company's task. Worse, every other caller
of `find()` that expects archived projects is still broken, just silently.
Behaviour for archived projects is a product decision, so ask. Here the answer
is "tasks in archived projects return 404".

```ts
// ✅ FIXED: ownership is checked against the real row, archived or not
const project = await this.projects.findIncludingDeleted(task.projectId)
if (!project || project.companyId !== user.companyId) return false
// controller: if project.deletedAt → 404, covered by the reproduction test
```

Then ask the agent to find every other caller of `find()` the soft-delete
commit may have broken. That search prevents the next six tickets.

---

## Recognising a Fix Loop

A **fix loop** is when the agent changes code, a check fails, it changes
something else, another check fails, and so on. Each step looks reasonable,
but nothing gets closer to the cause. Typical signs:

- The same error, or the same test, fails three times in a row.
- "Let me try a different approach" appears again and again.
- It edits files that have nothing to do with the bug.
- It adds `try/catch`, `?.`, `as any`, retries or longer timeouts.
- It changes or skips a test "to match the new behaviour", and the diff keeps
  growing past what you can explain.

The cause is almost always a missing fact about data, environment or intent.
More attempts in the same context will not supply it.

---

## Breaking Out of the Loop

| Step | Claude Code action | What it does |
|---|---|---|
| 1. Stop | Press `Esc` | Interrupts mid-turn, keeps what is done so far |
| 2. Undo | `Esc Esc` or `/rewind` | Restore code and conversation to before the loop |
| 3. Reset | `/clear` | Start a new conversation with an empty context |
| 4. Restate | A new prompt with what you learned | Gives it the missing fact |

Checkpoints do not undo shell side effects such as database changes, so check
`git status` and your local database after a rewind
([checkpointing docs](https://code.claude.com/docs/en/checkpointing)).

The restated prompt is where the value is. Include what is now **known**:

```text
✅ STRONG (after /clear)
Bug: 500 in TaskPolicy.view for tasks in soft-deleted projects.
Known: root cause is ProjectRepository.find() filtering deleted_at
(commit a41c9e2). Ruled out: null project_id, race condition.
Decision: archived → 404. Failing test: tests/integration/tasks/show_archived.spec.ts.
Make that test pass without modifying it. Show me the plan first.
```

> **💡 Tip:** restated twice and still looping? You are both missing
> something. Debug by hand for ten minutes, or ask a teammate.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| "Fix it" with no error or repro | The agent guesses the symptom and patches it | Paste error, logs, repro and what changed |
| Fixing before reproducing | You cannot tell fixed from hidden | A failing test first |
| Accepting the first hypothesis | Agents latch onto their first idea | Ask for several, with evidence for each |
| Accepting `?.` or `try/catch` as a fix | Turns a loud bug into a silent one | Ask "why was it null?" until you know |
| Letting a loop run "a few more tries" | Each try adds noise to the context | `Esc`, `/rewind`, `/clear`, restate |

---

## Questions to Test Yourself

1. Name the four pieces of evidence you gather before prompting, and what the
   agent does badly without each one.
2. Your reproduction test passes on the first run. What does that tell you, and
   what do you do next?
3. Why is `project?.companyId === user.companyId` worse than the crash it
   replaced?
4. Describe a prediction that would prove the soft-delete root cause, and one
   result that would disprove it.
5. The agent has changed four files and the test still fails. List your next
   four actions in Claude Code, in order.

---

## Related

- [Tests and TDD with an Agent](04-tests-and-tdd-with-an-agent.md) — the
  failing test as the agent's feedback loop.
- [Logs, Disks and Debugging — Part 2](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-2.md)
  — the triage runbook for when the bug is on the server.
- [Structured Logging](../../backend-fundamentals/08-logging-and-observability/02-structured-logging.md)
  — the request ids and fields that make logs useful evidence.
- [How AI Code Goes Wrong](../05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)
  — swallowed errors and symptom patches.
