# Part 2 — Bash and Zsh

Part 1 taught you to move around, work with files, connect commands with
pipes and find help. All of that happened *inside* a shell — but which one,
and how is it set up? Every time an install guide says "add this to your
shell profile", an AI says "export this variable", or a tool you just
installed is "not found", the answer depends on how your shell starts, what
it reads, and what it passes to the programs you run.

This part explains the shell itself: bash (Ubuntu's default) and zsh
(macOS's default), the config files each one reads, variables and the
environment, `.env` files and secrets, `PATH`, and the aliases, functions and
history that make daily work faster. **Keep a terminal open** and try each
command — most of them change nothing permanent.

> **📌 The whole part in one line:** know which shell you are in and which
> config file it reads, `export` what programs need, keep secrets in `.env`
> (out of git, history and chat), add to `PATH` without replacing it, and
> check any short name with `type` before you trust it.

## Files

1. [Bash vs Zsh](01-bash-vs-zsh.md) — what each shell is, sh/dash and fish,
   which one you are in, the differences beginners hit (globs, word splitting,
   arrays, comments, prompts), `chsh`, and Oh My Zsh's pros and cons.
2. [Config Files and Dotfiles](02-config-files-and-dotfiles.md) — login vs
   interactive shells, exactly which files bash and zsh read on Ubuntu and
   macOS, `source`, "I added it but it doesn't work", backing up dotfiles.
3. [Variables and Environment — Part 1](03-variables-and-environment-part-1.md)
   — shell vs environment variables, `export`, `printenv`, `env`, `unset`,
   `NAME=value command`, inheritance by child processes, common variables.
4. [Variables and Environment — Part 2](03-variables-and-environment-part-2.md)
   — `.env` files, dotenv and `node --env-file`, loading `.env` into a shell
   and its pitfalls, secrets in history, `.gitignore`, secrets and AI chat.
5. [PATH and "Command Not Found"](04-path-and-command-not-found.md) — how
   command lookup works, `type -a` / `command -v`, adding to PATH correctly,
   npm globals, `npx`, nvm, and a step-by-step debugging ladder.
6. [Aliases, Functions and History](05-aliases-functions-and-history.md) —
   `alias`/`unalias`, where to save them, small functions like `mkcd`,
   `Ctrl+R`, `!!`, `!$`, history settings, removing a secret from history.

## Read in this order

Read 1 → 6 in order. File 2 is the one people come back to: its tables of
"which file is read when" fix most "it works in one terminal but not another"
problems. Files 3 and 4 (the two variables parts) belong together — read them
in one sitting. If you are short on time, read file 2, file 4 (`.env` and
secrets) and file 5 (PATH) first.

## What you should be able to do after this part

- Say which shell you are in (`echo $0`) and what your default is
  (`echo $SHELL`), and spot a command written for the other shell.
- Choose the right file for an alias, a PATH change or an `nvm` setup on
  Ubuntu (bash) and macOS (zsh), and apply it with `source`.
- Explain the difference between a shell variable and an environment
  variable, and make a value reach `node` with `export` or `NAME=value cmd`.
- Load a `.env` file into a subshell safely, and keep secrets out of shell
  history, git and AI chat.
- Fix "command not found" by finding the program and checking `PATH`, without
  ever replacing `PATH`.
- Write an alias and a small function, reuse history with `Ctrl+R`, `!!` and
  `!$`, and remove a secret you typed by mistake.

## Where this connects

- **Before this part:** [Part 1 — Terminal Basics](../01-terminal-basics/).
- **Quoting and expansion** (why `"$VAR"`, globs, `~`):
  [01-quoting-and-expansion.md](../03-shell-scripting-basics/01-quoting-and-expansion.md).
- **Using `$API_TOKEN` with curl:**
  [03-authentication-and-api-keys.md](../04-curl-and-apis/03-authentication-and-api-keys.md).
- **Committed a `.env` by mistake:**
  [04-undoing-mistakes-and-gitignore.md](../05-git-essentials/04-undoing-mistakes-and-gitignore.md).
- **Deeper, server-focused:**
  [01-the-shell-and-filesystem-part-1.md](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md)
  and environment variables for services in
  [05-logs-disks-and-debugging-part-4.md](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-4.md).
- **Secrets in real projects:**
  [05-secrets-and-configuration-part-1.md](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md).

## Next

Part 3 — [Shell Scripting Basics](../03-shell-scripting-basics/) turns the
commands you type into scripts you can save and rerun: quoting and expansion,
your first script, conditions, loops and functions, and how to write (and
review) a safe script.
