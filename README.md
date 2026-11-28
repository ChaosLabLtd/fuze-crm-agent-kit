# Fuze CRM agent kit

<img src="assets/fuze.png" alt="Fuze CRM" width="96" />

Official agent skill and remote MCP plugin for [Fuze CRM](https://crm.withfuze.com/for-agents), published by ChaosLab Ltd. Track companies, contacts, deals, tasks and notes, and create dashboards and record-triggered follow-up workflows from your assistant.

## Get started

- [Connect to Claude, ChatGPT or another MCP client](https://crm.withfuze.com/for-agents). Remote MCP address: `https://crm.withfuze.com/mcp`; Streamable HTTP with OAuth 2.1. Review and approve authorization in your client. A new connection creates its own workspace.
- [Try the live browser demo](https://crm.withfuze.com/demo) if you don't have an MCP client. An explicit click starts a real, temporary workspace without an email address or card.
- Install the open Agent Skill in a supported client using the [Skills CLI](https://skills.sh/docs):

  ```sh
  npx skills add ChaosLabLtd/fuze-crm-agent-kit --skill fuze-crm
  ```

  Or inspect and copy [`skills/fuze-crm/SKILL.md`](skills/fuze-crm/SKILL.md) into your client's skills directory. A skill provides usage guidance; the separate MCP connection and authorization are still needed to access records.
- Plugin-capable clients that support [Agent Plugins](https://agent-plugins.org) can load this repository's `plugin.json`, `mcp.json` and skill. Review the package and authorize the remote connection. Public marketplace availability depends on each marketplace's review; it is not required for manual setup.

After connecting, ask: **Use Fuze CRM to read my workspace and help me track my first company and deal.** Use fictional data for a trial.

## What is included

- `plugin.json`: portable plugin manifest and ChatGPT/Codex presentation metadata.
- `mcp.json`: the official remote MCP server address (no credentials).
- `skills/fuze-crm/SKILL.md`: workflow guidance, safe record changes and verified-result examples.
- `assets/fuze.png`: official Fuze logo.

The CRM service is hosted separately; this repository is not the CRM server source code. Free is currently the only purchasable service tier (US$0). Connected Free workspaces are deleted after 90 days of inactivity, while browser/REST trials expire within 70 hours unless ownership is approved. See the live [pricing and limits](https://crm.withfuze.com/pricing) for the current service information.

[Documentation](https://crm.withfuze.com/docs/mcp) · [Privacy](https://crm.withfuze.com/privacy) · [Terms](https://crm.withfuze.com/terms) · [Support](mailto:hello@withfuze.com)
