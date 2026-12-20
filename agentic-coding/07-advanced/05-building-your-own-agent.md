# Building Your Own Agent

Your test summary script from [file 02](02-headless-mode-and-ci.md) works.
Now the team wants more: run it after every nightly build, post the summary to
the team channel, and link each failure to the file that probably caused it.
You could keep stacking bash around `claude -p`. Or you could write a small
program that *is* an agent.

This file opens the box. Your career roadmap explicitly parks "AI agents" as a
field of study for now ([career-roadmap.md](../../doc/career-roadmap.md#priority-order-what-not-to-study-yet)),
so treat it as an **introduction**: enough to understand what every agent is
doing underneath, and to recognise when building one is the right call. It is
not a course in agent engineering.

> **📌 In one line:** every agent is the same loop — the model asks for a
> tool, your code runs it and sends back the result, repeat until done — and
> the Agent SDK gives you Claude Code's version of that loop as a library.

## Table of Contents
1. [The Raw Idea: The Tool Loop](#the-raw-idea-the-tool-loop)
2. [What the Loop Leaves Out](#what-the-loop-leaves-out)
3. [The Agent SDK](#the-agent-sdk)
4. [A Minimal Agent for saas-api](#a-minimal-agent-for-saas-api)
5. [When Building Your Own Is Worth It](#when-building-your-own-is-worth-it)
6. [Common Mistakes](#common-mistakes)
7. [Questions to Test Yourself](#questions-to-test-yourself)
8. [Related](#related)

---

## The Raw Idea: The Tool Loop

At the bottom of every coding agent is a model API that supports **tool use**
(Part 1, [The Agent Loop and Tools](../01-foundations/03-the-agent-loop-and-tools.md)).
With the Messages API it works like this:

1. Your program sends the conversation plus a list of **tools** it is willing
   to run — each with a name, a description, and the shape of its input.
2. The model replies. Either it answers in text (done), or it includes a
   **`tool_use`** block: "call `read_file` with `{ path: 'test-output.txt' }`".
3. **Your code** runs that tool. The model never touches your disk; it only
   asks.
4. Your program sends the output back as a **`tool_result`**, appended to the
   conversation, and calls the model again.
5. Repeat until the model answers without asking for a tool.

```mermaid
sequenceDiagram
    participant P as Your program
    participant M as Model (Messages API)
    participant T as Your tools (files, shell)
    P->>M: messages + tool definitions
    M-->>P: tool_use: read_file("test-output.txt")
    P->>T: run read_file
    T-->>P: file contents
    P->>M: messages + tool_result
    M-->>P: tool_use: grep("computeTotal")
    P->>T: run grep
    T-->>P: matches
    P->>M: messages + tool_result
    M-->>P: final text answer (no tool_use)
```

In pseudo-code, the whole idea fits in a few lines:

```text
messages = [ user: "summarise failing tests in test-output.txt" ]
loop:
    reply = model(messages, tools)
    messages.append(reply)
    if reply has no tool_use:  print(reply.text); stop
    for each tool_use in reply:
        output = run_tool(tool_use.name, tool_use.input)   # YOUR code decides
        messages.append(tool_result(tool_use.id, output))
```

That is an agent. "Model + tools + loop" from Part 1 is not a metaphor; it is
this `loop:` block. Notice line by line what it implies: the whole `messages`
list is re-sent every iteration (the cost mechanism from
[file 04](04-cost-models-and-limits.md)), and `run_tool` runs whatever the model
asks for unless your code says no (the security problem from
[file 03](03-prompt-injection-and-agent-security.md)).

---

## What the Loop Leaves Out

Writing the loop is an afternoon. Writing it **well** is the hard part, and it
is what you get for free from Claude Code or the SDK:

| Concern | In your own raw loop, you must build |
|---|---|
| Stopping | A turn limit, a budget limit, detection of "going in circles" |
| Permissions | Which tools run freely, which need approval, which are refused |
| Good tools | Reading, searching and editing files reliably; running shell commands safely |
| Errors | Returning a failed tool's error to the model so it can recover |
| Context | Trimming or summarising when the conversation grows too big |
| Observability | Logging every tool call so you can see what it did |

> **💡 Tip:** writing the raw loop once, against a toy tool like "get the
> current time", is a good learning exercise. Shipping your own raw loop to do
> real work in your repo is usually not worth it.

---

## The Agent SDK

The **Claude Agent SDK** is the loop, the built-in tools and the permission
system behind Claude Code, packaged as a library for TypeScript and Python.
At the time of writing (2026):

```bash
npm install @anthropic-ai/claude-agent-sdk     # Node 18.14+
```

- Built-in tools: `Read`, `Write`, `Edit`, `Bash`, `Glob`, `Grep`,
  `WebSearch`, `WebFetch`.
- It needs `ANTHROPIC_API_KEY` in the environment, and it **does not load
  `.env`** for you. API usage is billed per token.
- If you build a product for other people on it, it must use API-key
  authentication, not a claude.ai login.
- Python is `pip install claude-agent-sdk` (Python 3.10+), with the same
  `query` idea.

Read the [Agent SDK overview](https://code.claude.com/docs/en/agent-sdk/overview)
and [quickstart](https://code.claude.com/docs/en/agent-sdk/quickstart) before
going beyond this file; the API surface moves.

---

## A Minimal Agent for saas-api

Goal: read the test output, look at the relevant code, and summarise failures.
Read-only. Save it as `scripts/agent/summarise-failures.ts`:

```ts
import { query } from "@anthropic-ai/claude-agent-sdk";

// Run from the saas-api root, after: npm test > test-output.txt 2>&1
const prompt = `Read test-output.txt. For each failing test, give the test file,
the test name, and the most likely cause in one line. If the log is not enough,
read the test and the code it calls. Do not change any files.`;

for await (const message of query({
  prompt,
  options: { allowedTools: ["Read", "Glob", "Grep"] },
})) {
  console.log(JSON.stringify(message));
}
```

```text
$ npm test > test-output.txt 2>&1
$ export ANTHROPIC_API_KEY=...        # from your secret store, not a committed file
$ npx tsx scripts/agent/summarise-failures.ts
```

What to notice:

- `query()` runs the whole loop from the previous section. You get a stream of
  **messages** back — the model's text, its tool calls, and a final result.
  Printing them all as JSON is the honest first step: run it once, read the
  shape, then filter for what you need using the message types in the SDK docs.
- `allowedTools` pre-approves `Read`, `Glob` and `Grep`. What happens to a tool
  that is *not* on the list depends on the permission mode and other options,
  so read the SDK's permissions page before your agent touches anything that
  writes. "Do not change any files" in the prompt is a request, not a control.
- The SDK docs' own example is a *fixing* agent:
  `allowedTools: ["Read", "Edit", "Glob"]` with `permissionMode: "acceptEdits"`.
  The moment you allow edits, all of Part 2 applies: a clean branch, and you
  review the diff.

**❌ WEAK:** an agent with `Bash` and `Edit` allowed, a vague prompt ("make the
tests pass"), run nightly, whose changes nobody reads.

**✅ STRONG:** the smallest tool list that does the job, a precise prompt, a
human-readable output, and edits only on a branch that a person reviews. The
rule from the roadmap still holds: **never merge code you cannot explain** —
including code your own agent wrote.

---

## When Building Your Own Is Worth It

Most of the time, it is not. Use the least machinery that does the job:

| You want to… | Use |
|---|---|
| Do a task now, with you in the loop | Interactive Claude Code |
| Run a repeatable task from a script or cron | `claude -p` with caps ([file 02](02-headless-mode-and-ci.md)) |
| React to PRs and issues | The GitHub Action |
| Reuse a workflow inside Claude Code | A skill or subagent ([Part 6](../06-customising-your-agent/)) |
| Put an agent **inside your own program** — custom logic around it, its output feeding other code, running per customer | The Agent SDK |
| Understand how agents work | The raw tool loop, once, as an exercise |

Signs the SDK is justified: the agent is one step in a larger program; you
need to process its messages in code, not read them; or it is part of a
product. Signs it is not: everything you need fits in a `claude -p` call and
twenty lines of bash.

> **📌 Remember:** an agent you build is still an agent. Everything in this
> part — caps, least privilege, prompt injection, secrets, review — applies to
> it, and now *you* are the one who must enforce it.

---

## Common Mistakes

| Mistake | Why it is wrong | Do this instead |
|---|---|---|
| Building a custom agent for a one-off task | Lots of code for something `claude -p` already does | Start with the CLI; build only when it stops fitting |
| Assuming `.env` is loaded | The SDK does not read it; the run fails or uses the wrong key | Export `ANTHROPIC_API_KEY` from your secret store |
| Treating "do not edit" in the prompt as a control | Prompts are requests; permissions are controls | Restrict tools; read the SDK permissions docs |
| Writing your own raw loop for real repo work | Stopping, permissions and errors are the hard part | Use the SDK; write the raw loop only to learn |
| Logging `message` objects to a public CI log | They may contain file contents and secrets the agent read | Log to a private place, or only the final text |
| Diving deep into agent frameworks now | The roadmap parks it; fundamentals pay more today | Learn the loop; return later |

---

## Questions to Test Yourself

1. Describe the tool loop in four steps, using the words `tool_use` and
   `tool_result`. Where does the tool actually run?
2. Looking at the pseudo-code, explain why a long agent session gets more
   expensive per turn.
3. In the raw loop, where exactly would you add a check that refuses
   `rm -rf`? What does the SDK give you instead?
4. Your SDK script fails with an authentication error, but `.env` has the key.
   Why?
5. Give one task where `claude -p` is enough and one where the Agent SDK is
   justified, and say what makes the difference.
6. Why is "Do not change any files" in the prompt not enough to make the
   example agent read-only?

---

## Related

- [The Agent Loop and Tools](../01-foundations/03-the-agent-loop-and-tools.md)
  — the same loop, from the user's side.
- [Headless Mode and CI](02-headless-mode-and-ci.md) — the simpler tool for
  most scripted jobs.
- [Prompt Injection and Agent Security](03-prompt-injection-and-agent-security.md)
  — what your own agent must defend against.
- [Cost Models and Limits](04-cost-models-and-limits.md) — why the loop's
  re-sent messages cost money.
- [Career Roadmap](../../doc/career-roadmap.md#priority-order-what-not-to-study-yet)
  — why this stays an introduction for now.
