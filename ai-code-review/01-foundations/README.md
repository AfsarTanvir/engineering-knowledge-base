# Part 1 — Foundations

You ask an AI to review the invoice endpoint it just wrote. It says the code
is clean and suggests a few comments. A week later that endpoint leaks one
company's invoices to another. The reviewer read the bug. It just was never
asked a question that would make it say so.

Every prompt in this folder (the senior-dev passes in Part 2, the SQA prompts
in Part 3, the workflow in Part 4) rests on three ideas from this part: why a
single "check everything" prompt misses things, how a review prompt is built
so that it cannot quietly skip a check, and what context the reviewer needs to
judge your code instead of typical code. Read this part once, properly; the
rest of the folder assumes it.

> **📌 The whole part in one line:** a review is only as reliable as its
> shape, so ask one concern at a time, force a verdict with quoted evidence
> for every checklist item, give the reviewer a lean context pack in a fresh
> session, and remember that no prompt guarantees nothing is missed.

## Files

1. [Why AI Reviewers Miss Things](01-why-ai-reviewers-miss-things.md) — the
   five mechanical causes (salience, plausibility bias, no notion of done,
   shared blind spots, long diffs), the layered defence, and the same buggy
   invoice diff reviewed with a weak and a strong prompt.
2. [Anatomy of a Review Prompt](02-anatomy-of-a-review-prompt.md) — the
   standard skeleton line by line: role, scope and "ignore", "answer every
   item", verdicts with quoted evidence, UNSURE, "do not edit", a test per
   finding, and how to write a checklist item a reviewer can actually answer.
3. [Giving the Reviewer Context](03-giving-the-reviewer-context.md) — the
   context pack: what to include, what to leave out, too little vs too much,
   fresh context vs the author's session, repo-access vs chat-tool variants,
   and a reusable template.

## Read in this order

Read 1 → 3 in order. File 1 is the *why*: without it, the skeleton in file 2
looks like bureaucracy. File 2 is the *how* every later prompt follows. File 3
fills the skeleton's CONTEXT section.

Then try it on your last agent-written change: run one focused pass (say,
tenant scoping only) with the skeleton and a context pack, in a fresh
session, and compare it with what "review this" gave you.

## What you should be able to do after this part

- Explain mechanically why "review this, check everything" reports the
  obvious issues and stays silent about the rest.
- Say why "the AI found nothing" is not evidence, and what is.
- Write the skeleton from memory, and say what failure each line blocks.
- Turn a vague checklist item ("check performance") into a specific,
  checkable one with its why.
- Build a context pack for a change, for an agent with repo access and for a
  chat tool, and judge when it is too thin or too fat.
- Explain why the session that wrote the code should not review it.

## Where this connects

- **Why AI code goes wrong in the first place:**
  [agentic-coding/05-reviewing-ai-code/](../../agentic-coding/05-reviewing-ai-code/)
  — the review mindset, failure modes and security of agent code. This folder
  does not repeat it.
- **Review inside the PR flow:**
  [Commits, PRs and Code Review](../../agentic-coding/04-everyday-workflows/06-commits-prs-and-code-review.md).
- **The context window and project memory:**
  [agentic-coding/03-prompting-and-context/](../../agentic-coding/03-prompting-and-context/).
- **Enforcing "do not edit":** plan mode in
  [Permissions and Modes](../../agentic-coding/02-setup-and-first-session/03-permissions-and-modes.md)
  and reviewer subagents in
  [Subagents](../../agentic-coding/06-customising-your-agent/05-subagents.md).
- **The rule over all of it:** [the One Rule](../../doc/career-roadmap.md#the-one-rule)
  — "Never merge code you cannot explain."

## Next

Part 2 — [Senior Developer Review](../02-senior-dev-review/) uses this
skeleton for one focused pass per concern: correctness, async and
`Promise.all`, queries, transactions, caching, security and tenant context,
and performance.
