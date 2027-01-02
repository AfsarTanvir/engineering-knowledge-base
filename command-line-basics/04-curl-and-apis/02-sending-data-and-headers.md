# Sending Data and Headers

The email provider's docs show "Send your first email" as a `curl` command
with `-X POST`, three `-H` lines and a JSON body in single quotes. You copy it,
change the address, and get `415 Unsupported Media Type`. Or the AI writes a
command with `?status=failed&limit=5` in the URL, and half of it silently
disappears.

This file shows the curl flags for the **method**, **headers** and **body**,
and the quoting that keeps them intact.

> **📌 In one line:** `-X` sets the method, `-H` adds a header, `-d` /
> `--json` / `-F` send a body, and `Content-Type` must match what you really
> send — with every URL and JSON body in single quotes.

## Table of Contents

1. [Choosing the Method: -X](#choosing-the-method--x)
2. [Adding Headers: -H](#adding-headers--h)
3. [Content-Type vs Accept](#content-type-vs-accept)
4. [Sending a Body: -d and --data-raw](#sending-a-body--d-and---data-raw)
5. [Sending JSON: --json and Files](#sending-json---json-and-files)
6. [Query Strings: Quoting, -G and --data-urlencode](#query-strings-quoting--g-and---data-urlencode)
7. [Uploading Files: -F](#uploading-files--f)
8. [BROKEN vs FIXED: JSON Sent as a Form](#broken-vs-fixed-json-sent-as-a-form)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Choosing the Method: -X

`-X` (`--request`) sets the HTTP method. Without it curl picks one for you:
`GET` normally, and `POST` when you send a body.

```bash
$ curl -X DELETE https://api.example.com/v1/customers/cus_B2
$ curl -X PATCH --json '{"email":"new@example.com"}' https://api.example.com/v1/customers/cus_B2
```

You often see `-X POST` together with `-d`. It is harmless but not needed;
with `-v` curl prints `Note: Unnecessary use of -X or --request, POST is
already inferred.`

> **⚠️ Warning:** `-X GET -d 'a=1'` sends a `GET` **with a body**. Most
> servers ignore that body. If the data should be in the URL, use `-G`
> (below).

---

## Adding Headers: -H

`-H` (`--header`) adds one request header. Repeat it for each header.

```bash
$ curl https://api.example.com/v1/orders \
    -H 'Accept: application/json' \
    -H 'X-Api-Version: 2024-06-01'
```

- The format is always `'Name: value'` — name, colon, space, value.
- Header names are not case sensitive: `content-type` = `Content-Type`.
- The `\` at the end of a line continues the command on the next line. It
  must be the **last** character: a space after it breaks the command.

---

## Content-Type vs Accept

Two headers beginners mix up. `Content-Type` says "the body **I am sending**
is in this format". `Accept` says "please **answer me** in this format".
Common `Content-Type` values:

| Value | Body looks like | curl flag that sends it |
|---|---|---|
| `application/json` | `{"name":"Ada","plan":"pro"}` | `--json`, or `-d` plus a header |
| `application/x-www-form-urlencoded` | `name=Ada&plan=pro` | `-d` (the default) |
| `multipart/form-data` | parts, often with files | `-F` |

If `Content-Type` does not match the body, the server cannot read it. Typical
answers: `400 Bad Request`, `415 Unsupported Media Type`, or `422` saying every
field is missing.

---

## Sending a Body: -d and --data-raw

`-d` (`--data`) sends a body and switches the method to `POST`. By default it
labels the body as a **form**:

```text
$ curl -d 'name=Ada&plan=pro' https://httpbin.org/post
{
  "form": { "name": "Ada", "plan": "pro" },
  "headers": { "Content-Type": "application/x-www-form-urlencoded", ... },
  ...
}
```

A leading `@` means "read the body from this file": `-d @body.txt`. Note that
`-d @file` removes newlines from the file.

`--data-raw` is like `-d`, but `@` has no special meaning. Use it when the
data really starts with `@`, such as a Twitter-style handle: `--data-raw
'@ada says hi'`. `--data-binary @file` sends a file byte for byte.

---

## Sending JSON: --json and Files

Most modern APIs want JSON. The classic way needs a header; `--json` (curl
7.82+) sends the body **and** sets `Content-Type: application/json` and
`Accept: application/json` in one flag:

```bash
$ curl -H 'Content-Type: application/json' -d '{"to":"+15550100"}' https://api.example.com/v1/messages
$ curl --json '{"to":"+15550100"}' https://api.example.com/v1/messages     # same request
```

On a curl older than 7.82 you get `curl: option --json: is unknown`; use the
`-H` + `-d` form there.

**Quoting JSON.** Put JSON in **single quotes**. Inside single quotes the
shell changes nothing, so the `"` characters reach curl untouched (rules in
[01-quoting-and-expansion.md](../03-shell-scripting-basics/01-quoting-and-expansion.md)).
The cost: `$VAR` inside single quotes is **not** expanded. To put variables
into JSON, build it with `jq -n` — see
[04-reading-json-with-jq.md](04-reading-json-with-jq.md).

**JSON from a file** is easier to edit and avoids quoting problems:

```bash
$ cat body.json
{"to":"+15550100","body":"Order #1001 shipped"}
$ curl --json @body.json https://api.example.com/v1/messages
$ curl -H 'Content-Type: application/json' -d @body.json https://api.example.com/v1/messages
```

`--json @-` reads the body from stdin, so another command can pipe it in.

---

## Query Strings: Quoting, -G and --data-urlencode

`&` and `?` are special characters in the shell. `&` means "run in the
background". An unquoted URL breaks at the first `&`:

```text
$ curl https://httpbin.org/get?status=failed&limit=5
[1] 48211                       ← curl went to the background
{ "args": { "status": "failed" }, ... }     ← limit=5 never arrived
```

The shell ran `curl https://httpbin.org/get?status=failed` in the background,
then treated `limit=5` as a separate command. **Always quote URLs:**

```bash
$ curl 'https://httpbin.org/get?status=failed&limit=5'
```

(zsh may also fail first with `zsh: no matches found`, because `?` is a
wildcard. Quotes fix that too.)

Values with spaces or `&` must be **URL-encoded** (`&` becomes `%26`, a space
becomes `+` or `%20`). Let curl do it. `-G` (`--get`) moves the `-d` data into
the URL and sends a `GET`; `--data-urlencode` encodes each value:

```text
$ curl -G 'https://httpbin.org/get' \
    --data-urlencode 'q=coffee & tea' \
    -d 'limit=5'
{ "args": { "limit": "5", "q": "coffee & tea" },
  "url": "https://httpbin.org/get?q=coffee+%26+tea&limit=5" }
```

---

## Uploading Files: -F

`-F` (`--form`) sends `multipart/form-data`, the format of an HTML form with a
file input. Each `-F` is one field. `@` means "attach this file".

```bash
$ curl https://api.example.com/v1/files \
    -H "Authorization: Bearer $API_TOKEN" \
    -F 'file=@invoice.pdf' \
    -F 'purpose=attachment'
```

- `-F 'file=@invoice.pdf;type=application/pdf'` sets the file's type.
- Do **not** add a `Content-Type` header with `-F`. curl sets
  `multipart/form-data; boundary=...` itself. A copied
  `-H 'Content-Type: application/json'` would mislabel the whole upload.
- `--form-string 'note=@ada'` sends text literally: `@` and `<` are not
  treated as file names. Use it for values you did not write yourself.

---

## BROKEN vs FIXED: JSON Sent as a Form

```bash
# ❌ BROKEN — JSON body, but -d labels it as a form
$ curl -i -d '{"amount":2500,"currency":"usd"}' https://api.example.com/v1/payments
HTTP/1.1 415 Unsupported Media Type
```

`-d` sent `Content-Type: application/x-www-form-urlencoded`, so the server
did not parse the JSON.

```bash
# ✅ FIXED — the label matches the body
$ curl -i --json '{"amount":2500,"currency":"usd"}' https://api.example.com/v1/payments
HTTP/1.1 201 Created
```

**When an AI writes a curl command for you, check:** the method, every `-H`
(is `Content-Type` right?), the body quoting, and whether the URL is quoted.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| JSON with `-d` and no header | Sent as a form; server cannot parse it | `--json`, or add `-H 'Content-Type: application/json'` |
| Unquoted URL with `&` | Shell cuts the URL and backgrounds curl | Put the URL in single quotes |
| JSON in double quotes | Inner `"` end the string early | Single quotes, or a file with `@` |
| `$VAR` inside single-quoted JSON | Not expanded; sends the text `$VAR` | Build the JSON with `jq -n --arg` |
| `-H 'Content-Type: application/json'` with `-F` | Mislabels a multipart body | Let curl set it |
| Space after a trailing `\` | Line no longer continues | Make `\` the last character |

---

## Questions to Test Yourself

1. What is the difference between `Content-Type` and `Accept`?
2. Which `Content-Type` does `curl -d 'x=1'` send? And `--json`? And `-F`?
3. Why does an unquoted `?a=1&b=2` lose `b=2`?
4. What do `-G` and `--data-urlencode` do together?
5. You get `415`. Which part of the request do you check first?
6. Why use `--form-string` instead of `-F` for a value a user typed?

---

## Related

- Previous: [HTTP and Your First curl](01-http-and-your-first-curl.md)
- Next: [Authentication and API Keys](03-authentication-and-api-keys.md)
- [Quoting and Expansion](../03-shell-scripting-basics/01-quoting-and-expansion.md)
- [Reading JSON with jq](04-reading-json-with-jq.md) — building JSON bodies.
- [Headers](../../backend-fundamentals/01-http-foundations/05-headers-part-1.md) and
  [HTTP Methods](../../backend-fundamentals/01-http-foundations/03-http-methods-part-1.md)
  — the concepts in depth.
- [Networking, Ports and Firewalls — Part 3](../../linux-and-deployment/01-linux-essentials/04-networking-ports-and-firewalls-part-3.md)
  — realistic curl calls against an API on a server.
