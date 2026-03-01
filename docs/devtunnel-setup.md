# Dev Tunnel Setup for Local MCP Server Testing

This guide helps you set up devtunnels to expose local MCP servers for testing with the Declarative Agent in M365 Copilot.

## Install Dev Tunnels CLI

```bash
# Windows (winget)
winget install Microsoft.devtunnel

# Or download from https://learn.microsoft.com/en-us/azure/developer/dev-tunnels/get-started
```

## Login

```bash
devtunnel user login
```

## Create Tunnels for Each MCP Server

You need a tunnel for each MCP server running locally.

### ADO-Flow MCP Server

```bash
# Start the ADO MCP server locally (default port 3001)
npx @microsoft/azure-devops --port 3001

# In another terminal, create and host a tunnel
devtunnel create ado-flow-tunnel --allow-anonymous
devtunnel port create ado-flow-tunnel --port-number 3001
devtunnel host ado-flow-tunnel
```

Copy the tunnel URL and set it in `.env.dev`:
```
ADO_MCP_SERVER_URL=https://<tunnel-id>.devtunnels.ms/mcp
```

### WorkIQ MCP Server

WorkIQ is typically available as a managed service. If running locally:

```bash
devtunnel create workiq-tunnel --allow-anonymous
devtunnel port create workiq-tunnel --port-number 3002
devtunnel host workiq-tunnel
```

Set in `.env.dev`:
```
WORKIQ_MCP_SERVER_URL=https://<tunnel-id>.devtunnels.ms/mcp
```

### Loop Pages MCP Server

Similarly for the Loop pages MCP server:

```bash
devtunnel create loop-tunnel --allow-anonymous
devtunnel port create loop-tunnel --port-number 3003
devtunnel host loop-tunnel
```

Set in `.env.dev`:
```
LOOP_MCP_SERVER_URL=https://<tunnel-id>.devtunnels.ms/mcp
```

## Test the Agent

1. Set all MCP server URLs in `.env.dev`
2. Run `teamsapp provision --env dev` to provision the app
3. Open M365 Copilot Chat and find your agent
4. Test with: "Generate my monthly update"

## Cleanup

```bash
devtunnel delete ado-flow-tunnel
devtunnel delete workiq-tunnel
devtunnel delete loop-tunnel
```
