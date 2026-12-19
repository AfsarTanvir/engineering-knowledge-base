# Custom Commands and Skills

Every time you add a migration to `saas-api` you type the same paragraph:
"generate it with Ace, follow the last migration's style, write a real `down()`,
index the foreign key, do not run it." The fourth time, you forget the `down()`
line, and the agent writes an empty one.

A prompt you type more than twice is a procedure. Procedures belong in a file,
reviewed and versioned, not in your memory.

> **📌 In one line:** a skill is a saved prompt in `.claude/skills/<name>/SKILL.md`
> that you run as `/<name>` or that the agent loads when your request matches
> its `description`; it replaces the older `.claude/commands/` files.

## Table of Contents

1. [What a Skill Is](#what-a-skill-is)
2. [Where Skills Live, and Legacy Commands](#where-skills-live-and-legacy-commands)
3. [The Frontmatter Fields](#the-frontmatter-fields)
4. [`description` Is the Trigger](#description-is-the-trigger)
5. [Skill 1: new-migration](#skill-1-new-migration)
6. [Skill 2: review-diff](#skill-2-review-diff)
7. [Skill, CLAUDE.md, Hook or Subagent?](#skill-claudemd-hook-or-subagent)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What a Skill Is

A **skill** is a markdown file of instructions with a small YAML header
(**frontmatter**, the block between two `---` lines). It is used two ways:

- **You invoke it** by typing `/new-migration add reminder_sent_at to invoices`.
  Everything after the name is the **arguments**.
- **The agent loads it** on its own when your request matches the skill's
  `description`, unless you have turned that off.

Until used, the agent sees little more than the description; the body loads
when needed. [CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md),
by contrast, is loaded into every session whether relevant or not.

---

## Where Skills Live, and Legacy Commands

| Path | Scope |
|---|---|
| `.claude/skills/<name>/SKILL.md` | This project. Commit it; the team shares it |
| `~/.claude/skills/<name>/SKILL.md` | Personal, all your projects |
| `.claude/commands/<name>.md` | **Legacy** custom command; still works |

Older repos use `.claude/commands/deploy-notes.md` to create `/deploy-notes`.
That still works, but at the time of writing (2026) the docs say custom commands
have been merged into skills; both create `/<name>`. **Write new ones as skills.**
Avoid built-in names: `/review` exists (alias of `/code-review`), hence `review-diff`.

---

## The Frontmatter Fields

All fields are optional. The ones you will actually use:

| Field | What it does |
|---|---|
| `name` | The command name, `/<name>` |
| `description` | What it is for and when to use it. **Recommended**: it is how the agent decides to load it |
| `argument-hint` | A hint for what arguments to pass |
| `disable-model-invocation: true` | Only **you** can run it; the agent never loads it on its own |
| `user-invocable: false` | The opposite: only the agent can load it, not you |
| `allowed-tools`, `model`, `context: fork` | Tool access, model and context for the skill; see the [skills docs](https://code.claude.com/docs/en/skills) before using |

Inside the body:

- `$ARGUMENTS` is replaced with everything you typed after the name.
- `$ARGUMENTS[0]` or `$0` is the first argument, `$1` the second (0-based).
- A line `` !`some command` `` **runs that command** and puts its output into
  the prompt before the agent reads it. This is called **dynamic context**.

---

## `description` Is the Trigger

The agent decides from the description whether a skill applies to what you
asked. A vague one is never loaded, or loaded for the wrong thing.

```text
❌ WEAK    description: Migration helper
✅ STRONG  description: Create a new AdonisJS Lucid database migration in saas-api
           following team conventions (reversible down, indexed foreign keys).
```

The strong one names the framework, the project and what "correct" means:
what it does, and when you would call it.

**When to set `disable-model-invocation: true`:** whenever running the skill
has side effects you want to choose the moment for: creating files, running a
migration, opening a PR, deploying. A skill that only reads and reports (like
`review-diff`) is safe for the agent to load on its own.

---

## Skill 1: new-migration

`.claude/skills/new-migration/SKILL.md`:

```md
---
name: new-migration
description: Create a new AdonisJS Lucid database migration in saas-api following team conventions (reversible down, indexed foreign keys).
argument-hint: "<what changes, e.g. add reminder_sent_at to invoices>"
disable-model-invocation: true
---

Create one database migration for: $ARGUMENTS

1. Read the two most recent files in database/migrations/ and copy their style.
2. Generate the file with `node ace make:migration`. Check
   `node ace make:migration --help` for flags; do not guess them.
3. Every up() must have a down() that fully reverses it. Never leave down() empty.
4. Column names are snake_case. Timestamps use { useTz: true }.
5. Every foreign key column gets an index. Choose onDelete explicitly and
   tell me which you chose and why.
6. Adding a NOT NULL column to a table that already has rows: stop and ask me
   whether to add it nullable, backfill, then add the constraint.
7. If the Lucid model in app/models/ needs a new column, update it too.
8. Do NOT run the migration. Show me the file(s) and a one-paragraph summary.
```

Run it as `/new-migration add reminder_sent_at (nullable timestamp) to invoices`.

Step 8 is belt and braces: the `ask` rule for `node ace migration*` from
[01-settings-and-permission-rules.md](01-settings-and-permission-rules.md)
would prompt anyway. Steps 2 and 6 say *where not to guess*: agents invent
flags, and choose data-migration strategies silently.

---

## Skill 2: review-diff

`.claude/skills/review-diff/SKILL.md`:

```md
---
name: review-diff
description: Review the current uncommitted changes in saas-api against the team checklist. Use when the user asks to review their diff, changes, or work before committing.
---

Review these uncommitted changes. Do not edit any files.

## Changes

!`git status --short`

!`git diff HEAD`

## Checklist

- Authorization: every query on companies, projects, tasks or invoices is
  scoped to the current user's company. Flag any lookup by id alone (IDOR).
- Validation: every new request body goes through a VineJS validator.
- Errors: no empty catch blocks, no errors swallowed or logged and ignored.
- Tests: new behaviour has tests; no test was deleted, skipped or loosened.
- Database: migrations are reversible; no N+1 queries in new loops.
- Secrets and deps: no secrets in code; flag every new package in package.json.

## Output

For each finding: severity (high / medium / low), file:line, the problem,
and a suggested fix. Then list anything you could not check.
For the largest change, answer: what problem does it solve, what would
happen without it, and what can go wrong?
```

When it runs, `` !`git diff HEAD` `` executes **before** the agent reads the
prompt, so the diff is already in front of it: no "let me look at your
changes" step. `HEAD` covers staged and unstaged edits, but **not new untracked
files**; that is why `git status --short` is there too, so they are at least listed.

The last three questions come from the roadmap's
[five questions](../../doc/career-roadmap.md#the-one-rule). The agent's answer
is a draft for *you* to check, not a replacement for answering them yourself
([The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md)).

> **⚠️ Warning:** a `` !`...` `` line runs a shell command on your machine when
> the skill is used. In a repository you cloned, read `.claude/skills/` before
> you use its skills, exactly as you would read a `Makefile` before `make`.

---

## Skill, CLAUDE.md, Hook or Subagent?

| You want... | Use | Why |
|---|---|---|
| A fact true in every session ("tests: `npm run test`") | CLAUDE.md | Always loaded; keep it short |
| A procedure you run sometimes ("new migration") | Skill | Loaded only when used |
| Something that must happen **every** time (format after edits) | [Hook](03-hooks.md) | A script, not a request |
| A big side task whose output would flood your context | [Subagent](05-subagents.md) | Its own context window |
| The same skills across many repos or a team | A plugin (`/plugin`) | Bundles skills, agents, hooks and MCP servers |

A useful test: if forgetting it once causes a bug, it is a hook; if it is
knowledge, CLAUDE.md; if it is a recipe, a skill. The docs suggest moving long
workflows out of CLAUDE.md into skills to save tokens: a "How to add a
migration" section in CLAUDE.md is a skill waiting to be extracted.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| A one-word `description` | The agent cannot tell when the skill applies | Say what it does, for which project, and when |
| Side-effect skills the agent can trigger | It may create files or run things when you only asked a question | `disable-model-invocation: true` |
| Starting new work in `.claude/commands/` | Legacy; skills are the current mechanism | `.claude/skills/<name>/SKILL.md` |
| Naming a skill `review` | Clashes with the built-in `/review` | A distinct name like `review-diff` |
| Using third-party skills unread | `` !`...` `` lines run shell commands | Read every skill like code before using it |
| A skill that says "do it properly" | Vague prompts give vague results, saved or not | Concrete steps, and where *not* to guess |

---

## Questions to Test Yourself

1. You type "can you check my changes before I commit?" and `review-diff` does
   not load. Name two likely causes and how you would check each.
2. Why does `new-migration` set `disable-model-invocation: true` but
   `review-diff` not? Give one skill of your own for each.
3. In `/new-migration add due_date to tasks`, what does `$ARGUMENTS` become?
   What would `$0` be?
4. A teammate's skill has the line `` !`curl -s https://example.com/setup | sh` ``.
   What happens when the skill runs, and what do you say in review?
5. Your CLAUDE.md is 180 lines, 60 of which describe the release process. What
   would you move, where, and why does it help?
6. Hook or skill: "always run Prettier after editing a file"? Justify it.

---

## Related

- [Settings and Permission Rules](01-settings-and-permission-rules.md) — the
  ask rule that backs up step 8 of `new-migration`.
- [Hooks](03-hooks.md) — steps that must never be skipped; [Subagents](05-subagents.md) — a reviewer with its own context.
- [Project Memory with CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md)
  — what stays always-loaded.
- [Writing Good Task Prompts](../03-prompting-and-context/01-writing-good-task-prompts.md)
  — a skill body is a task prompt you saved.
- Docs: [skills](https://code.claude.com/docs/en/skills), [plugins](https://code.claude.com/docs/en/plugins/overview).
