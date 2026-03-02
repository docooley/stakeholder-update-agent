# Provisioning Guide

## Known Issue: CLI Auth Blocked by Conditional Access

The `teamsapp auth login m365` CLI command fails with error `AADSTS530084` due to your organization's conditional access token protection policy. This blocks CLI-based provisioning.

## Solution: Provision via VS Code

1. **Open the project** in VS Code:
   ```
   code C:\Users\docooley\projects\foundations-stakeholder-update
   ```

2. **Install the Teams Toolkit extension** (if not already):
   - Extensions sidebar → search "Microsoft 365 Agents Toolkit" → Install

3. **Sign in** via the Teams Toolkit sidebar:
   - Click the Teams Toolkit icon in the left sidebar
   - Under "Accounts", click "Sign in to Microsoft 365"
   - This uses VS Code's auth flow which complies with your org's CA policy

4. **Provision**:
   - In the Teams Toolkit sidebar, under "Lifecycle", click **Provision**
   - Select the `dev` environment when prompted
   - Wait for the app to be registered in the Teams Developer Portal

5. **Test in Copilot**:
   - From the launch config dropdown, select "Preview in Copilot (Edge)"
   - Or go to https://m365.cloud.microsoft/chat and find "Foundations Update" agent

## After Provisioning

Once MCP server URLs are configured in `env/.env.dev`, re-provision to update the app package with the live endpoints.

## MCP Server URLs Required

Before the agent can fully function, set these in `env/.env.dev`:
- `WORKIQ_MCP_SERVER_URL` — WorkIQ endpoint
- `ADO_MCP_SERVER_URL` — Azure DevOps MCP server endpoint  
- `LOOP_MCP_SERVER_URL` — Loop Pages MCP server endpoint

The ADO MCP server (`@azure-devops/mcp`) is already installed globally and verified working with org `dev-mc`.
