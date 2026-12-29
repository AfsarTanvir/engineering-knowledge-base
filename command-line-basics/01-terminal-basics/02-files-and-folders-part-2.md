# Files and Folders — Part 2

The Stripe webhook test fails and the AI says: "check the last lines of
`logs/app.log`, then find where `STRIPE_SECRET_KEY` is read." You can open
files one by one in VS Code — or answer both in ten seconds with `tail` and
`grep`. Part 1 moved and changed files; this part **reads, finds and
measures** them, plus wildcards that make one command work on many files.

> **📌 In one line:** read with `cat`, `less`, `head` and `tail -f`, count with
> `wc`, find files with `find` and text with `grep -rn`, measure with `du -sh`
> and `df -h` — and quote wildcards when a command should see them itself.

## Table of Contents

1. [Viewing and Counting: cat, less, head, tail, wc](#viewing-and-counting-cat-less-head-tail-wc)
2. [Finding Files: find](#finding-files-find)
3. [Finding Text: grep](#finding-text-grep)
4. [Sizes and Types: du, df, file](#sizes-and-types-du-df-file)
5. [Wildcards (Globs)](#wildcards-globs)
6. [Seeing the Shape: tree](#seeing-the-shape-tree)
7. [BROKEN vs FIXED: Unquoted Pattern in find](#broken-vs-fixed-unquoted-pattern-in-find)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## Viewing and Counting: cat, less, head, tail, wc

| Command | Use it for |
|---|---|
| `cat FILE` | Print a **short** file all at once (con**cat**enate) |
| `less FILE` | Read a **long** file page by page |
| `head -n 20 FILE` | The **first** 20 lines (default 10) |
| `tail -n 20 FILE` | The **last** 20 lines (default 10) |
| `tail -f FILE` | **Follow**: keep printing new lines as they are added |
| `wc -l FILE` | **Count** lines (**w**ord **c**ount; `-w` words, `-c` bytes) |

```text
$ tail -n 3 logs/app.log
2026-11-27T10:15:02Z INFO  POST /webhooks/stripe 200
2026-11-27T10:15:09Z ERROR Stripe signature verification failed
2026-11-27T10:15:09Z INFO  POST /webhooks/stripe 400

$ wc -l logs/app.log
1842 logs/app.log
```

Inside `less`, the keys are:

| Key | Action |
|---|---|
| `Space` / `b` | Next page / back one page |
| `/word` then Enter | Search forward for "word"; `n` = next match |
| `g` / `G` | Go to start / end of file |
| `q` | **Quit** |

`tail -f logs/app.log` watches a running server's log live. It never ends by
itself: press **Ctrl+C** to stop watching (the server keeps running).

> **⚠️ Warning:** `cat .env` puts your secrets on screen, in screen shares and
> screenshots. To check a key exists: `grep -c STRIPE_SECRET_KEY .env` (count only).

---

## Finding Files: find

`find` walks a folder tree and lists files that match your tests.

```text
$ find . -name "*.log"                    # by name, starting from here (.)
./logs/app.log
./logs/error.log

$ find src -type f -name "*.test.js"      # -type f: files only
$ find . -name "*.js" -not -path "./node_modules/*"
```

| Part | Meaning |
|---|---|
| `.` or `src` | **Where** to start searching |
| `-name "*.log"` | Name matches the pattern (`-iname` ignores case) |
| `-type f` / `-type d` | Only files / only directories |
| `-not -path "..."` | Skip a path, e.g. `node_modules` |

> **⚠️ Warning:** `-delete` or `-exec rm {} \;` at the end of a `find` deletes
> every match. Run the `find` **without** them first and read the list.

---

## Finding Text: grep

`grep` searches **inside** files and prints the lines that match.

```text
$ grep -rn "STRIPE_SECRET_KEY" src
src/config.js:4:  stripeKey: process.env.STRIPE_SECRET_KEY,
src/stripe.js:2:const stripe = new Stripe(process.env.STRIPE_SECRET_KEY);
```

Each result is `file:line-number:the line`. Add `-i` to ignore case:
`grep -rni "todo" src`.

| Flag | Long form | What it does |
|---|---|---|
| `-r` | `--recursive` | Search every file in the folder and below |
| `-n` | `--line-number` | Show line numbers |
| `-i` | `--ignore-case` | `todo` also matches `TODO` and `Todo` |
| — | `--exclude-dir=node_modules` | Skip a folder (much faster in a Node project) |

`find` = "which **files** are called X?"; `grep` = "which **lines** contain
X?"; `which` (file 01) = "where is the **program** X?".

---

## Sizes and Types: du, df, file

```text
$ du -sh *                                # size of everything here
287M    node_modules
4.0K    package.json
48K     src

$ df -h                                   # free space on each disk
Filesystem      Size  Used Avail Use% Mounted on
/dev/nvme0n1p2  468G  391G   54G  88% /

$ file export.csv logo.png                # what kind of file, really?
export.csv: CSV ASCII text
logo.png:   PNG image data, 512 x 512, 8-bit/color RGBA, non-interlaced
```

| Command | Flags | Answers |
|---|---|---|
| `du` (**d**isk **u**sage) | `-s` summary only, `-h` human sizes | "How big is this folder?" |
| `df` (**d**isk **f**ree) | `-h` human sizes | "How full is my disk?" |
| `file NAME` | — | "What kind of file is this, really?" |

`file` reads the content, not the name — handy for a download with no extension.

---

## Wildcards (Globs)

**Wildcards** (**globs**) are patterns the **shell** turns into matching file
names **before** the command runs.

| Pattern | Matches | Example |
|---|---|---|
| `*` | Any characters (also none) | `*.json` → `package.json tsconfig.json` |
| `?` | Exactly one character | `log?.txt` → `log1.txt logA.txt` |
| `[abc]` | One character from the set | `file[12].txt` → `file1.txt file2.txt` |

```text
$ echo *.json                             # preview what a glob expands to
package.json tsconfig.json
```

> **💡 Tip:** before `rm *.log`, run `echo *.log` to see exactly what `rm` gets.

Two details: `*` does **not** match hidden files (`.env` is safe from
`rm *`), and when nothing matches, bash passes the pattern unchanged while
zsh stops with `zsh: no matches found: *.zzz`.

---

## Seeing the Shape: tree

`tree` draws a folder as a tree (not installed by default on Ubuntu):

```text
$ sudo apt install tree                   # macOS: brew install tree
$ tree -L 2 -I node_modules               # -L 2: two levels; -I: ignore a pattern
.
├── package.json
└── src
    ├── config.js
    └── index.js
```

Add `-a` for hidden files. Great for showing an AI your project layout.

---

## BROKEN vs FIXED: Unquoted Pattern in find

You want every `.ts` file. The project root happens to have `a.ts` and `b.ts`.

```text
❌ BROKEN
$ find . -name *.ts
find: paths must precede expression: `b.ts'
```

The shell expanded `*.ts` **first**, so `find` received `-name a.ts b.ts`.
With only one `.ts` file here it is worse: no error, but `find` searches for
that one exact name and silently misses all the others.

```text
✅ FIXED
$ find . -name "*.ts"                     # quotes: find gets the pattern itself
./a.ts
./b.ts
./src/client.ts
```

Rule: quote the pattern when the **command** should do the matching (`find
-name`, `grep`), leave it unquoted when the **shell** should (`ls *.ts`).

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `cat` on a huge log | Floods the terminal | `less`, `head` or `tail -n 50` |
| `cat .env` to "check" a key | Shows secrets on screen and in recordings | `grep -c KEY_NAME .env` |
| `find . -name *.ts` | The shell expands the glob too early | `find . -name "*.ts"` |
| `grep -r` in a Node project root | Searches all of `node_modules`; very slow | `--exclude-dir=node_modules`, or search `src` |
| Expecting `tail -f` to finish | It follows forever | Press Ctrl+C |

---

## Questions to Test Yourself

1. Which command shows the last 50 lines of `logs/app.log`, then new ones?
2. Inside `less`: how do you search for "ERROR", go to the next match, quit?
3. What is the difference between `find . -name "config*"` and
   `grep -rn "config" .`?
4. `du -sh *` does not list `.git`. Why?
5. Why does `find . -name *.js` sometimes work and sometimes fail?
6. How do you check that `.env` contains `API_TOKEN` without printing it?

---

## Related

- Previous: [Files and Folders — Part 1](02-files-and-folders-part-1.md) — paths, `cd`, `cp`, `rm`.
- Next: [Pipes, Redirection and Exit Codes](03-pipes-redirection-and-exit-codes.md)
  — connecting these commands together.
- [Text Tools: grep, sed, awk](../06-everyday-dev-tools/04-text-tools-grep-sed-awk.md)
  — more `grep` flags and text processing.
- [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md)
  — globs and quotes in depth.
- Deeper: [Logs, Disks and Debugging — Part 1](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-1.md).
