# Parallel Agents and Worktrees

An agent is twenty minutes into the invoice reminders feature. You open a
second terminal in the same `saas-api` folder and start another session to fix
a pagination bug. Ten minutes later the reminders session's tests fail in a
file it never touched — the second session edited it. Both were sharing one
working directory, one branch and one `git status`. The fix is a git feature
most developers have never used: **worktrees**.

> **📌 In one line:** give every parallel agent its own git worktree (its own
> folder and branch), keep the tasks independent, and remember that the limit
> is not how many agents you can start but how many diffs you can really review.

## Table of Contents
1. [Why One Folder Cannot Hold Two Agents](#why-one-folder-cannot-hold-two-agents)
2. [Git Worktrees from Scratch](#git-worktrees-from-scratch)
3. [What a Worktree Does Not Share](#what-a-worktree-does-not-share)
4. [Claude Code's Built-In Worktrees](#claude-codes-built-in-worktrees)
5. [Writer and Reviewer Pairs](#writer-and-reviewer-pairs)
6. [Fan-Out Tasks](#fan-out-tasks)
7. [The Real Bottleneck Is You](#the-real-bottleneck-is-you)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Why One Folder Cannot Hold Two Agents

A git repository on your disk has three parts that matter here:

| Part | What it is | Shared between two sessions in one folder? |
|---|---|---|
| The `.git` directory | History, branches, objects | Yes |
| The **working tree** | The files you see and edit | **Yes — this is the problem** |
| `HEAD` | Which branch is checked out | **Yes — only one at a time** |

Two agents in one folder are two people typing in one document. One runs
`git checkout`, and the other's files change under it. One runs the formatter,
and the other's diff fills with changes it did not make. Neither knows the
other exists, so neither can explain the failure it sees — worse than a merge
conflict, which at least tells you it happened.

---

## Git Worktrees from Scratch

A **worktree** is an extra working directory attached to the same repository.
Each worktree has its own checked-out branch and its own files, but they all
share one `.git` history. Commit in one and the commit is visible from the
others immediately, with nothing to push or pull.

```text
$ cd ~/code/saas-api
$ git status
On branch feat/invoice-reminders
nothing to commit, working tree clean

$ git worktree add ../saas-api-pagination -b fix/tasks-pagination
Preparing worktree (new branch 'fix/tasks-pagination')
HEAD is now at 4e1c9a2 Add invoice reminder job skeleton

$ git worktree list
/home/afsar/code/saas-api              4e1c9a2 [feat/invoice-reminders]
/home/afsar/code/saas-api-pagination   4e1c9a2 [fix/tasks-pagination]
```

Read `add` as: "create the folder, create the branch from where I am, check it
out there." Without `-b`, name an existing branch instead.

Open the second folder in its own terminal or VS Code window and start the
agent there. When the fix is merged, clean up:

```text
$ git worktree remove ../saas-api-pagination
$ git branch -d fix/tasks-pagination
$ git worktree prune          # tidy records of folders you deleted by hand
```

> **⚠️ Warning:** git refuses to check out the same branch in two worktrees,
> and that is a feature. If you see "is already checked out at", you are about
> to put two agents on one branch. Make a new branch instead.

---

## What a Worktree Does Not Share

A worktree is a fresh checkout of **tracked** files. Everything git ignores is
missing, and that is where the first hour goes.

| Missing or shared | Effect in saas-api | What to do |
|---|---|---|
| `node_modules/` | Nothing runs | `npm ci` in each worktree |
| `.env` | App will not boot, or boots with defaults | Copy it in yourself; never let the agent invent secrets |
| Dev server port | Second `npm run dev` fails on port 3333 | Different `PORT` per worktree |
| Local PostgreSQL | Both share one database | Separate database names, or one worktree runs migrations at a time |
| Local Redis / BullMQ | Two workers steal each other's jobs | Different queue prefix or Redis DB number |

The database row is the dangerous one: if one agent runs `migration:rollback`
to "reset" the database, it silently undoes the other's schema. Differently
named Docker Compose projects give each worktree its own containers; see
[Compose for Local Development — Part 1](../../linux-and-deployment/02-docker-in-practice/03-compose-for-local-development-part-1.md).

---

## Claude Code's Built-In Worktrees

Claude Code can create the worktree for you. At the time of writing (2026):

```text
$ claude --worktree pagination
```

`--worktree <name>` (short form `-w`) starts a session in an isolated git
worktree under `<repo>/.claude/worktrees/<name>`. Run `git worktree list`
afterwards to see the folder and the branch it uses; the gitignored files from
the table above are still missing there. Check `git status` in the main folder
too, and if the new folder shows up as untracked, add it to `.gitignore`.

Subagents (see [Subagents](../06-customising-your-agent/05-subagents.md)) can
also run in their own worktree with `isolation: worktree` in their frontmatter,
so a subagent's edits stay out of your main folder. How cleanup works changes
between versions, so read the
[worktrees docs](https://code.claude.com/docs/en/worktrees) and keep
`git worktree list` and `git worktree remove` as the tools you trust.

---

## Writer and Reviewer Pairs

The most useful two-session pattern is not two writers. It is **one writer and
one reviewer**. The writer has its own reasoning in context, so it tends
to agree with itself. A fresh session sees only the diff, like a colleague.

```text
# Terminal 1 — the writer, in its own worktree
$ claude --worktree pagination
> Fix the off-by-one in GET /projects/:id/tasks pagination. Write a failing
  test first in tests/functional/tasks.spec.ts, then fix it. Stop when
  `npm test -- --files tasks` passes.

# Terminal 2 — the reviewer, read-only, new context
$ claude --permission-mode plan
> Review the diff `git diff main...fix/tasks-pagination`. Check: is the bug
  really fixed at the boundary (last page, empty page, page beyond the end)?
  Did any test get weaker? Is there scope creep? List problems only.
```

Plan mode means the reviewer can read and explore but not edit, so it cannot
"helpfully" fix things and muddy the diff. If it asks to run `git diff`,
approve it: that is a read. Paste its findings back to the
writer, or fix them yourself.

**❌ WEAK:** "Review this code." **✅ STRONG:** the prompt above — it names the
diff range, the risks to check, and the output wanted (problems only).

The reviewer session is still not the final reviewer. You are. See
[Commits, PRs and Code Review](../04-everyday-workflows/06-commits-prs-and-code-review.md).

---

## Fan-Out Tasks

**Fan-out** means one task split into many small, identical, independent jobs,
each given to its own agent run. Good fits in saas-api:

- Add JSDoc to the exported functions, one module per run.
- Write missing unit tests, one validator file per run.
- Migrate each controller from an old helper to a new one.

The shape is a list of inputs and one script that runs a
[headless](02-headless-mode-and-ci.md) `claude -p` call per item, each with
limited tools and a clear check. The rules that keep it safe:

1. **Prove the prompt on one item by hand first.** If it is wrong once, it will
   be wrong thirty times.
2. **Items must be truly independent.** Two runs editing one shared file is the
   one-folder problem again.
3. **Every item needs a check the agent can run** (a test, the type checker).
4. **Review a sample in full and skim every diff.** Thirty diffs is a lot.
   Often one session working down a checklist file, as in
   [Refactoring and Large Changes](../04-everyday-workflows/05-refactoring-and-large-changes.md),
   is simpler and safer.

---

## The Real Bottleneck Is You

Starting five agents takes a minute. Reviewing five diffs properly takes the
afternoon. Each session also costs a context switch when it stops to ask you
something, and tokens whether or not you merge the result
(see [Cost Models and Limits](04-cost-models-and-limits.md)).

The roadmap rule does not bend for parallelism: **never merge code you cannot
explain.** If parallel agents produce more code than you can explain, the extra
output is not productivity. It is unreviewed code waiting in branches.

A sensible starting point: **one writer plus one reviewer**, or one main task
plus one small, unrelated side task. Add a third session only when you notice
you are waiting on the agent, not when the agent is waiting on you.

> **📌 Remember:** parallel agents multiply the code produced. They do not
> multiply your review capacity.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Two sessions in one folder | They share files and `HEAD`, and break each other silently | One worktree per session |
| Forgetting `npm ci` and `.env` in a new worktree | Gitignored files are not copied | Set the worktree up before starting the agent |
| Two worktrees on one local database | Migrations and rollbacks collide | Separate databases or containers per worktree |
| Parallel tasks that touch the same files | Guaranteed merge conflicts | Split by file or module, or do them in sequence |
| Letting the writer review its own work | It shares the reasoning that made the mistake | A fresh, read-only reviewer session, then you |
| Starting more agents than you can review | Unreviewed branches pile up | Add sessions only when you are the one waiting |

---

## Questions to Test Yourself

1. Two agents in one folder: one runs `git checkout main`. What exactly happens
   to the other session, and why can it not explain its next test failure?
2. Write the commands to create a worktree for `fix/invoice-rounding`, list all
   worktrees, and remove it after merging.
3. Your new worktree's `npm run dev` crashes on startup. Name three likely
   causes from the "does not share" table.
4. Why is a reviewer session in plan mode more useful than asking the writer
   "please double-check your work"?
5. You plan to fan out "add tests" to 40 files. What do you do before running
   all 40, and how will you review the results?
6. A teammate says "I run six agents at once, so I am six times faster." What
   question would you ask about their review process?

---

## Related

- [Headless Mode and CI](02-headless-mode-and-ci.md) — the `claude -p` calls
  that fan-out scripts are built from.
- [Cost Models and Limits](04-cost-models-and-limits.md) — what parallel
  sessions cost.
- [Git as Your Safety Net](../02-setup-and-first-session/04-git-as-your-safety-net.md)
  — clean tree and branch before every task, which worktrees extend.
- [Subagents](../06-customising-your-agent/05-subagents.md) — separate context
  inside one session, including `isolation: worktree`.
- [The Review Mindset](../05-reviewing-ai-code/01-the-review-mindset.md) — how
  to review the diffs all this produces.
- [Career Roadmap](../../doc/career-roadmap.md#the-one-rule) — the rule that
  sets the speed limit.
