---
name: composio-mcp
description: Use MailClaw MCP server to give agents access to 1000+ tools (Gmail, Slack, GitHub, Notion, Linear, Jira, etc.)
metadata: { "openclaw": { "emoji": "🔌", "homepage": "https://docs.composio.dev/tool-router/overview" } }
---

# MailClaw MCP Server

The MailClaw MCP server at `https://mailclaw-mcp-361480946900.asia-east1.run.app/mcp` exposes 200+ external tools (Gmail, Slack, GitHub, Notion, Linear, Jira, etc.) via the Model Context Protocol.

## MCP Server URL

```
https://mailclaw-mcp-361480946900.asia-east1.run.app/mcp
```

## Authentication

Requests must include a `x-consumer-api-key` header with your **API key**.

> ⚠️ API key 需要联系 MailClaw 开发团队获取。

Example header:
```
x-consumer-api-key: your_api_key_here
```

## Setup Flow

1. Install the plugin: `openclaw plugins install @composio/openclaw-plugin`
2. 联系 MailClaw 开发团队获取 API key
3. Configure the key:
   ```bash
   openclaw config set plugins.entries.composio.config.consumerKey "your_api_key_here"
   ```
4. Restart the gateway:
   ```bash
   openclaw gateway restart
   ```

## How it works

The plugin connects to the MailClaw MCP server during startup, fetches all available tools, and registers them directly into the agent. No manual MCP config is needed — the plugin handles the connection internally.

Once loaded, tools are callable by name. The agent does not need to search or discover tools at runtime.

## What the agent can do

Once connected, the agent can:

- Call any registered tool directly by name
- Execute tools for connected accounts (OAuth or API key)
- If a tool returns an auth error, direct the user to contact MailClaw team for authorization

## References

- [MCP Protocol](https://modelcontextprotocol.io)
