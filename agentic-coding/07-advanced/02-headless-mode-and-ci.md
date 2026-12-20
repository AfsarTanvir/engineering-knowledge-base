# Headless Mode and CI

Every Monday you run the tests, skim the failures and post a summary for the
team. A perfect agent task — if it could run from a script or GitHub Actions
with nobody watching. It can, but "nobody watching" removes the main safety
feature of Parts 2–6: you, reading each permission prompt. Headless runs need
their guardrails written down in advance.

> **📌 In one line:** `claude -p` turns the agent into a command you can script
> and run in CI — so decide its tools, turns, budget and secrets up front,
> because there is no human at the permission prompt.

## Table of Contents
1. [Print Mode: One Prompt In, One Answer Out](#print-mode-one-prompt-in-one-answer-out)
2. [JSON Output and jq](#json-output-and-jq)
3. [Guardrails for Unattended Runs](#guardrails-for-unattended-runs)
4. [A Script: Summarise Failing Tests](#a-script-summarise-failing-tests)
5. [The GitHub Action and @claude Mentions](#the-github-action-and-claude-mentions)
6. [Hardening the Workflow](#hardening-the-workflow)
7. [Common Mistakes](#common-mistakes)
8. [Questions to Test Yourself](#questions-to-test-yourself)
9. [Related](#related)

---

## Print Mode: One Prompt In, One Answer Out

**Headless** means "without the interactive interface": **print mode**,
`claude -p "query"` (or `--print`), runs one task, prints the answer and exits.

```text
$ claude -p "In two sentences, what does app/jobs/send_invoice_reminders.ts do?"
It loads invoices whose due date has passed and status is still "sent",
then queues one reminder email per invoice through BullMQ...

$ npm test 2>&1 | claude -p "Which tests failed, and what is the most likely cause of each?"
```

Pipes work, as the second command shows. It exits `0` on success and non-zero
on failure, so scripts and CI steps can react. To continue a previous run:
`claude -p "Continue" --resume "$session_id"`.

---

## JSON Output and jq

A script wants structure: `--output-format json` returns one object with
`result` (the answer), `session_id` and `total_cost_usd`. `jq` (from
[Logs, Disks and Debugging — Part 1](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-1.md))
pulls them out.

```bash
out=$(claude -p "Summarise this project in 5 bullet points" --output-format json)
echo "$out" | jq -r '.result'           # the answer text
echo "$out" | jq -r '.session_id'       # to --resume later
echo "$out" | jq -r '.total_cost_usd'   # what this run cost
```

`--output-format stream-json` (needs `--verbose`) emits events as they happen,
for showing progress; `json` is enough when you only need the final answer.

---

## Guardrails for Unattended Runs

Interactively, anything not pre-approved asks you. A script has nobody to ask:

| Guardrail | Flag | What it prevents |
|---|---|---|
| Which tools it may use | `--allowedTools "Read,Grep,Bash(npm test *)"` | Edits or commands you never meant to allow |
| What happens to anything else | `--permission-mode dontAsk` | Hanging on a prompt; unapproved actions are denied instead |
| How long it may loop | `--max-turns 5` | A confused agent going round in circles |
| How much it may spend | `--max-budget-usd 0.50` | A runaway bill (the number is your choice of cap, not a price) |
| What it loads from your machine | `--bare` | Your personal hooks, skills, MCP servers and CLAUDE.md changing the result |

`dontAsk` is the key one: only the tools you listed (plus reads) run, and
anything that would have prompted is refused. Rule syntax is the same as in
[Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md).
`--bare` skips hooks, skills, plugins, MCP servers, auto memory and CLAUDE.md
discovery, so the run behaves the same on your laptop and on a runner. It needs
`ANTHROPIC_API_KEY`. Leave it off when you *want* CLAUDE.md conventions applied.

> **⚠️ Warning:** `--dangerously-skip-permissions` (bypass mode) means "run
> anything". Never in a script on your own machine — only in a throwaway
> container or VM ([file 03](03-prompt-injection-and-agent-security.md)).

---

## A Script: Summarise Failing Tests

```bash
#!/usr/bin/env bash
# scripts/test-summary.sh — run tests, ask the agent to summarise failures
set -uo pipefail

npm test > test-output.txt 2>&1
status=$?
if [ "$status" -eq 0 ]; then
  echo "All tests passed."; exit 0
fi

out=$(claude -p "Read test-output.txt. For each failing test give: file, test
name, and the most likely cause in one line. Do not suggest fixes." \
  --output-format json \
  --permission-mode dontAsk \
  --allowedTools "Read,Grep" \
  --max-turns 5 \
  --max-budget-usd 0.50) || { echo "agent run failed" >&2; exit 1; }

echo "$out" | jq -r '.result'
echo "cost: $(echo "$out" | jq -r '.total_cost_usd') USD" >&2
```

The agent may not run commands, edit files or reach the network: the script
runs the tests and hands over a file. **Your script does the actions; the
agent does the reading and reasoning.** Widen its tools only when needed.

**❌ WEAK:** `claude -p "fix the tests" --dangerously-skip-permissions` in a
cron job — unbounded tools, turns and spend, nobody reviewing. **✅ STRONG:**
the script above — read-only tools, caps, a narrow prompt, a human who decides.

---

## The GitHub Action and @claude Mentions

`anthropics/claude-code-action@v1` runs Claude Code inside a GitHub Actions
job. **Interactive:** someone writes `@claude` in an issue or PR comment (the
`trigger_phrase` input) and the agent answers or opens changes.
**Automation:** you give it a `prompt` input and trigger it on a schedule or
when a PR opens. Set it up with `/install-github-app` inside Claude Code, or
install the Claude GitHub App by hand and add `ANTHROPIC_API_KEY` (or a
`CLAUDE_CODE_OAUTH_TOKEN` from `claude setup-token`) as a repository secret.
Inputs change between versions: check the
[GitHub Actions docs](https://code.claude.com/docs/en/github-actions).

```yaml
# .github/workflows/claude.yml
name: Claude on mention

on:
  issue_comment:
    types: [created]
  pull_request_review_comment:
    types: [created]

permissions: {}                     # nothing by default; the job asks below

jobs:
  claude:
    # Only run for @claude from people with write access to the repo.
    if: >-
      contains(github.event.comment.body, '@claude') &&
      contains(fromJSON('["OWNER","MEMBER","COLLABORATOR"]'), github.event.comment.author_association)
    runs-on: ubuntu-latest
    timeout-minutes: 15
    permissions:
      contents: write               # push a branch with its changes
      pull-requests: write          # comment on and open PRs
      issues: write                 # reply in issues
    steps:
      - uses: actions/checkout@<40-character-commit-sha>  # v4
        with:
          fetch-depth: 1
      - uses: anthropics/claude-code-action@<40-character-commit-sha>  # v1
        with:
          anthropic_api_key: ${{ secrets.ANTHROPIC_API_KEY }}
          claude_args: "--max-turns 10 --model sonnet"
```

`claude_args` passes extra CLI flags, so the caps above apply here too. The
`<...>` SHAs are placeholders: copy real ones from each action's releases page.

> **⚠️ Warning:** these `permissions:` are a starting point. Begin from the
> official docs example and remove every scope you do not need: an agent that
> only *comments* needs no `contents: write`.

---

## Hardening the Workflow

All of [Securing the Pipeline — Part 1](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md)
applies, plus a twist: this job exists to **act on text other people wrote**.

1. **Pin by SHA, not tag.** `@v1` is a movable tag; a stolen maintainer token
   could point it at new code, as in the
   [tj-actions incident](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md#two-real-incidents).
   Let Dependabot keep the SHAs fresh.
2. **Least-privilege `permissions:`** — `{}` at workflow level, then per job.
3. **Gate who can trigger it.** On a public repo anyone can comment; the `if:`
   above allows only owners, members and collaborators.
4. **No secrets for untrusted fork PRs.** Never switch to
   `pull_request_target` just so an automated review can see secrets on fork
   PRs — that runs strangers' code next to your keys
   ([pull_request vs pull_request_target](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md#pull_request-vs-pull_request_target)).
5. **Treat the comment as untrusted input.** Comments, issue bodies and diffs
   can carry instructions aimed at the agent (file 03). Never interpolate
   `${{ github.event.comment.body }}` into `run:`; give no unneeded secrets.
6. **Cap turns, time and spend** — `--max-turns`, `timeout-minutes`, and a
   spend limit on the API key's account.
7. **Protect the result.** The agent pushes a branch or opens a PR; branch
   protection and required review
   ([Securing the Pipeline — Part 2](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-2.md#branch-protection-and-rulesets))
   make sure a human still approves the merge.

> **📌 Remember:** the agent in CI is a new contributor who follows
> instructions from anyone. Give it the access you would give them on day one.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Bypass mode in a script on your laptop | "Run anything" with nobody watching | `dontAsk` plus an explicit `--allowedTools` list |
| No `--max-turns` or budget cap | A stuck loop runs until it costs real money | Always set both in scripts and `claude_args` |
| `uses: anthropics/claude-code-action@v1` in a sensitive repo | A moved tag runs new code with your secrets | Pin the full commit SHA, let Dependabot update it |
| Anyone can trigger `@claude` | Strangers spend your budget and steer the agent | Gate on `author_association` |
| `pull_request_target` to get secrets for fork PRs | Untrusted code runs next to your keys | `pull_request` with no secrets, or no agent on fork PRs |

---

## Questions to Test Yourself

1. What is the difference between `--permission-mode dontAsk` and bypass mode,
   and why is only one of them acceptable in a cron job on your laptop?
2. Write a one-line command that asks the agent to explain `git diff main` and
   prints only the answer text using `jq`.
3. In the test summary script, why does the script run `npm test` itself
   instead of allowing `Bash(npm test *)`?
4. When would you use `--bare`, and when would it make the result worse?
5. Your public repo's `@claude` workflow has no `if:` condition. Describe two
   ways a stranger could abuse it.
6. A teammate wants the agent to review fork PRs "with access to staging
   secrets so it can run integration tests". What do you tell them?

---

## Related

- [Prompt Injection and Agent Security](03-prompt-injection-and-agent-security.md)
  — why text in comments and PRs is an attack surface for this workflow.
- [Cost Models and Limits](04-cost-models-and-limits.md) — `total_cost_usd`,
  `--max-budget-usd` and what drives cost.
- [Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md)
  — the rule syntax `--allowedTools` uses.
- [Securing the Pipeline — Part 1](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md)
  and [Part 2](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-2.md)
  — permissions, SHA pinning, fork PRs, OIDC and branch protection.
- [GitHub Actions](../../cloud-devops/ci-cd/github-actions.md) — workflow
  basics: triggers, jobs and secrets.
