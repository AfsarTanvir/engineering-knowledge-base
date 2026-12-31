# Loops and Functions

The support team sends you 200 user IDs. For each one you must call the
third-party API and save the answer. The AI offers a script with
`while IFS= read -r id; do ... done < user-ids.txt` and a function called
`fetch_user`. Before you run it 200 times against a real service, you want
to know exactly what each line does. Loops repeat commands; functions give
a group of commands a name.

> **📌 In one line:** use `for` over a list or a glob (never over `$(ls)`),
> `while IFS= read -r line` to read a file line by line, and functions with
> `local` variables that `return` a status and `echo` their result.

## Table of Contents

1. [for Loops](#for-loops)
2. [while Loops](#while-loops)
3. [Reading a File Line by Line](#reading-a-file-line-by-line)
4. [break and continue](#break-and-continue)
5. [Functions and Their Arguments](#functions-and-their-arguments)
6. [local, return and exit](#local-return-and-exit)
7. [Example: Rename Many Files](#example-rename-many-files)
8. [Example: Call an API for a List of IDs](#example-call-an-api-for-a-list-of-ids)
9. [BROKEN vs FIXED: Looping Over Files](#broken-vs-fixed-looping-over-files)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## for Loops

`for NAME in LIST; do ... done` runs the body once for each word, with the
variable set to that word:

```text
$ for env in staging production; do echo "Checking $env"; done
Checking staging
Checking production
```

`for i in {1..3}` loops over `1 2 3` the same way (brace expansion).

The most common use is a **glob** over files. Each file name stays one
word, even with spaces — but quote `"$f"` when you use it:

```text
$ for f in logs/*.log; do echo "Found: $f"; done
Found: logs/app.log
Found: logs/error 2026.log
```

---

## while Loops

`while CMD; do ... done` repeats as long as `CMD` succeeds (exit code `0`):

```bash
count=0
while [[ $count -lt 3 ]]; do
  count=$((count + 1))      # $(( )) = whole-number maths
  echo "count=$count"       # prints count=1, count=2, count=3
done
```

Something inside must change the condition, or it runs forever (`Ctrl+C`).

---

## Reading a File Line by Line

The pattern to read one line at a time. Learn it exactly:

```bash
while IFS= read -r id; do
  echo "User: $id"
done < user-ids.txt
```

| Piece | Why it is there |
|---|---|
| `< user-ids.txt` | sends the file into the loop's input (after `done`, not after `read`) |
| `read -r id` | reads one line into `id`; `-r` keeps `\` as it is |
| `IFS=` | empty **IFS** (Input Field Separator) keeps spaces at the start and end of the line |

Without `IFS=` and `-r` the line `  spaced\path` becomes `spacedpath`. One
more trap: if the **last line has no newline** at the end, `read` fails on
it and the loop skips it. The safe version is:

```bash
while IFS= read -r line || [[ -n $line ]]; do ...; done < file.txt
```

> **⚠️ Warning:** `cat file | while read ...` runs the loop in a
> **subshell** (a child copy of the shell). Variables you change inside are
> lost after `done`. Use `done < file` instead.

---

## break and continue

`break` leaves the loop now; `continue` skips to the next round.

```bash
while IFS= read -r id; do
  [[ -z $id ]] && continue          # skip empty lines
  [[ $id == "STOP" ]] && break      # stop at a marker
  echo "User: $id"
done < user-ids.txt
```

---

## Functions and Their Arguments

A **function** is a named group of commands. Define it before you call it.
Inside, `$1`, `$2`, `$@` and `$#` are the **function's** arguments, not the
script's:

```bash
log() {
  echo "[$(date +%H:%M:%S)] $*"
}
greet() {
  local name="$1"
  local greeting="${2:-Hello}"      # default if no 2nd argument
  echo "$greeting, $name!"
}
log "Starting"                      # [20:48:26] Starting
greet "Rahim"                       # Hello, Rahim!
greet "Team" "Good morning"         # Good morning, Team!
```

You call a function like a command: name, space, arguments. No `()`.

---

## local, return and exit

| Keyword | Effect |
|---|---|
| `local x=...` | `x` exists only inside this function |
| `return N` | leave the **function** with status `N` (0–255) |
| `exit N` | stop the **whole script** with status `N` |

Without `local`, a function's variables are **global**: they overwrite
same-named variables in the rest of the script. `return` gives back a **status**, not data. To give back data, `echo` it and
capture it with `$( )`. The status works directly in `if`:

```bash
is_json_file() {
  local file="$1"
  [[ -f $file ]] || return 1
  jq empty "$file" 2>/dev/null   # jq empty: fails on invalid JSON;
}                                # its status becomes the return value
get_base_url() { echo "https://api.example.com/v1"; }

if is_json_file payload.json; then echo "valid"; fi
BASE_URL="$(get_base_url)"
```

---

## Example: Rename Many Files

The third-party export gives you `.CSV` files; your importer wants `.csv`.
**Preview first** by putting `echo` in front of the real command:

```text
$ for f in exports/*.CSV; do echo mv -n -- "$f" "${f%.CSV}.csv"; done
mv -n -- exports/report-feb.CSV exports/report-feb.csv
mv -n -- exports/report jan.CSV exports/report jan.csv
```

(`echo` does not show quotes; `"$f"` is still one argument.) It looks right,
so remove `echo` and run it again. New pieces:

- `${f%.CSV}` removes `.CSV` from the **end** of the value.
- `mv -n` ("no clobber") never overwrites an existing file.
- `--` means "end of options", so a file name starting with `-` is safe.

---

## Example: Call an API for a List of IDs

```bash
#!/usr/bin/env bash
# fetch-users.sh — fetch each user id listed in a file
# Usage: ./fetch-users.sh user-ids.txt
fetch_user() {
  local id="$1"
  curl -sf -H "Authorization: Bearer $API_TOKEN" \
    "https://api.example.com/v1/users/$id"
}

mkdir -p out
while IFS= read -r id; do
  [[ -z $id ]] && continue                   # skip empty lines
  if fetch_user "$id" > "out/$id.json"; then
    echo "OK    $id"
  else
    echo "FAIL  $id" >&2
  fi
  sleep 1                                    # avoid rate limits (HTTP 429)
done < "$1"
```

It prints `OK    u_101`, `FAIL  u_102`, … one line per id. A `\` at the end of a line continues the command on the next line. One
failure does not stop the loop, and failures go to stderr. Note a failed id
still leaves an empty `out/u_102.json`. Try it on 2–3 ids before 200.

---

## BROKEN vs FIXED: Looping Over Files

```text
❌ BROKEN — splits "error 2026.log" into two words
$ for f in $(ls logs); do echo "[$f]"; done
[app.log]
[error]
[2026.log]
```

```text
✅ FIXED — the glob keeps each name whole; skip when nothing matches
$ for f in logs/*.log; do [[ -e $f ]] || continue; echo "[$f]"; done
[logs/app.log]
[logs/error 2026.log]
```

Why `[[ -e $f ]] || continue`? In bash, a glob with no match stays as the
text `logs/*.log`, so the loop would run once with a file that does not exist.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `for f in $(ls)` | breaks names with spaces | `for f in *` |
| `while read line` | eats `\` and edge spaces | `while IFS= read -r line` |
| `cat file \| while read ...` | changes inside are lost (subshell) | `while ...; done < file` |
| No `local` in functions | overwrites script variables | `local name="$1"` |
| `return "some text"` | return only takes a number 0–255 | `echo` it, capture with `$( )` |
| Running a 200-call loop first time | rate limits, bad data at scale | test with 2–3 ids |

---

## Questions to Test Yourself

1. Why is `for f in *.json` better than `for f in $(ls *.json)`?
2. What do `IFS=` and `-r` do in `while IFS= read -r line`?
3. A loop does `cat ids.txt | while read id; do n=$((n+1)); done`. Why is
   `n` still `0` afterwards?
4. What is the difference between `return 1` and `exit 1` inside a function?
5. How do you get a string *out* of a function into a variable?
6. How do you preview a `mv` loop before running it for real?

---

## Related

- Previous: [Conditions and Tests](03-conditions-and-tests.md)
- Next: [Writing Safe Scripts](05-writing-safe-scripts.md)
- [Quoting and Expansion](01-quoting-and-expansion.md) — globs and word splitting
- [Aliases, Functions and History](../02-bash-and-zsh/05-aliases-functions-and-history.md) — functions in your shell
- [Authentication and API Keys](../04-curl-and-apis/03-authentication-and-api-keys.md)
- [Text Tools: grep, sed, awk](../06-everyday-dev-tools/04-text-tools-grep-sed-awk.md)
