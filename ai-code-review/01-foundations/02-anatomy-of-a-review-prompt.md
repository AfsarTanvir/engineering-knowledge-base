# Anatomy of a Review Prompt

You found a good review prompt online. On Monday it catches a missing
`await` in the `saas-api` notification job. On Wednesday, same prompt, it
rewrites half of `TasksController` "for readability", flags nothing in the
transaction you were worried about, and invents a line 88 in a 60-line file.

Not bad luck: the prompt lacked the lines that stop those failures. Every
prompt in this folder uses one skeleton, and each line in it blocks a specific
way an AI review goes wrong. This file walks through it, line by line.

> **📌 In one line:** a review prompt is a contract: one concern, a checklist
> it must finish, a verdict with quoted evidence per item, an honest "unsure",
> no edits, and a test that would prove each finding.

## Table of Contents

1. [The Skeleton](#the-skeleton)
2. [ROLE, GOAL and CONTEXT](#role-goal-and-context)
3. [SCOPE, Ignore, and "Do Not Edit"](#scope-ignore-and-do-not-edit)
4. [CHECKLIST: Answer Every Item](#checklist-answer-every-item)
5. [RULES: Verdicts, Evidence, Quotes, UNSURE](#rules-verdicts-evidence-quotes-unsure)
6. [OUTPUT: Ranked Risks and a Test per Finding](#output-ranked-risks-and-a-test-per-finding)
7. [Writing a Good Checklist Item](#writing-a-good-checklist-item)
8. [Using It in a Chat Tool](#using-it-in-a-chat-tool)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## The Skeleton

```text
ROLE: You are a <senior backend reviewer | SQA engineer> reviewing <what>.
GOAL: <one sentence: what a good outcome is>.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md)

SCOPE: Review ONLY <concern>. Ignore <out of scope>. Do not edit any files.

CHECKLIST — answer EVERY item:
1. <item>
2. <item>
...

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
<table or list format, ending with: top 3 risks ranked by severity, and for each FOUND a test that would prove it>
```

What each part prevents, at a glance:

| Line | Failure it blocks |
|---|---|
| ROLE / GOAL | A generic review aimed at nobody's standard |
| CONTEXT | Findings about code it never saw; guesses about your schema |
| SCOPE + Ignore | Attention spent on naming and comments instead of the concern |
| Do not edit | Fixes you did not ask for, mixed into the evidence |
| Answer EVERY item | Silence that hides a skipped check |
| Verdict + evidence | Opinions you cannot check |
| Quote the code | Invented line numbers and invented code |
| UNSURE | Guessing in either direction |
| No style nits | Real findings buried under trivia |
| Test that would prove it | Findings that sound right and are not |

---

## ROLE, GOAL and CONTEXT

**ROLE** sets the frame: a *senior backend reviewer* thinks about data,
failures and production; an *SQA engineer* about cases, inputs and untested
paths. It is cheap and helps a little; the checklist does the real work.

**GOAL** is one sentence defining a good outcome: "find defects that could
leak tenant data or corrupt invoices; style is out of scope". Without it the
model optimises for *looking* helpful, which means more suggestions. With it,
"nothing found for item 3" is an acceptable answer, not a failure to pad.

**CONTEXT** is the reviewer's whole world: it only knows what is in its
window. The five placeholders are the minimum to judge the change against
*your* project instead of typical code; filling them is
[Giving the Reviewer Context](03-giving-the-reviewer-context.md).

---

## SCOPE, Ignore, and "Do Not Edit"

**`Review ONLY <concern>`** is the focused pass from
[Why AI Reviewers Miss Things](01-why-ai-reviewers-miss-things.md#five-reasons-one-prompt-misses-things):
one concern means the whole review budget goes to one set of questions.

**`Ignore <out of scope>`** matters as much. Salient things (naming,
comments, "consider a try/catch") pull the review towards them unless named
as out of bounds. For an R-DB pass: "ignore naming, error messages and
authorization (separate pass)".

**`Do not edit any files`** keeps review and fixing as separate steps:

- **Evidence stays clean.** A finding is a claim about *this* code; edits move the code under it.
- **No unreviewed changes.** Its fix is new code nobody reviewed, from a pass that can be wrong.
- **It stays a reviewer.** Once it has written a fix, it defends it.

With repo access, enforce it rather than ask: run the reviewer in plan mode
(`claude --permission-mode plan`), which reads but does not edit
([Permissions and Modes](../../agentic-coding/02-setup-and-first-session/03-permissions-and-modes.md#the-permission-modes)),
or a reviewer subagent with no Edit tool
([Subagents](../../agentic-coding/06-customising-your-agent/05-subagents.md)).

---

## CHECKLIST: Answer Every Item

`answer EVERY item` turns "any problems?" into a list with a definite end.
It is the fix for silence: if item 4 has no answer, you see the gap and
re-ask. Keep a pass short (roughly a dozen items at most, as a rule of thumb);
a long list drifts back towards "check everything", so split it.

---

## RULES: Verdicts, Evidence, Quotes, UNSURE

**`FOUND / NOT FOUND / N/A`** gives three different answers three words:

- `FOUND` — the problem is in the diff. Quote it.
- `NOT FOUND` — checked, and the problem is not there. Say where it looked:
  "`invoices_controller.ts:14` scopes by `company_id`".
- `N/A` — the item does not apply: "no cache code in this diff". One line.

**Evidence (`file:line` or a one-line reason)** makes every verdict checkable
in seconds, above all `NOT FOUND`: a wrong one is a miss that looks like a pass.

**Quote the exact code** because line numbers are easy to get wrong or
invent; a quote you can search for (`grep -n "findOrFail(params.projectId)"`).
If the quoted code is not in the diff, the finding is fabricated: drop it.

**`UNSURE` and what would settle it** gives an honest exit. Without it the
reviewer guesses, and both wrong guesses cost you (a false alarm or a false
all-clear). "UNSURE — does `Invoice` set `company_id` in a `beforeCreate`
hook? Need `app/models/invoice.ts`" is a precise to-do: add it and re-ask.

**`No style nits unless they hide a bug`** keeps the list short enough to
read. The exception matters: `isPaid` on a field meaning "sent" *is* a bug risk.

---

## OUTPUT: Ranked Risks and a Test per Finding

**Top 3 risks ranked by severity** forces a judgement call (a cross-tenant
leak outranks a slow query outranks a missing log line) and says where to start.

**A test that would prove it** makes each finding falsifiable: "a company-B
user calling `GET /projects/<A's project>/invoices` gets 404". If it passes on
the current code, the finding was wrong; if it fails, you have proof and a
regression test, then the fix ([Verifying Findings](../04-workflow-and-prompt-library/02-verifying-findings.md)).

> **💡 Tip:** ask for a table (item, verdict, evidence): a missing row is
> obvious, and it pastes straight into a PR comment.

---

## Writing a Good Checklist Item

The checklist is where most of the prompt's value lives. A good item is:

- **Specific** — names a code shape, not a quality.
- **Checkable** — can be answered with a quote or a line number.
- **One concern** — two concerns in one item get half an answer.
- **With the why** — one clause on the consequence, for borderline cases and severity.

```text
❌ WEAK
- Check performance.
```

```text
✅ STRONG
- Every query (Lucid/Knex call or raw SQL) inside a loop over request input
  or query results → N+1; quote the loop and the query. Why: query count
  grows with data, one round trip each.
```

The weak item asks for an opinion. The strong one asks for a shape and a
quote: either it is there or it is not.

| ❌ Vague | ✅ Specific and checkable |
|---|---|
| Check security | Every record loaded by an id from params/body is filtered by `company_id` from the auth context, not from the body |
| Check error handling | Every `catch` either rethrows, returns an error response, or logs with the record id; quote any empty `catch` |
| Check async code | Every `Promise` in the diff is awaited, returned or deliberately detached; quote any that is not |
| Check the tests | Each acceptance criterion has a test that fails if the behaviour breaks; name the criterion and the test |

> **⚠️ Warning:** an item that says "always" invites the reviewer to suggest
> the bug: "always use `Promise.all`" gets it recommended inside a transaction.
> Write the condition into the item, as Part 2's checklists do.

---

## Using It in a Chat Tool

The skeleton is tool-neutral. In a chat tool with no repo access, replace
the "run `git diff main...HEAD`" note with the pasted diff, paste related
files and schema instead of naming them, and keep `Do not edit` (or "findings
only, no rewrites"). Everything else works the same in any tool.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Dropping "answer EVERY item" to save words | Silence comes back | Keep it, and check the table has every row |
| Accepting `NOT FOUND` with no evidence | A wrong all-clear looks like a pass | Require where it looked |
| No UNSURE option | The reviewer guesses, both ways | Ask for UNSURE plus what would settle it |
| Letting the reviewer fix as it goes | Unreviewed code, muddied evidence | Findings only; fix in a separate step |
| Items like "check X", or 30 of them in one pass | Opinions, not verdicts; drifts to "check everything" | Name the code shape and consequence; split passes |

---

## Questions to Test Yourself

1. Which line of the skeleton fixes "silence is ambiguous", and how?
2. `NOT FOUND` vs `N/A`: give a `saas-api` example of each for a caching item.
3. A finding quotes code that is not in the diff. What do you conclude?
4. Give three reasons a reviewer should not edit files during review.
5. Rewrite "check transactions" as a specific, checkable item with a why.
6. Why ask for a test per finding instead of a fix per finding?

---

## Related

- [Why AI Reviewers Miss Things](01-why-ai-reviewers-miss-things.md) — the causes each line answers.
- [Giving the Reviewer Context](03-giving-the-reviewer-context.md) — filling the CONTEXT placeholders.
- [The Master Review Prompt](../02-senior-dev-review/01-the-master-review-prompt.md) — the skeleton as a triage pass.
- [Prompt Library](../04-workflow-and-prompt-library/03-prompt-library.md) — every prompt on this skeleton, by ID.
- [Writing Good Task Prompts](../../agentic-coding/03-prompting-and-context/01-writing-good-task-prompts.md)
  — the same idea (leave fewer gaps) for prompts that write code.
- [The Review Mindset](../../agentic-coding/05-reviewing-ai-code/01-the-review-mindset.md#asking-the-agent-to-explain-its-own-change)
  — asking for line numbers you then check.
