# Unico MCP

Unico MCP connects Claude and other MCP clients to your Unico account. It is a remote
[Model Context Protocol](https://modelcontextprotocol.io) server operated by Unico at
`https://mcp.unico.app/mcp`. This repository holds only the plugin wrapper that points
your client at that server; the server itself is not open source.

You need a Unico account to use it. You sign in with your own Unico credentials, and
every action runs with the permissions of the person who signed in.

## What Unico MCP can do in your account

Besides reading your products, flows, branches, verification processes and access keys,
it can make changes, always with the permissions of the person who signed in:

- **Change access:** create, rotate and revoke the API access keys your backend uses, and
  add or remove the web domains allowed to embed your verification journey.
- **Start verifications:** create Human Token verification processes for your end users.
  It returns a link for your app; it does not message anyone.
- **Change settings:** create branches and update journey branding (logo, colors, theme,
  options).

Creating or rotating a key requires an explicit confirmation. It never moves money.

The server also offers an integration guide and a ready-made prompt that walk Claude
through adding Unico Human Token to your own application.

## Permissions and data

- **Reads** your Unico account: products, flows, branches, verification processes and
  their results, and access keys.
- **Writes:** can create, rotate and revoke API access keys; add or remove the domains
  allowed to embed your verification journey; create Human Token verification processes;
  create branches; and change journey branding.
- **Acts as you:** it uses the signed-in user's own Unico permissions and can do nothing
  that user cannot do in Unico.
- **Sensitive data:** verification results can include identity documents and biometric
  verification data.

This plugin contains no code that runs on your machine. It only configures your client to
connect to `https://mcp.unico.app/mcp` over HTTPS. Requests go to Unico and nowhere else.
See Unico's [privacy notice](https://devcenter.unico.io/privacy/usa/policies/privacy-notice).

## Install

### Claude (claude.ai, Claude Desktop, Cowork)

Add **Unico MCP** from the Claude directory, or add a custom connector with the URL
`https://mcp.unico.app/mcp`.

### Claude Code

```bash
claude plugin install unico-mcp --marketplace acesso-io/unico-mcp-plugin
```

Or add the server directly:

```bash
claude mcp add --transport http unico https://mcp.unico.app/mcp
```

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=unico&config=eyJ1cmwiOiJodHRwczovL21jcC51bmljby5hcHAvbWNwIn0%3D)

Or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "unico": {
      "url": "https://mcp.unico.app/mcp"
    }
  }
}
```

### VS Code and GitHub Copilot

[Add to VS Code](https://vscode.dev/redirect/mcp/install?name=unico&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fmcp.unico.app%2Fmcp%22%7D)

Unico MCP is published in the [MCP Registry](https://registry.modelcontextprotocol.io) as
`app.unico/unico-mcp`. Install it from the MCP server gallery, or add this to
`.vscode/mcp.json`:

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

### Gemini CLI

```bash
gemini extensions install https://github.com/acesso-io/unico-mcp-plugin
```

### OpenAI Codex

```bash
codex mcp add unico --url https://mcp.unico.app/mcp
```

### Antigravity

This repository is also an Antigravity plugin (`.antigravity-plugin/plugin.json` and
`mcp_config.json`).

### Other MCP clients

Point any client that supports remote MCP servers over Streamable HTTP at
`https://mcp.unico.app/mcp`. For a client that only runs local servers, use the
`mcp-remote` bridge:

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

AI agents installing Unico MCP for a user can follow [llms-install.md](llms-install.md).

## Sign in

The first time your client connects, it opens a browser window where you sign in with
your Unico account (OAuth 2.1). Any MCP client can register itself; clients without a
browser can use the device authorization flow instead. No API key or token is stored in
this repository or in your configuration.

## Example prompts

- "I want to try Unico Human Token. Create a test company called Acme Labs and generate
  API keys for my sandbox."
- "Add Human Token face verification to the sign-up flow of my Next.js app, and set the
  capture screen to use our brand color #0A2540."
- "Create a new verification process for the onboarding flow, then list all processes
  from the last 24 hours and tell me how many were approved."

## Documentation

- Unico developer docs: <https://developer.unico.io>
- Privacy notice: <https://devcenter.unico.io/privacy/usa/policies/privacy-notice>

## Support and security

For help with Unico MCP, or to report a security issue, contact Unico through the
[Unico help center](https://help.unico.io/hc).

## License

This plugin wrapper is released under the [MIT License](LICENSE). The Unico MCP server and the Unico name and logo are not covered by it.
