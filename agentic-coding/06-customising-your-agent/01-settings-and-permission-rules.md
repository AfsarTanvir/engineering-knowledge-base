# Settings and Permission Rules

Third week with Claude Code on `saas-api`. You have clicked "Yes" on
`npm run test` two hundred times, stopped reading the prompts around the
hundredth, and yesterday approved a `git push` you did not mean to approve.

Prompts only protect you while you read them. This file moves the boring
decisions ("tests are fine", "never read `.env`") into a JSON file you review.

> **📌 In one line:** settings files hold allow / ask / deny rules that decide
> before you are asked; deny beats ask beats allow, the project file is
> committed and the local file is not, and none of it is a sandbox.

## Table of Contents

1. [Where Settings Live and Which File Wins](#where-settings-live-and-which-file-wins)
2. [Permission Rule Syntax](#permission-rule-syntax)
3. [deny > ask > allow](#deny--ask--allow)
4. [A Project settings.json for saas-api](#a-project-settingsjson-for-saas-api)
5. [What to Commit and What to Keep Local](#what-to-commit-and-what-to-keep-local)
6. [BROKEN vs FIXED: Rules That Do Not Match](#broken-vs-fixed-rules-that-do-not-match)
7. [A Guardrail, Not a Sandbox](#a-guardrail-not-a-sandbox)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Where Settings Live and Which File Wins

A **settings file** is JSON that configures Claude Code. Four places:

| Scope | Path | Shared with the team? |
|---|---|---|
| User | `~/.claude/settings.json` | No: applies to all your projects |
| Project | `.claude/settings.json` | **Yes: commit it** |
| Local | `.claude/settings.local.json` | No: add it to `.gitignore` |
| Managed | `/etc/claude-code/managed-settings.json` (Linux) | Set by an admin |

The keys you will use most at the time of writing (2026) are `permissions`
(`allow`, `ask`, `deny`, `defaultMode`, `additionalDirectories`), `env`,
`model` (an alias like `sonnet`), `hooks` ([03-hooks.md](03-hooks.md)) and
`sandbox.enabled`.

**Precedence**, highest first: managed → `--settings` on the command line →
local → project → user. A scalar key such as `model` comes from the highest
file that sets it, but **arrays merge**: all the `allow` lists combine. So a
local file cannot "remove" a team deny rule; it stays in the merged list.

`permissions.defaultMode` sets the starting mode (modes are in
[Permissions and Modes](../02-setup-and-first-session/03-permissions-and-modes.md)).
`auto` and `bypassPermissions` are **not honoured** from project or local
settings, so a repo you clone cannot quietly start you in "run everything".

Settings are **strict JSON**: no comments, no trailing commas (validate with
`python3 -m json.tool .claude/settings.json`). Changes apply without a restart.
`/status` → **Setting sources** shows which files loaded; `/permissions` shows
the merged rules.

---

## Permission Rule Syntax

A **rule** is a string naming a tool and, optionally, what it may touch:

| Rule | Matches |
|---|---|
| `Bash(npm run build)` | Exactly that command |
| `Bash(npm run test *)` | Commands starting `npm run test ` (the space before `*` matters) |
| `Bash(npm run test:*)` | Older spelling of the line above; equivalent |
| `Read(./.env)` / `Read(./secrets/**)` | The Read tool on `.env` / anything under `secrets/` |
| `Edit(src/**)` | File edits under `src/` (`//` at the start = absolute path) |
| `WebFetch(domain:example.com)` | Fetching pages from that domain |
| `mcp__saas-db__*` | Every tool from the MCP server named `saas-db` |

Two details cause most broken rules:

- **The space before `*`.** `Bash(git diff *)` matches `git diff src/` but not
  `git difftool`; `Bash(git diff*)` (no space) matches both.
- **There is no `Write(...)` path rule.** Use `Edit(...)` and `Read(...)`; a
  `Write(./.env)` rule silently matches nothing.

> **📌 Remember:** a Bash rule matches the **text of the command**. It knows
> nothing about what the command does. Hold on to that for the last section.

---

## deny > ask > allow

Every tool call is checked against the merged lists in a fixed order:

```mermaid
flowchart TD
    A[Agent wants to call a tool] --> B{Matches a deny rule?}
    B -- yes --> X[Blocked, in every mode]
    B -- no --> C{Matches an ask rule?}
    C -- yes --> P[You are asked]
    C -- no --> D{Matches an allow rule?}
    D -- yes --> R[Runs without asking]
    D -- no --> M[The current permission mode decides]
```

- **Deny applies in every mode**, including `acceptEdits` and `auto`.
- **Allow cannot carve an exception out of deny.** Deny `Read(./.env.*)` and
  you cannot then allow `Read(./.env.example)`. Rename it (`env.example`) or
  accept that the agent cannot read it.
- **Unlisted actions fall through to the mode**, hence the prompts you still get.

---

## A Project settings.json for saas-api

Checks are free, anything that leaves your machine or changes a database needs
a human, and secrets and mass deletion are off the table:

```json
{
  "permissions": {
    "allow": [
      "Bash(npm run lint)", "Bash(npm run typecheck)",
      "Bash(npm run test)", "Bash(npm run test *)",
      "Bash(git status)", "Bash(git diff)", "Bash(git diff *)", "Bash(git log *)"
    ],
    "ask": [
      "Bash(git push)", "Bash(git push *)",
      "Bash(node ace migration*)"
    ],
    "deny": [
      "Read(./.env)", "Read(./.env.*)", "Edit(./.env)", "Edit(./.env.*)",
      "Bash(rm -rf *)",
      "Bash(git push --force *)", "Bash(git push -f *)"
    ]
  }
}
```

Review it the way you would review a PR:

- **Allow:** lint, typecheck and tests are the agent's feedback loop
  ([Tests and TDD with an Agent](../04-everyday-workflows/04-tests-and-tdd-with-an-agent.md));
  `git status`, `diff` and `log` only read. Each command is listed bare *and*
  with `*`, so `npm run test` and `npm run test -- --files tests/unit/invoice.spec.ts`
  are both covered.
- **Ask:** a push publishes your work; a migration changes a database. Both
  deserve your eyes every time. `migration*` has **no space** on purpose: Ace
  commands are `migration:run`, `migration:rollback`, `migration:fresh`.
- **Deny:** `.env` holds the database password and API keys (the agent can
  learn variable *names* from `start/env.ts`). `rm -rf` and force-push destroy
  work you cannot recover.

`git push --force origin x` matches an ask rule *and* a deny rule; deny wins.

---

## What to Commit and What to Keep Local

| Put it in... | Examples |
|---|---|
| **Project** `.claude/settings.json` (commit) | Team deny rules, ask-before-push, shared hooks, the test allow |
| **Local** `.claude/settings.local.json` (gitignore) | Your extra allows (`Bash(docker compose ps)`), your `defaultMode` |
| **User** `~/.claude/settings.json` | Preferences for every project, e.g. `"model": "sonnet"` |

> **⚠️ Warning:** never put a secret in **any** settings file, even under `env`:
> the local file is one `git add -A` from being committed. Use `.env` or a secret manager
> ([Secrets and Configuration](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md)).

---

## BROKEN vs FIXED: Rules That Do Not Match

```json
{ "permissions": { "ask": ["Bash(node ace migration *)"], "deny": ["Write(./.env)"] } }
```

❌ **BROKEN.** The real command is `node ace migration:run`, no space after
`migration`, so the ask rule never matches and migrations fall through to the
mode. `Write(./.env)` is not a path rule that exists. Both look right and do nothing.

```json
{ "permissions": { "ask": ["Bash(node ace migration*)"], "deny": ["Read(./.env)", "Edit(./.env)"] } }
```

✅ **FIXED.** Then **test the rules**: ask the agent to run
`node ace migration:status` (expect a prompt) and to read `.env` (expect a
refusal). A rule you never saw fire is a rule you are guessing about.

---

## A Guardrail, Not a Sandbox

Rules match the *text* of a tool call, and the agent can often reach the same
result through different text:

- `Bash(rm -rf *)` does not match `rm -r -f build`, `find . -delete`, or a Node
  script that deletes files.
- `Bash(git push --force *)` does not match `git push origin main --force`.
- Do not assume `Read(./.env)` covers every shell command that could print the
  file. The [permissions docs](https://code.claude.com/docs/en/permissions) say
  what each rule type covers in your version.

So rules are a **guardrail** against the honest mistake. A **sandbox** is
enforced by the operating system whatever the text: `/sandbox` or
`"sandbox": { "enabled": true }` (macOS, Linux, WSL2; sandboxed Bash has no
network by default). For hostile input, add containers and keep production
credentials off the machine. The threat model is in
[Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md).

> **📌 Remember:** the strongest rule is the credential that is not there. An
> agent cannot leak a production password your laptop does not have.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| A trailing comma or `//` comment in settings | Invalid JSON; the file protects nothing | `python3 -m json.tool` before committing |
| `Write(./.env)` as a deny rule | There is no `Write` path rule; it matches nothing | `Read(./.env)` and `Edit(./.env)` |
| `Bash(node ace migration *)` | Ace uses `migration:run`; the space breaks the match | `Bash(node ace migration*)`, then test it |
| Allowing `Bash(git *)` to stop prompts | Also allows `git push --force` and `git reset --hard` | Allow read-only commands one by one |
| Committing `settings.local.json` | Your personal allows become the whole team's | Gitignore it; shared rules go in `settings.json` |
| Treating deny rules as a security boundary | They match text; there is usually another way | Sandbox, containers, no prod credentials |

---

## Questions to Test Yourself

1. A teammate's local file allows `Read(./.env)` and the project file denies
   it. Can the agent read `.env` in their session? Use two rules from this file.
2. Why does deny `Read(./.env.*)` plus allow `Read(./.env.example)` not let
   the agent read the example file? What would you do instead?
3. A teammate proposes `Bash(git *)` in the allow list "to stop the prompts".
   Name two commands it allows that you do not want, and suggest an alternative.
4. A cloned repo's settings set `"defaultMode": "bypassPermissions"`. What
   happens, and what *else* in that file should you read before starting?
5. Write three commands that delete `build/` without matching `Bash(rm -rf *)`.
   What does that tell you about deny rules?

---

## Related

- [Permissions and Modes](../02-setup-and-first-session/03-permissions-and-modes.md) — the beginner view.
- [Hooks](03-hooks.md) — when a rule cannot express it, a script can.
  [MCP Servers](04-mcp-servers.md) — `mcp__<server>__*` rules in use.
- [Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md)
  — why a guardrail is not enough on its own.
- [Working with Agents on a Team](../07-advanced/06-working-with-agents-on-a-team.md)
  — reviewing a shared `settings.json`. Docs: [settings](https://code.claude.com/docs/en/settings),
  [permissions](https://code.claude.com/docs/en/permissions).
