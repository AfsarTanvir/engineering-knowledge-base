# Agentic Coding

A learning track on working with AI coding agents — from "what is this thing?"
through installing one, prompting it well, and using it on real tickets, up to
customising it, running it in CI and keeping it secure.

An **AI coding agent** is not autocomplete and not a chat window. It is a model
that can read your repository, run commands, edit files, run your tests, look
at the result and try again — in a loop, until the task is done or it gets
stuck. That makes it far more useful than a chatbot, and it also makes it able
to do far more damage when it is wrong.

The hands-on examples use **Claude Code** in VS Code and the terminal, because
that is the setup this repo is written in. The ideas — context, planning,
verification, review, permissions — transfer to every other agent.

> **📌 The whole track in one line:** an agent makes you faster at everything
> you already understand and dangerous at everything you do not — so the skill
> is giving it good context, a way to check its own work, and a reviewer who
> can explain every line it wrote.

## The rule this track is built on

From [doc/career-roadmap.md](../doc/career-roadmap.md):

> **Never merge code you cannot explain.**

Agents do not change that rule. They make it more important. An agent can produce
in ten minutes a diff you would need an hour to understand. If you skip that hour,
you have stopped learning, and you have stopped being able to tell good output
from plausible output. Every part of this track comes back to that.

## Roadmap

| # | Folder | What it answers |
|---|---|---|
| 1 | [foundations/](01-foundations/) | What is an agent, how does the model underneath behave, and why does it get things wrong? |
| 2 | [setup-and-first-session/](02-setup-and-first-session/) | How do I install it, run a first session safely, and undo anything it does? |
| 3 | [prompting-and-context/](03-prompting-and-context/) | How do I ask for work so the result is right the first time? |
| 4 | [everyday-workflows/](04-everyday-workflows/) | How do I use it on real tickets: onboarding, features, bugs, tests, refactors, PRs? |
| 5 | [reviewing-ai-code/](05-reviewing-ai-code/) | How do I review what it wrote, and what does AI code typically get wrong? |
| 6 | [customising-your-agent/](06-customising-your-agent/) | How do I make it fit my project: settings, commands, skills, hooks, MCP, subagents? |
| 7 | [advanced/](07-advanced/) | Parallel agents, CI, prompt injection, cost, building your own, and team practice |

Parts 1–3 are for a complete beginner. Read them before you let an agent
touch a real repository. Parts 4–5 are the daily job. Parts 6–7 are for
once the basics feel boring.

## Status

- [x] 01 — Foundations
- [x] 02 — Setup and first session
- [x] 03 — Prompting and context
- [x] 04 — Everyday workflows
- [x] 05 — Reviewing AI-written code
- [x] 06 — Customising your agent
- [x] 07 — Advanced patterns

Files in this track are deliberately short: **200–250 lines at most**, so each
one fits in a single sitting.

## How to use this

1. **Install it in Part 2 before reading further.** This track has to be
   practised. Open `saas-api` (or any project of your own) and try each file
   as you read it.
2. **Always work on a branch with a clean `git status`.** Then nothing the agent
   does is hard to undo. Part 2 explains why.
3. **Answer the "Questions to Test Yourself" without the agent.** If you need
   the agent to answer questions about the agent, you have not learned it yet.
4. **Keep doing some tickets by hand.** Use the agent for most work, but
   regularly solve something without it. That is how you keep the skill you
   are using it to review.

## How this relates to the rest of the repo

- The **engineering knowledge** an agent cannot replace lives in the other
  tracks: [backend-fundamentals/](../backend-fundamentals/),
  [databases/](../databases/), [caching-and-background-jobs/](../caching-and-background-jobs/),
  [linux-and-deployment/](../linux-and-deployment/). You review agent output
  with that knowledge.
- **Security** of the code agents write and of the agents themselves builds on
  [cybersecurity/](../cybersecurity/), especially threat modeling and supply
  chain.
- **Testing** is the agent's feedback loop. See
  [13-testing-and-quality/](../backend-fundamentals/13-testing-and-quality/).

## What you should be able to do after this track

- Explain what an agent actually does between your prompt and its answer, and
  why it sometimes invents things confidently.
- Install and configure an agent, and run it with permissions you chose on
  purpose rather than clicked through.
- Write a task prompt with a goal, constraints and a definition of done, and
  keep the context window clean across a long task.
- Take a real ticket from plan to reviewed, tested, committed change, and
  explain every line of the diff.
- Spot the typical failure modes of AI code: invented APIs, weakened tests,
  missing authorization checks, and made-up packages.
- Add project memory, permission rules, a hook and an MCP server to a repo,
  and explain the security trade-off each one makes.
- Describe prompt injection against an agent and the setup that limits the
  damage when it happens.
