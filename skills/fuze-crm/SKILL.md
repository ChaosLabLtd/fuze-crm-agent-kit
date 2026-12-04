---
name: fuze-crm
description: Manage contacts, companies, sales opportunities, tasks, notes, dashboards and follow-up workflows in Fuze CRM. Use when the user asks to connect to Fuze, set up a CRM workspace, maintain their Fuze records, review their sales pipeline, or try a fictional CRM demo.
metadata:
  version: "1.1.0"
---

# Fuze CRM

Use the user's existing Fuze CRM connection for their requested CRM work. The hosted MCP server is `https://crm.withfuze.com/mcp` (Streamable HTTP, OAuth). A connection is scoped to one private workspace.

## Try first, connect when requested

- Reuse an existing authorized Fuze workspace or securely stored trial credentials. For MCP, call `workspace` first. It returns table and field keys, plan, limits, usage and dashboards. Do not create a second workspace to do the same work.
- When the user authorizes a free trial and an agent has HTTPS tools and secure credential storage, use `POST https://crm.withfuze.com/api/pilot/workspaces` with `Content-Type: application/json` and `{}`. No email, card or connector is needed. Store the returned `agentToken` and `claimToken` securely without printing the response or tokens. Never expose credentials in messages, public files, CRM data or logs. Use `GET /api/pilot/workspace` and `POST /api/pilot/commands/{op}` with the agent bearer token. See the [official API guide](https://crm.withfuze.com/llms.txt).
- A browser-capable assistant can open the [live demo](https://crm.withfuze.com/demo), click Start free live demo with the user's authorization, choose Add a sample company, then Create record. Verify the fictional company is saved. A chat that can only read pages should offer the demo link, not claim to have created a workspace. If secure credential storage is unavailable, prefer the browser demo or share its link.
- Show the user a saved record before suggesting ongoing access. If the user specifically requests MCP, use the client's normal remote connection flow and let them approve access. On the Fuze consent page they choose **Allow new workspace**, **Allow current browser demo**, or **Allow verified owner workspace** when available. To attach an existing demo, they need its active session in the same browser; to attach an owner workspace, they must be verified and signed in. If an eligible session is missing, select **Check for existing workspace**. Do not attach raw REST tokens; an HTTP trial must go through approved ownership and owner sign-in first. Never choose a workspace or approve consent on the user's behalf.
- Do not start a trial, connect a client, install a skill or write a sample record merely because you read these instructions.

## Client setup

For Claude, use the [official Fuze CRM directory listing](https://claude.ai/directory/bb00da6a-472b-450c-81d6-e2e942cbec33). For other clients, see [agent setup](https://crm.withfuze.com/for-agents).

- [Claude Code](https://crm.withfuze.com/guides/claude-code): `claude mcp add --transport http fuze-crm https://crm.withfuze.com/mcp`, then `/mcp` in Claude Code for authorization.
- [Codex](https://crm.withfuze.com/guides/codex): `codex mcp add fuze-crm --url https://crm.withfuze.com/mcp`, then `codex mcp login fuze-crm`.
- [OpenClaw](https://crm.withfuze.com/guides/openclaw): configure native OAuth using `openclaw mcp set fuze-crm '{"url":"https://crm.withfuze.com/mcp","transport":"streamable-http","auth":"oauth"}'`, then `openclaw mcp login fuze-crm`. This uses shared operator credentials: use a trusted private installation with appropriate access policies. The optional [ClawHub skill](https://clawhub.ai/sp-cl/skills/fuze-crm) can be installed with `openclaw skills install @sp-cl/fuze-crm` after review; installation alone grants no access.

## Work with the user's records

1. Read `workspace` to discover the schema (REST: `GET /api/pilot/workspace` with the bearer token). The built-in tables are `crm_company`, `crm_person`, `crm_deal`, `crm_task` and `crm_note`. Use the live schema rather than guessing field names, relation targets or select choices.
2. Search existing records with `list_records` before creating or updating them; page if necessary. Identify the exact record before changing it. Use its returned ID for relationships and updates.
3. Perform only the writes the user authorized. For an example workspace, use clearly fictional records. Explain impact before deleting records, replacing a handover link, or enabling a workflow that makes future changes. Never delete an actual customer record as part of a demo or test.
4. Read back saved records or workflow runs and report the actual outcome. If a tool reports an error, say which action failed; do not invent an ID, result or completed write.

### Small examples

- Find a company: `list_records` with `{"table":"crm_company","search":"Acme Ltd"}`.
- Add a fictional company when requested: `create_record` with `{"table":"crm_company","data":{"name":"Acme Ltd"}}`.
- Verify the save: call `list_records` with `{"table":"crm_company","search":"Acme Ltd"}` and confirm the returned record matches the one created, including its ID. For REST use the same JSON against `POST /api/pilot/commands/create_record` and `POST /api/pilot/commands/list_records` with `Content-Type: application/json` and a bearer credential read directly from protected storage. Use `GET /api/pilot/workspace` first to discover the schema. Report only the requested fictional record and actual readback result, not any token, request header or full credential-bearing response. If the create response was lost, search for the record before trying another write.
- Review the sales pipeline: `chart` with `{"table":"crm_deal","field":"stage"}`. Confirm the field exists and distinguish counts from monetary totals.
- Save a pipeline dashboard: `create_dashboard` with `{"name":"Pipeline","charts":[{"title":"Deals by stage","table":"crm_deal","field":"stage"}]}`.
- With the user's approval, create a task when a deal is created using `create_workflow` with `{"name":"Follow up new deals","trigger":{"table":"crm_deal","event":"record_created"},"steps":[{"action":"create_record","table":"crm_task","data":{"title":"Follow up: {{record.name}}","status":"To do","deal":"{{record.id}}"}}]}`. Check recent `list_workflow_runs` after a matching change. Pause using `set_workflow_enabled` if requested.

## Limits and ownership

Free is currently the only purchasable tier (US$0). It allows 1,000 records, 10 MB of logical record data, six tables (including five built-ins), two dashboards, 20 workflows and 5,000 record writes per UTC day. Read `workspace` for current limits. Connected and approved-owner Free workspaces are removed after 90 days of inactivity; unconnected browser/REST trials expire within 70 hours (provider limit 72 hours minus two hours) unless ownership is approved. Workflows run immediately on record events, one to three steps; no scheduled execution, cascading workflows, email, file uploads, payments or other external actions.

When a user explicitly wishes to take ownership, choose Take over workspace in a browser trial, use the REST `claimToken` or use `get_claim_link` for an unowned MCP workspace (it invalidates earlier handover codes). Direct the intended owner to the private handover flow; do not print or expose the token in public or shared messages. They enter their name and email on the handover page and await approval before expiry. Approved owners keep the same workspace and can sign in to authorize additional MCP connections explicitly. No agent plan purchase or automatic human-account approval.

Reference: [MCP tools and HTTP API](https://crm.withfuze.com/docs/mcp) · [Privacy](https://crm.withfuze.com/privacy) · [Terms](https://crm.withfuze.com/terms).
