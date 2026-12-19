# Part 6 — Customising Your Agent

By now you have typed "run the tests", "never touch `.env`" and "write a real
`down()`" more times than you can count, and clicked "Yes" on `npm run test`
hundreds of times. Every one of those is a decision you keep making by hand,
and anything decided by hand is eventually decided wrong on a tired afternoon.

This part moves those decisions into files in the repository: permission
rules, reusable skills, hooks that run every time, MCP servers that give the
agent new tools, and subagents that work in their own context. Each one is
also a new piece of code that runs with your permissions, so every file here
pairs a capability with the security trade-off it makes.

> **📌 The whole part in one line:** put the rules that cannot have exceptions
> in settings and hooks, the procedures you repeat in skills, the noisy work in
> subagents and the outside world behind least-privilege MCP servers, and
> review all of it like code, because it is code.

## Files

1. [Settings and Permission Rules](01-settings-and-permission-rules.md) —
   settings files and precedence, allow / ask / deny syntax, a `saas-api`
   `settings.json`, what to commit, and why rules are a guardrail, not a sandbox.
2. [Custom Commands and Skills](02-custom-commands-and-skills.md) — skills
   versus legacy `.claude/commands/`, `description` as the trigger, and two
   `saas-api` skills: `new-migration` and `review-diff`.
3. [Hooks](03-hooks.md) — enforcing instead of asking, events, exit code `2`,
   Prettier after edits, blocking protected files, tests on stop, and why a
   cloned repo's hooks need reading first.
4. [MCP Servers](04-mcp-servers.md) — what MCP is, `claude mcp add`, scopes
   and `.mcp.json`, a read-only Postgres role, and MCP servers as dependencies.
5. [Subagents](05-subagents.md) — separate context windows, the built-ins, a
   `code-reviewer` and a `test-runner` for `saas-api`, and when not to bother.

## Read in this order

Read 1 → 5 in order. File 1 comes first because every later file builds on
settings: hooks live in them, MCP tools are named in permission rules, and
subagents narrow the tools a session already has. Files 2 and 5 are a pair (a
procedure in your context versus a helper in its own), so compare the
`review-diff` skill with the `code-reviewer` subagent when you reach file 5.

Do one thing from each file on a branch of `saas-api` as you go: commit a
`settings.json`, add one skill, add the Prettier hook, create the read-only
database role, and define one subagent. Then start a fresh session and check
`/status`, `/permissions`, `/hooks` and `/mcp` show what you expect.

## What you should be able to do after this part

- Write a project `settings.json` with allow, ask and deny rules, explain the
  precedence, and test that each rule actually fires.
- Turn a prompt you keep repeating into a skill with a description that makes
  it load at the right time, and decide whether the agent may invoke it.
- Write a hook that blocks an action with exit code `2`, test it with piped
  JSON, and explain why `exit 1` does not block.
- Connect an MCP server at the right scope with a least-privilege credential,
  and prove the credential cannot write.
- Define a read-only subagent, brief it well, and say when the main session is
  the better choice.
- Review a cloned repo's `.claude/` folder and `.mcp.json` before running the
  agent in it.

## Where this connects

- **The beginner versions:** [Permissions and Modes](../02-setup-and-first-session/03-permissions-and-modes.md)
  and [Project Memory with CLAUDE.md](../03-prompting-and-context/03-project-memory-with-claude-md.md).
- **What the skills and subagents check for:** [Part 5](../05-reviewing-ai-code/)
  and the One Rule in [doc/career-roadmap.md](../../doc/career-roadmap.md#the-one-rule).
- **The security thinking behind hooks and MCP:**
  [Your Dependencies Are Your Code](../../cybersecurity/04-supply-chain-and-dependencies/01-your-dependencies-are-your-code.md)
  and [Cloud IAM and Least Privilege](../../cybersecurity/05-infrastructure-security/03-cloud-iam-and-least-privilege.md).
- **Where these settings get used without you watching:**
  [Headless Mode and CI](../07-advanced/02-headless-mode-and-ci.md).

## Next

Part 7 — [Advanced Patterns](../07-advanced/) runs several agents at once, puts
them in CI, defends them against prompt injection, and counts what it all costs.
