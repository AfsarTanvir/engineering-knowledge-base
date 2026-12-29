# Files and Folders — Part 1

The AI agent says: "Create `src/integrations/stripe/`, copy `.env.example` to
`.env`, then delete the old `tmp` folder." In the terminal that is three short
commands — if you know **where you are**, and that `rm` has no Trash.
This part covers moving and changing files; Part 2 covers reading and finding.

> **📌 In one line:** know where you are (`pwd`), move with `cd`, look with
> `ls -la`, create with `mkdir -p` and `touch`, copy with `cp -r`, move or
> rename with `mv` — and treat every `rm` as permanent.

## Table of Contents

1. [The Filesystem Tree](#the-filesystem-tree)
2. [Home, Dot and Dot-Dot](#home-dot-and-dot-dot)
3. [Absolute vs Relative Paths](#absolute-vs-relative-paths)
4. [pwd and cd: Where Am I, Go There](#pwd-and-cd-where-am-i-go-there)
5. [ls: Look Around](#ls-look-around)
6. [Creating: mkdir and touch](#creating-mkdir-and-touch)
7. [Copying and Moving: cp and mv](#copying-and-moving-cp-and-mv)
8. [Deleting: rm and rmdir](#deleting-rm-and-rmdir)
9. [BROKEN vs FIXED: Deleting in the Wrong Folder](#broken-vs-fixed-deleting-in-the-wrong-folder)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## The Filesystem Tree

On Linux and macOS, all files live in **one tree**. The top is called
**root**, written `/` (no drive letters like `C:\`). Folder = **directory**.

```text
/                         ← root: the top of everything
├── usr/bin/              ← installed programs (ls, git, curl…)
└── home/
    └── dev/              ← YOUR home folder
        └── projects/
            └── my-app/
                ├── .env
                ├── package.json
                └── src/
```

A **path** names a place in the tree, with `/` between names:
`/home/you/projects/my-app/src`.

---

## Home, Dot and Dot-Dot

| Name | Means | Example |
|---|---|---|
| `~` | Your **home** folder (`/home/you`) | `cd ~/projects` |
| `.` | The folder you are **in now** | `cp ../.env.example .` |
| `..` | The **parent** folder (one level up) | `cd ..` |
| `-` (with `cd`) | The **previous** folder you were in | `cd -` |

---

## Absolute vs Relative Paths

- An **absolute path** starts with `/` (or `~`). It works from anywhere:
  `/home/you/projects/my-app/src`.
- A **relative path** does not start with `/`. It is read **from the folder
  you are in now**: `src/index.ts`, `../other-app`.

```text
$ ls src     # from inside my-app: relative → /home/you/projects/my-app/src
$ ls ..      # from inside my-app: relative → /home/you/projects
$ ls /tmp    # absolute → the same result from any folder
```

> **📌 Remember:** an AI command with a relative path assumes you are in a
> certain folder — usually the project root. Check with `pwd` first.

---

## pwd and cd: Where Am I, Go There

`pwd` (**p**rint **w**orking **d**irectory) shows the folder you are in.
`cd` (**c**hange **d**irectory) moves you.

```text
$ cd ~/projects/my-app
$ pwd
/home/you/projects/my-app
$ cd src            # go into src
$ cd ..             # back up to my-app
$ cd                # no argument = go home
$ cd -              # jump back to the previous folder
/home/you/projects/my-app
```

> **💡 Tip:** type `cd ~/pro` and press **Tab** — the shell completes the
> name. If Tab does nothing, the path probably does not exist.

---

## ls: Look Around

`ls` (**l**i**s**t) shows what is in a folder (the current one by default).

```text
$ ls
package.json  src

$ ls -la
total 20
drwxrwxr-x 3 dev dev 4096 Nov 27 20:43 .
drwxrwxr-x 4 dev dev 4096 Nov 27 20:40 ..
-rw-rw-r-- 1 dev dev   28 Nov 27 20:43 .env
-rw-rw-r-- 1 dev dev   18 Nov 27 20:43 package.json
drwxrwxr-x 2 dev dev 4096 Nov 27 20:43 src
```

| Flag | Long form | What it does |
|---|---|---|
| `-l` | — | **Long** list: one file per line with details |
| `-a` | `--all` | Show **hidden** files (names starting with `.`) |
| `-h` | `--human-readable` | With `-l`: sizes as `4.0K`, `12M` instead of bytes |

How to read one `-l` line, left to right: the first letter is the type (`d` =
directory, `-` = file), then **permissions** (`rw-` etc., covered in
[Users, Permissions and SSH](../../linux-and-deployment/01-linux-essentials/03-users-permissions-and-ssh-part-1.md)),
link count, **owner**, group, **size**, **last change time**, **name**.

**Hidden files** have names starting with a dot: `.env`, `.gitignore`, `.git/`.
They are not secret — `ls` just skips them unless you add `-a`.

---

## Creating: mkdir and touch

```text
$ mkdir logs                              # make one folder
$ mkdir src/integrations/stripe
mkdir: cannot create directory 'src/integrations/stripe': No such file or directory
$ mkdir -p src/integrations/stripe        # -p: create parents too, no error if exists
$ touch src/integrations/stripe/client.ts # create an empty file
```

- `mkdir` (**m**a**k**e **dir**ectory) fails if the parent is missing; `-p`
  (`--parents`) creates every missing folder on the way.
- `touch` creates an empty file. On an existing file it only updates the time.

---

## Copying and Moving: cp and mv

```text
$ cp .env.example .env                    # copy a file
$ cp src backup-src
cp: -r not specified; omitting directory 'src'
$ cp -r src backup-src                    # -r: copy a folder and everything in it
$ mv old-name.ts new-name.ts              # rename
$ mv notes.txt docs/                      # move into a folder
```

`cp SOURCE DEST` **c**o**p**ies; folders need `-r` (`--recursive`).
`mv SOURCE DEST` **m**o**v**es *or* renames — one command does both.

> **⚠️ Warning:** `cp` and `mv` **silently overwrite** an existing file.
> `cp .env.example .env` replaces your real `.env` — your keys are gone. Add
> `-i` (`--interactive`) to be asked first, or check with `ls -a` before.

---

## Deleting: rm and rmdir

```text
$ rm debug.log                  # delete a file
$ rm tmp
rm: cannot remove 'tmp': Is a directory
$ rmdir tmp                     # delete a folder, ONLY if it is empty
rmdir: failed to remove 'tmp': Directory not empty
$ rm -r tmp                     # -r: delete the folder and everything in it
$ rm -ri tmp                    # or add -i: ask before each file (y or n)
```

| Command | What it deletes |
|---|---|
| `rmdir DIR` | An **empty** folder — the safe choice |
| `rm -r DIR` | A folder and everything inside (`--recursive`) |
| `rm -f` | `--force`: never ask, no error if missing — you will see it as `rm -rf` |

> **⚠️ Warning:** `rm` does **not** use the Trash. Git can restore tracked
> files; `.env` and untracked work are gone forever. Read every `rm -rf` an AI
> suggests **twice**: what path, relative to which folder?

---

## BROKEN vs FIXED: Deleting in the Wrong Folder

The AI says "clean the build output with `rm -rf dist`".

```text
❌ BROKEN
$ cd ~/projects
$ rm -rf dist
```

You were in `~/projects`, not in `my-app`. Either a different `dist` is now
gone, or nothing happened and `-f` hid the "No such file" error.

```text
✅ FIXED
$ cd ~/projects/my-app
$ pwd
/home/you/projects/my-app
$ ls dist                       # look before you delete
index.js  index.js.map
$ rm -r dist                    # no -f: you will see an error if it is wrong
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Running a relative-path command without `pwd` | The path points somewhere else in another folder | `pwd` first, or use an absolute path |
| `cp .env.example .env` when `.env` exists | Silently overwrites your real secrets | `cp -i`, or `ls -a` first |
| `rm -rf` copied without reading | No Trash, no undo; `-f` hides mistakes | `ls` the path first, drop `-f` |
| "My `.env` disappeared" after `ls` | Plain `ls` hides dotfiles | `ls -a` |
| `cp folder dest` without `-r` | `cp` skips folders by default | `cp -r folder dest` |

---

## Questions to Test Yourself

1. You are in `/home/you/projects/my-app/src`. Write the absolute path that
   `../package.json` points to.
2. `rmdir logs` vs `rm -r logs`: what is the difference, and which is safer?
3. Why does `ls` not show `.env`, and which flag shows it?
4. `mv config.ts settings.ts` — move or rename? What if `settings.ts` exists?
5. The AI suggests `rm -rf ./build`. Which two things do you check first?

---

## Related

- Previous: [Terminal, Shell and Commands](01-terminal-shell-and-commands.md).
- Next: [Files and Folders — Part 2](02-files-and-folders-part-2.md) — view, find, measure.
- [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md)
  — `rm -rf` and other dangerous patterns.
- [Undoing Mistakes and .gitignore](../05-git-essentials/04-undoing-mistakes-and-gitignore.md)
  — what git can bring back.
- Deeper: [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md).
