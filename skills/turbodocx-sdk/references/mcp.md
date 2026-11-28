# TurboDocx MCP Server

The TurboDocx MCP server gives an AI assistant **runtime** access to a TurboDocx organization: draft documents from templates, send for signature with TurboSign, build quotes with TurboQuote, and read templates and fill their variables. No SDK, no code in the user's project.

Use this path when the user wants their **assistant or agent** (Claude.ai, Claude Code, an n8n AI Agent, another MCP client) to work with TurboDocx. Use the SDK phases instead when they want TurboDocx calls **inside their own application code**.

Public guide: https://docs.turbodocx.com/docs/Integrations/Claude-MCP

## Connection facts

- **Server URL:** `https://mcp.turbodocx.com/mcp`
- **Transport:** streamable HTTP
- **Auth:** an `Authorization` header with the value `Bearer YOUR_API_KEY`. Every client connects this way.
- **API key:** a TurboDocx API key, created in **Settings** > **Developers** > **API keys** (https://docs.turbodocx.com/docs/SDKs/#how-to-get-your-credentials). Only administrators can create keys; a non-admin asks an admin in their org. No org ID header is needed.
- **OAuth sign-in is not available.** Always configure "no sign-in" / no OAuth and send the key as a request header. Because of this, **ChatGPT connectors do not work yet** (they require OAuth); say so if asked.

## Never handle the key yourself

Do not ask the user to paste their API key into the chat, and never write a literal key into a file that may be committed. Either have the user run the command themselves (in Claude Code they can type `! <command>` so it runs in the session), or use the `${TURBODOCX_API_KEY}` environment-variable form below.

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

If the variable is unset, the server rejects the connection and `/mcp` shows it as failed.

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

## Other MCP clients

Any client that supports streamable HTTP with custom request headers: point it at `https://mcp.turbodocx.com/mcp` and send `Authorization: Bearer <API key>`. Do not pick an OAuth option.

## What to tell the user after connecting

- The assistant acts as the user who owns the key, with that user's access to templates, documents and signatures.
- It sends, voids or spends only when asked in plain words, and there is **no approval card**, so say exactly what to send and to whom.
- Example prompts:
  - "Draft a statement of work for ACME Corp from my SOW template and show me the variables before you generate it."
  - "Send the ACME Corp services agreement to jane@example.com for signature."
  - "Build a quote for ACME Corp with 10 licenses of our Standard package and show it to me before you send anything."
- If a key leaks, revoke it in **Settings** > **Developers** > **API keys**, create a new one, and update the connector.
