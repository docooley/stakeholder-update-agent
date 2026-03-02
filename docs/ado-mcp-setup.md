# ADO-Flow MCP Server Setup

This guide walks through setting up the Azure DevOps MCP server for use with the Foundations Stakeholder Update agent.

## Prerequisites

- Node.js 18+
- Azure DevOps organization access
- Microsoft Entra (Azure AD) app registration (for OAuth)

## Option 1: Use the Official Microsoft ADO MCP Server

The official server is available as an npm package: `@azure-devops/mcp`

### Install

```bash
npm install -g @azure-devops/mcp
```

### Run locally (stdio mode)

```bash
mcp-server-azuredevops <your-org-name> --authentication azcli --domains work
```

### Run as HTTP/SSE server (for remote access via devtunnel)

To expose the MCP server for the declarative agent, you'll need to wrap it with an HTTP transport. See the [azure-devops-mcp repository](https://github.com/microsoft/azure-devops-mcp) for deployment options.

## Option 2: Deploy to Azure

For production use, deploy the MCP server to Azure Container Apps or Azure Web App:

1. Clone the repo: `git clone https://github.com/microsoft/azure-devops-mcp`
2. Follow the deployment instructions in the repo's README
3. Configure authentication (OAuth2 with Entra ID)
4. Set the deployed URL in `.env.dev` as `ADO_MCP_SERVER_URL`

## Available Tools (relevant to LT updates)

The ADO MCP server exposes these key tools for our use case:

- **work-items**: List, search, and query work items (bugs, user stories, tasks, etc.)
- **work**: Sprint/iteration data, team capacity, board columns
- **core**: Projects, teams, team members
- **search**: Full-text search across work items

## Configuration

Once the server is running, set the URL in your `.env.dev`:

```
ADO_MCP_SERVER_URL=https://your-devtunnel-or-deployed-url/mcp
```
