# Quoting and Expansion

The AI gives you this command to test a third-party API:

```bash
curl -H 'Authorization: Bearer $API_TOKEN' https://api.example.com/v1/me
```

You get `401 Unauthorized`, but your token is correct. The problem is the
**single quotes**: inside them `$API_TOKEN` is not replaced, so curl sends the
literal text `$API_TOKEN`. Before any command runs, the shell rewrites the
line — variables, `$( )`, `*`, `{a,b}`, word splitting. Quotes decide which
of these happen. Learn this step and most "works in my terminal, breaks in
the script" problems disappear.

> **📌 In one line:** single quotes keep everything literal, double quotes
> allow `$VAR` and `$( )` but keep spaces safe — put double quotes around
> every `"$variable"` unless you have a reason not to.

## Table of Contents

1. [What Expansion Means](#what-expansion-means)
2. [Single Quotes, Double Quotes, Backslash](#single-quotes-double-quotes-backslash)
3. [Variables: $VAR and ${VAR}](#variables-var-and-var)
4. [Command Substitution: $( )](#command-substitution--)
5. [Globs, Braces and Tilde](#globs-braces-and-tilde)
6. [Word Splitting: Why Quotes Matter](#word-splitting-why-quotes-matter)
7. [BROKEN vs FIXED: JSON in a curl Command](#broken-vs-fixed-json-in-a-curl-command)
8. [Bash vs Zsh Notes](#bash-vs-zsh-notes)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## What Expansion Means

**Expansion** means the shell replaces special text with something else
*before* the command starts. The command never sees `$HOME` or `*.js`.

| You type | The command receives | Name |
|---|---|---|
| `$HOME` | `/home/you` | variable expansion |
| `$(date +%F)` | `2026-11-27` | command substitution |
| `*.js` | `a.js b.js` | glob (filename) expansion |
| `{1..3}` | `1 2 3` | brace expansion |
| `~` | `/home/you` | tilde expansion |

To *see* the result, put `echo` in front: it prints the expanded line and
runs nothing. `echo rm *.log` prints `rm app.log error.log`.

---

## Single Quotes, Double Quotes, Backslash

| Quoting | `$VAR`, `$( )` expanded? | `*`, `{ }` expanded? | Spaces kept? |
|---|---|---|---|
| none | yes | yes | no — split into words |
| `"double"` | **yes** | no | **yes** |
| `'single'` | no | no | yes |

```text
$ NAME="Rahim"
$ echo 'Hello $NAME' "Hello $NAME"
Hello $NAME Hello Rahim
```

The **backslash** `\` *escapes* the next character: it turns off its special
meaning. Inside double quotes you need it for `$`, `"`, `` ` `` and `\`.
Inside single quotes **nothing** is special, not even `\`, so to put a `'`
inside, close the quotes, add `\'`, and open again:

```text
$ echo "Price: \$5, she said \"hi\""
Price: $5, she said "hi"
$ echo 'It'\''s fine'
It's fine
```

> **📌 Remember:** single quotes for text that must stay exactly as written
> (regex, jq filters, JSON without variables). Double quotes when you need a
> variable inside.

---

## Variables: $VAR and ${VAR}

`$VAR` and `${VAR}` mean the same. The braces show where the name **ends** —
you need them when a letter, digit or `_` follows:

```text
$ FILE="report"
$ echo "$FILE_2026.txt"
.txt
$ echo "${FILE}_2026.txt"
report_2026.txt
```

The first one looked for a variable called `FILE_2026`. It does not exist,
and an unset variable silently becomes empty text. ([File 05](05-writing-safe-scripts.md)
shows how `set -u` makes this an error.) You will also see `${PORT:-3000}`:
the value of `PORT`, or `3000` if it is empty or unset.

---

## Command Substitution: $( )

`$(command)` runs the command and puts its **output** in its place:

```text
$ echo "Today is $(date +%F), $(ls | wc -l) files here"
Today is 2026-11-27, 4 files here
```

Old scripts use backticks, `` `date` ``, for the same thing. Prefer `$( )`.

---

## Globs, Braces and Tilde

A **glob** is a file-name pattern: `*` (any text), `?` (one character),
`[abc]` (one of these). The shell replaces it with matching names. In a
folder with `a.js b.js c.ts`:

```text
$ echo *.js "*.js" *.py
a.js b.js *.js *.py
```

`"*.js"` is quoted, so it stays as text. And `*.py` matched nothing, so
**bash passes the pattern unchanged** — `rm *.py` would look for a file
literally named `*.py`.

**Brace expansion** builds text from a list or range. It ignores files:

```text
$ echo file-{1..3}.txt
file-1.txt file-2.txt file-3.txt
$ mkdir -p src/{controllers,services}     # creates both folders
```

**Tilde** `~` becomes your home folder only when unquoted at the start of a
word. Inside quotes, use `$HOME`:

```text
$ echo ~/projects "~/projects" "$HOME/projects"
/home/you/projects ~/projects /home/you/projects
```

---

## Word Splitting: Why Quotes Matter

After expanding an **unquoted** variable, bash splits the result on spaces,
tabs and newlines. Each piece becomes a separate argument:

```text
$ F="my report.txt"
$ touch $F            # 2 arguments: creates "my" and "report.txt"
$ touch "$F"          # 1 argument: creates "my report.txt"
```

To see exactly which arguments a command gets, `printf '[%s]\n'` prints
each one on its own line, in brackets:

```text
$ API_TOKEN=sk_test_123
$ printf '[%s]\n' Bearer $API_TOKEN
[Bearer]
[sk_test_123]
$ printf '[%s]\n' "Bearer $API_TOKEN"
[Bearer sk_test_123]
```

> **⚠️ Warning:** file names from users, uploads and third-party services
> often contain spaces. An unquoted `rm $FILE` can delete the wrong files.

---

## BROKEN vs FIXED: JSON in a curl Command

JSON uses double quotes, so people wrap it in single quotes — and then the
variable inside is not expanded. Preview with `printf` before sending:

```text
❌ BROKEN — the API receives the text "$EMAIL"
$ EMAIL=dev@example.com
$ printf '[%s]\n' -d '{"email": "$EMAIL"}'
[-d]
[{"email": "$EMAIL"}]
```

```text
✅ FIXED (1) — double quotes, escape the inner quotes
$ printf '[%s]\n' -d "{\"email\": \"$EMAIL\"}"
[-d]
[{"email": "dev@example.com"}]

✅ FIXED (2) — close the single quotes around the variable
$ printf '[%s]\n' -d '{"email": "'"$EMAIL"'"}'
[-d]
[{"email": "dev@example.com"}]

✅ SAFEST — let jq build the JSON (handles " inside the value)
$ jq -n --arg email "$EMAIL" '{email: $email}'
{
  "email": "dev@example.com"
}
```

> **💡 Tip:** in any AI curl command with a token, check the `Authorization`
> header is in **double** quotes — the top cause of a "mysterious" 401.

---

## Bash vs Zsh Notes

| Situation | bash (Ubuntu default) | zsh (macOS default) |
|---|---|---|
| Glob matches nothing (`echo *.py`) | passes `*.py` unchanged | error: `zsh: no matches found: *.py` |
| Unquoted `$F` with spaces | split into words | **not** split (one argument) |

So a command can work in your zsh terminal and break in a bash script.
Quote anyway — `"$F"` is correct in both. The zsh no-match error often hits
URLs: `curl https://x.com/a?id=1` fails because `?` is a glob. Quote URLs.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `'Bearer $API_TOKEN'` | single quotes stop expansion | `"Bearer $API_TOKEN"` |
| `rm $FILE` | a name with spaces becomes several arguments | `rm "$FILE"` |
| `"$FILE_backup"` | shell reads the name `FILE_backup` | `"${FILE}_backup"` |
| `cd "~/projects"` | `~` is not expanded inside quotes | `cd ~/projects` or `"$HOME/projects"` |
| Unquoted URL with `?` or `&` | glob in zsh; `&` starts a background job | `curl "https://...?a=1&b=2"` |

---

## Questions to Test Yourself

1. What do `echo '$HOME'` and `echo "$HOME"` print, and why?
2. Why does `echo "$FILE_old"` print nothing even though `FILE` is set?
3. What does `touch $NAME` do if `NAME="a b c"`? How do you fix it?
4. What does bash pass to `rm` for `rm *.tmp` when no `.tmp` file exists?
5. Write a `-d` argument that sends `{"id": "<value of $ID>"}` correctly.
6. How can you see which arguments a command will receive, without running it?

---

## Related

- Next: [Your First Script](02-your-first-script.md)
- [Writing Safe Scripts](05-writing-safe-scripts.md) — `set -u` for unset variables
- [Variables and Environment — Part 1](../02-bash-and-zsh/03-variables-and-environment-part-1.md)
- [Bash vs Zsh](../02-bash-and-zsh/01-bash-vs-zsh.md)
- [Sending Data and Headers](../04-curl-and-apis/02-sending-data-and-headers.md)
  and [Reading JSON with jq](../04-curl-and-apis/04-reading-json-with-jq.md)
- Deeper: [The Shell and Filesystem — Part 1](../../linux-and-deployment/01-linux-essentials/01-the-shell-and-filesystem-part-1.md)
