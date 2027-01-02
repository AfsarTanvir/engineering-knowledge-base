# Aliases, Functions and History

You type `cd ~/projects/my-app && npm run dev` twenty times a day. An hour
ago you typed `export API_TOKEN=tok_live_...`, and it is still in your
history file. And `gp` on a teammate's laptop pushed to GitHub — their shell
had an alias you didn't know about.

Aliases and functions save typing. History saves retyping — and remembers
more than you might want. Use all three on purpose, and check what a short
name really does before you trust it.

> **📌 In one line:** `alias name='command'` makes a shortcut, a function
> handles arguments, both go in `~/.bashrc` (or `~/.zshrc`); `type name`
> shows what a name really runs; use `Ctrl+R`, `!!` and `!$` to reuse
> history, and remember history is a plain text file on disk.

## Table of Contents

1. [Aliases](#aliases)
2. [Where to Save Them](#where-to-save-them)
3. [Small Functions](#small-functions)
4. [BROKEN vs FIXED: An Alias That Needs an Argument](#broken-vs-fixed-an-alias-that-needs-an-argument)
5. [History: Finding and Reusing Commands](#history-finding-and-reusing-commands)
6. [History Settings and Removing a Secret](#history-settings-and-removing-a-secret)
7. [A Few Useful Aliases](#a-few-useful-aliases)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Aliases

An **alias** is a short name the shell replaces with a longer command.

```text
$ alias gs='git status'
$ gs
On branch main
nothing to commit, working tree clean
```

No spaces around `=`; command in **single quotes**. `alias` alone lists all
of them. `type` shows what a name really is:

```text
$ type ll
ll is aliased to `ls -alF'
```

Ubuntu's `~/.bashrc` already defines `ll`, `la`, `l` and colour aliases.
**Remove** one with `unalias gs`. **Skip** one once with `\ls` or `command ls`.

> **⚠️ Warning:** aliases work only in **interactive** shells. Scripts and
> cron jobs don't see them, and many AI agent tools don't either — the usual
> reason an AI's `gs` gets "command not found".

---

## Where to Save Them

A typed alias is gone when you close the terminal. To keep it, add it to a
config file ([file 02](02-config-files-and-dotfiles.md)):

| Shell | File |
|---|---|
| bash on Ubuntu | `~/.bash_aliases` (Ubuntu's `~/.bashrc` loads it if it exists) or `~/.bashrc` |
| zsh | `~/.zshrc` |

```text
$ echo "alias gs='git status'" >> ~/.bash_aliases
$ source ~/.bashrc
```

The outer double quotes keep the inner single quotes. `>>` appends (`>`
would overwrite the file).

---

## Small Functions

An alias cannot put an argument in the **middle** of a command. A
**function** can: it is a named block of commands; `$1` is the first argument.

```bash
# in ~/.bashrc
mkcd() {
  mkdir -p "$1" && cd "$1"
}
```

Now `mkcd ~/projects/demo/src` creates the folder and moves into it.
`mkdir -p` creates missing parents too; `&&` runs `cd` only if `mkdir`
succeeded; `"$1"` in quotes keeps names with spaces in one piece.

A second one lists the **names** in `.env` without values — safe to share:

```bash
envnames() { grep -v '^#' "${1:-.env}" | cut -d= -f1; }
```

`grep -v '^#'` drops comment lines (`-v` = invert). `cut -d= -f1` splits at
`=` (`-d`, delimiter) and keeps field 1. `${1:-.env}` = "first argument, or
`.env`". `type envnames` prints a function's code. More in
[Loops and Functions](../03-shell-scripting-basics/04-loops-and-functions.md).

---

## BROKEN vs FIXED: An Alias That Needs an Argument

```text
❌ BROKEN
$ alias mkcd='mkdir -p $1 && cd $1'
$ mkcd demo
mkdir: missing operand
```

Aliases have no `$1`: it was empty, and `demo` was stuck on the end, after `cd`.

```text
✅ FIXED
$ mkcd() { mkdir -p "$1" && cd "$1"; }
$ mkcd demo
$ pwd
/home/you/demo
```

On one line, a function needs spaces inside `{ }` and a `;` before `}`.

---

## History: Finding and Reusing Commands

You saw `↑` and `Ctrl+R` in [Part 1](../01-terminal-basics/04-getting-help-and-shortcuts.md). The full set:

| Type this | It means |
|---|---|
| `history` | Show the list with numbers (zsh: last 16 only; `history 1` for all) |
| `history \| grep curl` | Find old commands containing `curl` |
| `!!` | The whole previous command |
| `sudo !!` | Run the previous command again, with `sudo` in front |
| `!$` | The **last argument** of the previous command |
| `!42` | Run command number 42 from `history` |
| `Ctrl+R`, then type | Search backwards; `Ctrl+R` again for older matches, `Enter` to run, `Esc` to edit |

```text
$ mkdir -p ~/projects/my-app/scripts
$ cd !$
cd ~/projects/my-app/scripts
```

Bash prints the expanded command and runs it **immediately** — risky with
`!42`. To make bash show it first and wait for `Enter`:

```text
$ shopt -s histverify      # add to ~/.bashrc; zsh: setopt HIST_VERIFY
```

---

## History Settings and Removing a Secret

History lives in memory, then is written to `~/.bash_history` when the shell
exits. Ubuntu's `~/.bashrc` sets:

| Setting | Meaning |
|---|---|
| `HISTSIZE=1000` | Commands kept in memory for this shell |
| `HISTFILESIZE=2000` | Lines kept in the `~/.bash_history` file |
| `HISTCONTROL=ignoreboth` | Skip duplicates and commands starting with a space |
| `shopt -s histappend` | Append to the file instead of overwriting it |

Raise the sizes in `~/.bashrc` if you like. zsh uses `HISTSIZE`, `SAVEHIST`
and `HISTFILE`.

**You typed a secret.** Remove it like this:

```text
$ history | tail -3
  505  export API_TOKEN=tok_live_REALVALUE
  506  echo done
  507  history | tail -3
$ history -d 505           # delete entry 505 from this shell's list
```

Older sessions may have saved it already, so also open `~/.bash_history` in
an editor and delete the line.

> **⚠️ Warning:** `history -c` only clears the list in **this** shell's
> memory. It does not clean `~/.bash_history`, and other open terminals keep
> their own lists and can write the secret back when they close. And none of
> this un-leaks a key that a screen share or a log already saw — if it was a
> live key, **rotate** it. Next time, start the command with a space
> ([Variables, part 2](03-variables-and-environment-part-2.md)).

---

## A Few Useful Aliases

```bash
# ~/.bash_aliases  (zsh: ~/.zshrc)
alias ..='cd ..'
alias gs='git status'
alias dev='cd ~/projects/my-app && npm run dev'
alias ports='ss -tlnp'          # what is listening on which port (06-everyday-dev-tools)
```

Keep dangerous commands long. `alias rm='rm -i'` (ask before each delete)
feels safe but trains you to trust `rm` — on a server without it, nothing asks.

> **💡 Tip:** Oh My Zsh users: run `alias | less` once to see its many short
> git aliases ([file 01](01-bash-vs-zsh.md)).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Using `$1` in an alias | Aliases are text replacement, with no arguments | Write a function |
| Expecting aliases in scripts or AI tool calls | They load only in interactive shells | Use the full command in scripts and prompts |
| `alias gs = 'git status'` | Spaces around `=` break it | `alias gs='git status'` |
| Running `!42` without checking | It runs immediately; you may not remember 42 | `shopt -s histverify`, or `history` first |
| Thinking `history -c` erased a secret | The file and other terminals still have it | `history -d N`, edit the file, rotate the key |
| Trusting an unknown short command | It may be an alias for something else | `type name` first |

---

## Questions to Test Yourself

1. What is the difference between `alias ll='ls -alF'` typed in a terminal
   and the same line in `~/.bash_aliases`?
2. Why can't `alias mkcd='mkdir -p $1 && cd $1'` work? Write the function.
3. A teammate's laptop has `gp`. How do you find out what it does?
4. What do `!!` and `!$` stand for? Give one use of each.
5. You typed `export STRIPE_SECRET_KEY=sk_live_...`. List every cleanup step.
6. An AI agent runs your alias `dev` and gets "command not found". Likely why?

---

## Related

- Previous: [PATH and "Command Not Found"](04-path-and-command-not-found.md).
- Next part: [Shell Scripting Basics](../03-shell-scripting-basics/).
- [Getting Help and Shortcuts](../01-terminal-basics/04-getting-help-and-shortcuts.md)
  — `Ctrl+R`, `↑` and other keys.
- [Loops and Functions](../03-shell-scripting-basics/04-loops-and-functions.md)
  — functions in scripts.
- [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md)
  — checking what a command really does.
