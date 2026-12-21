# Correctness and Business Logic

The ticket: "When an invoice is paid after its due date, add a 5% late fee.
Paid invoices cannot be paid again." The agent writes `InvoicesController.pay`
and three tests. All green. In production, a customer who pays at 10:00 on the
due date is charged a late fee, the fee on a 10,005-cent invoice comes out as
500.25 cents, and a double-click on "Pay" adds the fee twice.

None of it crashes. The tests passed because the agent wrote them from the
same assumptions as the code. This pass checks the code against the **ticket**.

> **📌 In one line:** trace every acceptance criterion to a line of code, then
> push the edges (empty, zero, negative, huge, duplicate, unicode, money, time,
> retries) through it and ask what existing callers now see differently.

## Table of Contents

1. [Start from the Ticket, Not the Code](#start-from-the-ticket-not-the-code)
2. [Edge Inputs](#edge-inputs)
3. [State Transitions and Idempotent Writes](#state-transitions-and-idempotent-writes)
4. [Error Paths](#error-paths)
5. [Money, Time and Off-by-One](#money-time-and-off-by-one)
6. [Behaviour Changes for Existing Callers](#behaviour-changes-for-existing-callers)
7. [MISSED vs CAUGHT: the Late Fee](#missed-vs-caught-the-late-fee)
8. [The Checklist](#the-checklist)
9. [The Prompt](#the-prompt)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## Start from the Ticket, Not the Code

Write the acceptance criteria as a list, then find the line that implements
each one. In the late-fee ticket, "fee after the due date" and "5% of the
total" have lines (both buggy, see below); "cannot be paid again" has none.
A criterion with no line is a missing feature. A changed line with no
criterion is scope creep ([How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)).

---

## Edge Inputs

The agent tests the example in the ticket. Push the edges through instead:

| Input class | saas-api example | What to check |
|---|---|---|
| Empty | `items: []` on an invoice | Total 0? Rejected by the validator? |
| null / undefined | `dueAt` is null for drafts | Does `isLate` throw or silently return `false`? |
| Zero | `totalCents = 0` | 5% of zero is fine; dividing by a zero count is not |
| Negative | A credit note, `-500` | Does the fee logic run on refunds? |
| Very large | 10,000 line items; `perPage=1000000` | Capped by the validator? Integer overflow in a sum? |
| Duplicates | Same `userId` twice in an invite list | Two invites, or a unique-constraint 500? |
| Unicode | `"Café"` typed as one `é` vs `e` + combining accent | Equality, uniqueness and sorting after normalisation |

This pass checks that the **business logic** is right for whatever the validator
lets through ([Why Validation Matters](../../backend-fundamentals/04-validation-and-input/01-why-validation-matters.md)).

---

## State Transitions and Idempotent Writes

Draw the states the entity can be in and the moves the code allows:

```text
draft ──send──► sent ──pay──► paid
  │               │
  └───cancel──────┴──cancel──► cancelled
```

Can the new code move `cancelled → paid`? `paid → paid`? AI code usually sets
`status = 'paid'` without checking where it came from. The same check answers
idempotency: **what happens if this write runs twice** (double-click, client
retry, job retry)? A guard in the `WHERE` clause makes the second run a no-op:
`... WHERE id = ? AND status = 'sent'`, then check the affected row count.
Keys and stored results: [Idempotency](../../system-design/reliability/idempotency.md) and
[Idempotent Jobs — Part 1](../../caching-and-background-jobs/03-background-jobs/05-idempotent-jobs-part-1.md).

---

## Error Paths

- **Swallowed errors:** a `catch` that logs and returns success, or a `null`
  the caller reads as "not found".
- **Wrong status codes:** validation as `500`, "already paid" as `200` with an
  error body, another tenant's record as `403` (confirms it exists) not `404`.
- **Partial work and shape:** an error after the first of two writes (deep
  check in R-TX); a bare `throw new Error()` instead of the project's error
  classes ([Error Taxonomy](../../backend-fundamentals/07-error-handling/01-error-taxonomy.md)).

---

## Money, Time and Off-by-One

**Money.** Amounts are integer cents (minor units) in an integer column. Every
multiplication or division needs a rounding step whose rule matches the
ticket. Floats in money maths are a finding; so is a `numeric` column read
through node-postgres, which returns it as a **string** by default, so `a + b`
concatenates ([Money in a Float](../../databases/fundamentals/02-tables-rows-and-data-types-part-1.md#broken-vs-fixed-money-in-a-float)).

**Time.** Store `timestamptz`, compute in UTC, convert to the company's
timezone only for business rules that are about a calendar day ("due today",
"end of month"). A `date` column compared with `new Date()` is a classic
off-by-a-day bug. Ask what happens at midnight, at month end, and across a
daylight-saving change ([timestamp vs timestamptz](../../databases/fundamentals/02-tables-rows-and-data-types-part-2.md#time-zones-timestamp-vs-timestamptz)).

**Off-by-one.** `<` vs `<=`, inclusive vs exclusive ranges, `page` from 0 or
1, fetching `n + 1` to detect "has more". Test each boundary on both sides.

---

## Behaviour Changes for Existing Callers

AI diffs often "improve" a shared function while adding the feature. For each
changed function, endpoint or job payload, find the callers (`grep -rn
"calculateTotal" app/`) and ask whether the response shape, nullability,
defaults (sort order, page size), status or error codes changed, and whether
jobs already queued still match the new payload. That is a finding even when
it is an improvement, unless the ticket or PR says so
([What Counts as a Breaking Change](../../backend-fundamentals/02-rest-api-design/04-api-versioning.md#what-counts-as-a-breaking-change)).

---

## MISSED vs CAUGHT: the Late Fee

```ts
// ❌ MISSED — reads cleanly, tests pass
async pay({ params, auth }: HttpContext) {
  const user = auth.getUserOrFail()
  const invoice = await Invoice.query()
    .where({ id: params.id, companyId: user.companyId }).firstOrFail()
  const isLate = DateTime.now() > invoice.dueOn            // dueOn: midnight of the due day
  const fee = isLate ? invoice.totalCents * 0.05 : 0       // 10_005 * 0.05 = 500.25
  invoice.totalCents += fee
  invoice.status = 'paid'                                  // from any status, any number of times
  await invoice.save()
  return invoice
}
```

```text
✅ CAUGHT — R-CORRECT output (excerpt)
3. State transitions   FOUND  invoices_controller.ts:9  status set to 'paid' with no check;
                              cancelled→paid and paid→paid both allowed.
                              Test: pay a cancelled invoice → expect 409, totals unchanged.
5. Money               FOUND  :7  `totalCents * 0.05` gives 500.25; no rounding rule.
                              Test: total 10_005 → fee 500 (ask PO: round or floor?).
6. Time                FOUND  :6  compares now() with midnight of the due date;
                              paying on the due day counts as late.
                              Test: due 2026-03-10, paid 2026-03-10 15:00 company time → no fee.
7. Idempotency         FOUND  :9  second request adds the fee again.
                              Test: two pay requests → one fee, second returns 409.
```

The reviewer does not rewrite `pay`: each finding becomes a failing test, then a fix.

---

## The Checklist

1. **Each acceptance criterion maps to `file:line`** — a missing line is a missing feature.
2. **Each change maps to a criterion** — anything else is scope creep to question.
3. **Edge inputs** (empty, null, zero, negative, huge, duplicate, unicode) — the agent tests the happy example only.
4. **State transitions** — only allowed moves; illegal ones rejected with the right code.
5. **Money** — integer minor units, explicit rounding, no floats, no string `numeric` maths.
6. **Time** — UTC storage, company timezone for calendar rules, DST and month end.
7. **Idempotency of writes** — a repeated request or retry does no extra harm.
8. **Off-by-one** — `<` vs `<=`, ranges, page indexes, limits; tested on both sides.
9. **Error paths** — no swallowed errors; correct status codes; partial work undone.
10. **Existing callers** — no unannounced change to shapes, defaults or error codes.
11. **Tests match the ticket, not the code** — expected values come from the ticket.

---

## The Prompt

### Prompt R-CORRECT

```text
ROLE: You are a senior backend reviewer reviewing an AI-written change for correctness.
GOAL: Every acceptance criterion is proven implemented, and every business-logic bug is found.

CONTEXT:
- Ticket / acceptance criteria: {{ticket}}
- Change under review: {{diff}}            (with repo access: "run `git diff main...HEAD`")
- Related code to read: {{files}}          (include callers of every changed function)
- Schema / data model: {{schema}}
- Project conventions: {{conventions}}      (e.g. CLAUDE.md)

SCOPE: Review ONLY correctness and business logic. Ignore performance, style and
security (other passes cover them). Do not edit any files.

CHECKLIST — answer EVERY item:
1. Each acceptance criterion: the file:line that implements it, or NOT FOUND.
2. Each changed behaviour not required by any criterion.
3. Edge inputs: empty, null/undefined, zero, negative, very large, duplicates, unicode.
4. State transitions: list allowed moves; any illegal move the code permits.
5. Money: integer minor units, explicit rounding, no float or string arithmetic.
6. Time: timezone, date vs timestamp, midnight, month end, DST.
7. Idempotency: what a repeated request, double-click or job retry does.
8. Off-by-one: comparisons, ranges, page indexes, limits.
9. Error paths: swallowed errors, wrong status codes, partial work left behind.
10. Existing callers: changed shapes, defaults, error codes, job payloads.
11. Tests: do expected values come from the ticket or were they copied from the code?

RULES:
- For each item give: FOUND / NOT FOUND / N/A, then file:line evidence or a one-line reason.
- Quote the exact code for every FOUND. If you are not sure, say UNSURE and what would settle it.
- If the ticket is ambiguous (e.g. rounding rule), say so; do not guess the business rule.
- No style nits unless they hide a bug. Do not propose rewrites of unrelated code.

OUTPUT:
A table: # | item | verdict | file:line | evidence. Then the top 3 risks ranked by
severity, and for each FOUND a test (inputs and expected result) that would prove it.
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Reviewing the code against itself | It always agrees with itself | Start from the acceptance criteria |
| Trusting the agent's tests for business rules | They encode the agent's assumptions | Expected values come from the ticket |
| Letting the reviewer guess an unclear rule | A confident guess becomes a "fix" | Mark it UNSURE; ask the product owner |
| Accepting `status = 'x'` assignments | Illegal transitions and double writes | Guard the current state in the `WHERE` |
| Testing only one side of a boundary | Off-by-one hides on the other side | Test just below, at and just above |

---

## Questions to Test Yourself

1. A criterion has no matching line, but the tests pass. What happened, and what is the finding?
2. Why is `invoice.totalCents * 0.05` a finding even when the total is a whole number of cents?
3. `numeric` totals come back from node-postgres as strings. Write a bug this causes.
4. "Due today is not overdue." Which timezone decides "today", and how do you test it?
5. How do you make "mark invoice paid" safe to run twice, without a new table?
6. The agent changed a shared helper's default sort order. Is that a finding if it is better?

---

## Related

- [The Master Review Prompt](01-the-master-review-prompt.md) — the triage that always schedules this pass first.
- [Async Code and Promise.all](03-async-and-promise-all.md) — the next pass: concurrency bugs.
- [How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md) — plausible but wrong logic, swallowed errors.
- [Test Design Techniques](../03-sqa-test-review/01-test-design-techniques.md) — boundaries, decision tables and state transitions as tests.
- [Optimistic vs Pessimistic Locking — Part 1](../../databases/transactions-and-concurrency/06-optimistic-vs-pessimistic-locking-part-1.md) — checking the affected row count.
- [Pagination, Filtering, and Sorting](../../backend-fundamentals/02-rest-api-design/03-pagination-filtering-sorting.md) — page and limit boundaries.
