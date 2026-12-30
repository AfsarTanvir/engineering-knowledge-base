# Bash vs Zsh

An AI suggests `curl https://httpbin.org/get?page=1`. It works on your Ubuntu
laptop. Your teammate on a Mac runs the same line and gets
`zsh: no matches found`. The difference is not curl. It is the **shell** that
read the line before curl ever started.

You need to know which shell you are in, and the few places they differ.

> **📌 In one line:** bash is the default on Ubuntu, zsh is the default on
> macOS; they run almost the same commands, but differ in globbing, word
> splitting, arrays, prompts and config files — check `echo $SHELL` and
> `echo $0` before you trust a pasted command.

## Table of Contents

1. [What Bash and Zsh Are](#what-bash-and-zsh-are)
2. [A Short History and Who Uses What](#a-short-history-and-who-uses-what)
3. [Which Shell Am I In?](#which-shell-am-i-in)
4. [Differences a Beginner Actually Hits](#differences-a-beginner-actually-hits)
5. [BROKEN vs FIXED: A URL in Zsh](#broken-vs-fixed-a-url-in-zsh)
6. [Trying and Switching Shells](#trying-and-switching-shells)
7. [Oh My Zsh: What It Is, Pros and Cons](#oh-my-zsh-what-it-is-pros-and-cons)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What Bash and Zsh Are

A **shell** reads what you type, works out what you mean (variables, `*`
patterns, pipes) and starts the real programs (Part 1). Bash and zsh are two
different shell programs.

- **bash** — "Bourne Again SHell", from GNU. On almost every Linux server,
  Docker image and CI system.
- **zsh** — "Z shell". Mostly bash-compatible for everyday commands, plus
  smarter Tab completion, spelling correction and rich prompts.
- **sh** — a **standard** (POSIX sh), not one program. On Ubuntu `/bin/sh` is
  a small shell called **dash** (`ls -l /bin/sh` shows `/bin/sh -> dash`), so
  `#!/bin/sh` scripts run in dash, not bash.
- **fish** — friendly, but **not** bash-compatible. Not covered here.

---

## A Short History and Who Uses What

| Shell | Born | Default on |
|---|---|---|
| sh (Bourne shell) | 1979 | Ubuntu's `/bin/sh` is dash, a modern sh |
| bash | 1989 | Ubuntu, Debian, most Linux distros, most servers and containers |
| zsh | 1990 | macOS since Catalina (10.15, 2019) |

> **📌 Remember:** newer bash uses the GPLv3 licence, which Apple avoids. So
> a Mac's `bash` is old version 3.2, and bash 4/5 features may fail there.

---

## Which Shell Am I In?

```text
$ echo $SHELL          # your DEFAULT (login) shell, set for your user account
/bin/bash
$ echo $0              # the shell running RIGHT NOW in this window
bash
```

`$SHELL` does not change when you start another shell by hand. If you type
`zsh` inside bash, `$SHELL` still says `/bin/bash`, but `$0` says `zsh`.
`-bash` with a leading dash means a **login shell** ([file 02](02-config-files-and-dotfiles.md)).

---

## Differences a Beginner Actually Hits

For `cd`, `ls`, `git`, `npm`, `curl`, pipes and redirection, they are the
same. These are the places they are not.

### 1. A `*` or `?` that matches nothing

A **glob** is a pattern like `*.log` that the shell turns into a list of
matching file names. If nothing matches:

```text
bash$ echo *.log
*.log                                   ← bash passes the pattern through as-is

zsh$ echo *.log
zsh: no matches found: *.log            ← zsh stops; the command never runs
```

This is why URLs with `?` fail in zsh (see BROKEN vs FIXED below). The fix
is quoting: [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md).

### 2. Word splitting of variables

In bash, an unquoted variable containing spaces is split into several words;
zsh does not split it. A script can "work" in zsh and break in bash. The rule
for both: write `"$VAR"` in double quotes (details in the quoting file).

### 3. Arrays start at different numbers

```text
bash$ files=(a.txt b.txt c.txt); echo ${files[0]}
a.txt                                   ← bash: first item is index 0

zsh$ files=(a.txt b.txt c.txt); echo ${files[1]}
a.txt                                   ← zsh: first item is index 1
```

Run a bash script that uses `${arr[0]}` in zsh and you get an empty value,
not an error.

### 4. Comments typed at the prompt

In plain zsh (no Oh My Zsh), `#` typed at the prompt is **not** a comment.
Pasting `ls -la  # show hidden` passes `#`, `show` and `hidden` to `ls` as file
names. Fix: add `setopt interactivecomments` to `~/.zshrc`.

### 5. The prompt and the config files

| Thing | bash | zsh |
|---|---|---|
| Prompt variable | `PS1='\u@\h:\w\$ '` | `PROMPT='%n@%m:%~%# '` |
| Main config file | `~/.bashrc` | `~/.zshrc` |
| Reload PATH cache | `hash -r` | `rehash` |
| `history` shows | everything kept | only the last 16 (`history 1` for all) |

`\u`/`%n` = user name, `\h`/`%m` = host name, `\w`/`%~` = current folder.

---

## BROKEN vs FIXED: A URL in Zsh

```text
❌ BROKEN  (zsh on macOS)
$ curl https://httpbin.org/get?page=1
zsh: no matches found: https://httpbin.org/get?page=1
```

Zsh sees `?` as "any one character" and looks for a matching **file**. None
exists, so zsh does not run curl at all. Bash passes the text through, so the
same line "worked" on Ubuntu.

```text
✅ FIXED  (works in bash and zsh)
$ curl 'https://httpbin.org/get?page=1'
{
  "args": {
    "page": "1"
  },
  ...
```

Single quotes mean "do not interpret anything inside". Quote every URL with
`?`, `&`, `*`, `[` or `]` in it, in both shells.

> **💡 Tip:** when an AI gives you a command, ask yourself "which shell was
> this written for?" A `#!/bin/bash` line, `${arr[0]}` or `PS1` means bash;
> `setopt`, `PROMPT=` or `.zshrc` means zsh.

---

## Trying and Switching Shells

**Try zsh without changing anything** (Ubuntu):

```text
$ sudo apt install zsh      # sudo: run as administrator; apt: Ubuntu's installer
$ zsh                       # starts zsh inside your current bash window
$ exit                      # back to bash
```

The first time, zsh shows a setup menu; press `0` for an empty `~/.zshrc`.

**Make zsh your default** for new terminals:

```text
$ chsh -s "$(which zsh)"    # chsh = CHange SHell; -s = the new shell's path
Password:
```

- `$(which zsh)` becomes the full path, e.g. `/usr/bin/zsh`. It must be in
  `/etc/shells`; `apt install zsh` adds it.
- It takes effect at your **next login**: log out of Ubuntu and back in.
- To go back: `chsh -s /bin/bash`.

> **⚠️ Warning:** zsh never reads `~/.bashrc`. Copy your aliases, `nvm`
> setup and PATH lines into `~/.zshrc`, or "everything breaks" after switching.

---

## Oh My Zsh: What It Is, Pros and Cons

**Oh My Zsh** is a free, community collection of zsh settings: prompt themes
and **plugins** that add aliases and completion for git, docker, npm and more.
Its installer writes a new `~/.zshrc` (backing up the old one).

| Pros | Cons |
|---|---|
| Pretty prompt showing git branch, in minutes | Slower shell start-up, more with many plugins |
| Useful completion for git, npm, docker | Dozens of short aliases you never chose (`gst`, `gp`, `gco`) |
| Sensible defaults (history sharing, `#` comments) | When something breaks, it is harder to know which file did it |
| Huge community, many guides | Its install command is `curl ... \| sh` — runs remote code |

With the git plugin, `gp` means `git push` — easy to run by accident. Run
`alias | grep git` once to see what you have. Read any install script before
piping it into `sh` — see [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Thinking `echo $SHELL` shows the current shell | It shows your default shell, not the one running now | Use `echo $0` too |
| Unquoted URLs with `?` or `&` | zsh fails with "no matches found"; `&` breaks both shells | Wrap URLs in single quotes |
| Switching to zsh and expecting `~/.bashrc` to work | zsh never reads `~/.bashrc` | Move your settings into `~/.zshrc` |
| Writing a bash script and running it with `sh script.sh` | On Ubuntu `sh` is dash, which lacks bash features | Run `bash script.sh` or use `#!/usr/bin/env bash` |
| Installing Oh My Zsh without looking at its aliases | Short aliases like `gp` can run `git push` | Run `alias` and read the list once |

---

## Questions to Test Yourself

1. Your Mac teammate gets `zsh: no matches found` from a curl command. What
   caused it and how do you fix it so it works in both shells?
2. You typed `zsh` inside a bash window. What do `echo $SHELL` and `echo $0`
   print now?
3. Why does `/bin/sh` on Ubuntu not behave exactly like bash?
4. An AI script uses `${list[0]}` to get the first item. What happens if you
   run it in zsh?
5. You ran `chsh -s /usr/bin/zsh`, but new terminal tabs still open bash. Why?
6. Give one reason to install Oh My Zsh and one reason to be careful with it.

---

## Related

- Previous part: [Part 1 — Terminal Basics](../01-terminal-basics/) and
  [Terminal, Shell and Commands](../01-terminal-basics/01-terminal-shell-and-commands.md).
- Next: [Config Files and Dotfiles](02-config-files-and-dotfiles.md) — which
  file each shell reads, and when.
- [Aliases, Functions and History](05-aliases-functions-and-history.md) —
  checking and writing aliases.
- [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md)
  — globs, word splitting and quotes in depth.
- [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md)
  — deeper, server-focused view of the shell.
