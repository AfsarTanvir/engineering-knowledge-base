# Writing Safe Scripts

The AI writes a cleanup script. Line 3 is `cd "$BUILD_DIR"` and line 4 is
`rm -rf ./*`. If `BUILD_DIR` is wrong, `cd` fails — and by default bash
**keeps going**, so `rm -rf ./*` runs in whatever folder you were in. This
file collects the habits that make scripts fail early and loudly, clean up
after themselves, and can be checked before they run.

> **📌 In one line:** start with `set -euo pipefail`, know its gotchas,
> quote every variable, clean up with `trap ... EXIT`, check with
> `bash -n` and `shellcheck`, and give risky scripts a `--dry-run`.

## Table of Contents

1. [set -e: Stop on Errors](#set--e-stop-on-errors)
2. [set -u: Stop on Unset Variables](#set--u-stop-on-unset-variables)
3. [set -o pipefail: Failures Inside Pipes](#set--o-pipefail-failures-inside-pipes)
4. [Cleanup with trap and mktemp](#cleanup-with-trap-and-mktemp)
5. [Checking Before Running: bash -n and shellcheck](#checking-before-running-bash--n-and-shellcheck)
6. [The Dry-Run Pattern](#the-dry-run-pattern)
7. [A Complete Script: API Health Check + Webhook](#a-complete-script-api-health-check--webhook)
8. [BROKEN vs FIXED: The cd + rm Script](#broken-vs-fixed-the-cd--rm-script)
9. [Checklist: Reviewing an AI-Written Script](#checklist-reviewing-an-ai-written-script)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## set -e: Stop on Errors

`set -e` ("exit on error") stops the script when a command fails (non-zero
exit code). Put `set -euo pipefail` right after the shebang. But `-e` has
**exceptions**: a failure does *not* stop the script in the test of an
`if`/`while`/`until`, in any part of `A && B` or `A || B` except the last
command, or after `!`. That is on purpose: `if grep -q ...` must be allowed to "fail". The gotchas
you will actually hit (all tested in bash 5):

| Code | What happens under `set -e` |
|---|---|
| `COUNT=$(grep -c TODO app.ts)` | no match → grep exits 1 → **script stops silently** |
| `((n++))` when `n` is 0 | `(( 0 ))` counts as "false" → **script stops** |
| `local x=$(curl ...)` | `local` succeeds, so a curl failure is **ignored** |
| `[[ -n $X ]] && echo hi` as a function's last line | function returns 1 → **script stops** at the call |
| `if my_func; then` | `-e` is **off inside** `my_func` for that call |

Fixes: `COUNT=$(grep -c TODO app.ts || true)`, `n=$((n + 1))`,
`local x; x=$(curl ...)` (two lines), and a full `if ... fi` instead of
`&&` at the end of a function.

> **📌 Remember:** `set -e` is a safety net with holes, not a guarantee. For
> the commands that matter, check the result yourself with `if`.

---

## set -u: Stop on Unset Variables

`set -u` ("nounset") turns a typo or a missing variable into an error,
instead of silently using empty text:

```text
$ cat clean.sh
set -u
echo "Deleting $BUILD_DIR/cache"
$ bash clean.sh
clean.sh: line 2: BUILD_DIR: unbound variable
```

Without `-u` this prints `Deleting /cache` — with `rm -rf` instead of
`echo`, a disaster. Gotcha: optional values now need a default, or the
script stops. `$1` with no arguments is also "unbound", and so is the
variable in a check like `[[ -z $API_TOKEN ]]`. Write `"${1:-}"` (empty if
missing), `"${PORT:-3000}"`, and `[[ -z ${API_TOKEN:-} ]]`.

---

## set -o pipefail: Failures Inside Pipes

Normally a pipeline's exit code is that of the **last** command only. So in
`curl ... | jq .`, a failed curl is hidden: jq succeeds on empty input, and
`set -e` sees success. With `pipefail`, the pipeline fails if **any** part
fails:

```text
$ set -o pipefail
$ curl -sS https://api.example.com/v1/me | jq .
curl: (6) Could not resolve host: api.example.com
$ echo $?
6
```

Gotcha: when a reader quits early (`head`, `grep -q`), a writer that is
still writing gets **SIGPIPE** and exits with `141`. With `pipefail` + `-e`
the script stops — only sometimes, depending on output size. Under
`pipefail`, `yes | head -n 1` returns `141`. For "first line" or "does it
contain", save the output in a variable first, or add `|| true`.

---

## Cleanup with trap and mktemp

`mktemp` creates a temporary file with a unique, random name (`mktemp -d`:
a folder). Never invent names like `/tmp/out.json` — two runs would collide.

`trap 'COMMANDS' EXIT` runs `COMMANDS` when the script ends — normally,
through `exit`, or because `set -e` stopped it:

```bash
TMP_DIR="$(mktemp -d)"
trap 'rm -rf -- "$TMP_DIR"' EXIT
curl -sS -o "$TMP_DIR/response.json" "https://api.github.com/users/octocat"
```

To report **where** it failed, add an `ERR` trap:
`trap 'echo "Error on line $LINENO: $BASH_COMMAND" >&2' ERR`. A failing
`cp` on line 3 then also prints `Error on line 3: cp missing.txt /tmp/x`.

---

## Checking Before Running: bash -n and shellcheck

`bash -n script.sh` ("no execute") only **reads** the script and reports
syntax errors, such as ``deploy.sh: line 9: syntax error near unexpected token `fi'``.
It runs nothing, so it is always safe.

**ShellCheck** is a free linter (a tool that finds likely bugs) for shell
scripts: unquoted variables, `[ ]` mistakes, `$(ls)` loops and much more.
Install with `sudo apt install shellcheck` (macOS: `brew install shellcheck`)
and add the ShellCheck extension in VS Code to see warnings while you type.

```text
$ shellcheck deploy.sh
In deploy.sh line 5:
cp $SRC dist/
   ^--^ SC2086 (info): Double quote to prevent globbing and word splitting.
```

It also prints a suggested fix and a wiki link for each code (`SC2086`).
Ask the AI to make its script pass `shellcheck` — then run it yourself.

---

## The Dry-Run Pattern

A **dry run** shows what a script *would* do without doing it. Wrap the
risky commands in a small `run` function:

```bash
DRY_RUN=0
if [[ ${1:-} == "--dry-run" ]]; then DRY_RUN=1; fi
run() {
  if [[ $DRY_RUN -eq 1 ]]; then echo "[dry-run] $*"; else "$@"; fi
}
run rm -rf -- "$OLD_BUILD_DIR"
```

`"$@"` runs the arguments as a command, keeping each one whole. Always try
`--dry-run` first on anything that deletes, moves, or calls a paid API.

---

## A Complete Script: API Health Check + Webhook

```bash
#!/usr/bin/env bash
# check-api-health.sh — check a third-party API; alert a webhook if it is down.
# Usage: ./check-api-health.sh [--dry-run]    Needs: API_TOKEN, WEBHOOK_URL
set -euo pipefail

HEALTH_URL="${HEALTH_URL:-https://api.example.com/v1/health}"
: "${API_TOKEN:?API_TOKEN is not set}"
: "${WEBHOOK_URL:?WEBHOOK_URL is not set}"

DRY_RUN=0
if [[ ${1:-} == "--dry-run" ]]; then DRY_RUN=1; fi

TMP_FILE="$(mktemp)"
trap 'rm -f -- "$TMP_FILE"' EXIT
log() { printf '[%s] %s\n' "$(date +%H:%M:%S)" "$*" >&2; }

# -w prints only the status code; || true: a network error must not end the script
status="$(curl -sS -o "$TMP_FILE" -w '%{http_code}' --max-time 10 \
  -H "Authorization: Bearer $API_TOKEN" "$HEALTH_URL" || true)"

if [[ $status == "200" ]]; then
  log "API healthy (HTTP $status)"
  exit 0
fi

log "API unhealthy (HTTP $status)"
payload="$(jq -cn --arg url "$HEALTH_URL" --arg status "$status" \
  '{text: "Health check failed for \($url): HTTP \($status)"}')"

if [[ $DRY_RUN -eq 1 ]]; then
  log "[dry-run] would POST to webhook: $payload"
else
  curl -sS --fail --max-time 10 -X POST -H "Content-Type: application/json" \
    -d "$payload" "$WEBHOOK_URL" >/dev/null
  log "Alert sent"
fi
exit 1
```

With `--dry-run` and a 503 it logs `API unhealthy (HTTP 503)` and
`[dry-run] would POST to webhook: {"text":"Health check failed ..."}`. If the host cannot be reached, curl prints its error and the status is
`000`. The exit code (`0` healthy, `1` not) lets cron or CI react. The curl
flags are explained in [Debugging API Calls](../04-curl-and-apis/05-debugging-api-calls.md).

---

## BROKEN vs FIXED: The cd + rm Script

```bash
❌ BROKEN
#!/usr/bin/env bash
cd $BUILD_DIR
rm -rf ./*
```

```bash
✅ FIXED
#!/usr/bin/env bash
set -euo pipefail
: "${BUILD_DIR:?BUILD_DIR is not set}"
cd -- "$BUILD_DIR" || exit 1
rm -rf -- ./*
```

Worse than a wrong path is an **empty** one: unquoted `cd $BUILD_DIR`
becomes plain `cd`, which goes to your **home folder** and succeeds — so
`set -e` cannot help. The `:?` check stops on empty; `|| exit 1` stops even
without `-e`; the quotes keep a path with spaces in one piece.

---

## Checklist: Reviewing an AI-Written Script

1. Shebang `#!/usr/bin/env bash` and `set -euo pipefail` at the top?
2. Every variable quoted? `rm`, `mv`, `cd` with a variable guarded by a check?
3. Required env vars checked with a clear message? No secrets written in the file?
4. `curl` uses `--fail` (or checks the status), `--max-time`, and quoted URLs?
5. Temporary files from `mktemp`, removed by `trap ... EXIT`?
6. Any `sudo`, `rm -rf`, `curl | bash`, `--force`? Do you know why each is there?
7. `bash -n` and `shellcheck` pass? Tried `--dry-run` or on 1–2 items first?

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| No `set -euo pipefail` | errors are ignored, empty vars used | add it after the shebang |
| Trusting `set -e` fully | `if`, `&&`, `local x=$(...)` hide failures | check important commands with `if` |
| `((n++))` under `set -e` | stops when `n` was 0 | `n=$((n + 1))` |
| `"$1"` under `set -u` | stops when no argument was given | `"${1:-}"` |
| `curl` without `--fail` | HTTP 500 counts as success | `--fail` or check `-w '%{http_code}'` |

---

## Questions to Test Yourself

1. Name three situations where `set -e` does **not** stop the script.
2. Why can `COUNT=$(grep -c ERROR app.log)` silently end a `set -e` script?
3. What does `set -u` do with `$1` when no argument is given? How do you allow it?
4. Why can `set -o pipefail` make `cmd | head -n 1` fail with code 141?
5. What does `trap 'rm -f -- "$TMP"' EXIT` guarantee?
6. What is the difference between `bash -n` and `shellcheck`?

---

## Related

- Previous: [Loops and Functions](04-loops-and-functions.md)
- [Reading Commands Before You Run Them](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md)
- [Debugging API Calls](../04-curl-and-apis/05-debugging-api-calls.md) — `--fail`, `-w`, timeouts
- [How AI Code Goes Wrong](../../agentic-coding/05-reviewing-ai-code/02-how-ai-code-goes-wrong.md)
- Deeper: [Logs, Disks and Debugging — Part 3](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-3.md)
