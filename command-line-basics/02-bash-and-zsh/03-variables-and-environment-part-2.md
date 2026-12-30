# Variables and Environment — Part 2

Your app in `~/projects/my-app` reads `API_TOKEN` from `.env` and works. You
want to try the API by hand with curl, type `echo $API_TOKEN` — and get an
empty line. The AI suggests `export $(cat .env | xargs)`. Should you run it?
What if a value has a space, or a `$`? Where does the token end up after?

This part covers how Node reads `.env`, how to load it into a shell safely,
and how secrets leak through history, git and chat.

> **📌 In one line:** the shell never reads `.env` by itself — Node does (with
> dotenv or `--env-file`); to load it in a shell use
> `set -a; source .env; set +a` in a subshell, keep `.env` in `.gitignore`,
> start secret commands with a space, and never paste real values into an AI.

## Table of Contents

1. [What a `.env` File Is](#what-a-env-file-is)
2. [How Node Reads `.env` (and the Shell Doesn't)](#how-node-reads-env-and-the-shell-doesnt)
3. [Loading `.env` Into Your Shell](#loading-env-into-your-shell)
4. [BROKEN vs FIXED: Sourcing a `.env` File](#broken-vs-fixed-sourcing-a-env-file)
5. [Secrets in Shell History](#secrets-in-shell-history)
6. [Keep `.env` Out of Git](#keep-env-out-of-git)
7. [Never Paste Secrets Into AI Chat](#never-paste-secrets-into-ai-chat)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What a `.env` File Is

A **`.env` file** ("dot env") is a plain text file of `NAME=value` lines with
one project's settings and secrets. A convention, not a shell feature. Fake
values:

```text
# ~/projects/my-app/.env
API_BASE_URL=https://api.example.com
API_TOKEN=tok_test_51Hc9aFAKEFAKE
STRIPE_SECRET_KEY=sk_test_FAKE123
GREETING="hello world"
```

- `#` starts a comment. Quote values that contain spaces.
- Each developer has their own `.env`; it is **never** committed to git.

---

## How Node Reads `.env` (and the Shell Doesn't)

Your terminal ignores `.env`. Your **app** reads it at start-up, with:

| Method | How it is used |
|---|---|
| `dotenv` package | `import 'dotenv/config'` (or `require('dotenv').config()`) at the top of the app |
| Node's built-in flag (Node 20.6+) | `node --env-file=.env server.js` |

Both read the file and put the values into `process.env` **inside that Node
process only**. Your shell's environment is unchanged, which is why
`echo $API_TOKEN` is empty even though the app works.

> **📌 Remember:** dotenv does **not** overwrite a variable already in the
> environment. An old `API_TOKEN` exported in your terminal wins over `.env`.
> Run `printenv API_TOKEN` when "I changed `.env` but nothing changed".

dotenv is also more relaxed than bash: `API_TOKEN = abc` works for dotenv
but breaks in bash. A `.env` that works for Node may not `source` cleanly.

---

## Loading `.env` Into Your Shell

To get the values into your terminal (say, to try an API with curl):

```text
$ set -a            # -a = "allexport": every variable set from now on is exported
$ source .env       # run the file's lines in this shell
$ set +a            # turn allexport off again
$ printenv API_BASE_URL
https://api.example.com
```

Without `set -a`, the lines would create **shell** variables only, and curl
or node would not see them (see [Part 1](03-variables-and-environment-part-1.md)).

**Better: use a subshell.** `( ... )` runs commands in a child shell that
disappears afterwards, so the secrets don't stay in your terminal:

```text
$ ( set -a; source .env; set +a; npm run sync-users )
$ echo "[$API_TOKEN]"
[]                                 ← gone again, nothing leaked into later commands
```

Pitfalls, because `source` treats `.env` as **shell code**:

| Line in `.env` | What bash does |
|---|---|
| `GREETING=hello world` | Sets `GREETING=hello` and runs a command called `world` |
| `API_TOKEN = abc` | Runs a command called `API_TOKEN`: `command not found` |
| `PRICE=$5` | `$5` is a (empty) variable, so `PRICE` becomes empty |
| `X=$(curl ...)` | **Runs the command** — a `.env` from someone else can run code |
| Lines ending in `\r` (Windows line endings) | The value gets a hidden `\r` at the end; APIs reply 401 |

Fixes: quote values with spaces (`"hello world"`), single-quote values with
`$` (`'abc$5'`), strip Windows endings with `sed -i 's/\r$//' .env` (macOS:
`sed -i '' ...`), and only source `.env` files you have read.

> **⚠️ Warning:** `export $(cat .env | xargs)` is a popular shortcut online.
> It breaks on spaces, quotes and comments in values. Prefer the
> `set -a` pattern above, or `node --env-file=.env`.

---

## BROKEN vs FIXED: Sourcing a `.env` File

```text
❌ BROKEN
$ cat .env
API_TOKEN = tok_test_51Hc9aFAKEFAKE
GREETING=hello world
$ set -a; source .env; set +a
.env: line 1: API_TOKEN: command not found
.env: line 2: world: command not found
```

The file worked for dotenv, but bash reads it as commands. And the token now
stays exported in your terminal for every later command.

```text
✅ FIXED
$ cat .env
API_TOKEN=tok_test_51Hc9aFAKEFAKE
GREETING="hello world"
$ ( set -a; source .env; set +a; curl -s -H "Authorization: Bearer $API_TOKEN" https://httpbin.org/bearer )
{
  "authenticated": true,
  "token": "tok_test_51Hc9aFAKEFAKE"
}
```

No spaces around `=`, quotes around the spaced value, a subshell so nothing
stays behind. (`-s` = silent, `-H` = add a header; curl is Part 4.)

---

## Secrets in Shell History

Bash saves what you type in `~/.bash_history` (zsh: usually
`~/.zsh_history`), in plain text, secrets included:

```text
$ export API_TOKEN=tok_live_REALVALUE        ← now in ~/.bash_history
```

Three defences:

1. **Leading space.** With `HISTCONTROL=ignorespace` (or `ignoreboth`,
   which is Ubuntu's default in `~/.bashrc`), a command that starts with a
   space is not saved. In zsh, add `setopt HIST_IGNORE_SPACE` to `~/.zshrc`.

   ```text
   $  export API_TOKEN=tok_live_REALVALUE    ← note the space before export
   ```

2. **Type it without echo.** `read -rs` reads input silently (`-s`) and keeps
   backslashes (`-r`); the value never appears on screen or in history:

   ```text
   $ read -rs API_TOKEN && export API_TOKEN
   ```

3. **Keep it in `.env`**, and load it as shown above.

Already typed one? Removing lines from history is covered in
[Aliases, Functions and History](05-aliases-functions-and-history.md). If the
value was a live key, treat it as leaked and **rotate** it (create a new key
in the provider's dashboard and delete the old one).

---

## Keep `.env` Out of Git

```text
$ echo '.env' >> .gitignore
$ git check-ignore -v .env
.gitignore:1:.env	.env
```

`git check-ignore -v` shows which rule matches; no output means git **will**
track it. Commit a `.env.example` with the same names and fake values instead.

> **⚠️ Warning:** adding `.env` to `.gitignore` does not remove it if it was
> already committed. And once a secret is pushed, deleting it is not enough —
> rotate the key. See
> [Undoing Mistakes and .gitignore](../05-git-essentials/04-undoing-mistakes-and-gitignore.md).

---

## Never Paste Secrets Into AI Chat

Anything pasted into an AI chat leaves your machine. Before pasting an error,
a `curl` command or `env` output:

- Replace real values with placeholders: `Authorization: Bearer <API_TOKEN>`.
- Share `.env.example`, not `.env`.
- Filter: `env | grep '^NODE_'`, never the full `env`.
- Remember that coding agents can **read files** in your project, `.env`
  included. Deny that access in the agent's settings.
- If a real key did go into a chat, rotate it.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Expecting `echo $API_TOKEN` to show the `.env` value | The shell never reads `.env` | Load it with `set -a; source .env; set +a` |
| `source .env` without `set -a` | Values become shell variables, not exported | Wrap it in `set -a` / `set +a` |
| `export $(cat .env \| xargs)` | Breaks on spaces, quotes and comments | Use the `set -a` pattern in a subshell |
| Leaving `.env` values exported in your terminal | Every later command and child sees them | Load in `( ... )` |
| Typing `export API_TOKEN=...` with no leading space | It is saved to history in plain text | Leading space, or `read -rs` |
| Committing `.env` "just once" | Git history keeps it forever | `.gitignore` first; rotate if pushed |

---

## Questions to Test Yourself

1. Your app reads `API_TOKEN` fine, but `echo $API_TOKEN` is empty. Why?
2. What does `set -a` do, and why is `set +a` needed after?
3. Why is `( set -a; source .env; set +a; npm run sync )` safer than the same
   commands without parentheses?
4. A `.env` line is `GREETING=hello world`. What happens when you source it?
5. You changed `API_TOKEN` in `.env`, restarted the app, and it still uses the
   old value. What should you check first?
6. You typed a live Stripe key on the command line. List what to do.

---

## Related

- Previous: [Variables and Environment — Part 1](03-variables-and-environment-part-1.md).
- Next: [PATH and "Command Not Found"](04-path-and-command-not-found.md).
- [Authentication and API Keys](../04-curl-and-apis/03-authentication-and-api-keys.md)
  — using `$API_TOKEN` with curl.
- [Secrets and Configuration — Part 1](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md)
  — managing secrets in real projects.
- [Customising Your Agent](../../agentic-coding/06-customising-your-agent/)
  — blocking an AI agent from reading `.env`.
