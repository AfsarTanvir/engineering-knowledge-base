# Reading JSON with jq

You call the payment provider's "list payments" endpoint and curl prints 300
lines of JSON. You only need one thing: which payments failed? Or the AI
writes `jq -r '.data[] | select(.status=="failed") | .id'` in a script, and
you need to know what it does before you run it.

`jq` is a small program that reads JSON and prints the parts you ask for.

> **📌 In one line:** `jq '.'` pretty-prints, `.a.b` digs into objects, `.[]`
> walks arrays, `select()` filters, `-r` removes quotes for scripts, and
> `jq -n --arg` builds safe JSON bodies for curl.

## Table of Contents

1. [Install and First Look](#install-and-first-look)
2. [Fields, Nested Fields and Arrays](#fields-nested-fields-and-arrays)
3. [Filtering with select()](#filtering-with-select)
4. [Reshaping: Objects, map and Defaults](#reshaping-objects-map-and-defaults)
5. [Raw Output: -r](#raw-output--r)
6. [curl into jq, and Saving to a Variable](#curl-into-jq-and-saving-to-a-variable)
7. [Building JSON with jq -n --arg](#building-json-with-jq--n---arg)
8. [BROKEN vs FIXED: JSON Built by Hand](#broken-vs-fixed-json-built-by-hand)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Install and First Look

```bash
$ sudo apt install jq        # Ubuntu   (macOS: brew install jq)
$ jq --version               # prints e.g. jq-1.7.1
```

A **filter** is the expression that tells jq what to print. The simplest is
`.`, "the whole input". It pretty-prints (shortened here):

```text
$ jq '.' payments.json
{
  "object": "list",
  "has_more": false,
  "data": [
    { "id": "pay_001", "amount": 2500, "currency": "usd", "status": "succeeded",
      "customer": { "id": "cus_A1", "email": "ada@example.com" },
      "metadata": { "order_id": "1001" } },
    { "id": "pay_002", "amount": 990, "currency": "usd", "status": "failed", ... },
    { "id": "pay_003", "amount": 15000, "currency": "eur", "status": "succeeded", ... }
  ]
}
```

All examples below use this file. Always put the filter in **single quotes**,
so the shell does not touch `"`, `|` or `$`.

---

## Fields, Nested Fields and Arrays

`.name` reads a field. Chain them to go deeper. A missing field is not an
error — jq prints `null`:

```text
$ jq '.has_more' payments.json
false
$ jq '.data[0].customer.email' payments.json
"ada@example.com"
$ jq '.data[1].metadata.order_id' payments.json
null
$ jq -c '.data[0] | keys' payments.json
["amount","currency","customer","id","metadata","status"]
```

`keys` lists field names. `|` inside a filter works like a shell pipe. `-c`
(`--compact-output`) prints each result on one line.

For arrays: `.data[0]` is the first element, `.data[-1]` the last, `.data[]`
every element one after another, and `.data | length` the count (`3`).

```text
$ jq '.data[].id' payments.json
"pay_001"
"pay_002"
"pay_003"
```

`.data[].id` means "for each element of `data`, print its `id`".

---

## Filtering with select()

`select(condition)` keeps only the elements where the condition is true:

```text
$ jq '.data[] | select(.status == "failed") | .id' payments.json
"pay_002"
$ jq '.data[] | select(.amount > 1000) | .id' payments.json
"pay_001"
"pay_003"
```

Comparisons: `==`, `!=`, `>`, `<`, `>=`, `<=`, joined with `and` / `or`:
`select(.status == "succeeded" and .currency == "usd")`. The filter is in
single quotes; strings inside it, like `"failed"`, in double quotes.

---

## Reshaping: Objects, map and Defaults

`{ }` builds a smaller object. `{id, amount}` is short for
`{id: .id, amount: .amount}`:

```text
$ jq -c '.data[] | {id, email: .customer.email}' payments.json
{"id":"pay_001","email":"ada@example.com"}
{"id":"pay_002","email":"bob@example.com"}
{"id":"pay_003","email":"chen@example.com"}
```

`map(f)` applies `f` to every element and keeps the array; `add` sums it.
`//` gives a default when a value is `null` or missing, and `"\(...)"` puts a
value inside a string:

```text
$ jq '.data | map(.amount) | add' payments.json
18490
$ jq -r '.data[] | "\(.id) \(.metadata.order_id // "none")"' payments.json
pay_001 1001
pay_002 none
pay_003 1003
```

---

## Raw Output: -r

jq prints strings **with** quotes, because that is valid JSON. In scripts you
want bare text. `-r` (`--raw-output`) removes the quotes:

```text
$ jq -r '.data[0].customer.email' payments.json
ada@example.com
$ jq -r '.data[] | [.id, .status, .amount] | @tsv' payments.json
pay_001	succeeded	2500
pay_002	failed	990
pay_003	succeeded	15000
```

`@tsv` turns an array into one tab-separated line, ready for `sort` or `cut`.

---

## curl into jq, and Saving to a Variable

Pipe the body into jq, with `-sS` so the progress meter does not clutter the
screen (`curl -sS https://api.github.com/users/octocat | jq -r '.login'`).
Save a value in a shell variable with `$( )`:

```bash
$ FAILED_ID=$(curl -sS -H "Authorization: Bearer $API_TOKEN" \
    'https://api.example.com/v1/payments?limit=10' \
    | jq -r '.data[] | select(.status == "failed") | .id')
$ echo "$FAILED_ID"
pay_002
```

If the response is **not** JSON (say, an HTML error page), jq says so:

```text
$ curl -sS https://api.example.com/v1/payments | jq .
jq: parse error: Invalid numeric literal at line 1, column 10
```

It means "this is not JSON". Run the curl with `-i` and no jq to see it.

---

## Building JSON with jq -n --arg

`-n` (`--null-input`) means "read no input; build from nothing". `--arg name
value` makes a jq variable `$name` holding a **string**; `--argjson` takes a
number, `true`/`false` or JSON. jq escapes quotes and special characters:

```text
$ jq -nc --arg email "$CUSTOMER_EMAIL" --argjson amount 2500 '{email: $email, amount: $amount}'
{"email":"ada@example.com","amount":2500}
```

Pipe it into curl; `--json @-` reads the body from stdin:

```bash
$ jq -n --arg to '+15550100' --arg body 'Order #1001 shipped' '{to: $to, body: $body}' \
  | curl -sS --json @- https://api.example.com/v1/messages
```

Inside the filter, `$to` is a **jq** variable; the single quotes keep the
shell away from it.

---

## BROKEN vs FIXED: JSON Built by Hand

```bash
# ❌ BROKEN — the quotes inside the message break the JSON
MSG='He said "hi" & left'
curl --json "{\"text\":\"$MSG\"}" https://api.example.com/v1/notes
# sends {"text":"He said "hi" & left"}  → 400 Bad Request
```

```bash
# ✅ FIXED — jq escapes the value
jq -nc --arg text "$MSG" '{text: $text}' | curl -sS --json @- https://api.example.com/v1/notes
# sends {"text":"He said \"hi\" & left"}
```

If an AI glues JSON with `\"` and `$VAR`, ask for `jq -n --arg` instead.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Filter in double quotes | Shell expands `$` and eats `"` | Single quotes around the filter |
| Using a quoted value in a script | `"pay_002"` is not `pay_002` | `jq -r` |
| `.data.id` when `data` is an array | Error: `Cannot index array with string "id"` | `.data[].id` or `.data[0].id` |
| Trusting `null` as "no data" | A typo in a field name also gives `null` | Check names with `keys` |
| Building JSON with string glue | Quotes in values break it | `jq -n --arg` |
| Piping without checking the response | HTML error page → parse error | Look with `curl -i` first |

---

## Questions to Test Yourself

1. What is the difference between `jq '.name'` and `jq -r '.name'`?
2. Write a filter that prints the `email` of every customer in `payments.json`.
3. Write a filter that prints only the payments whose `currency` is `"eur"`.
4. jq says `parse error: Invalid numeric literal`. What does that tell you?
5. Why is `jq -n --arg` safer than `"{\"name\":\"$NAME\"}"`?
6. What does `.metadata.order_id // "none"` do?

---

## Related

- Previous: [Authentication and API Keys](03-authentication-and-api-keys.md)
- Next: [Debugging API Calls](05-debugging-api-calls.md)
- [Sending Data and Headers](02-sending-data-and-headers.md) — `--json @-`.
- [Pipes, Redirection and Exit Codes](../01-terminal-basics/03-pipes-redirection-and-exit-codes.md)
- [Text Tools: grep, sed, awk](../06-everyday-dev-tools/04-text-tools-grep-sed-awk.md)
  — for text that is not JSON.
- [Logs, Disks and Debugging — Part 1](../../linux-and-deployment/01-linux-essentials/05-logs-disks-and-debugging-part-1.md)
  — jq on JSON logs.
- Official manual: `man jq`, or [jqlang.org/manual](https://jqlang.org/manual/).
