# Your First Script

Every week you type the same commands: go to `~/projects/my-app`, call the
third-party API to check your token, read the answer. Or the AI writes
`scripts/seed-test-data.sh` and says "run it". Either way you meet a
**shell script**: a text file of commands that the shell runs top to
bottom, exactly as if you typed them. This file shows how to create one,
run it, pass it arguments and read its result.

> **📌 In one line:** start with `#!/usr/bin/env bash`, `chmod +x` it, run it
> with `./script.sh`, read arguments from `"$1"` and `"$@"`, and end with an
> exit code that says whether it worked.

## Table of Contents

1. [A Script Is Just a Text File](#a-script-is-just-a-text-file)
2. [The Shebang Line](#the-shebang-line)
3. [Making It Executable and Running It](#making-it-executable-and-running-it)
4. [Three Ways to Run: ./, bash, source](#three-ways-to-run--bash-source)
5. [Arguments: $1, $@, $#, $0](#arguments-1---0)
6. [echo vs printf](#echo-vs-printf)
7. [Asking the User: read](#asking-the-user-read)
8. [Exit Codes from Scripts](#exit-codes-from-scripts)
9. [BROKEN vs FIXED: A Script That Takes a Name](#broken-vs-fixed-a-script-that-takes-a-name)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## A Script Is Just a Text File

Create `scripts/hello.sh` in VS Code with this content:

```bash
#!/usr/bin/env bash
# hello.sh — print a greeting and the current folder
echo "Hello from my first script"
echo "You are in: $(pwd)"
```

Lines starting with `#` are **comments** (ignored). Put one at the top
saying what the script does. The `.sh` ending is only a habit for humans.

---

## The Shebang Line

The first line, `#!/usr/bin/env bash`, is the **shebang** ("hash" `#` +
"bang" `!`). When you run the file directly, the system reads it to know
**which program** runs the rest. It must be the very first line.

| Shebang | Meaning |
|---|---|
| `#!/usr/bin/env bash` | find `bash` in your `PATH` — works on Linux and macOS (**use this**) |
| `#!/bin/bash` | bash at exactly this path — fine on Ubuntu |
| `#!/bin/sh` | `sh`; on Ubuntu that is **dash**, which has no `[[ ]]` or arrays |

> **⚠️ Warning:** a bash script that starts with `#!/bin/sh` fails on Ubuntu
> with errors like `./x.sh: 2: [[: not found`. Check that the shebang of every
> AI-written script matches the syntax inside.

---

## Making It Executable and Running It

A new file is not allowed to run as a program. Add the **execute** permission
with `chmod +x` ("change mode, add execute"):

```text
$ ./scripts/hello.sh
bash: ./scripts/hello.sh: Permission denied
$ chmod +x scripts/hello.sh
$ ./scripts/hello.sh
Hello from my first script
You are in: /home/you/projects/my-app
```

`ls -l` now shows `-rwxrwxr-x` (`x` = executable), and git remembers this
bit when you commit. Why `./`? The shell looks for
commands only in the folders in `PATH` (see
[PATH and Command Not Found](../02-bash-and-zsh/04-path-and-command-not-found.md)).
Your project folder is not one of them, so `hello.sh` alone gives
`command not found`. `./` means "the file in this folder".

---

## Three Ways to Run: ./, bash, source

| Command | Needs `chmod +x`? | Uses shebang? | Runs in |
|---|---|---|---|
| `./script.sh` | yes | yes | a **new** child shell |
| `bash script.sh` | no | no — always bash | a **new** child shell |
| `source script.sh` (or `. script.sh`) | no | no | **your current** shell |

A child shell gets a copy of your environment; its variables and `cd` are
thrown away when it ends. `source` runs the lines in **your** shell, so
changes stay. Here `setvar.sh` contains `GREETING="hi"` and `cd /tmp`:

```text
$ bash setvar.sh
$ echo "[$GREETING] $(pwd)"
[] /home/you/projects/my-app
$ source setvar.sh
$ echo "[$GREETING] $(pwd)"
[hi] /tmp
```

Use `./` or `bash` for normal scripts; `source` only for files whose job is
to change your shell, like `~/.bashrc`.

> **⚠️ Warning:** never `source` a script you have not read: an `exit`
> inside it closes your terminal.

---

## Arguments: $1, $@, $#, $0

Words after the script name are **arguments**. Inside the script:

| Variable | Contains |
|---|---|
| `$0` | the name used to run the script |
| `$1`, `$2`, … | the first, second, … argument |
| `$#` | how many arguments there are |
| `"$@"` | all arguments, each kept as a separate word |

```text
$ ./args.sh users 42 "hello world"     # args.sh echoes $0 $1 $2 $#
Script name: ./args.sh
First:       users
Second:      42
Count:       3
```

`"hello world"` was quoted when you ran it, so it is **one** argument. To
pass all arguments on to another command, write `"$@"` **with quotes**:
`./show.sh a "b c"` then passes `a` and `b c`. Unquoted `$@` would pass
three arguments: `a`, `b`, `c`.

---

## echo vs printf

`echo` is fine for simple messages. `printf` prints a **format** string and
fills `%s` (text) and `%d` (whole number) from the arguments. It adds no
newline unless you write `\n`:

```text
$ printf '%s has %d items\n' "cart" 3
cart has 3 items
```

`echo` differs between shells (is `\n` a newline or not? `-e`?), and a value
like `-n` is eaten as an option. For values you do not control, write
`printf '%s\n' "$VALUE"`.

---

## Asking the User: read

`read` waits for one line of input and stores it in a variable:

```bash
read -r -p "Environment (staging/production): " ENV_NAME
read -r -s -p "API token: " TOKEN
echo    # -s hides typing, so print the missing newline
echo "Deploying to $ENV_NAME with a token of ${#TOKEN} characters"
```

Flags: `-r` raw, do not treat `\` as special (**always use it**); `-p` show
a prompt; `-s` silent, hide what is typed. `read -s` keeps a token off the
screen and out of your shell history.

---

## Exit Codes from Scripts

Every command ends with an **exit code**: `0` means success, anything else
means failure (`$?` from
[Pipes, Redirection and Exit Codes](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md)).
A script's exit code is the code of its **last command** (if the last line
is `ls /does-not-exist`, the script exits with `ls`'s code `2`), unless it
calls `exit N` to choose one:

| Code | Usual meaning |
|---|---|
| `0` | success |
| `1` | general error (use this for your own failures) |
| `126` | found but not executable (forgot `chmod +x`) |
| `127` | command not found |

Exit codes let other tools react: `./check.sh && npm run deploy` deploys
only if the check passed, and CI pipelines stop on a non-zero code.

---

## BROKEN vs FIXED: A Script That Takes a Name

```bash
❌ BROKEN
#!/bin/sh
curl -s https://api.github.com/users/$1
```

Problems: `sh` instead of bash; no check that an argument was given (with
none, it quietly fetches `/users/`); `$1` is unquoted.

```bash
✅ FIXED
#!/usr/bin/env bash
# fetch-user.sh — show one GitHub user's public profile
# Usage: ./fetch-user.sh <username>
if [ $# -ne 1 ]; then
  echo "Usage: $0 <username>" >&2
  exit 1
fi
USERNAME="$1"
curl -s "https://api.github.com/users/$USERNAME"
```

`[ $# -ne 1 ]` means "argument count is not equal to 1" (file 03 explains
tests). `>&2` sends the message to **stderr**, the error stream, so it does
not mix with real output. Run with no argument, it prints the usage line and
exits with code `1`.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Running `hello.sh` without `./` | the current folder is not in `PATH` | `./hello.sh` |
| Forgetting `chmod +x` | `Permission denied` (exit 126) | `chmod +x script.sh` once |
| `#!/bin/sh` with bash syntax | Ubuntu's `sh` is dash | `#!/usr/bin/env bash` |
| `source` to run a normal script | its `exit` and `cd` hit your own shell | `./script.sh` |
| No usage check | script runs with empty values | check `$#`, print usage, `exit 1` |

---

## Questions to Test Yourself

1. What does the shebang do, and why is `#!/usr/bin/env bash` preferred?
2. You get `Permission denied` running `./deploy.sh`. What is the fix?
3. A script does `cd build`. Why are you still in the old folder afterwards?
4. For `./run.sh "a b" c`, what are `$1`, `$2` and `$#`?
5. Why use `printf '%s\n' "$VALUE"` instead of `echo $VALUE`?
6. A script's last line is `grep -q TODO app.ts` and there is no TODO. What
   is the script's exit code?

---

## Related

- Previous: [Quoting and Expansion](01-quoting-and-expansion.md)
- Next: [Conditions and Tests](03-conditions-and-tests.md)
- [Config Files and Dotfiles](../02-bash-and-zsh/02-config-files-and-dotfiles.md) — `source` in practice
- [Writing Safe Scripts](05-writing-safe-scripts.md) — stopping on errors
- Deeper: [Users, Permissions and SSH — Part 1](../../linux-and-deployment/01-linux-essentials/03-users-permissions-and-ssh-part-1.md) — what `rwx` means
