# Running the EduBase MCP Server Yourself

Use this only when the hosted server (`https://www.edubase.net/mcp`) does not fit: the client runs
local MCP servers only, or the server has to stay on the user's machine or network.

## Table of Contents
1. [Get API credentials](#get-api-credentials)
2. [Run it locally](#run-it-locally)
3. [Connect to a remote server with a Bearer token](#connect-to-a-remote-server-with-a-bearer-token)
4. [Host it for others](#host-it-for-others)
5. [Environment variables](#environment-variables)
6. [Troubleshooting](#troubleshooting)

---

## Get API credentials

1. In EduBase, open **Integrations** and add an integration.
2. Choose the type **MCP** and give it a name (e.g. *Claude*). An existing **EduBase API** integration
   works too.
3. Optionally set a **Key validity**. An expired key stops the connection until it is rotated.
4. Choose **Add**, then open the integration. Its window shows:

| In EduBase | Environment variable |
|------------|----------------------|
| **API URL** | `EDUBASE_API_URL` |
| **App ID** | `EDUBASE_API_APP` |
| **Secret key** | `EDUBASE_API_KEY` |

The values stay available there, so they can be copied again later. The window also has the
ready-made **Bearer token**.

**"This feature is currently not available in your account!"** Choose **enter the code** and use the
activation code `MCPGITHUB`, or ask for access at info@edubase.net.

**Treat the Secret key as a password.** Give the user the configuration with placeholders and let them
fill it in. Do not ask them to paste the key into the conversation. If it was exposed, rotate it:
edit the integration → **Admin settings** → **Invalidate and rotate current secret key**.

The API URL is `https://www.edubase.net/api` on the shared cloud, or `https://<domain>/api` on a
dedicated instance.

---

## Run it locally

### Claude Desktop with Node.js

```json
{
  "mcpServers": {
    "edubase": {
      "command": "npx",
      "args": ["-y", "@edubase/mcp"],
      "env": {
        "EDUBASE_API_URL": "https://www.edubase.net/api",
        "EDUBASE_API_APP": "<YOUR_APP_ID>",
        "EDUBASE_API_KEY": "<YOUR_SECRET_KEY>"
      }
    }
  }
}
```

### Claude Desktop with Docker

```json
{
  "mcpServers": {
    "edubase": {
      "command": "docker",
      "args": [
        "run", "-i", "--rm",
        "-e", "EDUBASE_API_URL",
        "-e", "EDUBASE_API_APP",
        "-e", "EDUBASE_API_KEY",
        "edubase/mcp"
      ],
      "env": {
        "EDUBASE_API_URL": "https://www.edubase.net/api",
        "EDUBASE_API_APP": "<YOUR_APP_ID>",
        "EDUBASE_API_KEY": "<YOUR_SECRET_KEY>"
      }
    }
  }
}
```

The image is also published as `ghcr.io/edubase/mcp`.

### Where the configuration goes

In Claude Desktop: **Settings → Developer → Edit Config**, which opens `claude_desktop_config.json`:

- **macOS:** `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows:** `%APPDATA%\Claude\claude_desktop_config.json`

If the file already lists other servers, **merge** the `"edubase"` block into the existing
`"mcpServers"` object. Then quit Claude Desktop fully and open it again.

### Claude Code

```bash
claude mcp add edubase -e EDUBASE_API_URL=https://www.edubase.net/api -e EDUBASE_API_APP=<YOUR_APP_ID> -e EDUBASE_API_KEY=<YOUR_SECRET_KEY> -- npx -y @edubase/mcp
```

### Smithery

```bash
npx -y @smithery/cli install @EduBase/MCP --client claude
```

---

## Connect to a remote server with a Bearer token

For clients that cannot sign in with OAuth, send the credentials as a Bearer token. The token is the
base64 encoding of `APP_ID:SECRET_KEY`, or the ready-made one from the integration's window.

```json
{
  "mcpServers": {
    "edubase": {
      "command": "npx",
      "args": [
        "-y",
        "mcp-remote",
        "https://www.edubase.net/mcp",
        "--header",
        "Authorization: Bearer <YOUR_BEARER_TOKEN>"
      ]
    }
  }
}
```

---

## Host it for others

Start the server with `EDUBASE_STREAMABLE_HTTP_MODE=true`. It listens on port 3000 unless
`EDUBASE_HTTP_PORT` says otherwise. Always put it behind HTTPS.

| Client authentication | How | Use |
|-----------------------|-----|-----|
| OAuth 2.1 | `EDUBASE_OAUTH=true`; users approve on the EduBase consent screen | Production |
| Bearer token | Each client sends its own token | Production |
| None | Everyone shares the server's `EDUBASE_API_APP` and `EDUBASE_API_KEY` | Testing or a closed network only |

---

## Environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `EDUBASE_API_URL` | `https://www.edubase.net/api` | Base API URL, ending in `/api` |
| `EDUBASE_API_APP`, `EDUBASE_API_KEY` | — | App ID and Secret key. Required, unless clients of an HTTP server authenticate themselves |
| `EDUBASE_READONLY` | `false` | `true` exposes only the tools that read data |
| `EDUBASE_TOOLSETS` | `all` | Comma-separated toolsets to expose |
| `EDUBASE_TOOL_SEARCH` | `false` | `true` lists a few tools and finds the rest on demand |
| `EDUBASE_ELICITATION` | `true` | Asks the user to confirm changes that cannot be undone, if the client supports it |
| `EDUBASE_OUTPUT_SCHEMAS` | `fields` | `off` / `fields` / `on`: how much of the output schemas is listed |
| `EDUBASE_CONTENT_RESOURCES` | `true` | Lists the account's Exams and Quiz sets as MCP resources |
| `EDUBASE_STREAMABLE_HTTP_MODE` | `false` | `true` starts an HTTP server with streamable HTTP transport |
| `EDUBASE_SSE_MODE` | `false` | `true` starts an HTTP server with SSE transport |
| `EDUBASE_HTTP_PORT` | `3000` | Port of the HTTP server |
| `EDUBASE_OAUTH` | `false` | `true` requires OAuth 2.1 sign-in on the streamable HTTP server |
| `EDUBASE_OAUTH_AUTHORIZATION_SERVER` | from the API URL | Public URL of the EduBase instance handling the sign-in |
| `EDUBASE_OAUTH_RESOURCE_URL` | from the API URL | Public URL of this MCP server |
| `EDUBASE_FILEBIN_ALLOWED_HOSTS` | any public host | Hosts the file upload tool may send files to |
| `EDUBASE_ALLOW_PRIVATE_NETWORK` | `false` | `true` lets the file upload tool of an HTTP server reach private addresses |

What the server switches off cannot be switched on again by a client. The toolset names are listed in
the main skill. `EDUBASE_DYNAMIC_TOOLSETS` is no longer supported: remove it, and use
`EDUBASE_TOOL_SEARCH` to keep the tool list small.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---------|--------------|-----|
| No EduBase tools visible | Config not saved, or the client not restarted | Save, quit the client fully and reopen it |
| `edubase_get_user_me` returns an error | Wrong or expired credentials | Compare them with the integration's window; rotate an expired key |
| API URL error | Wrong format | It has to end in `/api`, e.g. `https://www.edubase.net/api` |
| `node: bad option: -y` | The config runs `node` instead of `npx` | Set `"command": "npx"` |
| Docker: server not found | Docker is not running | Start Docker first |
| Some tools are missing | Toolset or read-only filter | Check `EDUBASE_TOOLSETS` and `EDUBASE_READONLY` |
| Warning about `EDUBASE_DYNAMIC_TOOLSETS` | No longer supported | Remove it, or use `EDUBASE_TOOL_SEARCH=true` |

**Sources:** [Run the MCP server yourself](https://help.edubase.net/ai/mcp-self-host/) ·
[The REST API](https://help.edubase.net/integrations/api/) ·
[EduBase MCP on GitHub](https://github.com/EduBase/MCP)
