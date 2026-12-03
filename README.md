# Fuze CRM agent kit

<img src="assets/fuze.png" alt="Fuze CRM" width="96" />

Official agent skill and remote MCP plugin for [Fuze CRM](https://crm.withfuze.com/for-agents), published by ChaosLab Ltd. Track companies, contacts, deals, tasks and notes, and create dashboards and record-triggered follow-up workflows from your assistant.

## Get started

- [Try a free live browser demo](https://crm.withfuze.com/demo). An explicit click starts or resumes a real, temporary workspace without email, a card or an MCP connector. Save a fictional company and confirm it appears in the CRM.
- [Direct HTTP signup](https://crm.withfuze.com/for-agents#api) lets an HTTPS-capable agent create a real trial without OAuth when the user asks. Keep credentials in protected storage.
- [Connect to Claude, ChatGPT or another MCP client](https://crm.withfuze.com/for-agents#connect) when you want ongoing AI access. Remote MCP address: `https://crm.withfuze.com/mcp`; Streamable HTTP with OAuth 2.1. Review and approve authorization yourself. A new connection creates its own separate workspace, not a connection to the trial.
- Install the open Agent Skill in a supported client using the [Skills CLI](https://skills.sh/docs):

  ```sh
  npx skills add ChaosLabLtd/fuze-crm-agent-kit --skill fuze-crm
  ```

  Or inspect and copy [`skills/fuze-crm/SKILL.md`](skills/fuze-crm/SKILL.md) into your client's skills directory. The skill documents both immediate trial routes and the separately authorized MCP connection.
- Plugin-capable clients that support [Agent Plugins](https://agent-plugins.org) can load this repository's `plugin.json`, `mcp.json` and skill. Review the package and authorize the remote connection. Public marketplace availability depends on each marketplace's review; it is not required for manual setup.

To try it, ask: **Help me try Fuze CRM with fictional data. Reuse my existing workspace if I have one. Otherwise, start a free trial using your browser or HTTP tools. Show me a saved company.** To keep the same trial records, request ownership before expiry.

## What is included

- `plugin.json`: portable plugin manifest and ChatGPT/Codex presentation metadata.
- `mcp.json`: the official remote MCP server address (no credentials).
- `skills/fuze-crm/SKILL.md`: workflow guidance, safe record changes and verified-result examples.
- `assets/fuze.png`: official Fuze logo.

The CRM service is hosted separately; this repository is not the CRM server source code. Free is currently the only purchasable service tier (US$0). Connected Free workspaces are deleted after 90 days of inactivity, while browser/REST trials expire within 70 hours unless ownership is approved. See the live [pricing and limits](https://crm.withfuze.com/pricing) for the current service information.

[Documentation](https://crm.withfuze.com/docs/mcp) · [Privacy](https://crm.withfuze.com/privacy) · [Terms](https://crm.withfuze.com/terms) · [Support](mailto:hello@withfuze.com)
