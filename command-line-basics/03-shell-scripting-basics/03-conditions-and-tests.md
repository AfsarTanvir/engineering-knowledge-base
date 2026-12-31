# Conditions and Tests

The AI's setup script starts with `if [ -z "$API_TOKEN" ]; then` and later
has `[[ -d node_modules ]] || npm install`. To trust it, you must read these
lines: what is tested, and what happens if the test fails? Conditions are
how a script makes decisions: "only deploy if tests passed", "stop if the
`.env` is missing", "use the staging URL for staging".

> **📌 In one line:** `if` runs a command and checks its exit code — `[ ]`
> and `[[ ]]` are just commands that test strings, numbers and files — so
> always put spaces inside the brackets and quotes around the variables.

## Table of Contents

1. [How if Really Works](#how-if-really-works)
2. [if, elif, else](#if-elif-else)
3. [[ ] vs [[ ]]](#--vs--)
4. [String, Number and File Tests](#string-number-and-file-tests)
5. [Combining: &&, || and !](#combining---and-)
6. [Checking a Command Directly](#checking-a-command-directly)
7. [case: Many Choices](#case-many-choices)
8. [Checking Required Environment Variables](#checking-required-environment-variables)
9. [BROKEN vs FIXED: Test Syntax](#broken-vs-fixed-test-syntax)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## How if Really Works

`if` does not compare things itself. It **runs a command** and looks at its
exit code: `0` → the `then` part runs; anything else → the `else` part.

`[` is a command too (its other name is `test`). `[ -f .env ]` runs `[`
with the arguments `-f`, `.env` and `]`. It exits `0` if `.env` is a file:

```text
$ [ -f .env ]; echo $?
0
$ [ -f nothing.txt ]; echo $?
1
```

This is why **spaces matter**: `[` is a command name and each part is a
separate argument. `[-f .env]` means "run a command called `[-f`".

---

## if, elif, else

```bash
if [ -f .env ]; then
  echo ".env found"
elif [ -f .env.example ]; then
  echo "No .env yet — copy .env.example and fill it in"
else
  echo "No .env and no example file"
fi
```

`elif` ("else if") is tried only when the earlier tests failed; `else` runs
when every test failed (both optional); `fi` (`if` backwards) ends it. The
`;` before `then` is needed when `then` is on the same line.

---

## [ ] vs [[ ]]

| | `[ ]` (also called `test`) | `[[ ]]` |
|---|---|---|
| Works in | every shell, including `sh`/dash | bash and zsh only |
| Unquoted empty variable | error: `unary operator expected` | safe |
| `&&` and `||` inside | no — use two tests | yes |
| Pattern match `== staging*` | no | yes |

```text
$ NAME=""
$ [ $NAME = "x" ]
bash: [: =: unary operator expected
$ [[ $NAME == "x" ]]; echo $?
1
```

With `[ ]`, the empty `$NAME` disappears and `[` sees `= x ]` — broken. Use
`[[ ]]` in bash scripts. If you use `[ ]`, quote **every** variable:
`[ "$NAME" = "x" ]`. (You can always quote inside `[[ ]]` too — it never hurts.)

---

## String, Number and File Tests

| Test | True when… |
|---|---|
| `-z "$S"` | string is empty (**z**ero length) |
| `-n "$S"` | string is **n**ot empty |
| `"$A" == "$B"` / `"$A" != "$B"` | strings are equal / not equal (`=` also works) |
| `$N -eq 5`, `-ne`, `-lt`, `-le`, `-gt`, `-ge` | numbers: equal, not equal, less than, less or equal, greater, greater or equal |
| `-e PATH` | something **e**xists at that path |
| `-f PATH` | it is a regular **f**ile |
| `-d PATH` | it is a **d**irectory |
| `-r` / `-w` / `-x PATH` | it is readable / writable / executable |

> **⚠️ Warning:** `<` and `>` compare **text**, not numbers. In
> `[[ 10 < 9 ]]` the answer is "true", because the character `1` sorts
> before `9`. For numbers, use `-lt` and `-gt`.

```text
$ COUNT=5
$ if [[ $COUNT -gt 10 ]]; then echo big; elif [[ $COUNT -gt 3 ]]; then echo medium; fi
medium
$ [[ "staging-eu" == staging* ]] && echo "is a staging environment"
is a staging environment
```

---

## Combining: &&, || and !

`&&` means "and then, only if it succeeded"; `||` means "or else, only if it
failed"; `!` turns success into failure and back.

```bash
[[ -d node_modules ]] || npm install          # install only if missing
[[ -f .env && -n $API_TOKEN ]] && echo ready  # both must be true
if [[ ! -f .env ]]; then echo "no .env"; fi   # NOT a file
```

> **⚠️ Warning:** `A && B || C` is **not** if/else. If `A` succeeds but `B`
> fails, `C` runs too. For real either/or logic write a full `if`.

---

## Checking a Command Directly

Because `if` checks exit codes, you can test **any** command. You do not
need `[ ]` and you do not need `$?`:

```text
$ if grep -q '^API_TOKEN=' .env; then echo "token is set in .env"; fi
token is set in .env
$ if ! grep -q '^STRIPE_SECRET_KEY=' .env; then echo "STRIPE_SECRET_KEY missing"; fi
STRIPE_SECRET_KEY missing
```

`grep -q` ("quiet") prints nothing; it only sets the exit code. Also useful:

```bash
if command -v jq >/dev/null; then echo "jq is installed"; fi
if curl -sf "https://api.example.com/health" >/dev/null; then
  echo "API is up"
else
  echo "API is down (curl exit $?)"
fi
```

`command -v jq` succeeds if `jq` can be found. `curl -f` ("fail") makes curl
exit non-zero on HTTP 4xx/5xx; without it, curl "succeeds" on a 500.

---

## case: Many Choices

`case` compares one value against several patterns. Cleaner than a long
`elif` chain:

```bash
case "$1" in
  staging)
    URL="https://staging.api.example.com" ;;
  production|prod)
    URL="https://api.example.com" ;;
  *)
    echo "Usage: $0 {staging|production}" >&2
    exit 1 ;;
esac
echo "Deploying to $URL"
```

`|` means "or", so `./deploy.sh prod` works too. `*` matches anything, so it
is the default branch: `./deploy.sh dev` prints the usage. Each branch ends
with `;;`, and `esac` (`case` backwards) closes it.

---

## Checking Required Environment Variables

The most useful check in an integration script: stop early, with a clear
message, if a secret is missing — instead of sending an empty token to the
API and getting a confusing `401`.

```bash
if [[ -z $API_TOKEN ]]; then
  echo "API_TOKEN is not set. Load it: set -a; source .env; set +a" >&2
  exit 1
fi
```

A one-line form you will see in AI scripts:

```text
$ : "${STRIPE_SECRET_KEY:?STRIPE_SECRET_KEY is not set}"
bash: STRIPE_SECRET_KEY: STRIPE_SECRET_KEY is not set
```

`${VAR:?message}` stops the script with that message if `VAR` is empty or
unset. `:` is a command that does nothing; it only gives the expansion a
place to run.

---

## BROKEN vs FIXED: Test Syntax

```bash
❌ BROKEN
if[ $ENV = "production" ]then      # no space after if, no ; before then
if [ "$ENV"="production" ]; then   # no spaces around = : always true!
if [ "$COUNT" > 10 ]; then         # > is a redirect: creates a file "10"
```

```bash
✅ FIXED
if [[ $ENV == "production" ]]; then
if [[ $COUNT -gt 10 ]]; then
```

The second broken line is the dangerous one. `"$ENV"="production"` is one
non-empty string, and a test of one non-empty string is always true — so the
"production only" branch runs everywhere. The third creates a file named
`10` instead of comparing.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| `[-f .env]` | `[` needs spaces; it is a command | `[ -f .env ]` |
| `[ $VAR = x ]` with empty `VAR` | `unary operator expected` | `[[ $VAR == x ]]` or quote it |
| `[ "$A"="$B" ]` | one string → always true | spaces: `"$A" = "$B"` |
| `[[ $N > 10 ]]` for numbers | text comparison | `-gt`, `-lt` |
| `cmd; if [ $? -eq 0 ]` | longer, and easy to break | `if cmd; then` |
| `curl` without `-f` in a check | succeeds even on HTTP 500 | `curl -sf` |

---

## Questions to Test Yourself

1. What does `if` actually check? Why can you write `if grep -q ...`?
2. Why does `[ $NAME = "x" ]` fail when `NAME` is empty, and how do you fix it?
3. Which test checks "folder exists"? Which checks "string is empty"?
4. Why is `[[ 10 < 9 ]]` true?
5. Write a `case` that accepts `start`, `stop` and prints usage otherwise.
6. Write three lines that stop a script if `WEBHOOK_URL` is not set.

---

## Related

- Previous: [Your First Script](02-your-first-script.md)
- Next: [Loops and Functions](04-loops-and-functions.md)
- [Pipes, Redirection and Exit Codes](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md) — `&&`, `||`, `$?`
- [Variables and Environment — Part 2](../02-bash-and-zsh/03-variables-and-environment-part-2.md) — loading `.env`
- [Writing Safe Scripts](05-writing-safe-scripts.md) — how `set -e` treats tests
- [Debugging API Calls](../04-curl-and-apis/05-debugging-api-calls.md) — `curl --fail` in detail
