# Foundations Stakeholder Update Agent

A **Declarative Agent** for M365 Copilot that automates monthly leadership team (LT) updates by pulling from multiple data sources and outputting a structured update to a Loop page.

## Architecture

```
User (BizChat/Teams) → Declarative Agent
                          ├─ WorkIQ Plugin       → Meeting notes, Teams messages, documents
                          ├─ ADO-Flow Plugin     → Work item status, sprint data
                          ├─ Loop Pages Plugin   → Read raw notes + Write formatted output
                          └─ System Prompt       → Workflow, template, tone/style
```

## How It Works

1. **You trigger** the agent from M365 Copilot Chat: *"Generate my monthly update"*
2. **Agent reads raw notes** from your collaborative Loop page (primary grounding context)
3. **Agent gathers meeting context** via WorkIQ (Teams meetings, messages, docs)
4. **Agent pulls work item status** via ADO-Flow (Azure DevOps)
5. **Agent synthesizes** everything into a structured update using the template
6. **Agent writes** the formatted update to your output Loop page

## Prerequisites

- [Node.js](https://nodejs.org/) 18+
- [Microsoft 365 Copilot license](https://learn.microsoft.com/microsoft-365-copilot/extensibility/prerequisites#prerequisites)
- [Teams Toolkit VS Code Extension](https://aka.ms/teams-toolkit) or [CLI](https://aka.ms/teamsfx-toolkit-cli)
- Access to Azure DevOps, Teams, and Loop

## Quick Start

1. **Open in VS Code**: `code C:\Users\docooley\projects\foundations-stakeholder-update`
2. **Provision via Teams Toolkit extension** (CLI auth is blocked by org CA policy — see [Provisioning Guide](docs/provisioning-guide.md))
3. **Configure MCP servers** — see [ADO MCP Setup](docs/ado-mcp-setup.md) and [Devtunnel Setup](docs/devtunnel-setup.md)
4. **Set environment variables** in `env/.env.dev`:
   - `WORKIQ_MCP_SERVER_URL` — WorkIQ MCP server endpoint
   - `ADO_MCP_SERVER_URL` — Azure DevOps MCP server endpoint
   - `LOOP_MCP_SERVER_URL` — Loop Pages MCP server endpoint
3. **Provision**: Open in VS Code → Teams Toolkit sidebar → Provision (see [Provisioning Guide](docs/provisioning-guide.md))
4. **Test**: Open M365 Copilot Chat → find "Foundations Update" agent → *"Generate my monthly update"*

## Project Structure

| Path | Description |
|------|-------------|
| `appPackage/declarativeAgent.json` | Agent config — name, instructions, plugin references |
| `appPackage/instruction.txt` | System prompt — workflow, output template, guidelines |
| `appPackage/manifest.json` | Teams app manifest |
| `appPackage/plugins/workiqPlugin.json` | WorkIQ MCP plugin manifest |
| `appPackage/plugins/adoFlowPlugin.json` | ADO-Flow MCP plugin manifest |
| `appPackage/plugins/loopPagesPlugin.json` | Loop Pages MCP plugin manifest |
| `docs/ado-mcp-setup.md` | ADO MCP server installation guide |
| `docs/devtunnel-setup.md` | Dev tunnel setup for local testing |
| `env/.env.dev` | Environment variables (MCP URLs, Loop page IDs) |
| `teamsapp.yml` | Teams Toolkit lifecycle config |

## Update Template

The default output format (customizable in `instruction.txt`):

- **Highlights** — Key accomplishments and wins
- **In Progress** — Major workstreams and status
- **Risks & Blockers** — Items needing LT attention
- **Asks** — Requests for support or decisions
- **Looking Ahead** — Next month priorities

## Future: LT Consumer Views (Phase 5)

Individual LT members will be able to extract personalized summaries:
- Dave: *"Show me just the OKR status"*
- Michael: *"What's the technical direction?"*

Options under consideration: Copilot Space, parameterized agent lens, or per-member config.

## References

- [Declarative Agents for M365 Copilot](https://aka.ms/teams-toolkit-declarative-agent)
- [Build Declarative Agents with MCP](https://devblogs.microsoft.com/microsoft365dev/build-declarative-agents-for-microsoft-365-copilot-with-mcp/)
- [Azure DevOps MCP Server](https://github.com/microsoft/azure-devops-mcp)
