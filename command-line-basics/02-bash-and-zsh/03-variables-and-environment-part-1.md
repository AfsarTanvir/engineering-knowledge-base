# Variables and Environment — Part 1

You type `PORT=4000`, then `npm run dev`. The server still starts on 3000.
A third-party SDK's README says "set `STRIPE_SECRET_KEY` in your environment",
and your app logs `undefined`. Both values existed — in your shell. They
never reached Node.

The shell has two kinds of variables, and only one kind is passed to the
programs you start. Part 2 covers `.env` files and keeping secrets safe.

> **📌 In one line:** `NAME=value` makes a shell variable that only the shell
> sees; `export NAME` (or `NAME=value command`) puts it in the environment,
> which child programs like `node` receive — and nothing a child does can
> change the parent shell.

## Table of Contents

1. [Shell Variables](#shell-variables)
2. [Environment Variables and `export`](#environment-variables-and-export)
3. [Seeing Variables: `echo`, `printenv`, `env`](#seeing-variables-echo-printenv-env)
4. [Child Processes Inherit, Parents Do Not](#child-processes-inherit-parents-do-not)
5. [One Command Only: `NAME=value command`](#one-command-only-namevalue-command)
6. [Removing Variables: `unset`](#removing-variables-unset)
7. [Common Variables You Will See](#common-variables-you-will-see)
8. [BROKEN vs FIXED: The Port That Didn't Change](#broken-vs-fixed-the-port-that-didnt-change)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Shell Variables

A **variable** is a name that holds a text value. You create one by writing
`NAME=value` with **no spaces** around `=`, and read it with `$NAME`:

```text
$ PORT=4000
$ echo $PORT
4000
$ echo "Server on port ${PORT}"
Server on port 4000
```

- `$PORT` is replaced by the value **before** `echo` runs.
- `${PORT}` = `$PORT`; braces help when text follows: `"${PORT}0"` gives
  `40000`, but `"$PORT0"` looks for a variable called `PORT0`.
- Names are case-sensitive; environment variables are UPPER_CASE by convention.

> **⚠️ Warning:** `PORT = 4000` (with spaces) runs a command called `PORT`
> with arguments `=` and `4000`: `PORT: command not found`.

When to quote `$VAR`: [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md).

---

## Environment Variables and `export`

Plain `PORT=4000` is a **shell variable**: only this shell sees it. The
**environment** is a list of `NAME=value` pairs copied to every program the
shell starts. `export` puts a variable into it.

```text
$ PORT=4000
$ node -e 'console.log(process.env.PORT)'
undefined                          ← node did not receive it

$ export PORT
$ node -e 'console.log(process.env.PORT)'
4000                               ← now it did
```

`node -e '...'` runs a line of JavaScript; `process.env` is the environment
Node was given. Set and export in one step with
`export API_BASE_URL=https://httpbin.org`. In bash, `declare -p PORT` shows
`declare -x PORT="4000"` when exported (`-x`) and `declare -- ...` when not.

---

## Seeing Variables: `echo`, `printenv`, `env`

| Command | What it shows |
|---|---|
| `echo "$HOME"` | One variable (shell **or** environment) |
| `printenv HOME` | One **environment** variable; prints nothing if it isn't exported |
| `printenv` or `env` | **All** environment variables, one `NAME=value` per line |
| `set` | Everything: shell variables, environment and functions (long!) |

```text
$ env | grep -E '^(HOME|USER|SHELL|LANG)='
SHELL=/bin/bash
HOME=/home/you
LANG=en_US.UTF-8
USER=you
$ printenv NOT_SET_ANYWHERE
$ echo $?
1
```

`printenv` exits with code 1 when the variable is not in the environment.

> **⚠️ Warning:** `env` and `printenv` print **every** value, including tokens
> like `GITHUB_TOKEN`. Don't paste their full output into an issue, a chat or
> an AI prompt. Filter with `grep` for the names you need.

---

## Child Processes Inherit, Parents Do Not

A **process** is a running program. When your shell starts `node` or `npm`,
that process is its **child**, and gets a **copy** of the environment.

```text
bash (PORT=4000 exported)
 └── npm run dev            gets a copy: PORT=4000
      └── node server.js    gets a copy from npm: PORT=4000
```

Copies go one way: down. A child's changes never reach the parent:

```text
$ bash -c 'export TOKEN=abc'     # a child bash sets and exports TOKEN, then exits
$ echo "[$TOKEN]"
[]                               ← the parent shell is unchanged
```

So a script that "sets up your environment" does nothing when run as
`./setup.sh`: it runs in a child. To change *your* shell, `source` it (see
[file 02](02-config-files-and-dotfiles.md)). And a running server never sees
a variable you export later — it copied the environment at start. Restart it.

---

## One Command Only: `NAME=value command`

Put the assignment before the command, on the same line. It goes into that
one command's environment only:

```text
$ NODE_ENV=production node -e 'console.log(process.env.NODE_ENV)'
production
$ echo "[$NODE_ENV]"
[]                               ← your shell is not changed
```

You will see this often in `package.json` scripts and docs:

```text
$ PORT=5000 npm run dev
$ DEBUG=express:* node server.js
```

Several are fine: `PORT=5000 NODE_ENV=test npm test`. Prefer this for one-off runs.

---

## Removing Variables: `unset`

```text
$ export PORT=4000
$ unset PORT
$ echo "[$PORT]"
[]
```

`unset NAME` removes it from the shell **and** the environment. No `$`: you
name the variable, not its value. `PORT=` is different — the variable still
exists, empty. Closing the terminal forgets everything set by hand; only
dotfile lines come back in new terminals.

---

## Common Variables You Will See

| Variable | Meaning | Example value |
|---|---|---|
| `HOME` | Your home folder; `~` means the same | `/home/you` |
| `USER` | Your user name | `you` |
| `SHELL` | Your default login shell | `/bin/bash` |
| `PWD` | Current folder (updated by `cd`) | `/home/you/projects/my-app` |
| `PATH` | Folders searched for commands | `/usr/local/bin:/usr/bin:...` |
| `EDITOR` | Editor that tools like `git` open | `nano`, `vim`, `code --wait` |
| `LANG` | Language and text encoding | `en_US.UTF-8` |
| `NODE_ENV` | Node convention for the app's mode | `development`, `production` |

`PATH` has its own file: [PATH and "Command Not Found"](04-path-and-command-not-found.md).

---

## BROKEN vs FIXED: The Port That Didn't Change

```text
❌ BROKEN
$ PORT=4000
$ npm run dev
Server listening on port 3000
```

`PORT` is only a shell variable; `node` never got it and used its default
(`process.env.PORT || 3000`).

```text
✅ FIXED  (for one run)
$ PORT=4000 npm run dev
Server listening on port 4000

✅ FIXED  (for the rest of this terminal session)
$ export PORT=4000
$ npm run dev
Server listening on port 4000
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `PORT = 4000` | Spaces make the shell run a command called `PORT` | `PORT=4000`, no spaces |
| Setting a variable without `export` and expecting Node to see it | Shell variables are not passed to children | `export NAME=value` or `NAME=value cmd` |
| Running `./setup.sh` to set variables in your shell | The script runs in a child; its changes vanish | `source setup.sh` (after reading it) |
| `unset $PORT` | `$PORT` is the value (`4000`), not the name | `unset PORT` |
| Pasting full `env` output into a chat or ticket | It contains your tokens | `env \| grep '^NODE_'` or name single variables |
| Exporting while a server runs and expecting it to notice | It copied the environment at start | Restart the server |

---

## Questions to Test Yourself

1. What is the difference between `PORT=4000` and `export PORT=4000`?
2. `printenv MY_VAR` prints nothing, but `echo $MY_VAR` prints `hello`. Why?
3. After `NODE_ENV=test npm test`, what does `echo $NODE_ENV` print, and why?
4. A script contains `export API_TOKEN=...`. You run `./load-token.sh`, then
   `echo $API_TOKEN` is empty. Explain and fix.
5. Why does `PORT = 4000` give `command not found`?
6. You want to share your environment with an AI to debug a problem. What
   should you do instead of pasting `env`?

---

## Related

- Previous: [Config Files and Dotfiles](02-config-files-and-dotfiles.md).
- Next: [Variables and Environment — Part 2](03-variables-and-environment-part-2.md)
  — `.env` files, loading them, and secrets in history.
- [PATH and "Command Not Found"](04-path-and-command-not-found.md).
- [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md)
  — `"$VAR"` vs `$VAR`.
- [Logs, Disks and Debugging — Part 4](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-4.md)
  — environment variables for services on a server.
