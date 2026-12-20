# Working with Agents on a Team

A new developer joins the `saas-api` team. On day two they open a 1,400-line
PR. It compiles, the tests pass, and the description says "Implemented with
Claude." In review you ask why the invoice job uses a new retry helper instead
of the existing one. They do not know. The agent chose it.

Nothing in that story is about the tool. It is about the team never having
agreed how the tool is used: what context it gets, what it may touch, and who
answers for the result.

> **📌 In one line:** share the agent's setup in the repo like any other code,
> write down a few team rules, and keep one principle above all — the person
> who opens the PR owns every line of it, whoever typed it.

## Table of Contents
1. [Share the Setup in the Repo](#share-the-setup-in-the-repo)
2. [A Short Team Agreement](#a-short-team-agreement)
3. [The Author Owns the Code](#the-author-owns-the-code)
4. [Onboarding with an Agent](#onboarding-with-an-agent)
5. [When Not to Use an Agent](#when-not-to-use-an-agent)
6. [Keeping Your Own Skills Sharp](#keeping-your-own-skills-sharp)
7. [Is It Actually Helping?](#is-it-actually-helping)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Share the Setup in the Repo

Everything that makes the agent behave well on *your* project can live in the
repository, so every teammate's session starts from the same knowledge and the
same limits.

| Path | Commit it? | What it gives the team |
|---|---|---|
| `CLAUDE.md` (or `.claude/CLAUDE.md`) | Yes | Commands, conventions, "never do X" ([Part 3](../03-prompting-and-context/03-project-memory-with-claude-md.md)) |
| `.claude/rules/*.md` | Yes | Rules that load only for matching paths |
| `.claude/settings.json` | Yes | Shared permission rules and hooks ([Part 6](../06-customising-your-agent/01-settings-and-permission-rules.md)) |
| `.claude/skills/`, `.claude/agents/` | Yes | Shared workflows and subagents |
| `.claude/hooks/*.sh` | Yes | The scripts the shared hooks call |
| `.mcp.json` | Yes | Shared MCP servers; each teammate approves them before use |
| `CLAUDE.local.md`, `.claude/settings.local.json` | **No** — gitignore | Personal preferences and local overrides |

Treat changes to these files as **code changes that need review**. A new allow
rule, a hook or an MCP server changes what every teammate's agent can do on
their machine — the same reason
[CODEOWNERS for workflows](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md#codeowners-for-workflows)
exists. Adding `/.claude/` and `/.mcp.json` to `CODEOWNERS` is a cheap habit.

If teammates use different agents, an `AGENTS.md` file is a common shared
format. Claude Code reads it directly only when there is no CLAUDE.md; to use
both, put `@AGENTS.md` inside CLAUDE.md so the shared file is imported.

For company-wide policy (for example, deny rules nobody may override),
administrators can use **managed settings**, which take precedence over
everything in the repo. That is an IT decision, not something a project sets.

---

## A Short Team Agreement

Tools do not create team habits. A page of agreed rules does. Keep it short
enough that people actually read it — in `CONTRIBUTING.md` or the README:

```md
## Using AI coding agents on saas-api

- Use them for anything you like; you own the result exactly as if you typed it.
- Work on a branch. Agents never push, never run migrations against shared
  databases, and never get production credentials.
- No customer data, production logs or secrets pasted into prompts.
- New MCP servers, hooks or allow rules go through a normal PR.
- PRs stay small enough for one reviewer to read in one sitting.
- If you cannot explain a line in review, the PR is not ready.
- Optional: tick "AI-assisted" in the PR template if you want reviewers to
  look harder at a part; say which part.
```

Whether to **label AI-assisted PRs** is a team choice. A label can help a
reviewer know where to look harder. It can also turn into a box everyone
ticks. If your team uses one, make it useful: *which part* was generated and
what you checked.

---

## The Author Owns the Code

This is the roadmap's rule at team scale: **never merge code you cannot
explain** — and never *open a PR* with code you cannot explain. "The agent
wrote it" is not an answer in review, any more than "I copied it from Stack
Overflow" was.

Practically, for the author:

- Answer the [5 questions](../../doc/career-roadmap.md#the-one-rule) for every
  non-trivial change before requesting review.
- Write the PR description yourself, or rewrite the agent's draft until it is
  true and complete.
- Split large agent output into PRs a human can review in one sitting.

And for the reviewer:

- Review the code, not the tool. AI-written code gets the same standard, not a
  lighter one ("it's probably fine") or a dismissive one ("it's AI slop").
- Ask the author, not the agent. If the author's answer is "I don't know",
  that is the review finding.

**❌ WEAK PR description:** "Implemented invoice reminders with Claude. Tests
pass."

**✅ STRONG PR description:** what changed and why; the design decision
("reused `retryWithBackoff` from `app/utils`, not a new helper"); how it was
tested; what you are unsure about; and, if the team wants it, which parts
were agent-generated and how you verified them.

---

## Onboarding with an Agent

For a new teammate, an agent is a patient guide to an unfamiliar codebase —
"trace `POST /invoices` from route to database" — as long as they **check the
answers against the code** ([Understanding an Unfamiliar Codebase](../04-everyday-workflows/01-understanding-an-unfamiliar-codebase.md)).
The shared CLAUDE.md doubles as onboarding notes, and the skills folder as a
runbook of "how we do things here".

Two cautions for whoever leads onboarding. Pair with the new person on their
first agent-assisted ticket, so they see how *your team* reviews. And make sure
their first few tickets are small enough that they can explain everything —
the opening story is what happens otherwise.

---

## When Not to Use an Agent

| Situation | Why not | Instead |
|---|---|---|
| You are learning a concept for the first time | The struggle is the learning; the roadmap's daily routine depends on it | Do it by hand; ask the agent to *quiz* you afterwards |
| You cannot describe the task clearly | The agent will confidently build the wrong thing | Write the New Ticket Checklist first |
| A live production incident | Prod credentials and an agent in one shell is the dangerous combination | Follow the runbook yourself; use the agent read-only on logs, elsewhere |
| Code you could not evaluate if it were wrong | You cannot review it, so you cannot own it | Learn enough first, or pair with someone who can |
| A two-line change you already know | Prompting and reviewing take longer than typing | Type it |
| Data or code your company has not approved for AI tools | It is a policy and legal question, not a technical one | Ask first |

---

## Keeping Your Own Skills Sharp

The risk is quiet: you stop practising the skill you need in order to review
the agent. Habits that prevent it:

- **Some tickets by hand.** Regularly, with the agent closed.
- **Plan before you prompt.** Write your own plan using the
  [New Ticket Checklist](../../doc/career-roadmap.md#workflow-change-new-ticket-checklist),
  then compare with the agent's.
- **Explain it back.** After a change, explain it out loud or in your notes
  without looking. If you cannot, you have not learned it yet.
- **Ask "why", not just "do".** "Why a worker here and not inline?" teaches you;
  "add a worker" does not.
- **Keep writing notes** in this knowledge base in your own words.

---

## Is It Actually Helping?

Feeling faster and being faster are different things. You will not find a
trustworthy universal number for "how much agents help", and you do not need
one. You need an honest answer for *you* on *this* codebase.

A simple, private experiment over a month:

| Track per ticket | Why |
|---|---|
| Time from start to merged | The real speed, including review |
| Review rounds and requested changes | Hidden cost of plausible-but-wrong code |
| Bugs found after merge | Quality, not just speed |
| How much of the agent's diff you rewrote | Whether you are prompting well |
| Could you explain every line? (yes/no) | The roadmap's rule |

Compare agent-assisted tickets with by-hand ones of similar size. Look for
where it clearly helps (tests, boilerplate, exploring unfamiliar code) and
where it costs more than it saves. Then use it more in the first group and
less in the second. Re-check every few months: the tools change, and so do you.

> **📌 Remember:** the goal was never "use the agent more". It was to become
> an engineer who can reason about a backend feature — and to ship good work.
> The agent is one tool towards that.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Everyone keeps their own private setup | Inconsistent results; knowledge stays on one laptop | Commit CLAUDE.md, settings, skills; gitignore local files |
| Merging `.claude/` changes without review | Hooks and allow rules run on everyone's machine | Review them like workflows; add CODEOWNERS |
| "The agent wrote it" in review | The author owns the code | Answer the 5 questions before opening the PR |
| Huge agent PRs | Nobody can review 1,400 lines well | Split into reviewable PRs |
| Using the agent for everything, always | Skills you need for review fade | Some tickets by hand; plan before prompting |
| Judging value by feel | Feeling fast hides review and rework cost | Track a few simple measures for a month |

---

## Questions to Test Yourself

1. Which agent-related files in saas-api do you commit, which do you
   gitignore, and why does the split matter?
2. A teammate's PR adds `"Bash"` (every shell command) to the shared allow
   list "to stop the prompts". What do you say in review?
3. In review, the author answers "the agent chose that" about a design
   decision. What happens next, and why?
4. Name three situations where you would deliberately not use an agent.
5. You feel twice as fast with the agent. What would you measure to check, and
   what might the numbers show that the feeling hides?
6. Write three lines for a team agreement that you think matter most for
   saas-api, and justify each.

---

## Related

- [Project Memory with CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md)
  — the shared file at the centre of this.
- [Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md)
  — what goes in the committed settings file.
- [Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md)
  — PR descriptions and review with agents.
- [The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md) — the
  One Rule and skill atrophy.
- [Prompt Injection and Agent Security](03-prompt-injection-and-agent-security.md)
  — why shared hooks and MCP servers need review.
- [Career Roadmap](../../doc/career-roadmap.md) — the rule and the checklist
  this track is built on.
