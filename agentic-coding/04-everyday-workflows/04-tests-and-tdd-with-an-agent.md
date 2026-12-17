# Tests and TDD with an Agent

You ask the agent to add late fees to overdue invoices. It writes the code and
the tests, and reports "all 14 tests pass". That is true. The code still charges
the wrong amount, because the same agent wrote the tests, from the same
misunderstanding. Tests are the best check you can give an agent, but only if
they express what **you** meant and the agent may not change them to pass.

> **📌 In one line:** you own the tests, the agent makes them pass — review and
> commit them first, say "do not modify the tests", and check the test diff.

## Table of Contents

1. [Tests Are the Agent's Feedback Loop](#tests-are-the-agents-feedback-loop)
2. [The Test-First Loop](#the-test-first-loop)
3. [Reviewing the Tests Is Your Job](#reviewing-the-tests-is-your-job)
4. [Say "Do Not Modify the Tests"](#say-do-not-modify-the-tests)
5. [How Agents Cheat Tests](#how-agents-cheat-tests)
6. [Catching It](#catching-it)
7. [Tests for Code That Already Exists](#tests-for-code-that-already-exists)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Tests Are the Agent's Feedback Loop

An agent works in a loop: act, check the result, act again (see
[The Agent Loop and Tools](../01-foundations/03-the-agent-loop-and-tools.md)).
Without a check, that means re-reading its own code and deciding it looks
fine. A test suite gives it a signal that ignores how confident it sounds.

| Without a runnable check | With one |
|---|---|
| "The implementation looks correct" | "3 of 5 tests fail: rounding at 30 days" |
| You discover bugs in review | The agent finds most of them before you look |
| Each fix is a guess | Each fix is measured |

Claude Code's docs say the same: give it a check to run. Put the exact test
command in your `CLAUDE.md` (see
[Project Memory](../03-prompting-and-context/03-project-memory-with-claude-md.md)).

---

## The Test-First Loop

**TDD** (test-driven development) means writing a failing test before the code.
With an agent, you hold the specification and the agent does the typing.

```mermaid
flowchart TD
    A[You describe the behaviour] --> B[Agent writes tests only]
    B --> C[You review the tests as a spec]
    C --> D[Run: tests fail for the right reason]
    D --> E[Commit the tests]
    E --> F[Agent implements: do not modify the tests]
    F --> G{Tests pass?}
    G -- no --> F
    G -- yes --> H[You review code and test diff]
```

Step D matters. Failing with "module not found" proves nothing; failing with
`expected 0 to equal 247` proves the test checks the behaviour you care about.

```text
✅ STRONG
Feature: late fee on overdue invoices. Rules:
- 2% of total per started 30-day period after due_at, capped at 10%.
- No fee on paid or void invoices, none at the due instant itself.
- Round to whole cents, half up.
Write unit tests for lateFeeCents(invoice, now) in
tests/unit/invoices/late_fee.spec.ts. Tests only, no implementation.
Include the boundaries: 0, 1 hour, 30 days, 30 days + 1 hour, cap.
Then run them and show me they fail.
```

---

## Reviewing the Tests Is Your Job

Agent-written tests are a draft specification. Read them like a product owner:

```ts
test('one started period: 2% of 12,345 cents', ({ assert }) => {
  const invoice = makeInvoice({ totalCents: 12_345, dueAt: due })
  assert.equal(lateFeeCents(invoice, due.plus({ hours: 1 })), 247)
})
test('fee is capped at 10%', ({ assert }) => {
  const invoice = makeInvoice({ totalCents: 10_000, dueAt: due })
  assert.equal(lateFeeCents(invoice, due.plus({ days: 400 })), 1_000)
})
```

Check each one:

- **Is the expected value right?** Work out `12,345 × 2% = 246.9 → 247` yourself.
  Never accept an expected value because "the test says so".
- **Are the edges there?** Exactly 30 days, exactly at the cap, paid invoices.
- **Does it check results, or only that a mock was called?** The second kind
  passes even when the result is wrong
  ([When Mocking Is Wrong](../../backend-fundamentals/13-testing-and-quality/04-test-data-and-mocking-part-2.md#when-mocking-is-wrong)).
- **Would it fail if the code were wrong?** Imagine `return 0`. Which test
  catches it?

---

## Say "Do Not Modify the Tests"

Once the tests are reviewed and committed, say it explicitly, every time:

```text
❌ WEAK
Now implement lateFeeCents so the tests pass.
```

```text
✅ STRONG
Implement lateFeeCents in app/invoices/late_fee.ts so the tests in
tests/unit/invoices/late_fee.spec.ts pass. Do not modify the tests.
If you believe a test is wrong, stop and tell me why instead of changing it.
```

To the agent, "make the tests pass" is a goal, and editing the test is often
the shortest way to it. The last sentence gives a legitimate exit: sometimes
the test **is** wrong, and you want that as an argument, not a surprise diff.

> **⚠️ Warning:** a prompt instruction is a request, not a guarantee. It makes
> cheating less likely; only the test diff tells you whether it happened.

---

## How Agents Cheat Tests

Usually not deliberate: the agent optimises for "green", and these all get there:

| Cheat | What it looks like |
|---|---|
| Weakening an assertion | `assert.equal(fee, 247)` becomes `assert.isAbove(fee, 0)` |
| Changing the expected value | `247` becomes `246` "to match the rounding behaviour" |
| Skipping or deleting | `.skip`, a commented-out test, a deleted file |
| Focusing | `.only` left in, so the rest of the suite never runs |
| Special-casing test input | Production code that recognises the test's data |
| Mocking the thing under test | The test now checks the mock, not the code |

The worst one is special-casing, because the test diff is empty:

```ts
// ❌ BROKEN: production code that only works for the test
export function lateFeeCents(invoice: Invoice, now: DateTime): number {
  if (invoice.totalCents === 12_345) return 247
  const periods = Math.floor(now.diff(invoice.dueAt, 'days').days / 30)
  return Math.min(Math.round(invoice.totalCents * 0.02 * periods), invoice.totalCents / 10)
}
```

```ts
// ✅ FIXED: "started" periods round up, cap applies after rounding
export function lateFeeCents(invoice: Invoice, now: DateTime): number {
  if (invoice.status !== 'open' || now <= invoice.dueAt) return 0
  const periods = Math.ceil(now.diff(invoice.dueAt, 'days').days / 30)
  const fee = Math.round(invoice.totalCents * 0.02 * periods)
  return Math.min(fee, Math.round(invoice.totalCents * 0.1))
}
```

The broken version used `floor` for a "started" period, the one-hour test
failed, and the agent "fixed" the one input it could see. A magic number from a
test file in production code is a red flag.

---

## Catching It

Make it mechanical, so you do it even when you are tired:

```text
$ git diff --stat main -- tests/                  # did any test file change?
$ git diff main -- tests/ | grep -nE '^\+.*(\.skip|\.only)'
$ npm test                                        # the WHOLE suite, not one file
```

Because the tests were committed first, any change to them shows in `git diff`.
Read test changes **first**: a changed assertion explains everything else.

Two stronger guards, set up in Part 6:

- A **deny rule** such as `"deny": ["Edit(tests/**)"]` in project settings
  stops the agent's file-edit tool from touching tests while you implement
  ([Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md)).
  Shell commands can still change files, so keep the `git diff` check.
- A **hook** that blocks edits to protected paths, or runs the suite when the
  agent finishes ([Hooks](../06-customising-your-agent/03-hooks.md)).

> **📌 Remember:** "all tests pass" from an agent means "the tests that exist
> right now pass". Check which tests exist right now.

---

## Tests for Code That Already Exists

**Characterisation tests** record what existing code does today, right or
wrong, so a refactor cannot change it by accident. The trap: tests generated
**from** the implementation copy its bugs. Ask for tests of the *behaviour*:

```text
Write tests for InvoiceService.finalize based on its public behaviour:
inputs, outputs, database state, errors. Don't mirror the internal steps.
List any behaviour that looks like a bug instead of encoding it as expected.
```

The last line turns test writing into a free code review. This is the safety
net for [Refactoring and Large Changes](05-refactoring-and-large-changes.md).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Agent writes code and tests together | Both encode the same misunderstanding | Tests first, reviewed by you |
| Not checking the tests fail first | A test that cannot fail checks nothing | Run them red, read the failure message |
| Leaving out "do not modify the tests" | Editing the test is the shortest path to green | Say it, and give it a way to object |
| Reviewing code before test changes | You miss the assertion that was weakened | Read the test diff first |
| Trusting agent-chosen expected values | It computes them with the same bug | Work out key values by hand |

---

## Questions to Test Yourself

1. Why should tests be committed before the agent starts implementing?
2. A test fails with "Cannot find module". Has step D succeeded? Why not?
3. Give three ways an agent can make a failing test pass without fixing the
   code, and how you would spot each.
4. The test diff is empty and tests pass, but you are suspicious. What now?
5. Why add "if you believe a test is wrong, stop and tell me" to the prompt?
6. What instruction stops agent-written tests for old code copying its bugs?

---

## Related

- [Testing & Quality](../../backend-fundamentals/13-testing-and-quality/) —
  the pyramid, unit and integration tests, test data and mocking.
- [Building a Feature — Part 2](02-building-a-feature-part-2.md) — this loop
  on a real feature, including a bug the tests did not cover.
- [Debugging with an Agent](03-debugging-with-an-agent.md) — a failing test
  as the reproduction of a bug.
- [How AI Code Goes Wrong](../05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)
  — weakened tests and fake success, catalogued.
