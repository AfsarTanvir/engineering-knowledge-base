# Part 5 — Reviewing AI-Written Code

The agent says "done". The tests are green, the summary is confident, and the
diff is 300 lines across files you never opened. Before agents, the slow part
of your job was writing code. Now writing is cheap, and the slow part — the
part that decides whether the change is correct, safe and yours — is reading
it.

This part ties straight back to the rule your roadmap is built on:
**"Never merge code you cannot explain."** Agents do not relax that rule; they
make it the main thing you do all day. Here you learn how to review agent
output efficiently, what it typically gets wrong, and which security bugs it
reproduces most often.

> **📌 The whole part in one line:** read every agent diff until you can answer
> the roadmap's five questions, look first for the failure modes agents
> repeat, run a security pass, and keep enough of your own skill to tell
> correct from merely plausible.

## Files

1. [The Review Mindset](01-the-review-mindset.md) — the One Rule and the
   five questions applied to agent diffs, reading a diff in the right order,
   making the agent explain itself with evidence, and avoiding skill atrophy.
2. [How AI Code Goes Wrong](02-how-ai-code-goes-wrong.md) — a field guide:
   invented APIs, outdated versions, scope creep, swallowed errors, fake
   success, weakened tests, special-cased tests and wrong business logic.
3. [Security of AI-Generated Code](03-security-of-ai-generated-code.md) —
   missing authorization (IDOR), injection, secrets, insecure defaults,
   slopsquatting, and verifying every new dependency with `npm view`.

## Read in this order

Read 1 → 3 in order. File 1 gives you the habit and the reading order; file 2
gives you what to look for while reading; file 3 adds the security pass that
runs after the normal review.

Then take your last agent-written change (or ask the agent for a small one on
a branch) and review it with all three: the five questions, the `git diff
--stat` → tests → data → core path order, the failure-mode searches, and the
six-point security pass. Write your answers into the PR description.

## What you should be able to do after this part

- Answer the roadmap's five questions about an agent diff, and say which
  answers you had to go and find out.
- Read a large diff in an order that builds understanding, and make the agent
  explain its change with line numbers you then check.
- Spot invented APIs, weakened or special-cased tests, swallowed errors and
  out-of-scope changes within minutes, with a check for each.
- Find a missing authorization check in an agent-written endpoint and name the
  test that proves the fix.
- Verify a dependency the agent suggests before it is installed, and explain
  slopsquatting.
- Name the habits that keep your own skills sharp while you use an agent daily.

## Where this connects

- **The rule itself:** [doc/career-roadmap.md](../../doc/career-roadmap.md#the-one-rule)
  — the One Rule, the five questions and the daily routine.
- **Preventing the problems upstream:** good prompts and plans in
  [Part 3](../03-prompting-and-context/), tests as the agent's feedback loop in
  [Tests and TDD with an Agent](../04-everyday-workflows/04-tests-and-tdd-with-an-agent.md).
- **Review inside the PR flow:** [Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md).
- **The security fundamentals behind file 3:**
  [06-authorization/](../../backend-fundamentals/06-authorization/),
  [11-api-security/](../../backend-fundamentals/11-api-security/) and
  [cybersecurity/](../../cybersecurity/).
- **Attacks on the agent itself, not its code:**
  [Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md).

## Next

Part 6 — [Customising Your Agent](../06-customising-your-agent/) turns the
rules you have been asking for in prompts into settings, skills, hooks and
subagents the tool enforces.
