# Security of AI-Generated Code

You ask the agent for `GET /invoices/:id`. It writes a clean controller and a
passing test. Any logged-in user of any company can now read any invoice by
changing the number in the URL; the test only checks the owner's own invoice.

AI code does not invent new kinds of vulnerability. It reproduces the old ones
quickly, in code that looks reviewed. This file is the security pass for every
agent diff; the deep explanations live elsewhere in this repo, linked below.

> **📌 In one line:** agents write the classic bugs (missing authorization,
> injection, leaked secrets, insecure defaults) plus one new one, invented
> package names, so review every diff for them and verify every new
> dependency before it is installed.

## Table of Contents

1. [Why Agent Code Has Security Holes](#why-agent-code-has-security-holes)
2. [Missing Authorization Checks](#missing-authorization-checks)
3. [Injection](#injection)
4. [Secrets in Code](#secrets-in-code)
5. [Insecure Defaults](#insecure-defaults)
6. [Slopsquatting: Packages That Should Not Exist](#slopsquatting-packages-that-should-not-exist)
7. [Verifying a New Dependency](#verifying-a-new-dependency)
8. [A Security Pass on Every Agent Diff](#a-security-pass-on-every-agent-diff)
9. [Common Mistakes](#common-mistakes)
10. [Questions to Test Yourself](#questions-to-test-yourself)
11. [Related](#related)

---

## Why Agent Code Has Security Holes

- **It optimises for "works".** The prompt says "return the invoice"; the
  happy path returns the invoice. Nobody asked "for whom?".
- **It learned from average code.** Public code is full of tutorials that skip
  authorization, string-built SQL and `cors({ origin: '*' })`.
- **It cannot see your threat model.** It does not know `saas-api` is
  multi-tenant, or that `company_id` must come from the session.
- **Its tests share its blind spots.** If it never thought of another
  company's user, neither will its tests.

This file covers the code an agent **writes**. Attacks on the agent itself
(instructions hidden in files, issues or web pages) are in
[Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md).

---

## Missing Authorization Checks

The most damaging bug in agent-written APIs: **IDOR** / **BOLA** (Insecure
Direct Object Reference / Broken Object Level Authorization). The code checks
that *someone* is logged in, not that *this* user may see *this* record.

```ts
// ❌ BROKEN - authenticated, but any user can read any company's invoice
async show({ params }: HttpContext) {
  return Invoice.findOrFail(params.id)
}
```

```ts
// ✅ FIXED - the company comes from the session and is part of the query
async show({ params, auth }: HttpContext) {
  const user = auth.getUserOrFail()
  return Invoice.query()
    .where('id', params.id)
    .where('company_id', user.companyId)
    .firstOrFail()                // 404 for other companies' invoices
}
```

**Review it:** for every endpoint ask "what stops company 1's user touching
company 2's data?" and point at the line; require a test where another
company's user gets a 404. Full explanation:
[Authentication vs Authorization](../../backend-fundamentals/06-authorization/01-authn-vs-authz.md#broken-object-level-authorization-bola--idor)
and [Multi-Tenancy — Part 2](../../backend-fundamentals/06-authorization/03-ownership-abac-and-multi-tenancy-part-2.md).

---

## Injection

Agents use the ORM safely; the risk is raw SQL for search, reports or "speed":

```ts
// ❌ BROKEN - the search term becomes part of the SQL
const rows = await db.rawQuery(`SELECT * FROM tasks WHERE title ILIKE '%${q}%'`)

// ✅ FIXED - bindings keep it data; and the tenant scope is there too
const rows = await db.rawQuery(
  'SELECT * FROM tasks WHERE company_id = ? AND title ILIKE ?',
  [user.companyId, `%${q}%`]
)
```

**Review it:** search the diff for `rawQuery`, `raw(`, template strings near
SQL, `exec(`/`spawn(` with user input, and file paths built from request data.
Full explanation: [Injection Attacks — Part 1](../../backend-fundamentals/11-api-security/02-injection-attacks-part-1.md)
and [Part 2](../../backend-fundamentals/11-api-security/02-injection-attacks-part-2.md).

---

## Secrets in Code

To "make it work", an agent may hard-code a key it saw in an error, a fixture
or a file it was allowed to read:

```ts
// ❌ BROKEN - a real key as a fallback, now in git history forever
const stripe = new Stripe(env.get('STRIPE_SECRET_KEY') ?? 'sk_live_51H...')
```

```ts
// ✅ FIXED - no fallback; startup validation fails loudly if it is missing
const stripe = new Stripe(env.get('STRIPE_SECRET_KEY'))
```

**Review it:** look for keys, tokens and connection strings in code, tests,
fixtures and docs. Keep secrets out of the agent's reach: a `CLAUDE.md` rule
*and* a deny rule on `.env`
([Project Memory](../03-prompting-and-context/03-project-memory-with-claude-md.md#claudemd-skill-or-hook)).
If one leaked, rotate it: [Secrets and Configuration — Part 1](../../backend-fundamentals/11-api-security/05-secrets-and-configuration-part-1.md).

---

## Insecure Defaults

Agents pick settings that make an error go away, and open a hole:

| What the agent writes | Why it is dangerous | What to use | Read more |
|---|---|---|---|
| CORS that allows every origin with credentials | Any site can call your API as the user | An explicit list of origins | [CORS](../../backend-fundamentals/11-api-security/03-cors.md) |
| `Math.random()` for reset tokens or invite codes | Predictable | `crypto.randomBytes` / `randomUUID` | [Randomness, Tokens and IDs](../../cybersecurity/02-cryptography-for-engineers/03-randomness-tokens-and-ids.md) |
| `Invoice.create(request.all())` | The client can set `company_id` or `status` | A validator that picks allowed fields | [OWASP Top 10 for APIs](../../backend-fundamentals/11-api-security/01-owasp-top-10-for-apis.md) |
| `rejectUnauthorized: false` to fix a TLS error | Turns off certificate checks | Fix the certificate or CA config | [PKI and Certificates](../../cybersecurity/02-cryptography-for-engineers/04-pki-certificates-and-mtls.md) |
| Tokens or sessions with no expiry | A stolen token works forever | Short expiry plus rotation | [JWT — Part 1](../../backend-fundamentals/05-authentication/04-jwt-part-1.md) |
| Logging the whole request body | Passwords and tokens end up in logs | Log IDs, redact secrets | [Security Logging](../../cybersecurity/06-detection-and-response/01-security-logging-and-monitoring-part-1.md) |

---

## Slopsquatting: Packages That Should Not Exist

Models sometimes suggest packages that **do not exist**, with names that sound
right, like `lucid-soft-delete-helper` (made up for this example). They tend
to repeat the *same* invented names, so an attacker can register one on npm
with a malicious install script and wait for an agent, or a developer copying
from a chatbot, to install it.

This is **slopsquatting**: typosquatting (registering a near-miss of a real
name) applied to names AI made up. Classic forms and real incidents:
[Your Dependencies Are Your Code](../../cybersecurity/04-supply-chain-and-dependencies/01-your-dependencies-are-your-code.md#how-it-goes-wrong-five-real-patterns).

An agent makes it worse: **it can run `npm install` itself**, and install
scripts run at once with your user's permissions. Two cheap defences:

- A `CLAUDE.md` rule: "never add an npm dependency without asking me first".
- A permission rule that makes `Bash(npm install *)` *ask* every time,
  instead of being auto-approved (syntax in
  [Settings and Permission Rules](../06-customising-your-agent/01-settings-and-permission-rules.md)).

---

## Verifying a New Dependency

When the agent wants to add a package, check it before it is installed:

```text
$ npm view lucid-soft-delete-helper
npm error code E404              ← does not exist: the name was invented
```

```text
$ npm view bullmq name version repository.url time.created maintainers
$ npm view bullmq scripts        # any preinstall / install / postinstall?
$ curl -s https://api.npmjs.org/downloads/point/last-week/bullmq
```

(Output varies; run these yourself.) What you are checking:

| Check | Red flag |
|---|---|
| Does it exist? | `E404`: the model invented it. Do not "find something close" |
| Is the name exactly right? | It differs from the name in the project's own docs by a letter, a dash or a scope |
| Repository | Missing, or the GitHub repo does not link back to this npm package |
| Age (`time.created`) | Created days ago, for something that "everyone uses" |
| Downloads | Very low for a supposedly popular library. High is not proof of safety |
| Install scripts | A small utility that runs `postinstall` |
| Do you need it at all? | Three lines of code, or a helper `saas-api` already has |

Full checklist: [Choosing a Dependency](../../cybersecurity/04-supply-chain-and-dependencies/01-your-dependencies-are-your-code.md#choosing-a-dependency);
and [why not a version published an hour ago](../../cybersecurity/04-supply-chain-and-dependencies/02-scanning-and-updating-part-2.md#do-not-take-a-version-published-an-hour-ago).

---

## A Security Pass on Every Agent Diff

Five minutes, after the normal review from [The Review Mindset](01-the-review-mindset.md):

1. **Every endpoint:** where is the authorization check? Tenant scope in the query?
2. **Every query:** any raw SQL or string building?
3. **Every input:** validated, with allowed fields picked explicitly?
4. **`package.json` and lockfile:** any new dependency? Verified as above?
5. **Secrets and config:** keys, tokens, URLs, CORS, TLS, logging?
6. **Tests:** is there one that proves the *denied* case?

`/security-review` in Claude Code reviews pending changes for security: an
extra pair of eyes, not the pass itself. For risky PRs, use the checklist in
[Testing Your Own App](../../cybersecurity/06-detection-and-response/03-testing-your-own-app.md#a-review-checklist-for-risky-prs).

> **⚠️ Warning:** "the agent wrote it" is no answer in an incident review.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Trusting that a passing test covers security | Agent tests check the happy path | Require a test for the denied case |
| Letting the agent `npm install` freely | Invented or malicious packages run install scripts at once | Ask first; verify with `npm view` |
| Searching for "something close" to a 404 package | That is how typosquats get installed | Use the package the official docs name |
| Approving `request.all()` into a model | Mass assignment of `company_id` | Validators that pick fields |
| Treating `/security-review` as the review | It misses context and business rules | Your own security pass, plus it |

---

## Questions to Test Yourself

1. The agent wrote `Invoice.findOrFail(params.id)` in a `show` action and a
   test where the owner fetches their invoice. What test is missing?
2. The agent wants `npm install adonis-invoice-pdf-pro`. List your checks.
3. What is slopsquatting, and why do agents make it more dangerous?
4. Name three insecure defaults an agent might choose to "fix" an error, and
   what you would use instead.
5. Where do attacks on the agent itself fit, and which file covers them?
6. Why is a key used as a fallback value a leak even if `.env` is set?

---

## Related

- [How AI Code Goes Wrong](02-how-ai-code-goes-wrong.md) — the general modes.
- [Prompt Injection and Agent Security](../07-advanced/03-prompt-injection-and-agent-security.md)
  — attacks on the agent, not its code.
- [Authorization](../../backend-fundamentals/06-authorization/) and
  [API Security](../../backend-fundamentals/11-api-security/) — the
  fundamentals this file summarises.
- [Supply Chain and Dependencies](../../cybersecurity/04-supply-chain-and-dependencies/)
  — lockfiles, scanning and securing the pipeline.
- [Threat Modeling — Part 1](../../cybersecurity/01-security-mindset/02-threat-modeling-part-1.md)
  — thirty minutes that tell you where to look.
