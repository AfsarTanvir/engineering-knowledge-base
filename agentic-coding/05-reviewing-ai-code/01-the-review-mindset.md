# The Review Mindset

The agent finishes the invoice reminder feature. Tests pass, the summary is
confident, and the diff is 380 lines across eleven files. It is 6 PM. The
temptation is to skim it, see green checks, and merge.

That is the moment this whole track exists for. The agent wrote the code in
twenty minutes. Understanding it might take you an hour. If you skip that hour,
you own code you cannot debug, cannot defend in review and did not learn from.

> **📌 In one line:** an agent makes writing code cheap, so reviewing it
> becomes your main job; read every diff until you can answer the roadmap's
> five questions, and keep enough of your own skill to tell right from
> plausible.

## Table of Contents

1. [The One Rule Still Applies](#the-one-rule-still-applies)
2. [The Five Questions on an Agent Diff](#the-five-questions-on-an-agent-diff)
3. [Reading a Diff Efficiently](#reading-a-diff-efficiently)
4. [Asking the Agent to Explain Its Own Change](#asking-the-agent-to-explain-its-own-change)
5. [The Agent as a Second Reviewer](#the-agent-as-a-second-reviewer)
6. [Skill Atrophy and How to Avoid It](#skill-atrophy-and-how-to-avoid-it)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## The One Rule Still Applies

From [the career roadmap](../../doc/career-roadmap.md#the-one-rule):

> **Never merge code you cannot explain.**
>
> Every time AI or a senior gives you code, answer these 5 questions before you accept it:
>
> 1. What problem does this solve?
> 2. Why is this solution appropriate?
> 3. What would happen without it?
> 4. What are the alternatives?
> 5. What can go wrong?

The rule was written for ChatGPT snippets. With an agent it matters more, for
three reasons:

- **Volume.** A chat gave you 30 lines to paste. An agent hands you 300 lines
  already in place, across files you did not open.
- **It looks finished.** The code compiles, tests pass, and the summary says
  "done". Nothing prompts you to stop and think.
- **Plausible is not correct.** A language model produces code that *looks*
  like good code. Most of the time it also is good code. Review is how you find
  the times it is not ([How LLMs Work](../01-foundations/02-how-llms-work-just-enough.md)).

An agent changes who types the code. It does not change who is responsible
for it. Your name is on the commit.

---

## The Five Questions on an Agent Diff

Here is how each question turns into something concrete to look for, using
the reminder feature:

| Question | What to look at | Reminder feature example |
|---|---|---|
| 1. What problem does this solve? | Does the diff match the ticket, and only the ticket? | It also "tidied" `InvoicesController`. Why? |
| 2. Why is this solution appropriate? | Does it fit the existing architecture? | A BullMQ repeatable job in the worker fits; a timer in the API does not |
| 3. What would happen without it? | Can you name what each new piece is for? | Without `reminder_sent_at`, a retry would email twice |
| 4. What are the alternatives? | Could existing code have done it? | Was there already a scheduler or mailer it ignored? |
| 5. What can go wrong? | Failures, edge cases, security | Mail provider down? Invoice paid mid-run? Another company's invoices? |

If you cannot answer a question, that is not a failure. It is the next thing
to find out, by reading the code, asking the agent (carefully, see below) or
asking a senior.

> **💡 Tip:** write your five answers into the PR description. It forces the
> review to actually happen, and reviewers get a summary of the *why*, which
> the diff never shows.

---

## Reading a Diff Efficiently

Don't read eleven files top to bottom in alphabetical order. Read in an order
that builds understanding:

```text
$ git status                    # anything unexpected? new files? .env touched?
$ git diff --stat               # the shape: which files, how big
$ git diff -- tests/            # 1. the tests: what does it claim to do?
$ git diff -- database/         # 2. migrations: the data changes
$ git diff -- app/              # 3. the core logic
```

1. **The shape first.** `git diff --stat` shows which files changed. A change
   to `package.json`, a migration you did not expect, or a file outside the
   feature is a question before you read anything else.
2. **Tests next.** They tell you what the agent *thinks* it built. Check they
   test behaviour, not just that a function was called. (And check no test
   got weaker: [How AI Code Goes Wrong](02-how-ai-code-goes-wrong.md).)
3. **Data before logic.** Migrations and model changes are the hardest to undo.
4. **The core path.** Follow one real request or job run through the code.
5. **The rest.** Config, wiring, types.

VS Code's Source Control view shows the same changes side by side, and
`/diff` in Claude Code shows them inside the session. Use whichever lets you
read slowly.

> **⚠️ Warning:** "it's only a refactor" diffs deserve *more* attention, not
> less. A behaviour change hidden in 200 lines of moved code is exactly what
> skimming misses.

---

## Asking the Agent to Explain Its Own Change

The agent is a good tool for understanding its own diff, as long as you treat
the explanation as a **claim to check**, not as the truth. It can describe
what it *meant* to do while the code does something else.

```text
❌ WEAK
explain your changes
```

```text
✅ STRONG
For the reminder job in app/jobs/send_invoice_reminders.ts:
1. Walk me through one run, line by line, for an invoice 8 days overdue.
2. What happens if the job runs twice in the same minute? Point to the line
   that prevents a duplicate email.
3. What happens if InvoiceMailer throws for one invoice?
4. Which files did you change that the plan did not mention, and why?
Quote line numbers so I can check each answer.
```

The STRONG prompt asks for **evidence** (line numbers) and **edge cases**,
not a summary. Then you open the lines and check. If the answer to question 2
is "line 34 checks `reminder_sent_at`", but line 34 actually checks
`status`, you have just found a bug the tests missed.

---

## The Agent as a Second Reviewer

An agent is useful as an extra reviewer, especially for things humans skim:

- `/review` (alias of `/code-review`) asks for a review of your changes;
  `/security-review` focuses on security issues.
- A **fresh session** reviews better than the one that wrote the code: the
  writing session is anchored on its own reasoning. Start a new one (or a
  reviewer subagent, see
  [Subagents](../06-customising-your-agent/05-subagents.md)) and give it only
  the diff and the ticket.

```text
Review the diff from `git diff main...HEAD` against this ticket: <paste>.
Look for: missing authorization checks, behaviour outside the ticket,
error handling that hides failures, and tests that don't test the behaviour.
List findings with file:line. Don't fix anything.
```

But an AI reviewer is a **second** opinion, never the last one. It misses
things, flags non-issues, and cannot know the business context you know.
[Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md)
puts this into the PR flow. The final reviewer is you.

---

## Skill Atrophy and How to Avoid It

**Skill atrophy** means losing a skill you stop practising. If the agent
writes every query, after six months you may not be able to write a correct
`JOIN` from memory, or notice when its `JOIN` is wrong. Review only works if
you still have the skill you are reviewing with.

Signs it is happening:

- You can't start a small task without opening the agent.
- You accept a diff because "it looks like what I would write", but you
  couldn't have written it.
- You debug by asking the agent to try again, not by forming a hypothesis.

Habits that keep the skill:

| Habit | How |
|---|---|
| Predict first | Before reading the agent's diff, sketch how *you* would do it. Compare |
| Do some tickets by hand | Regularly solve a small ticket with no agent at all |
| Explain it back | After merging, explain the change aloud or in a note, from memory |
| Learn from every surprise | When the agent uses something you don't know, look it up in the docs |
| Keep the roadmap routine | The 45-minute daily study and the knowledge base notes, without the agent |

> **📌 Remember:** the goal of your roadmap is to reason about a feature
> *before* writing code. An agent can help you get there faster, or let you
> skip the reasoning entirely. Only the first one makes you mid-level.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Merging because tests pass | Tests can be weak, skipped or wrong | Answer the five questions first |
| Reading the diff file by file, A to Z | No mental model forms | Shape → tests → data → core path |
| Trusting the agent's summary | It describes intent, not what the code does | Ask for line numbers and check them |
| Letting the writing session review itself | It is anchored on its own reasoning | A fresh session or subagent |
| Treating AI review as final | It misses business context | You are the last reviewer |
| Never coding without the agent | Your review skill fades | Some tickets by hand, every week |

---

## Questions to Test Yourself

1. The agent's diff passes CI and its summary says "added reminders". Which
   of the five questions can you answer from that alone?
2. `git diff --stat` shows `package.json` and a migration changed. The ticket
   was "change the reminder email text". What do you do next?
3. Write a prompt asking the agent to explain how its change handles a
   failed email, with evidence you can check.
4. Why does a fresh session review a diff better than the session that wrote
   it?
5. Name two signs of skill atrophy and one habit that counters each.
6. A teammate says "AI review caught nothing, so it's fine". What is wrong
   with that reasoning?

---

## Related

- [How AI Code Goes Wrong](02-how-ai-code-goes-wrong.md) — the specific
  failure modes to look for while reading.
- [Security of AI-Generated Code](03-security-of-ai-generated-code.md) — the
  security pass on every agent diff.
- [Career Roadmap](../../doc/career-roadmap.md) — the One Rule, the daily
  routine and the mindset notes.
- [Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md)
  — review inside the PR workflow.
- [Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md)
  — `git diff` and undoing what you reject.
- [Working with Agents on a Team](../07-advanced/06-working-with-agents-on-a-team.md)
  — keeping your skills sharp as a team practice.
