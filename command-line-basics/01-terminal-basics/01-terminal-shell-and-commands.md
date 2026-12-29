# Terminal, Shell and Commands

The Stripe docs say "run this in your terminal". The AI agent says "open a
shell and type `npm run dev`". Are those the same thing? And when the AI
gives you `ls -la ~/projects/my-app`, which part is the command, which part
is an option, and which part is the thing it works on?

This file gives you the words, and the shape that every command shares.

> **📌 In one line:** the terminal is the window, the shell is the program
> inside it that reads your commands, and every command has the same shape —
> `command -options arguments` — that you can read left to right.

## Table of Contents

1. [Terminal, Shell, Console — What Is What](#terminal-shell-console--what-is-what)
2. [bash, zsh and sh — Which One Am I In?](#bash-zsh-and-sh--which-one-am-i-in)
3. [The Prompt](#the-prompt)
4. [Anatomy of a Command](#anatomy-of-a-command)
5. [Short and Long Flags](#short-and-long-flags)
6. [Where Commands Live: which and type](#where-commands-live-which-and-type)
7. [BROKEN vs FIXED: Copying a Command from Docs](#broken-vs-fixed-copying-a-command-from-docs)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Terminal, Shell, Console — What Is What

| Word | What it is | Example on Ubuntu |
|---|---|---|
| **Terminal** (terminal emulator) | The **window** that shows text and sends your keys | GNOME Terminal (`Ctrl+Alt+T`), VS Code's terminal panel |
| **Shell** | The **program** running inside the window. It reads what you type, runs it, prints the result | `bash` (Ubuntu default), `zsh` (macOS default) |
| **Console** | An older word. Today people use it to mean "terminal" | — |
| **Command line / CLI** | The way of working: you type text commands instead of clicking | — |

> **💡 Tip:** in VS Code, press `` Ctrl+` `` (the key above Tab) to open the
> built-in terminal. It starts in your project folder, which saves a `cd`.

---

## bash, zsh and sh — Which One Am I In?

A shell is just a program, and there are several:

- **bash** ("Bourne Again SHell") — the default on Ubuntu and most Linux.
  Most docs and AI answers assume it.
- **zsh** ("Z shell") — the default on macOS since 2019 (Catalina). For
  everyday commands it behaves almost the same as bash.
- **sh** — the old, minimal standard shell (on Ubuntu, `/bin/sh` is `dash`).

For this whole part, bash and zsh behave almost the same (Part 2 covers the
real differences). To see which shell you have:

```text
$ echo $SHELL
/bin/bash

$ echo $0
bash
```

- `$SHELL` is your **default** (login) shell — the one a new terminal starts.
- `$0` is the shell **running right now**. If you typed `zsh` to try it,
  `$0` says `zsh` while `$SHELL` still says `/bin/bash`.

On a Mac you usually see `/bin/zsh` and `-zsh` (the `-` means "login shell").

---

## The Prompt

The **prompt** is the text the shell prints when it waits for you. The
Ubuntu default looks like `you@laptop:~/projects/my-app$`:

| Part | Meaning |
|---|---|
| `you` | Your user name |
| `laptop` | The computer's name (hostname) |
| `~/projects/my-app` | The folder you are in now (`~` means your home folder) |
| `$` | "Ready, normal user". A `#` means you are **root** (the admin user) — be careful |

On macOS with zsh the default ends in `%` instead: `you@MacBook my-app %`.

> **📌 Remember:** in docs and in this track, a line that starts with `$ `
> shows a command. **Do not type the `$`** — it stands for your prompt. Lines
> without `$` are the output.

---

## Anatomy of a Command

Every command follows the same pattern — `command [options] [arguments]`:

```text
$ ls -l -a ~/projects/my-app
  ──  ─────  ─────────────────
  │     │           └── argument: WHAT to work on (a folder)
  │     └── options (flags): HOW to do it (-l long list, -a show all)
  └── command: WHAT program to run
```

- **Command** — the first word. It is the name of a program (`ls`, `git`,
  `curl`, `npm`) or something built into the shell (`cd`, `echo`).
- **Options**, also called **flags** — change how the command behaves. They
  start with `-` or `--`.
- **Arguments** — the things the command works on: file names, URLs, text.

The shell splits the line on **spaces**. That is why a file name with a space
needs quotes:

```text
$ ls My Documents        # ls gets TWO arguments: "My" and "Documents"
ls: cannot access 'My': No such file or directory
ls: cannot access 'Documents': No such file or directory

$ ls "My Documents"      # ONE argument
notes.txt
```

Everything after `#` is a **comment** — the shell ignores it. Some commands have **subcommands** — a second word that picks an action:

```text
$ git status             # command: git, subcommand: status
$ npm run dev            # command: npm, subcommand: run, argument: dev
```

---

## Short and Long Flags

| Short | Long | Meaning (for `ls`) |
|---|---|---|
| `-a` | `--all` | Show hidden files too |
| `-h` | `--human-readable` | Sizes like `4.0K` instead of `4096` |
| `-r` | `--reverse` | Reverse the sort order |

- **Short** = one dash + one letter: `-a`. Short flags can be **combined**:
  `ls -l -a` is the same as `ls -la`.
- **Long** = two dashes + a word: `--all`. Easier to read; cannot be combined.
- Some flags take a **value**: `head -n 5 file.txt`, `git commit -m "msg"`,
  `curl --max-time 10 URL`. The value follows the flag.
- The same letter can mean different things in different programs: `-r` is
  "reverse" in `ls` but "recursive" in `cp`/`rm`/`grep`.

> **💡 Tip:** when you read an AI-written command, prefer to ask for (or
> rewrite it with) long flags. `rm --recursive --interactive` explains itself;
> `rm -ri` does not.

---

## Where Commands Live: which and type

Most commands are **programs** — files somewhere on disk. A few are
**builtins** — part of the shell itself. Two commands tell you which:

```text
$ which node
/home/you/.nvm/versions/node/v22.11.0/bin/node

$ type ls
ls is aliased to `ls --color=auto'

$ type cd
cd is a shell builtin
```

| Command | What it tells you |
|---|---|
| `which NAME` | The file path of a program. Prints nothing if not found |
| `type NAME` | What the shell will **really** run: alias, builtin, function or file |

An **alias** is a short name for a longer command (Ubuntu's default
`~/.bashrc` also gives you `ll` = `ls -alF`). Aliases are covered in Part 2.

When `node --version` shows the wrong version, or a command the AI gave you
says `command not found`, `which` and `type` are your first checks.

---

## BROKEN vs FIXED: Copying a Command from Docs

A third-party README shows:

```text
$ npm install @acme/sdk
added 12 packages in 2s
```

```text
❌ BROKEN — you copied the whole block
$ $ npm install @acme/sdk
$: command not found
$ added 12 packages in 2s
added: command not found
```

The pasted `$` became the command name, and the shell tried to run the output
line too. Nothing was installed.

```text
✅ FIXED — copy only the command, without "$ "
$ npm install @acme/sdk
added 12 packages in 2s
```

Before you press Enter on any command, read it left to right: **which
program? which flags? which arguments?** If you cannot name each part, look
it up first (file 04 shows how).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Typing the `$` from docs | `$` is the prompt, not part of the command | Copy only what comes after `$ ` |
| Pasting output lines as commands | The shell tries to run them | Copy the command line only |
| File names with spaces, no quotes | The shell splits them into several arguments | Use `"My Documents"` |
| Assuming a flag means the same everywhere | `-r` is "reverse" in `ls`, "recursive" in `rm` | Check `--help` for each command |
| Working as root (`#` prompt) by accident | Root can break the whole system | Use your normal user; `sudo` only when needed |

---

## Questions to Test Yourself

1. What is the difference between a terminal and a shell? Give one example
   of each on Ubuntu.
2. `echo $SHELL` prints `/bin/bash` but `echo $0` prints `zsh`. What happened?
3. In `git commit -m "Add login" --verbose`, name the command, the
   subcommand, every flag, and the value of `-m`.
4. Why does `ls -la` work like `ls -l -a`, but `ls --all--reverse` fails?
5. Your prompt ends in `#` instead of `$`. What does that mean, and why
   should you be careful?
6. `which cd` prints nothing. Why, and which command would tell you more?

---

## Related

- Next: [Files and Folders — Part 1](02-files-and-folders-part-1.md) —
  moving around and changing files.
- [Getting Help and Shortcuts](04-getting-help-and-shortcuts.md) — `--help`,
  `man` and keyboard tricks.
- [bash vs zsh](../02-bash-and-zsh/01-bash-vs-zsh.md) — the real differences.
- [PATH and "command not found"](../02-bash-and-zsh/04-path-and-command-not-found.md)
  — where `which` gets its answer.
- Deeper: [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md).
