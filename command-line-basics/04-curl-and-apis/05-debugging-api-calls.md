# Debugging API Calls

Your Node app says "SMS failed" and nothing more. The provider's support asks
for "the exact request and response". Or a webhook never reaches your app, and
the AI agent suggests five different fixes. Before changing code, reproduce
the call with curl and **see** what happens.

> **📌 In one line:** `-v` shows the whole conversation, `--fail-with-body`
> makes HTTP errors a non-zero exit code, `-w '%{http_code}'` prints just the
> status, timeouts stop hangs — and the error number tells you which layer
> failed.

## Table of Contents

1. [Seeing Everything: -v](#seeing-everything--v)
2. [Making Errors Count: --fail and --fail-with-body](#making-errors-count---fail-and---fail-with-body)
3. [Status and Timing with -w](#status-and-timing-with--w)
4. [Timeouts and Retries](#timeouts-and-retries)
5. [Common Errors and What They Mean](#common-errors-and-what-they-mean)
6. [Copy as cURL from the Browser and Postman](#copy-as-curl-from-the-browser-and-postman)
7. [Testing Webhooks Locally](#testing-webhooks-locally)
8. [wget and HTTPie](#wget-and-httpie)
9. [BROKEN vs FIXED: A Script That Ignores HTTP Errors](#broken-vs-fixed-a-script-that-ignores-http-errors)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## Seeing Everything: -v

`-v` (`--verbose`) prints the whole conversation on stderr. Lines starting
with `*` are curl's own notes (DNS, connection, TLS), `>` is what **you
sent**, and `<` is what **the server sent back**:

```text
$ curl -v -H "Authorization: Bearer $API_TOKEN" https://api.example.com/v1/me
*   Trying 203.0.113.10:443...
* Connected to api.example.com (203.0.113.10) port 443
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384
> GET /v1/me HTTP/2
> Host: api.example.com
> Authorization: Bearer sk_test_51Hx...
>
< HTTP/2 401
< content-type: application/json
< www-authenticate: Bearer error="invalid_token"
<
{"error":"invalid_token","message":"The access token expired"}
```

Ask in order: did the connection work (`*`)? Did you send what you meant
(`>`)? What did the server answer (`<`)? Here: the token had expired. `-v`
does not show the request body; `--trace-ascii trace.txt` writes everything,
body included, to a file.

> **⚠️ Warning:** both print your token. Replace it with `***` before you
> paste the output anywhere — including an AI chat.

---

## Making Errors Count: --fail and --fail-with-body

By default curl treats **any** HTTP answer as success. A `404` or `500` still
gives exit code `0`, so `&&` and `if` in scripts think all is well.

| Flag | On a `4xx`/`5xx` status | Exit code |
|---|---|---|
| (none) | Prints the body | `0` |
| `-f` / `--fail` | Prints only a short error, hides the body | `22` |
| `--fail-with-body` (curl 7.76+) | Prints the error **and** the body | `22` |

```text
$ curl -sS --fail-with-body https://api.example.com/v1/orders/999; echo "exit=$?"
curl: (22) The requested URL returned error: 404
{"error": "order not found"}
exit=22
```

Use `--fail-with-body` in scripts: they stop, and you still see the error body.

---

## Status and Timing with -w

`-w` (`--write-out`) prints values after the transfer; `-o /dev/null` drops
the body:

```text
$ curl -sS -o /dev/null -w '%{http_code} %{time_total}s\n' https://api.example.com/v1/health
200 0.412300s
```

`000` means no HTTP answer at all (DNS failure, refused connection). To find
**which part** of a slow request is slow, see the timing table in
[Networking, Ports and Firewalls — Part 3](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md).

---

## Timeouts and Retries

Without limits, curl can wait a very long time on a server that went quiet.
`--connect-timeout 5` limits connecting to 5 seconds; `-m 20` (`--max-time`)
limits the whole request to 20 seconds; `--retry 3` retries up to 3 times.

```text
$ curl -sS --max-time 2 https://api.example.com/v1/slow-report
curl: (28) Operation timed out after 2001 milliseconds with 0 bytes received
```

`--retry` only retries **temporary** problems: timeouts and statuses such as
`408`, `429`, `500`, `502`, `503`, `504`. It waits 1 s, then 2 s, 4 s and so on
(`--retry-delay 2` sets a fixed wait). A `400` or `401` is never retried.

> **⚠️ Warning:** retrying a `POST` can **create the thing twice** — two
> charges, two SMS. Many payment APIs accept an `Idempotency-Key` header: send
> the same unique key on every retry and the provider runs the action once.
> Check the provider's docs before adding `--retry` to a `POST`.

---

## Common Errors and What They Mean

**curl errors** (no HTTP answer; `%{http_code}` is `000`). The number is
curl's exit code:

| Error | Means | Check |
|---|---|---|
| `(6) Could not resolve host` | DNS: name not found | Typo in the host? VPN? Internet? |
| `(7) Failed to connect ... Could not connect to server` | Nothing listening, or blocked | Is the app running? Right port? |
| `(28) Operation timed out` | No answer in time | Firewall, wrong host, server overloaded |
| `(60) SSL certificate problem` | Certificate not trusted | Wrong host, expired cert, company proxy |

**HTTP errors** (the server answered):

| Status | Usually means | First thing to check |
|---|---|---|
| `400` | Bad request | Body format, required fields, the error body |
| `401` | Not authenticated | Token missing, empty, expired, wrong quotes |
| `403` | Authenticated, not allowed | Key permissions/scopes, test vs live key |
| `404` | Not found | Path, base URL, API version, the ID |
| `405` | Method not allowed | `-X`: `GET` vs `POST` |
| `415` | Unsupported media type | `Content-Type` (use `--json`) |
| `422` | Validation failed | Field values; the body lists which fields |
| `429` | Too many requests | Slow down; read the `Retry-After` header |
| `5xx` | Provider's problem | Status page; retry later with backoff |

> **⚠️ Warning:** an AI may "fix" error `60` with `-k` (`--insecure`), which
> turns off certificate checks. Never use it with real keys: anyone in the
> middle could read them. Find out why the certificate fails instead.

---

## Copy as cURL from the Browser and Postman

When the frontend's request works and yours does not, copy the working one:

- **Chrome / Firefox DevTools:** `F12` → **Network** tab → right-click the
  request → **Copy** → **Copy as cURL** (on Windows, pick the **bash** version).
- **Postman:** open the request → **Code** button (`</>`) → **cURL**.

Run it, then remove headers one by one until it breaks: the last one removed
is the one that matters.

> **⚠️ Warning:** copied commands contain your **cookies and tokens**. Remove
> them before pasting into chats or tickets.

---

## Testing Webhooks Locally

A **webhook** is an API call in reverse: the provider sends a `POST` **to your
app** when something happens ("payment succeeded"). Three tools:

**1. Fake the webhook** — send the provider's sample payload to your app:

```bash
$ curl -i --json @sample-event.json http://localhost:3000/webhooks/payments
```

**2. See exactly what a client sends** — `nc -l` (netcat, listen mode) prints
the raw request it receives. In terminal 1:

```text
$ nc -l 9000
POST /webhooks HTTP/1.1
Host: localhost:9000
Content-Type: application/json

{"type":"payment.succeeded","id":"evt_1"}
```

Then run your curl against `http://localhost:9000/webhooks` in terminal 2.
`nc` never answers, so stop both with `Ctrl+C`. (Older netcat: `nc -l -p 9000`.)

**3. Receive real webhooks** — the provider cannot reach `localhost`. A
**tunnel** (ngrok, Cloudflare Tunnel) gives a temporary public URL that
forwards to your laptop; some providers ship a CLI for it (for example
`stripe listen --forward-to localhost:3000/webhooks`). Faked webhooks fail
**signature verification** (a header signed with a secret) — that is expected.

---

## wget and HTTPie

- **`wget`** is a downloader: `wget URL` saves a file, `-c` resumes. For APIs, use curl.
- **HTTPie** (`sudo apt install httpie`, command `http`) is a friendlier client:
  `http POST https://httpbin.org/post name=Ada` sends `{"name": "Ada"}` as JSON.
  Nice, but docs and AIs speak curl.

---

## BROKEN vs FIXED: A Script That Ignores HTTP Errors

```bash
# ❌ BROKEN — a 401 or 500 still exits 0, so "Sent!" is printed anyway
curl -s --json @message.json https://api.example.com/v1/messages && echo "Sent!"
```

```bash
# ✅ FIXED — HTTP errors fail, errors stay visible, and it cannot hang
curl -sS --fail-with-body --connect-timeout 5 --max-time 20 \
  -H "Authorization: Bearer ${API_TOKEN:?is not set}" \
  --json @message.json https://api.example.com/v1/messages && echo "Sent!"
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Trusting exit code `0` | HTTP errors exit `0` by default | `--fail-with-body` |
| Using `--fail` while debugging | Hides the error body that explains it | `--fail-with-body` |
| No timeouts in scripts | One quiet server hangs the job | `--connect-timeout` + `--max-time` |
| `--retry` on a payment `POST` | May charge twice | Idempotency key, or no retry |
| Fixing SSL errors with `-k` | Turns off protection for your keys | Find the real cause |
| Pasting `-v` output or "Copy as cURL" as is | Leaks tokens and cookies | Redact first |

---

## Questions to Test Yourself

1. In `-v` output, what do lines starting with `*`, `>` and `<` show?
2. A request returns `500` but your script continues. Why, and what flag fixes it?
3. `-w '%{http_code}'` prints `000`. What does that tell you?
4. Which statuses does `--retry` retry, and why is it risky for a `POST`?
5. You get `415`. Which header do you check?
6. Why can't the payment provider send a webhook to `http://localhost:3000`?

---

## Related

- Previous: [Reading JSON with jq](04-reading-json-with-jq.md) ·
  [Part 4 overview](README.md) · Next part: [Git Essentials](../05-git-essentials/)
- [Writing Safe Scripts](../03-shell-scripting-basics/05-writing-safe-scripts.md)
  — a full API health-check script.
- [Networking, Ports and Firewalls — Part 3](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md)
  — `-w` timing, `--resolve`, curl in deploy scripts.
- [Status Codes](../../backend-fundamentals/01-http-foundations/04-status-codes-part-1.md)
  and [HTTPS and TLS](../../backend-fundamentals/01-http-foundations/06-https-and-tls-part-1.md).
- [Processes, Ports and Background Jobs](../06-everyday-dev-tools/02-processes-ports-and-background-jobs.md)
  — "connection refused" because nothing listens on the port.
