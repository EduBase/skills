---
name: edubase-mcp-setup
description: >
  Guides setup and first use of the EduBase MCP server — the integration that connects Claude,
  ChatGPT and other AI assistants to the EduBase e-learning platform. Use this skill when the user
  asks how to connect, install, or configure EduBase in an AI assistant or MCP client; when the
  EduBase consent screen or sign-in fails; when they want to make the connection read-only, limit
  its tools, switch EduBase account, or revoke access; when they ask for EduBase API credentials
  (App ID, Secret key, Bearer token) or want to run the MCP server themselves; or when they want to
  check that the connection works and which EduBase account it uses.
---

# EduBase MCP Server — Setup & First Use

The EduBase MCP server connects an AI assistant to an EduBase account. Once connected, the agent
can create questions, build Quiz sets and Exams, manage users and classes, and read results, always
within the permissions of that account.

---

## Step 1 — Pick the connection

| Situation | Use |
|-----------|-----|
| Claude, ChatGPT, Claude Code, or any client supporting remote MCP servers with OAuth | **Hosted server** (Step 2) — the default |
| The client only runs local MCP servers, or the server has to run on the user's own machine or network | **Self-hosted server** → `references/self-hosting.md` |

Always start with the hosted server: nothing to install and no keys to copy. Do not send the user
to create API credentials unless they need the self-hosted route.

**Address:** `https://www.edubase.net/mcp` on the shared cloud. An organization with its own EduBase
domain uses that instead, e.g. `https://yourcompany.edubase.net/mcp`. If unsure, ask which address
the user sees in the browser when they use EduBase.

---

## Step 2 — Connect to the hosted server

### Claude, ChatGPT and other assistants

1. In the assistant's settings, find where custom connectors (MCP servers) are added.
2. Add a connector named *EduBase* with the address above. Leave authentication on **OAuth**; leave
   client ID and secret empty.
3. Choose **Connect**. The assistant opens EduBase in the browser.
4. Sign in to EduBase if needed, then approve the connection (Step 3).

In a company workspace of the assistant, an administrator may have to add or allow the connector.

### Claude Code

```bash
claude mcp add --transport http edubase https://www.edubase.net/mcp
```

Then run `/mcp` in a session, choose **edubase** and authenticate in the browser.

---

## Step 3 — Approve on the consent screen

EduBase shows which assistant asks for access, which EduBase account it will act as, and what it can
do. Tell the user to check two things before approving:

- **The account.** The **Authorize** button carries the name of the signed-in account. To use another
  one, choose **Log out** under the box and start the connection again from the assistant.
- **The return address** at the bottom (e.g. `claude.ai`). If it is not the assistant they started
  from, choose **Reject**.

Approving creates an integration named **MCP -** plus the assistant's name (e.g. *MCP - Claude*). If
the assistant already had access, the screen says **Update the previous integration** instead.

The user approves this themselves. Never ask for their EduBase password.

---

## Step 4 — Verify

Call `edubase_get_user_me`. It returns the connected account: its name, whether it is active, and
whether it is a generated exam account. Tell the user which account is connected.

- **Expected name** → the connection works.
- **Someone else's name** → it was approved while signed in to another account. Revoke it (see below)
  and connect again.
- **No `edubase_*` tools** → the connector is not connected or not switched on in this conversation.

`edubase_mcp_server_version` returns the version of the server, useful for support requests.

---

## Limit what the assistant can do

Options go into the connector's address and can be combined:

| Option | Effect |
|--------|--------|
| `?read_only=true` | Only the tools that read data |
| `?toolsets=exams,results` | Only the listed toolsets |
| `?tool_search=true` | Lists a few tools and finds the rest on demand |

Example, read-only compliance reporting:
`https://www.edubase.net/mcp?toolsets=organizations&read_only=true`

In a terminal, put the address in quotes, since `&` and `?` have a meaning in most shells.

**Toolsets:** `questions`, `quizzes`, `exams`, `results`, `users`, `classes`, `organizations`,
`integrations`, `tags`, `permissions`, `metrics`. The `files` toolset is always on.

**Tool search** is for clients that load every tool definition into the model's context. Claude Code
and the Claude apps already search tools on demand, so they do not need it. With it on, find a tool
with `edubase_search_tools`, then run it with `edubase_execute_read`, `edubase_execute_write` or
`edubase_execute_destructive`. The most common read tools stay directly callable.

Clients that can send custom headers may use `EduBase-Mcp-ReadOnly: true`, `EduBase-Mcp-Toolsets`
and `EduBase-Mcp-Tool-Search: true` instead.

---

## What the connection can and cannot do

- It acts **as the user who approved it**, with exactly their permissions.
- Changes that cannot be undone (deleting, transferring ownership, new exam rounds, key rotation) are
  confirmed with the user first. Some clients show the server's own confirmation, but not all support
  it, so ask in the conversation as well.
- Questions created through it are marked as AI-generated and wait for an educator's review.

---

## Disconnect or switch account

1. In EduBase, open **Integrations**.
2. Open the **MCP -** integration of the assistant.
3. Choose **revoke consent**. Access ends immediately.

Removing the connector in the assistant alone does **not** revoke access in EduBase. To switch
account, revoke, sign in to EduBase with the other account, then connect again.

---

## Troubleshooting

| Symptom | What to do |
|---------|------------|
| **OAuth integration is not available for you.** | The feature is off for this account. Ask the organization's EduBase administrator or info@edubase.net |
| **The authorization request is invalid.** | Start the connection again from the assistant, not from an old browser tab |
| The account page opens instead of the consent screen | The request expired (after 10 minutes). Start again from the assistant |
| The assistant cannot find content the user sees in EduBase | Check the account with `edubase_get_user_me`, then the `toolsets` in the address |
| Tools that create or delete are missing | `read_only=true` or `toolsets` in the address, or a limit set by the server's operator |
| The assistant has no place to add a connector | An administrator has to allow it, or the client needs the self-hosted route |
| Errors with an App ID, Secret key, `npx` or Docker | See `references/self-hosting.md` |

---

## First use

Suggest a small read-only request first, e.g. "What exams do I have, and when do they close?".

The hierarchy behind most requests: **Questions** are collected into **Quiz sets**, and an **Exam** is
a scheduled instance of one Quiz set, assigned to users.

All date-times sent to and returned by the tools are **UTC**. Convert from and to the user's time zone.

Related skills: `edubase-question-creator` (questions), `edubase-quiz-and-exam-builder` (Quiz sets and
Exams), `edubase-exam-journeys` (learning paths).

**Sources:** [Connect an assistant](https://help.edubase.net/ai/mcp-connect/) ·
[What an assistant can do](https://help.edubase.net/ai/mcp-security/) ·
[EduBase MCP on GitHub](https://github.com/EduBase/MCP) ·
[Developer documentation](https://developer.edubase.net)
