# Config Files and Dotfiles

The AI says "add `export PATH=...` to your `~/.bash_profile`". You do it,
open a new terminal tab on Ubuntu — and nothing changed. You did exactly what
you were told. The problem is *which* file: your terminal tab never reads
`~/.bash_profile`.

Every shell reads a few config files when it starts. Which ones depends on
the shell, on how it was started, and on the OS. Know the rules, and "I added
it but it doesn't work" takes one minute to fix.

> **📌 In one line:** on Ubuntu, new terminal tabs read `~/.bashrc`; logins
> read `~/.profile`; zsh reads `~/.zshrc` (and `~/.zprofile` on login, which
> is every new tab on macOS) — put settings in the file your shell actually
> reads, then `source` it or open a new terminal.

## Table of Contents

1. [What Dotfiles Are](#what-dotfiles-are)
2. [Login vs Interactive Shells](#login-vs-interactive-shells)
3. [What Bash Reads (Ubuntu)](#what-bash-reads-ubuntu)
4. [What Zsh Reads (and macOS)](#what-zsh-reads-and-macos)
5. [Where to Put What](#where-to-put-what)
6. [Applying Changes with `source`](#applying-changes-with-source)
7. [BROKEN vs FIXED: "I Added It but It Doesn't Work"](#broken-vs-fixed-i-added-it-but-it-doesnt-work)
8. [Backing Up Your Dotfiles](#backing-up-your-dotfiles)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## What Dotfiles Are

A **dotfile** is a file whose name starts with `.`, such as `~/.bashrc`. The
dot makes it **hidden** (`ls -a` shows it). Programs keep settings in them.

```text
$ ls -a ~ | grep -E '^\.(bashrc|profile|zshrc)$'
.bashrc
.profile
```

(`grep -E`: extended pattern; `^\.` = "starts with a dot", `$` = end.)
These are plain text files of shell commands, run top to bottom, as if typed.

---

## Login vs Interactive Shells

Two yes/no questions decide which files a shell reads.

- **Interactive** — you type commands into it and see a prompt. A script is
  **non-interactive**: nobody is typing.
- **Login** — the first shell after you prove who you are: SSH to a server,
  a text console (Ctrl+Alt+F3). It sets up things needed once per login.

| How the shell started | Login? | Interactive? |
|---|---|---|
| New tab in Ubuntu's Terminal, or VS Code's terminal on Linux | no | yes |
| `ssh user@server`, or a text console login | yes | yes |
| New tab in macOS Terminal.app or iTerm2 | **yes** | yes |
| `bash script.sh`, cron jobs, CI, many AI-agent tool calls | no | no |

Check it in bash:

```text
$ shopt -q login_shell && echo login || echo not-login
not-login
$ echo $-
himBHs
```

`shopt -q login_shell` (shell option, quiet) succeeds only in a login shell.
An `i` in `$-` means interactive. In zsh: `[[ -o login ]] && echo login`.

---

## What Bash Reads (Ubuntu)

From `man bash`, section INVOCATION:

| Kind of bash shell | Files read, in order |
|---|---|
| Interactive, **not** login (new terminal tab) | `/etc/bash.bashrc`, then `~/.bashrc` |
| Login (SSH, console) | `/etc/profile`, then the **first one that exists** of `~/.bash_profile`, `~/.bash_login`, `~/.profile` |
| Non-interactive (scripts) | none (only the file named in `$BASH_ENV`, if set) |
| On login-shell exit | `~/.bash_logout` |

Ubuntu adds two links to make this simpler:

- Ubuntu's default `~/.profile` runs `~/.bashrc` when the shell is bash. So a
  login shell gets your `~/.bashrc` settings too.
- Ubuntu's default `~/.bashrc` starts with a check that **stops right away if
  the shell is not interactive**. Anything in it is ignored by scripts.

> **⚠️ Warning:** "the first one that exists" is a trap. If you create
> `~/.bash_profile` (an AI or install guide may tell you to), bash login
> shells stop reading `~/.profile` — and with it your `~/.local/bin` PATH line
> and the call to `~/.bashrc`. On Ubuntu, don't create `~/.bash_profile`.

Ubuntu's desktop also reads `~/.profile` once, at **desktop login**, and
tabs inherit that. So `~/.profile` edits appear everywhere only after you log
out and back in.

---

## What Zsh Reads (and macOS)

From `man zsh`, section STARTUP/SHUTDOWN FILES (`$ZDOTDIR` defaults to `~`):

| File | Read when |
|---|---|
| `~/.zshenv` | **every** zsh, even scripts — keep it tiny or empty |
| `~/.zprofile` | login shells, before `.zshrc` |
| `~/.zshrc` | interactive shells |
| `~/.zlogin` | login shells, after `.zshrc` (rarely used) |
| `~/.zlogout` | when a login shell exits |

Each has a system-wide version that runs first (`/etc/zprofile` on macOS,
`/etc/zsh/zprofile` on Ubuntu, and so on). Important facts:

- zsh **never** reads `~/.bashrc`, `~/.bash_profile` or `~/.profile`.
- On **macOS**, every new Terminal tab is a login shell, so zsh reads
  `~/.zprofile` **and** `~/.zshrc`. Homebrew's installer tells you to add
  `eval "$(/opt/homebrew/bin/brew shellenv)"` to `~/.zprofile` for this reason.
- If you use **bash on macOS**, new tabs are login shells, so bash reads
  `~/.bash_profile` and **not** `~/.bashrc`. The usual fix is this line in
  `~/.bash_profile`: `[ -f ~/.bashrc ] && . ~/.bashrc`.

> **💡 Tip:** zsh on Ubuntu skips `~/.profile` (the desktop may still pass
> its PATH along). To reuse it, add `emulate sh -c '. ~/.profile'` to `~/.zprofile`.

---

## Where to Put What

| You want to add… | bash on Ubuntu | zsh (Ubuntu or macOS) |
|---|---|---|
| Aliases, functions, prompt, `nvm` setup | `~/.bashrc` | `~/.zshrc` |
| `export PATH=...` for your terminal | `~/.bashrc` | `~/.zshrc` (or `~/.zprofile`) |
| Variables the **whole desktop** should see | `~/.profile` (then log out and in) | `~/.zprofile` (then log out and in) |
| Things scripts and cron must see | Not a dotfile: set them in the script or job | Same |

On Ubuntu with bash: **`~/.bashrc` for almost everything** (nvm's installer
writes there too).

---

## Applying Changes with `source`

Open terminals read their dotfiles once, at start-up, so an edit changes
nothing there until you apply it:

```text
$ source ~/.bashrc       # run the file now, in THIS shell
$ . ~/.bashrc            # same thing; "." is the short, POSIX name of source
```

Or open a new tab. `source` runs the file **in the current shell**, so its
variables and aliases stay. `bash ~/.bashrc` would apply everything in a child
shell and throw it away. Like any script, only `source` files you have read.

---

## BROKEN vs FIXED: "I Added It but It Doesn't Work"

```text
❌ BROKEN  (Ubuntu, bash)
$ echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bash_profile
$ mytool --version
mytool: command not found
```

New tabs read `~/.bashrc`, not `~/.bash_profile`. And creating
`~/.bash_profile` switched off `~/.profile` for future login shells.

```text
✅ FIXED
$ rm ~/.bash_profile               # only if YOU just created it and it holds nothing else
$ echo 'export PATH="$HOME/.npm-global/bin:$PATH"' >> ~/.bashrc
$ source ~/.bashrc
$ mytool --version
1.4.2
```

`>>` appends (`>` would replace the whole file). The debugging ladder:

1. Which shell am I in (`echo $0`)? Does it read the file I edited?
2. Is that file skipped because another one wins (`~/.bash_profile`)?
3. Did I reload? `source` the file or open a new tab.
4. Is there a typo? `bash -n ~/.bashrc` checks syntax without running it.

---

## Backing Up Your Dotfiles

Your dotfiles hold hours of small fixes. Before you edit one, copy it:

```text
$ cp ~/.bashrc ~/.bashrc.bak-$(date +%F)
$ ls ~/.bashrc*
/home/you/.bashrc  /home/you/.bashrc.bak-2026-11-27
```

`date +%F` prints today's date (`YYYY-MM-DD`). For the long term, many
developers keep dotfiles in a **git repository** called `dotfiles`.

> **⚠️ Warning:** dotfiles often collect secrets: `export API_TOKEN=...`,
> tokens in `~/.npmrc`, cloud keys. Never push those to a public repo. Keep
> secrets in a separate file that is **not** in git (see
> [Variables and Environment — Part 2](03-variables-and-environment-part-2.md)).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Adding PATH lines to `~/.bash_profile` on Ubuntu | Tabs don't read it, and it disables `~/.profile` | Use `~/.bashrc` |
| Editing `~/.bashrc` after switching to zsh | zsh never reads it | Edit `~/.zshrc` |
| Expecting open terminals to pick up the change | Dotfiles are read once at start | `source` the file or open a new tab |
| `echo '...' > ~/.bashrc` | `>` replaces the whole file | Use `>>`, and back up first |
| Expecting aliases from `~/.bashrc` inside scripts | Scripts are non-interactive; Ubuntu's `.bashrc` exits early | Put what the script needs in the script |

---

## Questions to Test Yourself

1. You open a new tab in Ubuntu's Terminal. Which two bash files are read?
2. You SSH into an Ubuntu server. Which files does bash read, and how does
   `~/.bashrc` still get run?
3. Why can creating an empty `~/.bash_profile` on Ubuntu break your PATH?
4. On macOS with zsh, which files does a new Terminal tab read?
5. What is the difference between `source ~/.bashrc` and `bash ~/.bashrc`?
6. An AI adds an alias to `~/.bashrc` and a script you run can't find it. Why?

---

## Related

- Previous: [Bash vs Zsh](01-bash-vs-zsh.md).
- Next: [Variables and Environment — Part 1](03-variables-and-environment-part-1.md).
- [PATH and "Command Not Found"](04-path-and-command-not-found.md) — adding to PATH.
- [Aliases, Functions and History](05-aliases-functions-and-history.md) —
  what to put in `~/.bashrc`.
- [Your First Script](../03-shell-scripting-basics/02-your-first-script.md) —
  `source` vs running a script.
- [Logs, Disks and Debugging — Part 4](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-4.md)
  — environment variables on servers.
