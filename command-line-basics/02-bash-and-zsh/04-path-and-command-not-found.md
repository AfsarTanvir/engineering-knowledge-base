# PATH and "Command Not Found"

You run `npm install -g some-cli`, it says "added 1 package", and then:
`some-cli: command not found`. Or the AI says run `tsc`, and the terminal
says it doesn't exist — although TypeScript is right there in `node_modules`.
The program is on your disk. The shell just doesn't know where to look.

The answer is almost always one variable: `PATH`.

> **📌 In one line:** `PATH` is a colon-separated list of folders the shell
> searches, left to right, for a command name; fix "command not found" by
> finding where the program really is, and adding that folder with
> `export PATH="folder:$PATH"` — never by replacing `PATH`.

## Table of Contents

1. [What PATH Is](#what-path-is)
2. [How the Shell Finds a Command](#how-the-shell-finds-a-command)
3. [`which`, `type -a` and `command -v`](#which-type--a-and-command--v)
4. [Adding a Folder to PATH Correctly](#adding-a-folder-to-path-correctly)
5. [BROKEN vs FIXED: Replacing PATH](#broken-vs-fixed-replacing-path)
6. [Node Tools: npm Globals, `npx` and nvm](#node-tools-npm-globals-npx-and-nvm)
7. [The "Command Not Found" Debugging Ladder](#the-command-not-found-debugging-ladder)
8. [Common Mistakes](#common-mistakes)
9. [Questions to Test Yourself](#questions-to-test-yourself)
10. [Related](#related)

---

## What PATH Is

`PATH` is an environment variable ([file 03](03-variables-and-environment-part-1.md))
holding a list of folders separated by `:`. Split it to read it:

```text
$ echo $PATH | tr ':' '\n'
/home/you/.local/bin
/home/you/.nvm/versions/node/v24.15.0/bin
/usr/local/sbin
/usr/local/bin
/usr/sbin
/usr/bin
/sbin
/bin
/snap/bin
```

`tr ':' '\n'` (translate) replaces every `:` with a new line. Each line is a
folder of programs. The same folder twice is common and harmless.

---

## How the Shell Finds a Command

When you type `node server.js`, the shell checks, in this order:

1. Is `node` an **alias**? (a shortcut you defined — [file 05](05-aliases-functions-and-history.md))
2. Is it a **function**?
3. Is it a **builtin**, a command inside the shell itself, like `cd` or `export`?
4. Otherwise, look in each `PATH` folder **from left to right** for a file
   named `node` that is executable. The **first match wins.**

If the name contains a `/`, like `./deploy.sh` or `/usr/bin/node`, PATH is
not used at all: the shell runs exactly that file. This is why you type
`./script.sh` for a script in the current folder — `.` is not in PATH.

Bash also **remembers** where it found each command (a cache). If you move
or reinstall a program, it may keep trying the old place. Clear the cache
with `hash -r` (zsh: `rehash`).

---

## `which`, `type -a` and `command -v`

| Command | What it tells you |
|---|---|
| `which node` | The first file named `node` found in PATH |
| `type node` | What the **shell** will really run: alias, function, builtin or file |
| `type -a node` | **All** matches, in order — shows when two versions compete |
| `command -v node` | Path or name only; prints nothing and exits 1 if not found (good in scripts) |

```text
$ type -a node
node is /home/you/.nvm/versions/node/v24.15.0/bin/node
node is /usr/bin/node                         ← a second, older node from apt

$ type cd
cd is a shell builtin

$ which cd                                    ← prints nothing: cd is not a file
$ type nvm
nvm is a function
```

In bash, `which` is a separate program that only searches PATH, so it
misses aliases, functions and builtins (zsh's built-in `which` does show
them). Prefer `type -a`. Two matches for `node` explain "`node --version`
shows the wrong version": the first folder in PATH wins.

---

## Adding a Folder to PATH Correctly

Put the new folder **in front of** the existing value, and keep the old value:

```text
$ export PATH="$HOME/.local/bin:$PATH"
```

- `$HOME/.local/bin` — the new folder. Use `$HOME`, not `~`, inside quotes:
  `~` is not expanded inside double quotes.
- `:$PATH` — then everything that was there before.
- In front = searched first. To make it a fallback, put it at the end:
  `export PATH="$PATH:$HOME/.local/bin"`.

Typed in a terminal, this lasts until you close it. To keep it, add the line
to `~/.bashrc` (zsh: `~/.zshrc`) and `source` it ([file 02](02-config-files-and-dotfiles.md)).

> **💡 Tip:** `~/.local/bin` is the standard place for programs you install
> just for yourself (`pipx` and many installers use it). Ubuntu's `~/.profile`
> adds it to PATH, but **only if the folder existed when you logged in**. If
> you created it today, log out and in, or add the export line yourself.

---

## BROKEN vs FIXED: Replacing PATH

```text
❌ BROKEN
$ export PATH=~/.npm-global/bin
$ ls
bash: ls: command not found
```

The old list is gone: the shell searches one folder, so `ls`, `git` and
`node` all "disappear". Only this terminal is affected. Close it, or repair:

```text
$ export PATH=/usr/local/bin:/usr/bin:/bin
```

```text
✅ FIXED
$ export PATH="$HOME/.npm-global/bin:$PATH"
$ ls
README.md  node_modules  package.json  src
```

If the broken line is in `~/.bashrc`, every new tab breaks. Fix it with the
editor's full path (`/usr/bin/nano ~/.bashrc`), then open a new tab.

---

## Node Tools: npm Globals, `npx` and nvm

**Project tools** (`tsc`, `eslint`, `jest`) live in
`node_modules/.bin/` of the project. That folder is **not** in PATH, which is
why typing `tsc` fails. Use one of:

```text
$ npx tsc --version                 # npx runs the project's local copy
$ npm run build                     # npm adds node_modules/.bin to PATH for scripts
```

If the tool is **not** installed locally, `npx` offers to download a package
with that name. Read that prompt: a wrong or look-alike name is a risk.

**Global tools** (`npm install -g`) go into npm's global folder:

```text
$ npm prefix -g
/home/you/.nvm/versions/node/v24.15.0
```

Programs land in the `bin` folder under that prefix. That folder must be in
PATH. If Node came from `apt`, the prefix is `/usr` and global installs fail
with `EACCES` (permission denied) unless you use `sudo` — don't. Install
Node with **nvm** instead, or set a personal prefix with
`npm config set prefix ~/.npm-global` and add `~/.npm-global/bin` to PATH.

**nvm** (Node Version Manager) is not a program on PATH. It is a shell
**function**, loaded by lines its installer added to `~/.bashrc`. So in bash
`which nvm` prints nothing, and `nvm` is "not found" in zsh until you copy
those lines into `~/.zshrc`. When you `nvm use 22`, nvm changes PATH so a
different `node` comes first.

---

## The "Command Not Found" Debugging Ladder

1. **Spelling and name.** The package name is not always the command name:
   package `typescript` gives command `tsc`. Check the package docs.
2. **Is it installed?** For npm globals: `npm ls -g --depth=0`. On Ubuntu,
   the shell may print a hint like `Command 'jq' not found, but can be
   installed with: sudo apt install jq`.
3. **Is it a project tool?** Use `npx <name>` or an `npm run` script.
4. **Where is the file?** Look in the likely folder: `ls ~/.local/bin`,
   `ls "$(npm prefix -g)/bin"`.
5. **Is that folder in PATH?** `echo $PATH | tr ':' '\n'`. If not, add it.
6. **Did you reload?** New terminal, or `source ~/.bashrc`. Then `hash -r`.
7. **Is it executable?** `Permission denied` (exit code 126) is a different
   error from not found (exit code 127). Fix with `chmod +x file`.
8. **Only fails with `sudo`?** `sudo` uses its own short, safe PATH
   (`secure_path`), so tools in your home folder are not found. Run them
   without sudo, or with their full path.

> **📌 Remember:** when an AI says "add this to your PATH", check the line
> contains `$PATH`, that the folder exists (`ls` it), and which file it goes
> in for **your** shell.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `export PATH=/some/folder` | Replaces the whole list; nothing else is found | `export PATH="/some/folder:$PATH"` |
| `"~/.local/bin:$PATH"` in double quotes | `~` is not expanded inside quotes | Use `$HOME/.local/bin` |
| Using `which` to debug | It misses aliases, functions and builtins | `type -a name` |
| `sudo npm install -g` | Root-owned files, later permission errors | nvm, or a personal npm prefix |
| Typing `tsc` for a project dependency | `node_modules/.bin` is not in PATH | `npx tsc` or `npm run` |
| Reinstalling again and again | The folder is probably just not in PATH | Follow the ladder |

---

## Questions to Test Yourself

1. What does `echo $PATH | tr ':' '\n'` show, and why use `tr`?
2. `node --version` prints an old version after you installed a new one with
   nvm. Which command shows why?
3. In bash, why does `which nvm` print nothing, even though `nvm` works?
4. You ran `export PATH=~/bin` and now `ls` is not found. What happened, and
   how do you recover?
5. `tsc` is in `node_modules/.bin`. Give two ways to run it.
6. `mytool` works, but `sudo mytool` says "command not found". Why?

---

## Related

- Previous: [Variables and Environment — Part 2](03-variables-and-environment-part-2.md).
- Next: [Aliases, Functions and History](05-aliases-functions-and-history.md).
- [Config Files and Dotfiles](02-config-files-and-dotfiles.md) — where to
  save PATH changes.
- [Terminal, Shell and Commands](../01-terminal-basics/01-terminal-shell-and-commands.md)
  — `which` and `type` first introduced.
- [Package Managers](../06-everyday-dev-tools/01-package-managers.md) — npm,
  npx, apt and nvm in more depth.
- [Your First Script](../03-shell-scripting-basics/02-your-first-script.md)
  — `./script.sh` and `chmod +x`.
