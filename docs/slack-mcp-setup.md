# Slack MCP Server Setup

This guide helps you set up a Slack MCP server for use with the Stakeholder Update Agent.

## Overview

The Slack MCP plugin allows the agent to search Slack channels and threads for relevant team discussions, decisions, announcements, and context during update generation.

## Prerequisites

- Node.js 18+
- A Slack workspace with API access
- A Slack User OAuth Token (`xoxp-*`) or Bot Token (`xoxb-*`) with scopes:
  - `channels:history` — read public channel messages
  - `channels:read` — list channels
  - `groups:history` — read private channel messages (optional)
  - `groups:read` — list private channels (optional)
  - `search:read` — search messages
  - `users:read` — resolve user names

## Option 1: Use an Existing Slack MCP Server

If you already have a Slack MCP server running (e.g., via [slack-mcp](https://github.com/anthropics/slack-mcp) or similar), point the agent at it:

1. Get the server's HTTP endpoint URL
2. Set it in `env/.env.dev`:
   ```
   SLACK_MCP_SERVER_URL=https://your-slack-mcp-server/mcp
   ```

## Option 2: Run Locally with Dev Tunnel

If running a Slack MCP server locally:

```bash
# Start the Slack MCP server on port 3004
# (Replace with your actual Slack MCP server start command)
npx your-slack-mcp-server --port 3004

# In another terminal, create a dev tunnel
devtunnel create slack-tunnel --allow-anonymous
devtunnel port create slack-tunnel --port-number 3004
devtunnel host slack-tunnel
```

Copy the tunnel URL and set it in `env/.env.dev`:
```
SLACK_MCP_SERVER_URL=https://<tunnel-id>.devtunnels.ms/mcp
```

## Configuration in Profiles

Each profile can configure which Slack channels and search queries to use:

```json
{
  "sourceConfig": {
    "slack": {
      "channels": ["general", "my-team-channel"],
      "searchQueries": ["project-name", "important-topic"]
    }
  }
}
```

The agent will use these settings to scope its Slack searches during update generation.

## Cleanup

```bash
devtunnel delete slack-tunnel
```
