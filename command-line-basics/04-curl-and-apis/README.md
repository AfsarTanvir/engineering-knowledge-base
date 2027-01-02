# Part 4 — curl and APIs

Your job is connecting `my-app` to other people's services: a payment
provider, an email API, an SMS gateway, webhooks coming back in. Every one of
them has docs full of `curl` commands, and every AI agent tests an endpoint
with `curl` before it writes code. When a call fails, the fastest way to find
out why is to send the same request yourself and read the answer.

This part teaches HTTP from the terminal: how to send a request, add headers
and a body, authenticate without leaking your keys, pull values out of JSON
with `jq`, and debug a call that does not work. Parts 1–3 gave you the shell,
environment variables and quoting; this part uses all three.

> **📌 The whole part in one line:** a request is a method, URL, headers and
> body; curl sends it (`-X`, `-H`, `--json`), `-i`/`-v` show the answer, keys
> come from `$API_TOKEN` in double quotes and never sit in a URL, `jq` reads
> the JSON, and `--fail-with-body` plus timeouts make scripts honest.

## Files

1. [HTTP and Your First curl](01-http-and-your-first-curl.md) — request and
   response parts, status code families, `GET`, `-i`, `-I`, `-L`, `-o`/`-O`,
   and the `-sS` habit.
2. [Sending Data and Headers](02-sending-data-and-headers.md) — `-X`, `-H`,
   `-d`, `--data-raw`, `--json`, `-G` with `--data-urlencode`, `-F` uploads,
   `Content-Type` vs `Accept`, and quoting URLs and JSON.
3. [Authentication and API Keys](03-authentication-and-api-keys.md) — Bearer
   tokens, Basic auth with `-u`, API key headers, keys from `.env`, `-H @file`,
   `-K`, `.netrc`, test vs live keys, and what to do when a key leaks.
4. [Reading JSON with jq](04-reading-json-with-jq.md) — pretty printing,
   fields, arrays, `select()`, `map`, `-r`, piping curl into jq, and building
   safe JSON bodies with `jq -n --arg`.
5. [Debugging API Calls](05-debugging-api-calls.md) — reading `-v`,
   `--fail-with-body`, `-w '%{http_code}'`, timeouts and retries, a table of
   common errors, "Copy as cURL", testing webhooks locally, wget and HTTPie.

## Read in this order

Read 1 → 5 in order, with a terminal open. Every example against
`https://httpbin.org` (it echoes your request back) or `https://api.github.com`
(public `GET`) is safe to run. Examples against `https://api.example.com` show
the shape of a real third-party call; run them against your provider's
**sandbox** with **test keys**. If you are debugging a failing call right now,
jump to the error table in file 5, then come back.

## What you should be able to do after this part

- Name the parts of an HTTP request and response, and say from a status code
  whether your request or the server is at fault.
- Send `GET`, `POST`, `PATCH` and `DELETE` requests with headers, JSON bodies,
  query strings and file uploads — with correct quoting.
- Authenticate with a Bearer token, Basic auth or an API key header, taking the
  secret from an environment variable, and explain why keys do not belong in
  URLs.
- Extract fields, filter arrays and build request bodies with `jq`.
- Read `-v` output, make HTTP errors fail a script, add timeouts, and match an
  error to its likely cause.
- Read a `curl` command from docs or an AI and check its method, headers, body,
  key and base URL before you run it.

## Where this connects

- **Shell skills this part uses:** quoting in
  [01-quoting-and-expansion.md](../03-shell-scripting-basics/01-quoting-and-expansion.md),
  `.env` files in
  [03-variables-and-environment-part-2.md](../02-bash-and-zsh/03-variables-and-environment-part-2.md),
  exit codes and pipes in
  [03-pipes-redirection-and-exit-codes.md](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md).
- **curl in scripts:** the API health-check script in
  [05-writing-safe-scripts.md](../03-shell-scripting-basics/05-writing-safe-scripts.md).
- **curl on servers, in depth:**
  [04-networking-ports-and-firewalls-part-3.md](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md)
  (timing, `--resolve`, deploy scripts).
- **HTTP concepts:** [01-http-foundations/](../../backend-fundamentals/01-http-foundations/).
- **Secrets:** [05-secrets-and-configuration-part-1.md](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md).
- **Before running any pasted command:**
  [06-reading-commands-before-you-run-them.md](../06-everyday-dev-tools/06-reading-commands-before-you-run-them.md).

## Next

Part 5 — [Git Essentials](../05-git-essentials/) puts your project under
version control: commits, branches, remotes and pull requests, and how to
undo mistakes — including a secret you committed by accident.
