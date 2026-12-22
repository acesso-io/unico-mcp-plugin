# Unico MCP install guide for AI agents

Unico MCP is a remote server operated by Unico. There is nothing to build or run locally.

## Endpoint

```text
https://mcp.unico.app/mcp
```

The server uses OAuth 2.1. The user signs in with their own Unico account in the browser the
first time the client connects. Do not ask the user for a Unico API key or token to connect.
Clients without a browser can use the device authorization flow.

## Claude Code

```bash
claude mcp add --transport http unico https://mcp.unico.app/mcp
```

Then run `/mcp` in Claude Code and sign in with Unico when prompted.

Or install the plugin:

```bash
claude plugin install unico-mcp --marketplace acesso-io/unico-mcp-plugin
```

## Cursor

Add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "unico": {
      "url": "https://mcp.unico.app/mcp"
    }
  }
}
```

## VS Code

Add this to `.vscode/mcp.json`:

```json
{
  "servers": {
    "unico": {
      "type": "http",
      "url": "https://mcp.unico.app/mcp"
    }
  }
}
```

## OpenAI Codex

```bash
codex mcp add unico --url https://mcp.unico.app/mcp
```

## Clients that only run local servers

Use the `mcp-remote` bridge:

```json
{
  "mcpServers": {
    "unico": {
      "command": "npx",
      "args": ["-y", "mcp-remote@latest", "https://mcp.unico.app/mcp"]
    }
  }
}
```

## After connecting

To add Unico Human Token to an application, read the server's integration guide resource
first and follow it. The application never calls the MCP server: it calls Unico's API from
its own backend with an access key.
