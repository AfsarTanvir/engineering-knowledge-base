# Cost Models and Limits

It is 3 PM and the agent stops: you have hit your plan's usage limit. You look
back at the day. One session, started at 9 AM, used for six unrelated tasks,
with the full test log pasted in four times and five MCP servers connected
"just in case". None of that felt expensive while you were doing it.

Agent cost is not mysterious. It follows from one fact about how models work,
and once you see it, the habits that waste money become obvious.

> **📌 In one line:** you pay for tokens, and every turn re-reads the whole
> context — so keep sessions short and focused, pick the model and effort for
> the task, cap unattended runs, and check `/usage` and `/context` instead of
> guessing.

## Table of Contents
1. [What You Pay For: Tokens](#what-you-pay-for-tokens)
2. [Two Ways to Pay](#two-ways-to-pay)
3. [Seeing Usage](#seeing-usage)
4. [Choosing a Model](#choosing-a-model)
5. [Effort](#effort)
6. [Capping Unattended Runs](#capping-unattended-runs)
7. [Habits That Waste Tokens](#habits-that-waste-tokens)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What You Pay For: Tokens

A **token** is a chunk of text, roughly a short word or part of a longer one
([How LLMs Work — Just Enough](../01-foundations/02-how-llms-work-just-enough.md)).
Usage is measured in two kinds:

- **Input tokens** — everything the model reads on a turn: system prompt,
  CLAUDE.md, tool definitions, your messages, every file it read, every
  command output, and its own earlier replies.
- **Output tokens** — everything it writes: answers, code, tool calls, and any
  thinking it does before answering.

The fact that explains almost everything: **the model remembers nothing
between turns.** On each turn the whole conversation so far is sent again
([The Agent Loop and Tools](../01-foundations/03-the-agent-loop-and-tools.md)).
A 500-line test log you pasted at 10 AM is still being read at 3 PM, on every
single turn, until you clear it. Providers can cache repeated parts of a
prompt so they cost less, but they still fill the context window.

So cost grows with **how long the context is** multiplied by **how many turns
you take**. A focused session is cheaper per turn *and* gives better answers,
because the model is not wading through stale material
([Managing the Context Window](../03-prompting-and-context/02-managing-the-context-window.md)).

---

## Two Ways to Pay

| | Subscription (Pro, Max, Team, Enterprise…) | API key (Console) |
|---|---|---|
| How you log in | `claude`, then log in in the browser | `ANTHROPIC_API_KEY` in the environment |
| What you pay | A fixed plan price | Per token used |
| What runs out | Plan **usage limits**; you wait for them to reset | Money; and API rate limits |
| Good for | Daily interactive work | Scripts, CI, the Agent SDK |

> **⚠️ Warning:** credentials have a precedence order, and an
> `ANTHROPIC_API_KEY` in your environment **wins over your subscription
> login**. A key left in `~/.bashrc` from an experiment means your daily work is
> silently billed per token. Run `claude auth status` (or `/status`) to see
> which account a session uses.

Exact plan prices and limits change, so they are not repeated here. Read them
in your account and in the [costs docs](https://code.claude.com/docs/en/costs).

---

## Seeing Usage

Three tools, all worth using before you guess:

| Tool | What it shows | When |
|---|---|---|
| `/usage` (alias `/cost`) | Session cost, plan limits, activity | End of a task; when you feel slow or limited |
| `/context` | A coloured grid of what fills the context, with hints | When answers get worse; before a big task |
| `total_cost_usd` in `claude -p --output-format json` | Cost of one headless run | Scripts and CI ([file 02](02-headless-mode-and-ci.md)) |

`/context` is the one beginners skip and should not. It shows roughly *what* is
taking space — CLAUDE.md, MCP tool definitions, conversation — so you know
whether to `/clear`, `/compact`, trim CLAUDE.md, or turn off a server.

---

## Choosing a Model

Claude Code works with several models. Use the **aliases**; they point at the
current version of each model, so your settings do not go stale.

| Alias | Use it for (generally) |
|---|---|
| `haiku` | Small, quick, mechanical work; cheap subagents |
| `sonnet` | Everyday coding: features, tests, refactors |
| `opus` | The hardest reasoning: tricky bugs, design, planning |
| `opusplan` | `opus` while planning, `sonnet` while executing the plan |
| `sonnet[1m]`, `opus[1m]` | A larger context window, when a task truly needs it |
| `default` | Whatever your account's default is |

Other aliases exist (`fable`, for example), and what each one means changes
over time, so check `/model` and the
[model configuration docs](https://code.claude.com/docs/en/model-config).

Switch with `/model sonnet` in a session, `claude --model opus` at start, the
`ANTHROPIC_MODEL` environment variable, or `"model"` in settings.

`opusplan` matches the workflow from
[Explore, Plan, Code, Commit](../03-prompting-and-context/04-explore-plan-code-commit.md):
the plan is where a stronger model's judgement pays off; once the plan is
reviewed, carrying it out is more routine.

> **💡 Tip:** a larger context window is not free. Every turn of a big context
> is a big input. Reach for `[1m]` when the task needs it, not as a way to avoid
> `/clear`.

---

## Effort

**Effort** sets how much the model thinks before it answers:
`/effort [low|medium|high|xhigh|max|auto]` in a session, or `--effort` at
start. More effort means more thinking tokens and more time. It helps on hard
problems and is waste on easy ones.

| Task in saas-api | Sensible effort |
|---|---|
| Rename a variable, fix a typo, add a log line | Low |
| A normal endpoint with tests | Default / medium |
| A race condition in the BullMQ worker, a tricky migration plan | High or above |

---

## Capping Unattended Runs

In an interactive session you notice when something goes wrong. In a script
you do not. For every headless run, set:

```bash
claude -p "Summarise failing tests in test-output.txt" \
  --model haiku --max-turns 5 --max-budget-usd 0.25 \
  --permission-mode dontAsk --allowedTools "Read,Grep"
```

`--max-budget-usd` caps what one run may spend; the value is your choice of
ceiling, not an estimate of what the run costs. `--max-turns` stops a stuck
loop. In the GitHub Action, put the same flags in `claude_args`.

---

## Habits That Waste Tokens

Each fix below comes from the official cost guidance. The *why* column is the
part to remember, because it is the same mechanism every time: **less text in
context, on fewer turns.**

| Habit | Why it costs | Fix |
|---|---|---|
| One session for many unrelated tasks | Old tasks are re-read on every new turn | `/clear` between tasks |
| Letting the context fill up | Every turn carries the whole history | `/compact Keep the migration plan; drop test logs` |
| A 400-line CLAUDE.md | Loaded into every session, read on every turn | Keep it under ~200 lines; move workflows into skills, which load only when used |
| Many MCP servers and plugins enabled | Their tool definitions take context in every session | Disable unused servers with `/mcp`; prefer CLI tools like `gh` |
| Full test or build logs in context | Thousands of lines, mostly passing tests | A hook that filters output; run only the relevant tests |
| High effort for trivial edits | Thinking tokens spent on nothing | Lower `/effort` |
| Exploring a big area in the main session | Every file read stays in your context | A subagent: its reads stay in *its* context, only the summary returns; `model: haiku` for simple ones |
| Vague prompts | The agent reads widely to work out what you meant | Name the files, the goal and the check |
| Coding before planning on a complex task | A wrong direction costs a whole implementation | Plan mode first |

**❌ WEAK:** "Something is wrong with invoices, look around and fix it."
The agent reads controllers, models, services and tests to find out what
"wrong" means — all of it now in context for the rest of the session.

**✅ STRONG:** "`computeTotal()` in `app/services/invoice_service.ts` ignores
the discount when `taxRate` is 0. The failing case is in
`tests/unit/invoice_service.spec.ts`. Read those two files, fix it, and run
`npm test -- --files invoice_service`." Two files, one check, few turns.

> **📌 Remember:** a cheap session and a good session are usually the same
> session — short, focused, with the right files and a check to run.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| A stray `ANTHROPIC_API_KEY` in your shell | Overrides your subscription; you pay per token | `claude auth status`; remove it |
| Never running `/context` | You cannot fix what you cannot see | Check it when quality drops or before big tasks |
| `opus` at max effort for every edit | Slow, and spends limits on trivial work | Match model and effort to the task |
| Scripts with no `--max-budget-usd` or `--max-turns` | One stuck loop can run for a long time | Cap every unattended run |
| Every MCP server "just in case" | Constant context cost, plus injection risk | Enable what this project uses |
| Using `[1m]` instead of `/clear` | Bigger context, bigger input every turn | Clear between tasks; compact with focus |

---

## Questions to Test Yourself

1. Explain, using the word "turn", why pasting a long log early in a session
   costs more than pasting it late.
2. Your bill shows per-token API charges, but you have a Max subscription.
   What is the most likely cause, and how do you check?
3. `/context` shows MCP tool definitions taking a large share before you have
   typed anything. What do you do?
4. Which model and effort would you pick for: renaming a column across five
   files; designing a retry strategy for the invoice reminder worker? Why?
5. Why does moving a long "how to write a migration" section from CLAUDE.md
   into a skill save tokens?
6. A teammate's nightly script has no caps. Write the flags you would add, and
   explain what each protects against.

---

## Related

- [Managing the Context Window](../03-prompting-and-context/02-managing-the-context-window.md)
  — `/clear`, `/compact` and context hygiene in practice.
- [Project Memory with CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md)
  — keeping the always-loaded file short.
- [Subagents](../06-customising-your-agent/05-subagents.md) — separate context
  for verbose work.
- [Headless Mode and CI](02-headless-mode-and-ci.md) — `total_cost_usd` and
  capped runs.
- [Parallel Agents and Worktrees](01-parallel-agents-and-worktrees.md) — every
  parallel session costs, merged or not.
