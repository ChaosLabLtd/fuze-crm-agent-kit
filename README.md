# Fuze CRM agent kit

<img src="assets/fuze.png" alt="Fuze CRM" width="96" />

Official agent skill and remote MCP plugin for [Fuze CRM](https://crm.withfuze.com/for-agents), published by ChaosLab Ltd. Track companies, contacts, deals, tasks and notes, and create dashboards and record-triggered follow-up workflows from your assistant.

## Get started

- [Try a free live browser demo](https://crm.withfuze.com/demo). An explicit click starts or resumes a real, temporary workspace without email, a card or an MCP connector. Save a fictional company and confirm it appears in the CRM.
- [Watch the live product walkthrough](https://withfuze.com/fuze/crm-agent-walkthrough.mp4): an explicitly authorized demo with fictional records and the same workspace connected to MCP.
- [Direct HTTP signup](https://crm.withfuze.com/for-agents#api) is available to authorized developers without email, a card or an MCP connector. Use a trusted credential manager that retains credentials and credential-bearing responses outside the assistant's context. The distributed skill itself uses browser or authorized MCP access.
- [Find Fuze CRM in the Claude directory](https://claude.ai/directory/bb00da6a-472b-450c-81d6-e2e942cbec33), or [connect ChatGPT or another MCP client](https://crm.withfuze.com/for-agents) when you want ongoing AI access. Remote MCP address: `https://crm.withfuze.com/mcp`; Streamable HTTP with OAuth 2.1. Review the consent page and choose a workspace yourself.
- Install the open Agent Skill in a supported client using the [Skills CLI](https://skills.sh/docs):

  ```sh
  npx skills add ChaosLabLtd/fuze-crm-agent-kit --skill fuze-crm
  ```

  Or inspect and copy [`skills/fuze-crm/SKILL.md`](skills/fuze-crm/SKILL.md) into your client's skills directory. The [Fuze CRM skill is also on ClawHub](https://clawhub.ai/sp-cl/skills/fuze-crm).
- Plugin-capable clients that support [Agent Plugins](https://agent-plugins.org) can use the portable `plugin.json`, `mcp.json` and skill package. Review it and explicitly authorize the remote connection. Public plugin marketplace availability depends on each marketplace's review; it is not required for manual setup.

## Connect your client

Claude Code ([guide](https://crm.withfuze.com/guides/claude-code)):

```sh
claude mcp add --transport http fuze-crm https://crm.withfuze.com/mcp
```

Open Claude Code and use `/mcp` to authenticate.

Codex ([guide](https://crm.withfuze.com/guides/codex)):

```sh
codex mcp add fuze-crm --url https://crm.withfuze.com/mcp
codex mcp login fuze-crm
```

OpenClaw ([guide](https://crm.withfuze.com/guides/openclaw)), on a trusted private installation with native Streamable HTTP/OAuth support:

```sh
openclaw mcp set fuze-crm '{"url":"https://crm.withfuze.com/mcp","transport":"streamable-http","auth":"oauth"}'
openclaw mcp login fuze-crm
```

These OpenClaw commands use shared operator credentials; use a private gateway and appropriate access policies. To install only the reviewed skill from ClawHub, use `openclaw skills install @sp-cl/fuze-crm`. Skill installation does not sign in or grant any record access.

On the Fuze consent page choose **Allow new workspace**, **Allow current browser demo**, or **Allow verified owner workspace** when available. An active demo must be in the same browser used for authorization; an existing owner must already be verified and signed in. Select **Check for existing workspace** if your eligible session is not shown. An HTTP trial cannot be attached using an arbitrary agent token: request ownership and sign in after approval first. Reuse an already connected workspace rather than creating another one.

## Verify your first record

To try it, ask: **Help me try Fuze CRM with fictional data. Reuse my existing authorized workspace if I have one. Otherwise, I authorize a free browser trial. Show me a saved company.** Do not create real records or connect another client just to demonstrate Fuze.

For an authorized MCP workspace, call `workspace`, check the returned fields, then create a fictional company if there is not already a suitable sample: `create_record` with `{"table":"crm_company","data":{"name":"Acme Ltd"}}`. Call `list_records` with `{"table":"crm_company","search":"Acme Ltd"}` and verify that the saved record matches. In the REST trial, use the same operation names and JSON with `POST /api/pilot/commands/{op}` after reading `GET /api/pilot/workspace`. Use the bearer credential directly from secure storage; do not print the workspace creation response, headers or tokens. See the [API quickstart](https://crm.withfuze.com/for-agents#api). If the host lacks protected credential storage, use the browser demo or share its link instead.
The CLI configuration commands above are for the user to run in their own trusted environment. The skill does not run shell commands, change client or gateway settings, or handle raw API credentials.

To keep using the trial, attach an eligible current browser demo with OAuth or request and obtain ownership before expiry.

## What is included

- `plugin.json`: portable plugin manifest and ChatGPT/Codex presentation metadata.
- `mcp.json`: the official remote MCP server address (no credentials).
- `skills/fuze-crm/SKILL.md`: workflow guidance, safe record changes and verified-result examples.
- `assets/fuze.png`: official Fuze logo.

The CRM service is hosted separately; this repository is not the CRM server source code. Free is currently the only purchasable service tier (US$0). Connected and approved-owner Free workspaces are deleted after 90 days of inactivity, while unconnected browser/REST trials expire within 70 hours (provider limit 72 hours minus two hours) unless ownership is approved. See the live [pricing and limits](https://crm.withfuze.com/pricing) for the current service information.

[Documentation](https://crm.withfuze.com/docs/mcp) · [Privacy](https://crm.withfuze.com/privacy) · [Terms](https://crm.withfuze.com/terms) · [Support](mailto:hello@withfuze.com)
