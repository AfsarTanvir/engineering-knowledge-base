# Part 1 — Terminal Basics

You build integrations with Stripe, GitHub and other third-party services,
and an AI agent writes much of the code. Sooner or later every guide and
every agent says the same thing: "run this in your terminal". If you cannot
read what you are about to run, you have two bad options — run it blindly,
or not at all.

This part starts from zero. It names the pieces (terminal, shell, command,
flag, argument), teaches you to move around and change files safely, shows
how small commands join together with pipes and `&&`, and ends with the
help pages and shortcuts that let you answer your own questions. **Keep a
terminal open while you read** and type every example in `~/projects/my-app`
(or any practice folder).

> **📌 The whole part in one line:** every command is
> `command [options] [arguments]`; know where you are before you touch files,
> remember that `rm` and `>` cannot be undone, read pipes and `&&` left to
> right, and check any flag you do not know with `--help` or `man`.

## Files

1. [Terminal, Shell and Commands](01-terminal-shell-and-commands.md) —
   terminal vs shell, bash/zsh/sh, which shell you are in, the prompt, the
   anatomy of a command, short and long flags, `which` and `type`.
2. [Files and Folders — Part 1](02-files-and-folders-part-1.md) — the
   filesystem tree, `~` `.` `..`, absolute vs relative paths, `pwd`, `cd`,
   `ls -la`, hidden files, `mkdir -p`, `touch`, `cp -r`, `mv`, `rm`, `rmdir`.
3. [Files and Folders — Part 2](02-files-and-folders-part-2.md) — `cat`,
   `less`, `head`, `tail -f`, `wc`, `find`, `grep -rn`, `du -sh`, `df -h`,
   `file`, wildcards and `tree`.
4. [Pipes, Redirection and Exit Codes](03-pipes-redirection-and-exit-codes.md)
   — stdin/stdout/stderr, `>` `>>` `2>&1` `&>`, `/dev/null`, `|`, `tee`,
   `xargs`, exit codes and `$?`, `&&` `||` `;`.
5. [Getting Help and Shortcuts](04-getting-help-and-shortcuts.md) —
   `--help`, `man`, `tldr`, `apropos`, keyboard shortcuts, copy/paste,
   history and `!!`, working with several tabs.

## Read in this order

Read 1 → 5 in order; each file uses the words from the one before. File 1
is short on commands but gives you the vocabulary for everything else. The
two "Files and Folders" parts can be read on different days. If you only
have ten minutes, read the **BROKEN vs FIXED** sections of Files and
Folders — Part 1 and of Pipes — they show the two mistakes that delete real
work.

## What you should be able to do after this part

- Say what a terminal and a shell are, and check which shell you are in.
- Split any command into command, subcommand, flags, values and arguments.
- Move around with `cd`, check with `pwd`, and list hidden files with `ls -la`.
- Create, copy, move and delete files and folders — and know which of these
  cannot be undone.
- Read a log with `tail -f`, find files with `find` and text with `grep -rn`.
- Explain `>`, `>>`, `2>&1`, `|`, `&&`, `||` and `;` in a command an AI wrote.
- Use an exit code (`$?`) to tell if a command worked.
- Look up any flag with `--help` or `man`, and use Tab, Ctrl+C and Ctrl+R
  without thinking.

## Where this connects

- **The track overview:** [Command Line Basics](../README.md).
- **Deeper, server-focused version of this part:**
  [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md)
  and [Part 3](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-3.md).
- **File permissions (`rwx` in `ls -l`):**
  [Users, Permissions and SSH — Part 1](../../linux-and-deployment/01-linux-essentials/03-users-permissions-and-ssh-part-1.md).
- **Why reading commands matters with AI agents:**
  [Reviewing AI Code](../../agentic-coding/05-reviewing-ai-code/) and
  [Git as Your Safety Net](../../agentic-coding/02-setup-and-first-session/04-git-as-your-safety-net.md).
- **Later in this track:** dangerous command patterns in
  [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md).

## Next

Part 2 — [Bash and Zsh](../02-bash-and-zsh/) looks inside the shell itself:
the real differences between bash and zsh, config files like `~/.bashrc`,
environment variables and `.env`, `PATH` and "command not found", and
aliases.
