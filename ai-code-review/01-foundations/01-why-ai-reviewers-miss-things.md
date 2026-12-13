# Why AI Reviewers Miss Things

The agent finishes `GET /projects/:projectId/invoices` for `saas-api`. In the
same session you type "review this, check everything". It says the code is
clean and suggests JSDoc comments. You merge.

Two weeks later a customer sees another company's invoices, and the endpoint
takes eight seconds for your biggest client. Both bugs were in the twelve
lines the reviewer read. It missed them because of *how* you asked.

> **📌 In one line:** a single "check everything" prompt reports the most
> obvious things and stays silent about the rest, so reliability comes from
> layers (focused passes, a verdict for every item, verification, tests, and
> you), never from one perfect prompt.

## Table of Contents

1. [The Diff Both Reviews Saw](#the-diff-both-reviews-saw)
2. [Five Reasons One Prompt Misses Things](#five-reasons-one-prompt-misses-things)
3. [The Layered Defence](#the-layered-defence)
4. ["No Case Missed" Is a Goal, Not a Guarantee](#no-case-missed-is-a-goal-not-a-guarantee)
5. [❌ WEAK vs ✅ STRONG: the Same Diff Twice](#-weak-vs--strong-the-same-diff-twice)
6. [Common Mistakes](#common-mistakes)
7. [Questions to Test Yourself](#questions-to-test-yourself)
8. [Related](#related)

---

## The Diff Both Reviews Saw

Lines 12–24 of `app/controllers/invoices_controller.ts`:

```ts
async index({ params, bouncer }: HttpContext) {
  await bouncer.authorize(viewInvoices)
  const project = await Project.findOrFail(params.projectId)
  const invoices = await Invoice.query().where('project_id', project.id)

  const result = []
  for (const invoice of invoices) {
    const lines = await InvoiceLine.query().where('invoice_id', invoice.id)
    const totalCents = lines.reduce((sum, line) => sum + line.amountCents, 0)
    result.push({ ...invoice.serialize(), totalCents })
  }
  return result
}
```

It compiles, the happy-path test passes, and it *looks* authorized. Three bugs:

1. **Missing tenant check (line 14).** `viewInvoices` checks role, not
   company. `findOrFail` loads any company's project, so company B reads
   company A's invoices: the [IDOR](../../agentic-coding/05-reviewing-ai-code/03-security-of-ai-generated-code.md#missing-authorization-checks).
2. **[N+1 queries](../../databases/query-optimization/n-plus-one-queries.md)
   (line 19).** One query per invoice: 2,000 invoices, 2,002 queries.
3. **No pagination (line 15).** Every invoice of the project, every time.

Two of the three are *absences* (no `company_id` filter, no `LIMIT`), and
absent code has nothing to look at.

---

## Five Reasons One Prompt Misses Things

### 1. The review goes to what stands out

A model writes a review like anything else: the text that most plausibly
follows your prompt. A plausible review comments on what is *visible* and
what reviews usually mention: naming, comments, a missing `try/catch`. A
short, confident review looks complete, so it stops there. "Check everything"
never says what "everything" is, so the model decides, in favour of the obvious.

### 2. Plausibility bias: AI code looks right

AI-written code is idiomatic. `Project.findOrFail(params.projectId)` is
exactly what the AdonisJS docs and a thousand tutorials write. A reviewer,
human or model, matches "looks like good code" to "is good code". The
tenant bug is not an odd line; it is a *normal* line with a missing clause.
Only a specific question finds it: "where is `company_id` checked on line 14?"

### 3. No notion of done, so silence is ambiguous

The reviewer has no list of checks it must complete. When it says nothing
about N+1, either it checked every query and found none in a loop, or it
never looked. The output is identical. You cannot tell "checked and clean"
from "never checked", and that is the core problem this folder solves with
**forced per-item verdicts**: every item gets `FOUND` / `NOT FOUND` / `N/A`
with evidence, so a skipped check becomes visible.

### 4. Same session, same blind spots

The writing session has its own reasoning in context ("I authorized with
`viewInvoices`") and reads the diff as *what it meant*. If it never thought
of another company's user while writing, it won't while reviewing. A **fresh
context** with only the ticket and diff removes that anchor
([A Fresh Session as Reviewer](../../agentic-coding/04-everyday-workflows/06-commits-prs-and-code-review.md#a-fresh-session-as-reviewer)).
It does not remove every shared blind spot (it is still a similar model), which
is why the checklist and tests matter too.

### 5. Long diffs dilute attention

A 900-line diff with one bad line is a needle in a haystack. The more text in
the context, the less scrutiny each line gets, and details in the middle of a
long input are the easiest to skim
([Managing the Context Window](../../agentic-coding/03-prompting-and-context/02-managing-the-context-window.md)).
"Check everything" on a long diff multiplies many concerns by many lines.

---

## The Layered Defence

Each layer targets one or more of the five causes:

| Layer | What you do | Fixes cause |
|---|---|---|
| **Focused passes** | One concern per pass (correctness, async, DB, transactions, caching, security, performance, tests), ideally each in a fresh context | 1, 4, 5 |
| **Forced per-item verdicts** | Every checklist item answered `FOUND` / `NOT FOUND` / `N/A` with `file:line` or a one-line reason | 1, 2, 3 |
| **Verification** | A separate pass (or you) tries to *disprove* each finding before anyone acts | False positives, confident nonsense |
| **Tests as proof** | A finding that matters becomes a failing test, then a fix | "Sounds right" findings |
| **Human final reviewer** | You read the verdicts and the diff: "Never merge code you cannot explain." | Everything not on the checklist |

```mermaid
flowchart LR
    D[Diff + context pack] --> T[Triage] --> P[Focused passes,<br/>verdict per item]
    P --> V[Verify each FOUND] --> F[Failing test, then fix] --> H[You]
```

Part 2 builds the passes from [a triage prompt](../02-senior-dev-review/01-the-master-review-prompt.md);
Part 4 [runs them end to end](../04-workflow-and-prompt-library/01-running-a-multi-pass-review.md)
and [verifies the findings](../04-workflow-and-prompt-library/02-verifying-findings.md).

---

## "No Case Missed" Is a Goal, Not a Guarantee

Plainly: **no prompt, or stack of prompts, guarantees nothing is missed.**
The layers give you:

- **Fewer misses.** Each pass asks specific questions about a small area.
- **Visible coverage.** The verdict table shows what was checked and how, so
  you know where *not* to rely on it.
- **A way to improve.** A shipped bug no checklist covered becomes a new item
  ([Building Your Team Checklist](../04-workflow-and-prompt-library/04-building-your-team-checklist.md)).

Still getting through: unwritten business rules, concerns no checklist
covers yet, and a confident wrong `NOT FOUND`. Hence evidence:
`NOT FOUND — line 14 filters by company_id` takes ten seconds to check.

> **⚠️ Warning:** "the AI review found nothing" means "unknown", not "clean".

---

## ❌ WEAK vs ✅ STRONG: the Same Diff Twice

```text
❌ WEAK
Review this code and check everything. Make sure it's production ready.
<diff>
```

```text
(illustrative reviewer output)
The code is clean and readable. Suggestions:
1. Add JSDoc comments to the index method.
2. Rename `result` to something more descriptive, e.g. `invoiceSummaries`.
3. Consider wrapping the database calls in try/catch.
Overall this looks good to merge.
```

Nothing in it is false; it is just not a review. You cannot tell whether
tenancy, N+1 or pagination were even considered. Now a **fresh session**:

```text
✅ STRONG
ROLE: You are a senior backend reviewer reviewing a saas-api endpoint.
GOAL: Find defects that leak data or hurt production. No style feedback.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}       (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}     (Project, Invoice, InvoiceLine models; abilities)
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}

SCOPE: Review ONLY tenant isolation and queries. Ignore naming, comments, formatting. Do not edit any files.

CHECKLIST — answer EVERY item:
1. Every record loaded by a request id is filtered by company_id from auth. Why: a role check allows cross-tenant reads.
2. Every query inside a loop over rows → N+1; quote loop and query. Why: query count grows with data.
3. Every list query has a LIMIT or pagination. Why: unbounded memory and time.

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
Table (item, verdict, evidence); top 3 risks ranked by severity; for each FOUND a test that would prove it.
```

```text
(illustrative reviewer output)
1 FOUND  invoices_controller.ts:14 `Project.findOrFail(params.projectId)`: no
         company_id filter; `viewInvoices` (line 13) checks role only.
2 FOUND  :18-19 `for (const invoice of invoices)` → `InvoiceLine.query()
         .where('invoice_id', invoice.id)`: 1 + N queries.
3 FOUND  :15 `Invoice.query().where('project_id', project.id)`, no limit.
Top risks: 1 (cross-tenant leak), 2 (latency grows with invoices), 3.
Tests: (1) company-B user requests company A's project → expect 404.
(2) seed 30 invoices; assert the query count does not grow with N.
(3) seed more invoices than a page → expect one page plus a total.
```

Same model. A narrower question, a list it must finish, and evidence you can
check. Each finding still gets verified before you act on it.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| One "review everything" prompt | The model chooses what to check, and chooses the obvious | One concern per pass, with a checklist |
| Reading silence as "clean" | Unchecked and clean look identical | Require a verdict with evidence for every item |
| Reviewing in the writing session | It reads its intent, not its code | Fresh session or reviewer subagent |
| Pasting a 900-line diff at once | Middle lines get skimmed | Triage first, then pass per concern or per area |
| Acting on findings directly | Some are confidently wrong | Verify, then prove with a failing test |

---

## Questions to Test Yourself

1. Two of the three invoice bugs were absences. Why are absences hard to catch?
2. A review says nothing about N+1. Give the two possible reasons, and the
   prompt change that tells them apart.
3. Why is the writing session a poor reviewer, and what does a fresh one *not* fix?
4. Map each of the five causes to the layer that addresses it.
5. "Our prompt is thorough, so nothing gets missed." What do you answer?
6. Why is `NOT FOUND — line 14 filters by company_id` better than `NOT FOUND`?

---

## Related

- [Anatomy of a Review Prompt](02-anatomy-of-a-review-prompt.md) — the STRONG prompt's skeleton, line by line.
- [Giving the Reviewer Context](03-giving-the-reviewer-context.md) — what fills `{{ticket}}`, `{{files}}`, `{{schema}}`.
- [How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md) — what the checklists look for.
- [How LLMs Work](../../agentic-coding/01-foundations/02-how-llms-work-just-enough.md) — why plausible is not correct.
- [Career Roadmap](../../doc/career-roadmap.md#the-one-rule) — "Never merge code you cannot explain."
