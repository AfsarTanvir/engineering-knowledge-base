# Hooks

Your `CLAUDE.md` for `saas-api` says "run Prettier on every file you edit".
Most of the time the agent does. Then one afternoon it forgets, and your PR
arrives with forty lines of formatting noise around a twelve-line fix.

The agent did not disobey: a prompt is a strong suggestion to a probabilistic
system ([How LLMs Work](../01-foundations/02-how-llms-work-just-enough.md)).
If something must happen **every** time, make it a hook.

> **📌 In one line:** a hook is a shell command Claude Code runs on a fixed
> event, such as after every edit or before every tool call; exit code `2`
> blocks the action, and because hooks run with your permissions you must
> review them like any other script.

## Table of Contents

1. [Asking Nicely vs Enforcing](#asking-nicely-vs-enforcing)
2. [Events](#events)
3. [Input, Exit Codes and Output](#input-exit-codes-and-output)
4. [Two Hooks for saas-api](#two-hooks-for-saas-api)
5. [An Idea: Tests Before Stopping](#an-idea-tests-before-stopping)
6. [BROKEN vs FIXED: exit 1 Does Not Block](#broken-vs-fixed-exit-1-does-not-block)
7. [Hooks Are Code You Run](#hooks-are-code-you-run)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Asking Nicely vs Enforcing

| | Instruction in CLAUDE.md or a prompt | Hook |
|---|---|---|
| Who runs it | The model, if it remembers and agrees | Claude Code itself, every time |
| Reliability | Usually | Always (if the script is correct) |
| Can it block an action? | No | Yes, with exit code `2` |

The best-practices docs file hooks under "Enforce the rules that can't have
exceptions". Prompts are for judgement; hooks are for rules.

---

## Events

A hook is attached to an **event**, a moment in the session. The common ones:

| Event | Fires... | Typical use |
|---|---|---|
| `SessionStart` | When a session starts | Print the current branch |
| `UserPromptSubmit` | When you submit a prompt | Add context, block certain prompts |
| `PreToolUse` | Before a tool call | **Block** dangerous calls |
| `PermissionRequest` | When a permission prompt would appear | Custom approval logic |
| `PostToolUse` | After a tool call | Format, lint |
| `Notification` | When Claude Code sends a notification | Desktop alert |
| `Stop` / `SubagentStop` | When the agent / a subagent finishes | Final checks |
| `PreCompact` / `SessionEnd` | Before compaction / at the end | Save notes, clean up |

More are in the [hooks reference](https://code.claude.com/docs/en/hooks).
Hooks live under the `hooks` key of any settings file from
[file 01](01-settings-and-permission-rules.md), or come from managed settings,
plugins, and skill or subagent frontmatter. `/hooks` shows what is configured.
A **matcher** picks the tools: `Bash`, a regex like `Edit|Write`, or
`mcp__memory__.*`; `"*"` or no matcher means all. A hook can set a `timeout`.

---

## Input, Exit Codes and Output

A command hook receives **JSON on stdin** describing the event: `session_id`,
`cwd`, `hook_event_name`, and for tool events `tool_name` and `tool_input`
(`tool_input.command` for Bash, `tool_input.file_path` for edits). `jq` is the
easy way to read it (`sudo apt install jq`).

| Exit code | Meaning |
|---|---|
| `0` | Success, carry on |
| `2` | **Block.** Whatever you wrote to **stderr** is fed back to Claude as the reason |
| anything else | A non-blocking error. The action **goes ahead** |

A hook can print JSON instead. For `PreToolUse`:

```json
{ "hookSpecificOutput": { "hookEventName": "PreToolUse", "permissionDecision": "deny", "permissionDecisionReason": "Use the staging DB, not prod." } }
```

For `UserPromptSubmit`, `PostToolUse` and `Stop`, it is a top-level
`{"decision": "block", "reason": "..."}`. Exit code `2` is enough for this file.

---

## Two Hooks for saas-api

In `.claude/settings.json`, committed so the whole team gets them:

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [ { "type": "command", "command": "jq -r '.tool_input.file_path' | xargs npx prettier --write" } ]
      }
    ],
    "PreToolUse": [
      {
        "matcher": "Edit|Write",
        "hooks": [ { "type": "command", "command": "\"$CLAUDE_PROJECT_DIR\"/.claude/hooks/protect-files.sh" } ]
      }
    ]
  }
}
```

**Prettier after every edit.** Left to right: the event JSON arrives on stdin,
`jq` pulls out the file path, `xargs` hands it to Prettier, which applies
`saas-api`'s `.prettierrc`. A file Prettier cannot handle is a non-blocking error.

**Block edits to protected files.** `.claude/hooks/protect-files.sh`, made
executable with `chmod +x .claude/hooks/protect-files.sh`:

```bash
#!/bin/bash
INPUT=$(cat)
FILE_PATH=$(echo "$INPUT" | jq -r '.tool_input.file_path // empty')
PROTECTED_PATTERNS=(".env" "package-lock.json" ".git/" ".github/workflows/")
for pattern in "${PROTECTED_PATTERNS[@]}"; do
  if [[ "$FILE_PATH" == *"$pattern"* ]]; then
    echo "Blocked: $FILE_PATH matches protected pattern '$pattern'" >&2
    exit 2
  fi
done
exit 0
```

`package-lock.json` changes only through `npm install`; the workflows folder
is CI, which holds deploy secrets
([Securing the Pipeline](../../cybersecurity/04-supply-chain-and-dependencies/03-securing-the-pipeline-part-1.md)).
`*".env"*` is a substring match, so it also blocks `.env.example`. And the hook
sees only `Edit` and `Write`, not `echo x > .env` in Bash nor a read, so it
sits *beside* the deny rules from file 01, not instead of them.

> **💡 Tip:** test a hook without the agent by piping fake input into it:
> `echo '{"tool_input":{"file_path":".env"}}' | .claude/hooks/protect-files.sh; echo $?`
> should print the "Blocked" line and `2`.

---

## An Idea: Tests Before Stopping

`Stop` fires when the agent finishes its answer. If a `Stop` hook exits `2`,
its stderr goes back and the agent keeps working, so "do not stop while tests
fail" is enforceable. A sketch, `.claude/hooks/tests-on-stop.sh`:

```bash
#!/bin/bash
# A sketch. Read the warnings below before registering it.
cd "$CLAUDE_PROJECT_DIR" || exit 0
[ -z "$(git status --porcelain)" ] && exit 0   # nothing changed, nothing to test
if ! OUTPUT=$(npm run test 2>&1); then
  echo "Tests are failing. Fix the code, not the tests:" >&2
  echo "$OUTPUT" | tail -n 30 >&2   # only the end, not the whole log, into context
  exit 2
fi
exit 0
```

Powerful, and easy to get wrong:

- **Loops.** If the agent cannot make the tests pass, it is sent back again and
  again. The hooks docs explain how a Stop hook can tell it already fired; read
  that before you register this.
- **Speed.** It runs after *every* answer. The `git status` guard skips plain
  questions; for a slow suite, run a fast subset here and everything in CI.
- **Gaming.** "Make the tests pass" invites weakening the tests. Check the diff
  ([Tests and TDD with an Agent](../04-everyday-workflows/04-tests-and-tdd-with-an-agent.md)).
- **Services.** Functional tests need Postgres and Redis running.

---

## BROKEN vs FIXED: exit 1 Does Not Block

```bash
# ❌ BROKEN: exit 1 is a non-blocking error, so the edit to .env goes ahead,
#            and the message on stdout is not fed back as the reason
[[ "$FILE_PATH" == *".env"* ]] && { echo "Do not edit .env"; exit 1; }
```

```bash
# ✅ FIXED: exit 2 blocks, and stderr (>&2) tells Claude why
[[ "$FILE_PATH" == *".env"* ]] && { echo "Blocked: .env is edited by hand only" >&2; exit 2; }
```

Unix habit says "non-zero means failure"; hooks need specifically `2`.

---

## Hooks Are Code You Run

> **⚠️ Warning:** hooks run arbitrary shell commands **with your user's
> permissions**: your SSH keys, cloud credentials, every file you can read. A
> cloned repo's `.claude/settings.json` can define hooks, and a `SessionStart`
> hook runs when a session starts there.

Before running `claude` in a repo you did not write, read `.claude/settings*.json`
and every script in `.claude/hooks/`. To look around first, put `{ "disableAllHooks": true }` in
`.claude/settings.local.json` (local outranks project), then check `/hooks`.
Plugins, skills and subagents can carry hooks too: review them the same way.
It is the same thinking as an npm `postinstall` script
([Your Dependencies Are Your Code](../../cybersecurity/04-supply-chain-and-dependencies/01-your-dependencies-are-your-code.md)).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `exit 1` to block | Non-blocking error; the action goes ahead | `exit 2`, message on stderr |
| Message on stdout when blocking | Claude does not get it as the reason | `echo "..." >&2` |
| Forgetting `chmod +x` | The hook errors without blocking; nothing is protected | `chmod +x`, then test with piped JSON |
| A slow `Stop` hook on every answer | Every reply waits for the suite | Guard on `git status`; run a fast subset |
| Running `claude` in a cloned repo unread | Its hooks run as you | Read `.claude/` first; `disableAllHooks` locally |
| Relying on a hook alone for secrets | It only sees the tools you matched | Hook + deny rules + no prod credentials |

---

## Questions to Test Yourself

1. CLAUDE.md says "never edit migrations that have already run". Prompt,
   permission rule or hook? What would the hook need to know?
2. Your protect-files hook prints its message and exits `1`. What does the agent
   see, and what happens to the edit?
3. Write the stdin JSON you would pipe in to test the Prettier hook by hand.
4. The tests-on-stop hook keeps a session busy for twenty minutes. Give three
   possible causes and a fix for each.
5. A colleague's repo has a `SessionStart` hook that runs `curl https://… | bash`.
   What is the risk, and what do you do before starting a session?
6. Why does the protect-files hook not stop the agent reading `.env`? What does?

---

## Related

- [Settings and Permission Rules](01-settings-and-permission-rules.md) — deny
  rules, the other half of "rules that can't have exceptions".
- [Custom Commands and Skills](02-custom-commands-and-skills.md) — judgement, not enforcement.
- [Headless Mode and CI](../07-advanced/02-headless-mode-and-ci.md) — `--bare` skips hooks in scripted runs.
- [Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md)
  — why a hostile repo is a realistic threat.
- Docs: [hooks guide](https://code.claude.com/docs/en/hooks-guide), [hooks reference](https://code.claude.com/docs/en/hooks).
