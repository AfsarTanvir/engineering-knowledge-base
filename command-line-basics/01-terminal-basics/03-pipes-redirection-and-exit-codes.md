# Pipes, Redirection and Exit Codes

The AI gives you this:
`npm test 2>&1 | tee test.log | grep -i fail > /dev/null || echo "no failures"`.
It looks like noise, but it is four small commands joined by symbols —
`2>&1`, `|`, `>` and `||` — and each symbol has one simple meaning.
These symbols are also where dangerous mistakes hide: one `>` instead of
`>>` can wipe a file.

> **📌 In one line:** every command reads stdin and writes stdout and stderr;
> `>` and `>>` send output to a file, `|` sends it to the next command, the
> exit code (`$?`) says if it worked, and `&&` / `||` / `;` decide what runs
> next.

## Table of Contents

1. [Three Streams: stdin, stdout, stderr](#three-streams-stdin-stdout-stderr)
2. [Redirection to Files](#redirection-to-files)
3. [/dev/null: The Black Hole](#devnull-the-black-hole)
4. [Pipes](#pipes)
5. [tee and xargs](#tee-and-xargs)
6. [Exit Codes](#exit-codes)
7. [Chaining Commands](#chaining-commands)
8. [BROKEN vs FIXED: cd Then Delete](#broken-vs-fixed-cd-then-delete)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Three Streams: stdin, stdout, stderr

Every command has three **streams** (channels for data), each with a number:

| Number | Name | Default | Used for |
|---|---|---|---|
| 0 | **stdin** (standard input) | Your keyboard | Data coming **in** |
| 1 | **stdout** (standard output) | Your screen | Normal results |
| 2 | **stderr** (standard error) | Your screen | Errors and warnings |

stdout and stderr both show on screen, so they look the same — until you
send output somewhere else:

```text
$ ls src nope > out.txt
ls: cannot access 'nope': No such file or directory   ← stderr: still on screen
$ cat out.txt
src:                                                  ← stdout: went to the file
index.js
```

---

## Redirection to Files

**Redirection** sends a stream to a file instead of the screen.

| Symbol | Meaning | Example |
|---|---|---|
| `>` | stdout to file, **overwrite** | `ls > files.txt` |
| `>>` | stdout to file, **append** (add to the end) | `echo "PORT=3000" >> .env` |
| `2>` | stderr to file | `npm run build 2> errors.txt` |
| `2>&1` | stderr to **wherever stdout goes now** | `npm test > test.log 2>&1` |
| `&>` | stdout **and** stderr to file (bash and zsh) | `npm test &> test.log` |
| `<` | Read stdin **from** a file | `wc -l < logs/app.log` |

Read `2>&1` as "send stream 2 to the same place as stream 1".

> **⚠️ Warning:** `>` empties the file **before** the command even starts.
> `echo "API_TOKEN=abc" > .env` replaces your whole `.env` with one line. To
> add a line, use `>>`. If an AI command has `>` on a file you care about, stop.

**Order matters** with `2>&1`. The shell reads redirections left to right:

```text
$ npm test > test.log 2>&1     # ✅ stdout → file, then stderr → same file
$ npm test 2>&1 > test.log     # ❌ stderr → screen (where stdout was), then stdout → file
```

---

## /dev/null: The Black Hole

`/dev/null` is a special file that throws away everything written to it.

```text
$ find / -name "*.pem" 2>/dev/null     # hide "Permission denied" noise
$ npm ci > /dev/null                   # hide normal output, still see errors
```

Hide stderr only for noise you understand — while debugging, it is the answer.

---

## Pipes

A **pipe** `|` connects the stdout of one command to the stdin of the next.

```text
$ ls | wc -l                                   # how many files here?
7
$ grep ERROR logs/app.log | tail -n 5          # last 5 errors
$ history | grep curl                          # which curl commands did I run?
$ curl -s https://api.github.com/repos/nodejs/node | grep stargazers_count
  "stargazers_count": 112000,
```

(`curl -s` fetches a URL **s**ilently, with no progress bar — see Part 4.)

Read a pipeline **left to right**, one step at a time. To debug it, run the
first command alone, then add one `| step` at a time.

> **📌 Remember:** a pipe only carries **stdout**. Errors (stderr) still go
> to the screen. Use `2>&1 |` when you want to pipe errors too:
> `npm run build 2>&1 | grep -i error`.

---

## tee and xargs

`tee` writes its input to a file **and** to the screen — like a T-shaped pipe
fitting. Use it when you want to watch output and also keep it:

```text
$ npm test 2>&1 | tee test.log          # see it live, keep a copy
$ npm test 2>&1 | tee -a test.log       # -a: append instead of overwrite
```

`xargs` turns lines of input into **arguments** for a command. Some commands
(`rm`, `wc` with file names) want arguments, not stdin:

```text
$ find . -name "*.log" | xargs wc -l
  1842 ./logs/app.log
    12 ./logs/error.log
  1854 total
```

> **⚠️ Warning:** `... | xargs rm` deletes whatever the left side printed —
> run that side alone first. Names with spaces break plain `xargs`; the safe
> form is `find ... -print0 | xargs -0 rm` (names separated by a null byte).

---

## Exit Codes

Every command ends with an **exit code** (exit status), a number from 0 to
255: **0 = success**, anything else = failure (the number often says which
kind). The shell keeps the last exit code in the variable `$?`:

```text
$ ls nope
ls: cannot access 'nope': No such file or directory
$ echo $?
2

$ grep -q "API_TOKEN" .env      # -q: quiet, print nothing, only set the exit code
$ echo $?
0                               # 0 = found; 1 = not found; 2 = error (e.g. no file)
```

`$?` changes after **every** command — even after `echo`. Check it right
away. Exit codes are what `&&` and `||` use, and what CI uses to mark a job
red or green.

---

## Chaining Commands

| Symbol | Runs the next command… | Example |
|---|---|---|
| `&&` | Only if the previous one **succeeded** (exit 0) | `npm test && git push` |
| `\|\|` | Only if the previous one **failed** (non-zero) | `npm ci \|\| echo "install failed"` |
| `;` | **Always**, success or not | `date; npm test` |

```text
$ cd ~/projects/my-app && npm install && npm run dev
$ mkdir -p logs && touch logs/app.log
$ grep -q "API_TOKEN" .env || echo "API_TOKEN is missing from .env"
```

A chain of `&&` stops at the first failure — right for steps that depend on each other.

---

## BROKEN vs FIXED: cd Then Delete

The AI writes: "clean the build folder: `cd dist; rm -rf *`".

```text
❌ BROKEN
$ cd dist; rm -rf *
bash: cd: dist: No such file or directory
```

`dist` did not exist, so `cd` failed — but `;` runs the next command
**anyway**. `rm -rf *` ran in the folder you were already in. If that was
your project root, `src/`, `package.json` and everything else not hidden are
gone.

```text
✅ FIXED
$ cd dist && rm -rf *
bash: cd: dist: No such file or directory          ← rm never ran
```

Even better: no `cd` at all — `rm -rf dist/*`, or just `rm -rf dist`, after
`ls dist` to see what is inside. Whenever a command **after** `cd` changes or
deletes files, the joiner must be `&&`, never `;`.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `>` when you meant `>>` | `>` empties the file first | `>>` to append; double-check targets |
| `cmd 2>&1 > file` | Errors still go to the screen | `cmd > file 2>&1` or `cmd &> file` |
| `cd somewhere; rm ...` | If `cd` fails, `rm` runs in the wrong folder | `cd somewhere && rm ...` |
| `2>/dev/null` while debugging | You hide the error message you need | Keep stderr visible |
| Checking `$?` after an `echo` | `$?` now holds `echo`'s code | Check `$?` right after the command |
| `... \| xargs rm` unread | Deletes whatever was listed | Run the left side alone first |

---

## Questions to Test Yourself

1. What is the difference between `> log.txt` and `>> log.txt`?
2. Why does `npm test > test.log` still print some text on screen?
3. Explain `npm test > test.log 2>&1` word by word. What changes if you swap
   the two redirections?
4. `grep -q "STRIPE_SECRET_KEY" .env` prints nothing. How do you know whether
   it found the key?
5. Rewrite `npm ci; npm test; git push` so that it stops at the first failure.
6. Read the command at the top of this file (`npm test 2>&1 | tee ...`) and
   say what each part does. When does it print "no failures"?

---

## Related

- Previous: [Files and Folders — Part 2](02-files-and-folders-part-2.md).
- Next: [Getting Help and Shortcuts](04-getting-help-and-shortcuts.md).
- [Text Tools: grep, sed, awk](../06-everyday-dev-tools/04-text-tools-grep-sed-awk.md)
  — longer pipelines on logs and CSVs.
- [Writing Safe Scripts](../03-shell-scripting-basics/05-writing-safe-scripts.md)
  — `set -euo pipefail` and exit codes in scripts.
- [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md)
  — `>` overwrite and `curl | bash`.
- Deeper: [The Shell and Filesystem — Part 3](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-3.md).
