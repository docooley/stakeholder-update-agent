# Contributing to Stakeholder Update Agent

Thank you for your interest in contributing! This project is an open-source M365 Copilot Declarative Agent that generates structured updates from multiple data sources.

## How to Contribute

### Reporting Issues
- Use GitHub Issues to report bugs or request features
- Include your environment details (OS, Node.js version, Teams Toolkit version)
- For bugs, include steps to reproduce

### Submitting Changes
1. Fork the repository
2. Create a feature branch (`git checkout -b feature/my-feature`)
3. Make your changes
4. Test locally by provisioning and running the agent in M365 Copilot
5. Commit with a clear message
6. Push to your fork and open a Pull Request

### What to Contribute

**Profiles** — Share useful meeting/update profiles that others can adopt:
- Add your profile to `appPackage/profiles/`
- Include a descriptive `description` field
- Document any special data source requirements

**Templates** — Share output templates for different update formats:
- Add your template to `appPackage/templates/`
- Use placeholder tokens (`{Month}`, `{Workstream Name}`, etc.)

**Voice Profiles** — Share writing style guides:
- Add your voice profile to `appPackage/voice-profiles/`
- Include examples of the target style

**Documentation** — Improve setup guides, add MCP server docs, or clarify instructions

**MCP Plugins** — Add new data source plugins:
- Create the plugin manifest in `appPackage/plugins/`
- Update `declarativeAgent.json` to register it
- Add the env var to `.env.dev.example`
- Add a setup guide in `docs/`
- Update `instruction.txt` with the new data gathering step

## Code Style

- JSON files: 2-space indentation
- Markdown: standard formatting
- Keep files focused and well-documented

## Questions?

Open a GitHub Issue or Discussion if you have questions about contributing.
