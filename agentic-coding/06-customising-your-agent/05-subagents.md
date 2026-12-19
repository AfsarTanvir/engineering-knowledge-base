# Subagents

You ask the agent to run the `saas-api` test suite and fix what fails. Three
thousand lines of test output land in the conversation. By the time the fix
is in, the context window is half full of stack traces, and the agent has
quietly lost the constraint you gave it twenty minutes ago.

The work was fine; where it happened was the problem. A subagent does noisy
work elsewhere and brings back only the answer.

> **📌 In one line:** a subagent is a helper with its own context window, its
> own instructions and its own tool list; the main session delegates a task and
> gets back only the result, which keeps your context clean and gives you
> reviewers that did not write the code.

## Table of Contents

1. [What a Subagent Is](#what-a-subagent-is)
2. [Why a Separate Context Helps](#why-a-separate-context-helps)
3. [Built-in Subagents](#built-in-subagents)
4. [Defining One](#defining-one)
5. [A code-reviewer for saas-api](#a-code-reviewer-for-saas-api)
6. [A test-runner for saas-api](#a-test-runner-for-saas-api)
7. [Invoking Them, and Briefing Them Well](#invoking-them-and-briefing-them-well)
8. [When Not to Bother](#when-not-to-bother)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## What a Subagent Is

A **subagent** is a second agent that the main session starts for one task.
It has its own instructions (the markdown body of its file), its own allowed
tools, optionally its own model, and above all **its own context window**. When it finishes, only its final result returns to the main
conversation. Everything it read along the way stays behind.

```mermaid
flowchart LR
    M[Main session] -- "task: run tests, report failures" --> S[test-runner subagent]
    S -- runs npm run test, reads 3,000 lines --> S
    S -- "2 failures: file, line, message" --> M
```

---

## Why a Separate Context Helps

[Managing the Context Window](../03-prompting-and-context/02-managing-the-context-window.md)
explained that a full context makes an agent worse. Subagents help in three ways:

- **Noise stays out.** Test logs, a 40-file search, a long migration history:
  the subagent reads it, you get the summary.
- **Fresh eyes.** A reviewer subagent starts with a fresh context. It did not
  write the code and does not carry your conversation's assumptions, which is
  exactly what makes a second reviewer useful
  ([Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md)).
- **Narrow permissions.** A subagent's `tools` list can be smaller than the main
  session's, so a reviewer simply has no Edit tool.

The docs' token-saving advice agrees: delegate verbose work to subagents,
with `model: haiku` for simple ones.

---

## Built-in Subagents

Claude Code ships with some, and the main agent uses them on its own:

| Built-in | What it is for |
|---|---|
| `Explore` | Fast, read-only searching and reading of the codebase |
| `Plan` | Used in plan mode |
| `general-purpose` | General multi-step side tasks |

You do not have to define anything to benefit from these.

---

## Defining One

A subagent is a markdown file with YAML frontmatter:

| Location | Scope |
|---|---|
| `.claude/agents/<name>.md` | This project; commit it for the team |
| `~/.claude/agents/<name>.md` | You, in every project |

| Field | Required? | What it does |
|---|---|---|
| `name` | Yes | The subagent's name |
| `description` | Yes | When to use it; the main agent delegates based on this |
| `tools` | No | Allowlist of tools; leave a tool out and it cannot use it |
| `disallowedTools` | No | Tools to remove |
| `model` | No | `sonnet`, `opus`, `haiku` or `inherit` |
| `maxTurns` | No | A cap on how long it may run |
| `permissionMode`, `skills`, `mcpServers`, `hooks` | No | Advanced; see the [sub-agents docs](https://code.claude.com/docs/en/sub-agents) |
| `isolation: worktree` | No | Works in its own git worktree ([Part 7](../07-advanced/01-parallel-agents-and-worktrees.md)) |

`/agents` does not run one; at the time of writing (2026) it reminds you to ask
Claude to create a subagent or to edit `.claude/agents/` yourself.

---

## A code-reviewer for saas-api

`.claude/agents/code-reviewer.md`:

```md
---
name: code-reviewer
description: Reviews uncommitted changes in saas-api for bugs, missing authorization, weak tests and convention problems. Use after a change is written and before it is committed.
tools: Read, Glob, Grep, Bash
model: sonnet
---
You review code for saas-api (AdonisJS, TypeScript, PostgreSQL, Redis, BullMQ).
You never edit files. Use Bash only for read-only git commands:
git status, git diff, git log, git show.

1. Run git status and git diff HEAD. Read every changed file in full.
2. Check: every query on companies, projects, tasks or invoices is scoped to
   the current user's company (no lookup by id alone); request bodies go
   through a VineJS validator; no swallowed errors; new behaviour has tests and
   no test was deleted, skipped or loosened; migrations are reversible; no N+1
   queries; no secrets; every new package is flagged.
3. You did not see the conversation that produced this change. If something
   looks deliberate but wrong, flag it as a question, not a fact.

Report findings as High / Medium / Low with file:line, the problem, why it
matters and a suggested fix. End with "Not checked:" and anything you could
not verify. No praise, no summary of what the code does.
```

The `tools` line is enforcement; "use Bash only for read-only git commands" is
asking nicely. Bash is there for `git diff`. For a reviewer that *cannot*
change anything, drop Bash and have the main session say which files changed. The checklist matches the `review-diff`
skill from [file 02](02-custom-commands-and-skills.md): the skill runs in your
context, this runs in a fresh one.

---

## A test-runner for saas-api

`.claude/agents/test-runner.md`:

```md
---
name: test-runner
description: Runs the saas-api test suite and reports failures concisely. Use whenever tests need running after a change, instead of running them in the main conversation.
tools: Bash, Read, Grep, Glob
model: haiku
maxTurns: 10
---
You run tests for saas-api and report the result. You never edit files.

1. Run npm run test, or only the test files you were asked to run.
2. If Postgres or Redis is not reachable, say so and stop.
3. All passing: reply in one line with the number of tests.
4. Failures: for each one give the test name, file:line, the assertion
   message and the 5 most relevant stack-trace lines. You may read the test
   and the code under test to say which one *looks* wrong; say it is a guess.
5. Never modify, skip or delete a test. Run the suite at most twice.
```

`haiku` because running and summarising is simple; `maxTurns` stops it
wandering. It reports rather than fixes: fixing needs to know *why* the change
was made, and that lives in the main session.

---

## Invoking Them, and Briefing Them Well

| How | Example |
|---|---|
| Automatically | The main agent matches your request to a `description` |
| By asking | "Use the code-reviewer subagent on my uncommitted changes" |
| By @-mention | `@"code-reviewer (agent)"` in your prompt |
| From the shell | `claude --agent code-reviewer` |

A subagent knows only what it is told. The delegation message is its entire
brief, so write it like a task prompt
([Writing Good Task Prompts](../03-prompting-and-context/01-writing-good-task-prompts.md)):

```text
❌ WEAK    use the reviewer on this

✅ STRONG  Use the code-reviewer subagent on the uncommitted changes for the
           invoice reminder job. Intended behaviour: once a day, email the owner
           of each overdue invoice at most once, and set reminder_sent_at.
           Pay extra attention to the BullMQ job's retry behaviour (could it
           email twice?) and to company scoping in the overdue-invoices query.
```

Then check its findings. A subagent's review is input to *your* review, never
a replacement for it
([The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md)).

---

## When Not to Bother

- **Small tasks.** For a three-file change, briefing costs more than it saves.
- **When you need the details.** A summary hides the process. While debugging,
  the exact log line is often the clue, and a subagent may summarise it away.
- **When it edits.** Subagent edits are usually **not** restored by `/rewind`
  ([Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md)).
  Prefer subagents that read and report; if one must edit, commit first.
- **Cost.** Each subagent fills its own context window. Several at once
  multiply token use ([Cost Models and Limits](../07-advanced/04-cost-models-and-limits.md)).
- **One subagent per small idea.** Start with the built-ins and one or two of
  your own; add more only after doing the same delegation by hand several times.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| A vague `description` | The main agent never delegates to it | Say what it does and when to use it |
| No `tools` line on a reviewer | You have not chosen what it can do | List only the tools it needs |
| A one-line delegation | The subagent has none of your context | Brief it like a task prompt |
| Letting subagents edit freely | Their edits are usually not rewound | Read-and-report subagents; commit before edits |
| Treating its review as the review | It can miss things or be confidently wrong | You remain the final reviewer |
| Subagents for tiny tasks | Overhead and tokens for no benefit | Main session for small work |

---

## Questions to Test Yourself

1. Explain, using the context window, why a test-runner subagent can make the
   *main* session's later work better.
2. Your code-reviewer approves a change that looks up an invoice by id alone.
   What do you change: the subagent file, your brief, or your own process?
3. Why does `test-runner` report failures instead of fixing them?
4. You remove Bash from the reviewer's tools. What can it no longer do, and
   how does the main session make up for it?
5. A subagent edited six files and you want them back as they were. Why might
   `/rewind` not help, and what should you have done first?
6. Name a task from your own week where a subagent would *not* be worth it.

---

## Related

- [Custom Commands and Skills](02-custom-commands-and-skills.md) — `review-diff`, the same checklist in your context.
- [Hooks](03-hooks.md) — `SubagentStop`, and hooks in subagent frontmatter.
- [MCP Servers](04-mcp-servers.md) — a subagent can have its own `mcpServers`.
- [Parallel Agents and Worktrees](../07-advanced/01-parallel-agents-and-worktrees.md) — `isolation: worktree`.
- Docs: [sub-agents](https://code.claude.com/docs/en/sub-agents).
