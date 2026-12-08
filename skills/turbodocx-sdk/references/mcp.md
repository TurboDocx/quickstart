# TurboDocx MCP Server

The TurboDocx MCP server gives an AI assistant **runtime** access to a TurboDocx organization: draft documents from templates, send for signature with TurboSign, build quotes with TurboQuote, and read templates and fill their variables. No SDK, no code in the user's project.

Use this path when the user wants their **assistant or agent** (Claude.ai, Claude Code, an n8n AI Agent, another MCP client) to work with TurboDocx. Use the SDK phases instead when they want TurboDocx calls **inside their own application code**.

Public guide: https://docs.turbodocx.com/docs/Integrations/Claude-MCP

## Connection facts

- **Server URL:** `https://mcp.turbodocx.com/mcp`
- **Transport:** streamable HTTP
- **Auth:** an `Authorization` header with the value `Bearer YOUR_API_KEY`. Every client connects this way.
- **API key:** a TurboDocx API key, created in **Settings** > **Developers** > **API keys** (https://docs.turbodocx.com/docs/SDKs/#how-to-get-your-credentials). Only administrators can create keys; a non-admin asks an admin in their org. No org ID header is needed.
- **Plan limits:** tool calls count toward the org's API keys' own monthly allowance (separate from the app's), like any API key. With pay-as-you-go on (Settings > Billing and usage), signature sends, quote sends and document generation past it keep going, billed per document up to the spend cap. A refused call says why (for example "reached its monthly spend cap"): tell the user an admin can raise the cap or turn on pay-as-you-go, and don't retry.
- **OAuth sign-in is not available.** Always configure "no sign-in" / no OAuth and send the key as a request header. Because of this, **ChatGPT connectors do not work yet** (they require OAuth); say so if asked.

## Never handle the key yourself

Do not ask the user to paste their API key into the chat, and never write a literal key into a file that may be committed. Either have the user run the command themselves **in a separate terminal** (not through a `!` prefix or any tool you run: those put the command, and the key, into the session transcript), or use the `${TURBODOCX_API_KEY}` environment-variable form below.

## Claude Code

Personal setup (the user runs it, replacing `YOUR_API_KEY`):

```bash
claude mcp add --transport http turbodocx https://mcp.turbodocx.com/mcp --header "Authorization: Bearer YOUR_API_KEY"
```

- Default scope is the current project on this machine only. Add `--scope user` to use it in every project.
- **Never** use `--scope project` with this command: it writes the server, including the key, to `.mcp.json`, which teams usually commit.
- Verify: start Claude Code and run `/mcp`; `turbodocx` should show as connected.

Team setup, no secret in the repo: add this to the project's `.mcp.json` (you may write this file; it holds no key):

```json
{
  "mcpServers": {
    "turbodocx": {
      "type": "http",
      "url": "https://mcp.turbodocx.com/mcp",
      "headers": {
        "Authorization": "Bearer ${TURBODOCX_API_KEY}"
      }
    }
  }
}
```

Each person sets their own key before starting Claude Code:

```bash
export TURBODOCX_API_KEY=YOUR_API_KEY
```

If the variable is unset, Claude Code reports a missing environment variable for `.mcp.json` (or `/mcp` shows the server as failed) and never reaches TurboDocx: fix it by exporting the variable, not by changing the key.

## Claude.ai (web and desktop)

Walk the user through it; you cannot do this for them:

1. Left sidebar > **Plugins** > **Add** (top right) > **Add custom connector**.
2. **Name:** `TurboDocx`. **MCP server URL:** `https://mcp.turbodocx.com/mcp`. Click **Continue**.
3. **Authentication:** select **No sign-in**. Claude warns the server asked for sign-in; that is expected.
4. **Request headers** > **+ Add header**: name `authorization` (lowercase is fine), value `Bearer YOUR_API_KEY` (keep the space after `Bearer`), keep **Required** checked.
5. Leave **Advanced** > **Transport** on **Streamable HTTP**. Click **Add**.
6. Test in a new chat: "What TurboDocx templates do I have?"

Needs a Claude plan that allows custom connectors. Claude never shows the header value again; to change the key, remove the connector and add it again.

## n8n AI Agent

Uses n8n's built-in **MCP Client Tool** node (the TurboDocx community node is not needed):

1. On the **AI Agent** node, add a tool > **MCP Client Tool**.
2. Endpoint `https://mcp.turbodocx.com/mcp`; transport **HTTP Streamable** if asked.
3. **Authentication:** **Bearer Auth**. New credential with the API key only, **without** the word `Bearer` (n8n adds it).
4. **Tools to Include:** **All**, or only what the agent needs (leave out send and void tools for a draft-only agent).
5. Test: "List my TurboDocx templates".

For a single tool call in a workflow step without an agent, use the **MCP Client** node with the same endpoint and credential.

## Other coding agents and editors

Detect the client from the project or the user's words (`.codex/`, `opencode.json`, `.cursor/`, `.vscode/`, `.gemini/`, `.zed/`, Cline, Windsurf) and use its block. Prefer the env-var or password-prompt form where the client has one; where it doesn't, the key sits in plain text in that file, so use the user-level file and say so.

**Why the header matters:** without a valid `Authorization` header the server answers 401 and advertises OAuth metadata, so many clients (OpenCode, Codex, Gemini CLI, Zed, Cursor) start a browser OAuth sign-in. OAuth is not available yet, so a sign-in prompt or "needs authentication" status means the header is missing, the env var is unset in the client's process, or the key is wrong. GUI editors launched from a dock or start menu often don't see shell env vars; launch them from a shell that has `TURBODOCX_API_KEY` exported, or set it system-wide.

### OpenAI Codex (CLI, IDE extension)

`~/.codex/config.toml` (or project `.codex/config.toml` in a trusted project):

```toml
[mcp_servers.turbodocx]
url = "https://mcp.turbodocx.com/mcp"
bearer_token_env_var = "TURBODOCX_API_KEY"
```

`bearer_token_env_var` sends `Authorization: Bearer <value>` and skips Codex's OAuth. `codex mcp add` has no bearer flag, so edit the file. Verify with `/mcp`. If `turbodocx` is missing or errors there, update Codex: older releases needed `experimental_use_rmcp_client = true` for HTTP servers.

### OpenCode

`opencode.json` (project) or the global OpenCode config. Set `"oauth": false`, or OpenCode tries OAuth on remote servers:

```json
{
  "$schema": "https://opencode.ai/config.json",
  "mcp": {
    "servers": {
      "turbodocx": {
        "type": "remote",
        "url": "https://mcp.turbodocx.com/mcp",
        "oauth": false,
        "headers": { "Authorization": "Bearer {env:TURBODOCX_API_KEY}" }
      }
    }
  }
}
```

Current OpenCode nests servers under `mcp.servers`; older versions put `turbodocx` directly under `mcp`. Match the existing file. Verify with `opencode mcp list`.

### Cursor

`~/.cursor/mcp.json` (all projects) or `.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "turbodocx": {
      "url": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer ${env:TURBODOCX_API_KEY}" }
    }
  }
}
```

Verify in the Output panel under "MCP Logs".

### VS Code (GitHub Copilot agent mode)

`.vscode/mcp.json`. Top-level key is `servers`, not `mcpServers`. A password input keeps the key out of the file; VS Code asks for it the first time the server starts:

```json
{
  "inputs": [
    { "type": "promptString", "id": "turbodocx-key", "description": "TurboDocx API key", "password": true }
  ],
  "servers": {
    "turbodocx": {
      "type": "http",
      "url": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer ${input:turbodocx-key}" }
    }
  }
}
```

### Windsurf

`~/.codeium/windsurf/mcp_config.json` (or open it from Cascade's MCP panel), then press refresh in the panel:

```json
{
  "mcpServers": {
    "turbodocx": {
      "serverUrl": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer ${env:TURBODOCX_API_KEY}" }
    }
  }
}
```

### Gemini CLI

`~/.gemini/settings.json` (or project `.gemini/settings.json`). Gemini CLI resolves `$VAR` / `${VAR}` in any settings string, so the key stays in the environment:

```json
{
  "mcpServers": {
    "turbodocx": {
      "httpUrl": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer ${TURBODOCX_API_KEY}" }
    }
  }
}
```

Use `httpUrl` (streamable HTTP), not `url` (SSE). Prefer editing the file over `gemini mcp add --header`, which stores a literal key and leaves it in shell history. Verify with `/mcp`.

### Cline

Cline panel > MCP Servers > Configure > `cline_mcp_settings.json`. Set `type` explicitly; omitted, it defaults to legacy SSE and fails. The key is a literal here:

```json
{
  "mcpServers": {
    "turbodocx": {
      "type": "streamableHttp",
      "url": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Zed

`settings.json` (`zed: open settings file`) or Settings > AI > MCP Servers > Add Remote Server. No env-var form is documented, so the key is a literal; warn the user if their settings live in a dotfiles repo:

```json
{
  "context_servers": {
    "turbodocx": {
      "url": "https://mcp.turbodocx.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### Claude Desktop

Use the same custom connector steps as **Claude.ai** above; they work in the desktop app. `claude_desktop_config.json` only runs local servers. If the connector dialog has no **Request headers** section (still rolling out to some organizations), bridge with `mcp-remote` (needs Node):

```json
{
  "mcpServers": {
    "turbodocx": {
      "command": "npx",
      "args": ["-y", "mcp-remote@0.17.2", "https://mcp.turbodocx.com/mcp", "--header", "Authorization:${AUTH_HEADER}"],
      "env": { "AUTH_HEADER": "Bearer YOUR_API_KEY" }
    }
  }
}
```

### ChatGPT

Not supported yet: ChatGPT connectors and developer mode allow only OAuth or no authentication, not an API-key header.

### Anything else

Any client that supports streamable HTTP with custom request headers: point it at `https://mcp.turbodocx.com/mcp`, send `Authorization: Bearer <API key>`, and turn off or skip any OAuth option.

## What to tell the user after connecting

- The assistant acts as the user who owns the key, with that user's access to templates, documents and signatures.
- It sends, voids or spends only when asked in plain words, and there is **no approval card**, so say exactly what to send and to whom.
- Example prompts:
  - "Draft a statement of work for ACME Corp from my SOW template and show me the variables before you generate it."
  - "Send the ACME Corp services agreement to jane@example.com for signature."
  - "Build a quote for ACME Corp with 10 licenses of our Standard package and show it to me before you send anything."
- If a key leaks, revoke it in **Settings** > **Developers** > **API keys**, create a new one, and update the connector.
