# Getting Help and Shortcuts

The AI suggests `tar -xzvf sdk.tar.gz -C vendor/`. You have never seen
`-C`. You could ask the AI — but the AI wrote it, and it can be wrong. The
command itself can tell you in seconds. This file shows how, plus the
keyboard shortcuts that make the terminal fast instead of painful.

> **📌 In one line:** try `cmd --help` first, `man cmd` for the full manual
> (`/` to search, `q` to quit), `tldr cmd` for examples — and learn Tab,
> Ctrl+C, Ctrl+R and Ctrl+Shift+C/V before anything else.

## Table of Contents

1. [--help: The Fast Answer](#--help-the-fast-answer)
2. [man: The Full Manual](#man-the-full-manual)
3. [tldr, apropos and type](#tldr-apropos-and-type)
4. [Keyboard Shortcuts You Will Use Daily](#keyboard-shortcuts-you-will-use-daily)
5. [Copy, Paste and Clear](#copy-paste-and-clear)
6. [History and !!](#history-and-)
7. [Tabs and Several Terminals](#tabs-and-several-terminals)
8. [BROKEN vs FIXED: Stopping the Dev Server](#broken-vs-fixed-stopping-the-dev-server)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## --help: The Fast Answer

Most commands print a short summary of their flags with `--help`:

```text
$ mkdir --help
Usage: mkdir [OPTION]... DIRECTORY...
Create the DIRECTORY(ies), if they do not already exist.
...
  -p, --parents     no error if existing, make parent directories as needed,
                    with their file modes unaffected by any -m option
  -v, --verbose     print a message for each created directory
```

For long output, pipe it into `less`, or search it with `grep`:

```text
$ tar --help | grep -- " -C"
  -C, --directory=DIR        change to directory DIR
```

(`--` tells `grep` "no more options", so `" -C"` is not read as a flag.)

| Command | Help |
|---|---|
| `git commit --help` or `git help commit` | Opens git's full manual page for `commit` |
| `npm help install` | npm's page for `install` |
| `curl --help all` | All curl flags (plain `curl --help` shows a short list) |
| `help cd` | Help for bash **builtins** like `cd` (they have no `man` page of their own) |

> **⚠️ Warning:** do not guess that `-h` means help. In `ls`, `du` and `df`,
> `-h` means **human-readable**. Use the long `--help`.

---

## man: The Full Manual

`man tar` opens the complete **man**ual for `tar`, in the same pager as
`less` from file 02.

Sections: **NAME**, **SYNOPSIS** (how to call it), **DESCRIPTION**, **OPTIONS**,
and often **EXAMPLES** at the end.

| Key | Action |
|---|---|
| `Space` / `b` | Next / previous page |
| `/word` then Enter | Search for "word" — try `/-C` to find a flag |
| `n` / `N` | Next / previous match |
| `g` / `G` | Top / bottom |
| `q` | **Quit** |

How to read a SYNOPSIS line such as `mkdir [OPTION]... DIRECTORY...`:

- `[ ... ]` = **optional**.
- `...` = can be **repeated** (several options, several directories).
- CAPITAL words = **you** fill them in.

---

## tldr, apropos and type

**tldr** ("too long; didn't read") shows short, real examples instead of a
full manual. It is not installed by default:

```text
$ sudo apt install tldr       # macOS: brew install tlrc
$ tldr --update               # download the pages once
$ tldr tar
  Extract a (compressed) archive file into the current directory verbosely:
      tar xvf path/to/source.tar[.gz|.bz2|.xz]
```

**apropos** searches man page titles when you know **what** you want but not
the command name (`man -k` does the same):

```text
$ apropos "space usage"
df (1)               - report file system space usage
du (1)               - estimate file space usage
```

**type** (file 01) says if a name is a builtin (help: `help NAME`) or a
program (help: `--help` and `man`).

> **💡 Tip:** when an AI explains a flag, check it with `man` or `--help`.
> If the flag is not in the manual, the AI invented it — and that is common
> with less-known tools.

---

## Keyboard Shortcuts You Will Use Daily

| Keys | What it does |
|---|---|
| `Tab` | **Complete** a command, file or folder name. Press twice to list options |
| `↑` / `↓` | Previous / next command from history |
| `Ctrl+C` | **Stop** the running command, or cancel the line you are typing |
| `Ctrl+D` | "End of input". On an empty line it **exits** the shell (closes the tab) |
| `Ctrl+Z` | **Pause** (suspend) the running command — it is NOT stopped. `fg` brings it back |
| `Ctrl+L` | Clear the screen (same as `clear`) |
| `Ctrl+A` / `Ctrl+E` | Jump to the **start** / **end** of the line |
| `Ctrl+U` | Delete from the cursor to the start of the line (zsh: the whole line) |
| `Ctrl+K` | Delete from the cursor to the end of the line |
| `Ctrl+W` | Delete the word before the cursor |
| `Ctrl+R` | **Search** your history: type part of an old command |

Using `Ctrl+R`: press it, type `curl`, and the last command containing
"curl" appears. Press `Ctrl+R` again for older matches, **Enter** to run it,
`→` or `Esc` to edit it first, `Ctrl+G` to give up.

> **📌 Remember:** learn **Tab** (no typos in long paths) and **Ctrl+R** (no
> retyping long `curl` commands) first.

---

## Copy, Paste and Clear

| Action | Linux terminal / VS Code terminal | macOS |
|---|---|---|
| Copy | `Ctrl+Shift+C` | `Cmd+C` |
| Paste | `Ctrl+Shift+V` | `Cmd+V` |

In a terminal **`Ctrl+C` does not copy** — it stops the program. Hence `Shift`.
To clear the screen: `Ctrl+L` or `clear` (macOS also `Cmd+K`).

> **⚠️ Warning:** read a command **before** you paste it. Text copied from a
> web page can contain hidden characters or extra lines. Modern bash and zsh
> wait for Enter after a paste, but once you press it, everything runs.

---

## History and !!

The shell remembers what you typed:

```text
$ history | tail -n 3
  501  cd ~/projects/my-app
  502  npm run dev
  503  git status
$ !502                     # run command number 502 again
$ apt install tree
E: Could not open lock file ... (13: Permission denied)
$ sudo !!                  # !! = "the last command": runs sudo apt install tree
```

`!!` and `!502` run **immediately**, with no confirmation. Part 2 shows how
to keep secrets **out** of your history.

---

## Tabs and Several Terminals

One terminal is rarely enough. A normal setup: tab 1 runs `npm run dev`,
tab 2 runs `tail -f logs/app.log`, tab 3 is for `git`, `curl` and the rest.

| Action | GNOME Terminal | VS Code terminal |
|---|---|---|
| New tab / terminal | `Ctrl+Shift+T` | `` Ctrl+Shift+` `` |
| Switch | `Ctrl+PageUp` / `Ctrl+PageDown` | Click in the terminal list |
| Close | `Ctrl+Shift+W`, or `exit` | Trash icon, or `exit` |

---

## BROKEN vs FIXED: Stopping the Dev Server

```text
❌ BROKEN
$ npm run dev
Server listening on http://localhost:3000
^Z
[1]+  Stopped                 npm run dev
$ npm run dev
Error: listen EADDRINUSE: address already in use :::3000
```

`Ctrl+Z` only **paused** the server. It still holds port 3000, so the new one
cannot start.

```text
✅ FIXED
$ fg                       # bring the paused server back to the front
npm run dev
^C                         # Ctrl+C really stops it
$ npm run dev
Server listening on http://localhost:3000
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Pressing `Ctrl+C` to copy | It stops the running command | `Ctrl+Shift+C` |
| `Ctrl+Z` to stop a server | It only pauses; the port stays in use | `Ctrl+C`; if already paused, `fg` then `Ctrl+C` |
| Trusting an AI's flag explanation | AIs invent flags | Check with `--help` or `man` |
| Stuck in `man` or `less` | They wait for a key | Press `q` |
| `sudo !!` without looking | Runs the last command as admin, at once | Press `↑`, read it, then add `sudo` |

---

## Questions to Test Yourself

1. Give two ways to find out what `-C` means for `tar` in the terminal.
2. You are inside `man curl`. How do you find `--fail`, jump to the next
   match, and leave?
3. What is the difference between `Ctrl+C`, `Ctrl+Z` and `Ctrl+D`?
4. How do you find and rerun a long `curl` command from last week?
5. Why does `ls -h` not show help?
6. What do `[OPTION]...` and `DIRECTORY...` mean in a SYNOPSIS line?

---

## Related

- Previous: [Pipes, Redirection and Exit Codes](03-pipes-redirection-and-exit-codes.md).
- [Aliases, Functions and History](../02-bash-and-zsh/05-aliases-functions-and-history.md)
  — `Ctrl+R`, `!$` and history settings.
- [Processes, Ports and Background Jobs](../06-everyday-dev-tools/02-processes-ports-and-background-jobs.md)
  — `jobs`, `bg`, `fg` and "port already in use".
- [Cheat Sheet](../06-everyday-dev-tools/07-cheat-sheet.md) — the whole track on one page.
- Next part: [Bash and Zsh](../02-bash-and-zsh/).
