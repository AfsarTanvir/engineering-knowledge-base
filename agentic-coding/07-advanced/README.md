# Part 7 — Advanced Patterns

By now the agent is part of your daily work. You plan with it, review its
diffs, and your `saas-api` repo has a CLAUDE.md, permission rules and a hook or
two. The next questions are bigger: can it work on two things at once? Can it
run in CI with nobody watching? What happens when the text it reads is written
by an attacker? What does all this cost — and is it actually making you, and
your team, better?

This part answers those. It is the last part of the track, and every file in
it comes back to the same idea as the first: the agent multiplies what you
do, so the limits you set and the review you do matter more as it gets more
capable, not less.

> **📌 The whole part in one line:** run agents in parallel, in CI and in your
> own programs only with isolation, caps and least privilege — assume anything
> they read may be hostile — and judge the results by what you can review and
> explain, not by how much code appears.

## Files

1. [Parallel Agents and Worktrees](01-parallel-agents-and-worktrees.md) — git
   worktrees from scratch, `claude --worktree`, writer/reviewer pairs, fan-out,
   and why your review capacity is the real limit.
2. [Headless Mode and CI](02-headless-mode-and-ci.md) — `claude -p`, JSON
   output with `jq`, turn and budget caps, `dontAsk`, and a hardened GitHub
   Actions workflow for `@claude` mentions.
3. [Prompt Injection and Agent Security](03-prompt-injection-and-agent-security.md)
   — attacks on the agent itself, the dangerous combination, and the defences:
   deny rules, sandbox, containers, no real secrets, trust before you load.
4. [Cost Models and Limits](04-cost-models-and-limits.md) — tokens, why every
   turn re-reads the context, `/usage`, `/context`, models, effort, and the
   habits that waste tokens.
5. [Building Your Own Agent](05-building-your-own-agent.md) — the raw tool
   loop, a minimal Agent SDK script for saas-api, and when building one is
   worth it. An introduction only.
6. [Working with Agents on a Team](06-working-with-agents-on-a-team.md) —
   shared setup in the repo, a team agreement, who owns the code, when not to
   use an agent, and checking honestly whether it helps.

## Read in this order

Read 3 before 1 and 2 if you only have time for one file: prompt injection is
the risk that grows with everything else in this part. Otherwise read 1 → 6 in
order. Files 1 and 2 build on each other (fan-out scripts are made of
`claude -p` calls). File 4 explains the cost of everything in 1 and 2. File 5
is optional and deliberately short on depth, because your roadmap parks
"AI agents" as a field of study. Finish with 6, which is the track's closing
argument.

## What you should be able to do after this part

- Run two agent sessions on one repo in separate worktrees, with a fresh
  read-only session reviewing the other's diff.
- Script the agent with `claude -p`, JSON output and `jq`, with explicit tools,
  turn and budget caps, and set up the GitHub Action with least privilege,
  SHA-pinned actions and a trigger gate.
- Explain prompt injection, spot the "private data + untrusted content + a way
  out" combination in a setup, and remove at least one leg of it.
- Read `/usage` and `/context`, choose a model and effort for a task, and name
  the habits that waste tokens and why.
- Describe the tool loop underneath every agent, and say when the Agent SDK is
  worth using instead of the CLI.
- Write a short team agreement for agent use and defend "the author owns the
  code" in review.

## Where this connects

- **Back across the track:** permissions from
  [Part 2](../02-setup-and-first-session/03-permissions-and-modes.md), context
  from [Part 3](../03-prompting-and-context/02-managing-the-context-window.md),
  review from [Part 4](../04-everyday-workflows/06-commits-prs-and-code-review.md)
  and [Part 5](../05-reviewing-ai-code/01-the-review-mindset.md), and settings,
  hooks, MCP and subagents from [Part 6](../06-customising-your-agent/). The
  loop itself is [Part 1](../01-foundations/03-the-agent-loop-and-tools.md).
- **Security:** [cybersecurity/](../../cybersecurity/) — threat modeling in
  [01-security-mindset/](../../cybersecurity/01-security-mindset/), CI and
  dependencies in
  [04-supply-chain-and-dependencies/](../../cybersecurity/04-supply-chain-and-dependencies/),
  containers in
  [05-infrastructure-security/](../../cybersecurity/05-infrastructure-security/),
  and leaks in
  [06-detection-and-response/](../../cybersecurity/06-detection-and-response/).
- **Secrets:** [Secrets and Configuration](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md)
  — the rule that keeps an injected agent from finding anything worth taking.
- **The rule:** [doc/career-roadmap.md](../../doc/career-roadmap.md) — never
  merge code you cannot explain. That is where this track started, and where
  it ends.
