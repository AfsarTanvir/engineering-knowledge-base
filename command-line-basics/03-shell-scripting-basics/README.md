# Part 3 — Shell Scripting Basics

The AI answers your request with a file: `scripts/sync-users.sh`, forty
lines of `if [[ ... ]]`, `while IFS= read -r`, `"$@"` and `set -euo
pipefail`. It says "make it executable and run it". The script calls a
third-party API for every user and writes files into your project. You need
to know what each line does **before** it runs — and what happens when one
of those lines fails.

A shell script is just the commands from Parts 1 and 2, saved in a file and
glued together with quotes, conditions, loops and functions. This part
teaches exactly those pieces, in the order you need them, and ends with the
habits that make a script stop safely instead of carrying on after an error.
**Type the examples in a practice folder** — every snippet was tested in
bash 5.

> **📌 The whole part in one line:** quote every variable, start every
> script with `#!/usr/bin/env bash` and `set -euo pipefail` (and know its
> gaps), test with `if`, loop with globs and `while IFS= read -r`, clean up
> with `trap`, and run `bash -n`, `shellcheck` and `--dry-run` before the
> real thing.

## Files

1. [Quoting and Expansion](01-quoting-and-expansion.md) — single vs double
   quotes, `\`, `$VAR` vs `${VAR}`, `$( )`, globs, `{a,b}` and `{1..5}`, `~`,
   word splitting, bash vs zsh, and quoting JSON for a curl command.
2. [Your First Script](02-your-first-script.md) — the shebang, `chmod +x`,
   `./script.sh` vs `bash` vs `source`, arguments `$1 $@ $# $0`, `echo` vs
   `printf`, `read`, comments and exit codes.
3. [Conditions and Tests](03-conditions-and-tests.md) — `if`/`elif`/`else`,
   `[ ]` vs `[[ ]]`, string, number and file tests, `&&` `||` `!`, `case`,
   `if grep -q ...`, checking required environment variables.
4. [Loops and Functions](04-loops-and-functions.md) — `for` over lists,
   globs and ranges, `while`, `while IFS= read -r line`, `break`/`continue`,
   functions, `local`, `return` vs `exit`, renaming files, calling an API for
   a list of IDs.
5. [Writing Safe Scripts](05-writing-safe-scripts.md) — what
   `set -euo pipefail` does and where it fails you, `trap` and `mktemp`,
   `bash -n` and ShellCheck, the dry-run pattern, a complete API health
   check that posts to a webhook, and a review checklist for AI scripts.

## Read in this order

Read 1 → 5 in order. File 1 is the base for everything: almost every
scripting bug a beginner hits is a quoting bug. Files 2–4 build one script
step by step. File 5 is the one to **re-read every time an AI hands you a
script** — its checklist is your review routine. Short on time? Read the
BROKEN vs FIXED sections of files 1 and 5.

## What you should be able to do after this part

- Predict what the shell does to `'...'`, `"..."`, `$VAR`, `$( )`, `*` and
  `{1..3}`, and preview a command's real arguments with `printf '[%s]\n'`.
- Write a script with a shebang, make it executable, pass it arguments, and
  return a meaningful exit code.
- Read and write `if`, `[[ ]]`, `case` and `&&`/`||` tests, and stop early
  when an environment variable like `API_TOKEN` is missing.
- Loop over files and over lines of a file without breaking on spaces.
- Write small functions with `local` variables and correct `return` values.
- Explain what `set -e`, `set -u` and `pipefail` each do — and name the cases
  where they do **not** protect you.
- Review an AI-written script with `bash -n`, `shellcheck`, `--dry-run` and
  a checklist before running it.

## Where this connects

- **The track overview:** [Command Line Basics](../README.md).
- **What this part builds on:** exit codes and `&&` in
  [Pipes, Redirection and Exit Codes](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md),
  and variables, `.env` and `PATH` in [Part 2 — Bash and Zsh](../02-bash-and-zsh/).
- **Deeper, server-focused shell material:**
  [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md)
  and [Part 3](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-3.md).
- **Reviewing what an AI wrote:**
  [How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md).
- **Later in this track:** dangerous patterns in
  [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md).

## Next

Part 4 — [curl and APIs](../04-curl-and-apis/) uses these scripting skills
with real HTTP: sending requests with curl, headers and JSON bodies, API
keys from environment variables, reading responses with `jq`, and debugging
failed calls.
