# MeroFoundry MCP server

MeroFoundry's authoring MCP server lets a coding agent (Claude Code, Claude Desktop,
Cursor, Codex, or any MCP client) build and publish a complete application: data models,
records, business rules, pages and forms, authentication, custom domains, and a consumer
MCP server for the application's own end users.

- **Endpoint:** `https://platform.merofoundry.com/mcp`
- **Transport:** Streamable HTTP (JSON-RPC 2.0 over HTTPS)
- **Auth:** OAuth 2.1 with PKCE, dynamic client registration supported. The connection
  covers your workspace, and you can limit it to one application on the consent screen.
- **Free plan:** no card needed. See https://merofoundry.com/pricing for the plans.

## Connect

**Claude (web, desktop and phone):** open
[MeroFoundry in the Claude directory](https://claude.ai/directory/connectors/merofoundry) and select
**Connect**. On Team and Enterprise plans an owner adds it first.

**Claude Code:**

```bash
claude mcp add --transport http merofoundry https://platform.merofoundry.com/mcp
```

Register first at https://platform.merofoundry.com/register, then authorize when your
client opens the consent screen.

**Any other assistant:** see https://docs.merofoundry.app/mcp-connect.

## Passwords and keys

You enter passwords, API keys and other secrets for outside services in the MeroFoundry console,
not in the chat. Your assistant sets up the connection and tells you where to enter the key.

## What is here

This repository holds the registry metadata (`server.json`) for the hosted server. The
server itself is not open source. For a complete application built through it, see
[merofoundry/juniper-workshop](https://github.com/merofoundry/juniper-workshop).

- Site: https://merofoundry.com
- Architecture and specs: https://merofoundry.com/specs
- Docs: https://docs.merofoundry.app/guide
