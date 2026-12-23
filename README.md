<p align="center"><img src="icon.png" width="80" alt="MCPBackend logo"></p>

# MCP backend for AI coding agents by MCPBackend

**Remote MCP server for [MCPBackend](https://mcpbackend.com): backend for AI coding agents: projects, database tables, auth, row policies, API keys and webhooks.**

```
https://mcp.mcpbackend.com/mcp
```

Streamable HTTP with OAuth 2.1 (dynamic client registration, PKCE). There is nothing to install or host: add the URL as a remote MCP server in Claude, ChatGPT, Cursor or any MCP client, sign in with your MCPBackend account and approve access.

[Website](https://mcpbackend.com) · [Claude plugin](https://github.com/mcpbackend/plugin) · [n8n node](https://github.com/mcpbackend/n8n-nodes-mcpbackend) · [All integrations](https://github.com/mcpbackend)

## Setup by client

- **Claude:** Settings → Connectors → Add custom connector → `https://mcp.mcpbackend.com/mcp`, or install the [plugin](https://github.com/mcpbackend/plugin).
- **Claude Code:** `claude mcp add --transport http mcpbackend https://mcp.mcpbackend.com/mcp`
- **Cursor / VS Code / others:** add a remote server with URL `https://mcp.mcpbackend.com/mcp`; the client opens the sign-in page.

## Links

[Privacy](https://mcpbackend.com/privacy/) · [Terms](https://mcpbackend.com/terms/) · Support: [hello@mcpbackend.com](mailto:hello@mcpbackend.com)

This repository holds the public listing (`server.json` for the [official MCP Registry](https://registry.modelcontextprotocol.io)); the server itself is hosted by MCPBackend. MIT license.
