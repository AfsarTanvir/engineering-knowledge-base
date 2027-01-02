# Authentication and API Keys

The payment provider's dashboard shows your secret key, and its docs say
`curl https://api.example.com/v1/charges -u sk_test_4eC39...:`. The AI agent
suggests pasting your real key straight into the command. It works — and now
the key is in your shell history, maybe in a chat log, and in the output you
are about to paste into a GitHub issue.

Every third-party API needs to know **who is calling**. This file shows the
common ways to send a credential with curl, without leaking it.

> **📌 In one line:** send keys in a header (Bearer, Basic or `X-Api-Key`),
> take them from an environment variable in double quotes, never put them in
> URLs, use test keys while you learn, and rotate any key that leaks.

## Table of Contents

1. [Words First](#words-first)
2. [Bearer Tokens](#bearer-tokens)
3. [Basic Auth: -u](#basic-auth--u)
4. [API Key Headers and Why Not the URL](#api-key-headers-and-why-not-the-url)
5. [Keys from Environment Variables](#keys-from-environment-variables)
6. [Keeping Keys Off the Command Line](#keeping-keys-off-the-command-line)
7. [Test Keys, Sandboxes and Leaked Keys](#test-keys-sandboxes-and-leaked-keys)
8. [BROKEN vs FIXED: The Token That Was Never Sent](#broken-vs-fixed-the-token-that-was-never-sent)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Words First

| Word | Meaning |
|---|---|
| **Authentication** | Proving who you are |
| **API key** | A long secret string the provider gives you; it identifies your account |
| **Token** | A secret string that proves you are logged in; often expires |
| **Secret key vs publishable key** | Secret: server only, full power. Publishable/public: safe in a browser, limited |
| **Sandbox / test mode** | A fake copy of the service: no real money moves, no real SMS is sent |

Treat every secret as a password: whoever has it **is** you to the API.

---

## Bearer Tokens

The most common pattern. The token goes in the `Authorization` header after
the word `Bearer` ("the bearer of this token may enter"):

```bash
$ curl -H "Authorization: Bearer $API_TOKEN" https://api.example.com/v1/me
```

Note the **double quotes**: they let the shell replace `$API_TOKEN` with its
value. curl also has a shortcut, `--oauth2-bearer "$API_TOKEN"`, that builds
the same header.

If the token is missing, wrong or expired, you get `401 Unauthorized`, often
with a `WWW-Authenticate: Bearer` header and a body like
`{"error": "missing or invalid token"}`.

---

## Basic Auth: -u

**Basic auth** sends a username and password. `-u` (`--user`) builds the
header for you: `curl -u 'myuser:mypassword' https://api.example.com/v1/reports`.

Some payment APIs use the secret key as the username and an empty password.
The colon at the end means "empty password":

```text
$ curl -v -u "$STRIPE_SECRET_KEY:" https://api.example.com/v1/charges 2>&1 | grep Authorization
> Authorization: Basic c2tfdGVzdF9hYmMxMjM6
```

> **⚠️ Warning:** that `c2tf...` is **base64**, not encryption. Anyone can
> decode it with `echo 'c2tfdGVzdF9hYmMxMjM6' | base64 -d` and read
> `sk_test_abc123:`. Only HTTPS protects it on the wire.

Without the colon (`-u myuser`), curl asks for the password interactively —
which is actually a safe way to type one, because it is not saved in history.

---

## API Key Headers and Why Not the URL

Some providers want a custom header. The name is in their docs:

```bash
$ curl https://api.example.com/v1/contacts -H "X-Api-Key: $API_KEY"
```

Others **allow** the key in the query string:
`https://api.example.com/v1/contacts?api_key=abc123`. Avoid that when you have
a choice. A URL is copied into many places a header is not:

- your shell history (`~/.bash_history`),
- server, proxy and load-balancer access logs,
- error trackers and analytics that record the URL,
- screenshots, bug reports and chat messages.

> **📌 Remember:** headers are for secrets; URLs are for addresses.

---

## Keys from Environment Variables

Never type the real key into the command. Keep it in `.env` and load it into
the shell (the full method is in
[03-variables-and-environment-part-2.md](../02-bash-and-zsh/03-variables-and-environment-part-2.md)):

```bash
$ cd ~/projects/my-app
$ set -a; source .env; set +a        # export every variable in .env
$ echo "${#API_TOKEN}"               # print the LENGTH only, not the secret
40
```

`${#API_TOKEN}` is the value's length; `0` means empty. You check the key
loaded without showing it. `${VAR:?message}` stops with an error if it is empty:

```text
$ curl -H "Authorization: Bearer ${API_TOKEN:?is not set}" https://api.example.com/v1/me
bash: API_TOKEN: is not set
```

> **💡 Tip:** Ubuntu's bash sets `HISTCONTROL=ignoreboth`, so a command
> starting with a **space** is not saved in history.

---

## Keeping Keys Off the Command Line

Even `"$API_TOKEN"` has a weakness: the value is part of curl's command line
while it runs, and other users on a shared server can see it with `ps`. curl
can read headers and options from files instead:

**`-H @file`** — read headers from a file, one per line:

```bash
$ printf 'Authorization: Bearer %s\n' "$API_TOKEN" > ~/.config/my-app/auth.header
$ chmod 600 ~/.config/my-app/auth.header        # only you can read it
$ curl -H @"$HOME/.config/my-app/auth.header" https://api.example.com/v1/me
```

**`-K file`** (`--config`) — a file of curl options, written as long names:

```text
$ cat ~/.config/my-app/api.curl
header = "Authorization: Bearer sk_test_..."
silent
show-error
$ curl -K ~/.config/my-app/api.curl https://api.example.com/v1/me
```

**`.netrc`** — a file for Basic auth logins. `-n` (`--netrc`) tells curl to
read `~/.netrc` and use the entry whose `machine` matches the host:

```text
$ cat ~/.netrc
machine api.example.com
login myuser
password fake_password
$ curl -n https://api.example.com/v1/reports
```

Each file must be `chmod 600`, outside your project (or in `.gitignore`),
and never committed.

> **⚠️ Warning:** `curl -v` prints the `Authorization` header, token
> included. Before you paste verbose output into an AI chat, an issue or
> Slack, replace the token with `***`.

---

## Test Keys, Sandboxes and Leaked Keys

Most payment, email and SMS providers give two sets of keys. Use the **test**
set while you learn and debug:

| Provider style | Test | Live |
|---|---|---|
| Key prefix | `sk_test_...` | `sk_live_...` |
| Base URL | `https://sandbox.api.example.com` | `https://api.example.com` |
| Effect | Fake charges, fake emails | Real money, real customers |

Before you run an AI-suggested command, check which key and which base URL it
uses. A `POST` with a live key **charges a real card** or **sends a real SMS**.

**If a key leaks** (pushed to git, pasted in a chat, shown on a screen share):

1. Go to the provider's dashboard and **rotate** (regenerate) the key. This
   kills the old one. Deleting it from git is not enough — copies exist.
2. Put the new key in `.env` and in your server's secret settings.
3. Check the provider's logs for calls you did not make.

---

## BROKEN vs FIXED: The Token That Was Never Sent

```text
❌ BROKEN — single quotes: the shell does not expand $API_TOKEN
$ curl -i -H 'Authorization: Bearer $API_TOKEN' https://api.example.com/v1/me
HTTP/1.1 401 Unauthorized
```

The server received the literal text `$API_TOKEN`. With double quotes but an
**empty** variable (new terminal, `.env` not loaded), curl sends
`Authorization: Bearer ` with nothing after it — also `401`.

```text
✅ FIXED — double quotes, and a loud error if the variable is empty
$ curl -i -H "Authorization: Bearer ${API_TOKEN:?is not set}" https://api.example.com/v1/me
HTTP/1.1 200 OK
```

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Pasting the real key into the command | Saved in history; easy to share by accident | Use `$API_TOKEN` from `.env` |
| `'Bearer $API_TOKEN'` in single quotes | Sends the text `$API_TOKEN` | Double quotes |
| Key in the URL (`?api_key=`) | Ends up in logs and history | Send it in a header |
| Pasting `-v` output with the token | Leaks the key | Replace it with `***` first |
| Testing with live keys | Real charges, real messages | Use test keys and the sandbox URL |
| Deleting a leaked key from git only | Copies already exist | Rotate the key in the dashboard |

---

## Questions to Test Yourself

1. Write the header for a Bearer token stored in `$API_TOKEN`.
2. What does the trailing `:` in `-u "$STRIPE_SECRET_KEY:"` mean?
3. Is Basic auth encrypted? What protects it?
4. Give three places where a key in a URL can leak.
5. How do you check that `$API_TOKEN` is loaded without printing it?
6. A teammate pasted a live key into Slack. List the steps, in order.

---

## Related

- Previous: [Sending Data and Headers](02-sending-data-and-headers.md)
- Next: [Reading JSON with jq](04-reading-json-with-jq.md)
- [Variables and Environment — Part 2](../02-bash-and-zsh/03-variables-and-environment-part-2.md)
  — `.env` files and secrets in history.
- [Secrets and Configuration — Part 1](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md)
  — storing and rotating secrets in real projects.
- [Archives, Downloads and Checksums](../06-everyday-dev-tools/05-archives-downloads-and-checksums.md)
  — why base64 is not encryption.
