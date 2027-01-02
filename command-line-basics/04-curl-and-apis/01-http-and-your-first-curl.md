# HTTP and Your First curl

The SMS provider's docs say "test your setup by running this `curl` command".
You run it and get a screen of text. Did it work? Or the AI agent wants to run
`curl -sSIL ...` and you approve it without knowing what those letters do.

Every API you integrate speaks HTTP. `curl` lets you speak HTTP directly, with
no Node code in between, so you see exactly what the server says.

> **📌 In one line:** an HTTP request is a method, a URL, headers and an
> optional body; the response is a status code, headers and a body — and
> `curl` with `-i`, `-L`, `-o` and `-sS` lets you send one and read all three
> parts.

## Table of Contents

1. [What curl Is](#what-curl-is)
2. [HTTP in Two Minutes](#http-in-two-minutes)
3. [Status Code Families](#status-code-families)
4. [Your First GET](#your-first-get)
5. [Seeing Headers: -i and -I](#seeing-headers--i-and--i)
6. [Following Redirects: -L](#following-redirects--l)
7. [Saving the Body: -o and -O](#saving-the-body--o-and--o)
8. [Quiet but Not Blind: -s and -S](#quiet-but-not-blind--s-and--s)
9. [BROKEN vs FIXED: "curl Printed Nothing"](#broken-vs-fixed-curl-printed-nothing)
10. [Common Mistakes](#common-mistakes)
11. [Questions to Test Yourself](#questions-to-test-yourself)
12. [Related](#related)

---

## What curl Is

`curl` ("client for URLs") sends one request to a server and prints the
response. Ubuntu and macOS ship with it; `curl --version` 7.82 or newer has
every flag in this part. Third-party docs, AI agents, CI scripts and servers
all use it: it is the common language for "here is the exact request".

---

## HTTP in Two Minutes

**HTTP** is the set of rules a client (curl, a browser, your Node app) and a
server use to talk. The client sends a **request**; the server sends back one
**response**.

```text
POST /v1/messages HTTP/1.1          ← REQUEST: method, path, HTTP version
Host: api.example.com               ← headers, one "Name: value" per line
Content-Type: application/json
                                    ← empty line = headers end
{"to":"+15550100","body":"Hi"}      ← body (optional)

HTTP/1.1 201 Created                ← RESPONSE: status code + reason
Content-Type: application/json      ← headers
                                    ← empty line
{"id":"msg_91","status":"queued"}   ← body
```

| Part | What it is | Example |
|---|---|---|
| **Method** | The action you want | `GET` read, `POST` create, `PUT`/`PATCH` update, `DELETE` remove |
| **URL** | Where the thing is | `https://api.example.com/v1/messages?limit=5` |
| **Headers** | `Name: value` lines with extra information | `Authorization`, `Content-Type`, `Accept` |
| **Body** | Data you send (usually JSON) | `{"to":"+15550100"}` — `GET` normally has none |

A URL has parts too: `https://` is the **scheme**, `api.example.com` is the
**host**, `/v1/messages` is the **path**, and `?limit=5&page=2` is the
**query string** — `name=value` pairs joined by `&`.

---

## Status Code Families

The first digit tells you who is to blame.

| Family | Meaning | Common ones |
|---|---|---|
| `2xx` | Success | `200 OK`, `201 Created`, `204 No Content` (success, empty body) |
| `3xx` | Go somewhere else | `301`/`302` redirect — see the `Location` header |
| `4xx` | **Your** request is wrong | `400` bad input, `401` no/bad credentials, `403` not allowed, `404` not found, `422` validation failed, `429` too many requests |
| `5xx` | **The server** failed | `500` bug on their side, `502`/`503`/`504` server down or overloaded |

> **📌 Remember:** with a `4xx`, change your request. With a `5xx`, your
> request may be fine — check the provider's status page and retry later.
> Part 5 has a full table: [05-debugging-api-calls.md](05-debugging-api-calls.md).

---

## Your First GET

With no flags, curl sends a `GET` and prints only the **body**.
`httpbin.org` is a free test service that echoes back what you sent.

```text
$ curl https://httpbin.org/get
{
  "args": {},
  "headers": { "Accept": "*/*", "Host": "httpbin.org", "User-Agent": "curl/8.18.0" },
  "url": "https://httpbin.org/get"
}
```

You see the body only, no status code. An error body and a success body can
look alike, so this is not enough.

---

## Seeing Headers: -i and -I

`-i` (long name `--show-headers`; it was called `--include` before curl 8.10,
and both names still work) prints the status line and response headers before
the body:

```text
$ curl -i https://api.github.com/users/octocat
HTTP/2 200
content-type: application/json; charset=utf-8
x-ratelimit-limit: 60
x-ratelimit-remaining: 59

{"login": "octocat", "id": 583231, ...}
```

Read top to bottom: status (`200`, good), headers (59 of 60 requests left this
hour), an empty line, then the body.

`-I` (capital i, `--head`) sends a **HEAD** request: "give me the headers, no
body". Useful to check a file or page exists without downloading it.

> **⚠️ Warning:** many APIs do not support `HEAD` and answer `405 Method Not
> Allowed` or `404`. For APIs, prefer `-i` with a normal `GET`.

---

## Following Redirects: -L

A `3xx` response says "the thing is somewhere else" and puts the new address
in the `Location` header. curl does **not** follow it by default:

```text
$ curl -i http://api.github.com/users/octocat
HTTP/1.1 301 Moved Permanently
Location: https://api.github.com/users/octocat
```

`-L` (`--location`) tells curl to follow redirects to the final answer:
`curl -L http://api.github.com/users/octocat` returns the JSON.

> **💡 Tip:** for APIs, a redirect usually means your URL is wrong (`http`
> instead of `https`, an extra `/`). Fix the URL instead of adding `-L`.
> `-L` can also turn a `POST` into a `GET` on `301`/`302`, dropping your body.

---

## Saving the Body: -o and -O

`-o file` (`--output`) writes the body to a file you name. `-O`
(`--remote-name`) names the file after the last part of the URL.

```bash
$ curl -o octocat.json https://api.github.com/users/octocat
$ curl -O https://example.com/files/report.pdf       # creates ./report.pdf
$ curl -s -o /dev/null https://httpbin.org/get       # throw the body away (useful in Part 5)
```

When the body goes to a file or a pipe, curl prints a **progress meter**
(`% Total % Received ...`) on the screen instead. `-o` overwrites an existing
file without asking. Downloads with checksums:
[05-archives-downloads-and-checksums.md](../06-everyday-dev-tools/05-archives-downloads-and-checksums.md).

---

## Quiet but Not Blind: -s and -S

`-s` (`--silent`) hides the progress meter **and** error messages. `-S`
(`--show-error`) brings the error messages back. `-s` alone is dangerous: if the connection fails, you see nothing at all.
The pair `-sS` is the safe habit — no meter, but errors still appear:

```text
$ curl -s http://localhost:3999/health
$ echo $?
7
$ curl -sS http://localhost:3999/health
curl: (7) Failed to connect to localhost port 3999 after 0 ms: Could not connect to server
```

`$?` is the exit code (from
[03-pipes-redirection-and-exit-codes.md](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md)).
`7` means "could not connect". The meter and error messages go to **stderr**,
so they never mix into the body you pipe to another command.

Short flags combine: read an AI's `curl -sSiL` as quiet (`-s`), show errors
(`-S`), include headers (`-i`), follow redirects (`-L`).

---

## BROKEN vs FIXED: "curl Printed Nothing"

```text
❌ BROKEN — no output, no clue
$ curl -s http://api.github.com/users/octocat
```

`-s` hides errors, and without `-i` you cannot see the `301` (empty body).

```text
✅ FIXED — see the status, then fix the URL (http → https)
$ curl -sS -i http://api.github.com/users/octocat
HTTP/1.1 301 Moved Permanently
Location: https://api.github.com/users/octocat
```

Rule: when a result surprises you, add `-i` (or `-v`) **before** changing anything.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Reading only the body | An error body can look like success | Use `-i` and read the status line first |
| Using `-s` alone | Connection errors become silent | Use `-sS` |
| Adding `-L` to every API call | Hides a wrong URL; can drop a POST body | Fix the URL; use `-L` for downloads |
| Using `-I` to test an API | Many APIs reject `HEAD` | Use `-i` with `GET` |
| Treating every `4xx` as "server broken" | `4xx` means your request is wrong | Read the error body, fix the request |

---

## Questions to Test Yourself

1. Name the four parts of an HTTP request and the three parts of a response.
2. A call returns `503`. Is your request probably wrong? What do you do?
3. What is the difference between `-i` and `-I`?
4. Why is `curl -s` alone a bad habit, and what is the fix?
5. `curl https://api.example.com/v1/users` prints nothing. Which flag do you
   add first, and why?
6. Explain each letter of `curl -sSiL`.

---

## Related

- Next: [Sending Data and Headers](02-sending-data-and-headers.md)
- [Part 4 overview](README.md)
- [Debugging API Calls](05-debugging-api-calls.md) — `-v` and error tables.
- [Request and Response](../../backend-fundamentals/01-http-foundations/02-request-and-response-part-1.md)
  and [Status Codes](../../backend-fundamentals/01-http-foundations/04-status-codes-part-1.md)
  — HTTP in depth.
- [Networking, Ports and Firewalls — Part 3](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md)
  — curl on servers.
