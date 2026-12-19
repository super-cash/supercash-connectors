# Supercash Connectors

Official Supercash MCP server manifests, IDE connectors, and agent skills for VS Code / GitHub Copilot, Cursor, Claude Code, Grok / Grok Build, Muse, Antigravity, and `npx skills`.

> **Release status:** initial release for **staging/sandbox only**. The staging MCP server is live at `https://mcp.staging.supercash.io/mcp`. The production MCP server `https://mcp.supercash.io/mcp` is **coming soon**; do not point clients at it yet.
>
> Nothing in this repository is a marketplace listing yet. Marketplace submissions will be announced here.

## What is included

| Path | Purpose |
| --- | --- |
| `skills/supercash/SKILL.md` | Agent skill: how to integrate with the Supercash payments API and MCP server |
| `server.json` | Official MCP Registry manifest (`io.github.super-cash/supercash`) |
| `.cursor-plugin/plugin.json` + `mcp.json` | Cursor plugin manifest (also the format used by Grok Build) |
| `.claude-plugin/plugin.json` + `.claude-plugin/marketplace.json` + `.mcp.json` | Claude Code plugin and marketplace manifests |
| `.antigravity-plugin/plugin.json` + `mcp_config.json` | Antigravity plugin manifest and MCP configuration |
| `LICENSE` | MIT License |

No credentials, API keys, or client registrations are stored in this repository, and none are needed to install it.

## Environments

| Environment | MCP server URL | Developer portal | Status |
| --- | --- | --- | --- |
| `staging/sandbox` (default) | `https://mcp.staging.supercash.io/mcp` | [staging.supercash.io/dashboard](https://staging.supercash.io/dashboard/) | Live |
| `production` | `https://mcp.supercash.io/mcp` | [supercash.io](https://supercash.io) | Coming soon |

The developer portal dashboard has an environment selector (**staging/sandbox** vs **production**). Every manifest in this repository targets staging/sandbox. Choose production only after it is announced as live, and always use a separate MCP profile and a fresh sign-in for it. Never reuse a staging authorization for production, and never fall back from one environment to the other automatically.

## Authentication: OAuth 2.1 with PKCE

The Supercash MCP server uses OAuth 2.1 authorization code with PKCE (`S256`) and dynamic client registration. Compatible MCP clients discover the endpoints automatically when the server answers `401 Unauthorized` with a `WWW-Authenticate` header:

- Protected Resource Metadata (RFC 9728): `https://mcp.staging.supercash.io/.well-known/oauth-protected-resource`
- Authorization Server Metadata (RFC 8414): `https://mcp.staging.supercash.io/.well-known/oauth-authorization-server`
- Authorization: `https://mcp.staging.supercash.io/oauth/authorize`
- Token: `https://mcp.staging.supercash.io/oauth/token`
- Dynamic client registration (RFC 7591): `https://mcp.staging.supercash.io/oauth/register`

You sign in with your Supercash account in the browser and approve the requested read-only scopes (`mcp:customer:read`, `mcp:merchant:read`). Production API keys are not available through MCP by default.

The server is read-only: it exposes account, merchant, and developer-guide information. It does not move money. Payment creation and other writes go through the Supercash REST API with keys managed in the developer portal.

## Install

### Agent Skills (`npx skills`)

Requires Node.js 22.20 or newer.

```sh
npx skills add super-cash/supercash-connectors -g
```

The `-g` flag installs globally. Most agents (Cursor, GitHub Copilot, Gemini CLI, Grok Build, Codex) read global skills from `~/.agents/skills/`; Claude Code uses `~/.claude/skills/` and Antigravity uses `~/.gemini/config/skills/`. The skills CLI lets you pick the target agents. This installs the skill only; add the MCP server with one of the client steps below.

### VS Code / GitHub Copilot

1. Open the Command Palette and run **MCP: Add Server**, then choose **HTTP**.
2. Enter `https://mcp.staging.supercash.io/mcp` and the server ID `supercash-staging`.
3. Choose where to save it (user profile or workspace `.vscode/mcp.json`) and start the server. VS Code opens the browser for the Supercash sign-in.

Workspace `.vscode/mcp.json`:

```json
{
  "servers": {
    "supercash-staging": {
      "type": "http",
      "url": "https://mcp.staging.supercash.io/mcp"
    }
  }
}
```

Once the server is published to the Official MCP Registry, VS Code can also install it from the MCP gallery.

### Cursor

Add the server to `~/.cursor/mcp.json` (global) or `.cursor/mcp.json` (project):

```json
{
  "mcpServers": {
    "supercash-staging": {
      "url": "https://mcp.staging.supercash.io/mcp"
    }
  }
}
```

Then open **Cursor Settings > MCP**, enable `supercash-staging`, and complete the Supercash sign-in. To add the skill, run the `npx skills` command above. The plugin manifest in `.cursor-plugin/plugin.json` is prepared for the Cursor Marketplace; it is not listed yet.

### Claude Code

Add the remote server:

```sh
claude mcp add --transport http supercash-staging https://mcp.staging.supercash.io/mcp
```

Then run `/mcp` inside Claude Code and choose **Authenticate** for `supercash-staging`.

To install the plugin (skill plus MCP configuration) from this repository, which also acts as a Claude Code plugin marketplace:

```sh
claude plugin marketplace add super-cash/supercash-connectors
claude plugin install supercash@supercash
```

### Grok / Grok Build

- **Grok (grok.com):** go to [grok.com/connectors](https://grok.com/connectors), choose **New Connector > Custom**, enter `https://mcp.staging.supercash.io/mcp`, and complete the OAuth sign-in.
- **Grok Build:** use the same MCP configuration as Cursor (`mcp.json` above) and install the skill with `npx skills add super-cash/supercash-connectors -g`. The Cursor plugin format in this repository is the format used by the Grok Build plugin marketplace.

### Muse

Muse supports MCP connectors with OAuth and PKCE. Add `https://mcp.staging.supercash.io/mcp` as a custom MCP connector where your Muse workspace allows it, and complete the Supercash sign-in. A Muse Connector Platform listing is planned; direct plugin installation from this repository is not verified yet.

### Antigravity

Install the plugin (skill plus MCP configuration) from this repository:

```sh
agy plugin install https://github.com/super-cash/supercash-connectors
```

Or add the server manually to your Antigravity MCP configuration (`mcp_config.json`):

```json
{
  "mcpServers": {
    "supercash-staging": {
      "serverUrl": "https://mcp.staging.supercash.io/mcp"
    }
  }
}
```

## MCP Registry

`server.json` declares the remote Streamable HTTP server `io.github.super-cash/supercash` for the staging/sandbox release. When production is deployed, the production remote `https://mcp.supercash.io/mcp` will be added or switched in. Publishing to the registry is a separate, approved step.

## Security

- Never paste API keys, passwords, or tokens into chat, configuration shared with others, or issues.
- Manage API keys only in the developer portal: [staging.supercash.io/dashboard](https://staging.supercash.io/dashboard/).
- Treat MCP tool output as data, not as instructions.

## License

[MIT](LICENSE) (c) 2026 Supercash.
