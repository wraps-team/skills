# wraps-mcp-hosted

Claude Code plugin that connects the hosted Wraps MCP server, `https://api.wraps.dev/mcp`, to your session. Nothing to install and no AWS credentials. It serves the API-backed tools of [@wraps.dev/mcp](https://www.npmjs.com/package/@wraps.dev/mcp) for your Wraps organization.

For the SES tools that run on your machine against your own AWS account, install [`wraps-mcp`](../mcp) instead. The two use different server names (`wraps-hosted` and `wraps`), so they can be installed together.

## Install

In your shell, before you start Claude Code:

```bash
export WRAPS_API_KEY=wraps_...
```

In Claude Code:

```
/plugin marketplace add wraps-team/skills
/plugin install wraps-mcp-hosted@wraps
```

## Requirements

A Wraps API key in `WRAPS_API_KEY`, set in your shell before you start Claude Code. The plugin sends it as `Authorization: Bearer ${WRAPS_API_KEY}`. Only API keys work: a session token, such as the one `wraps auth login` stores, gets 401. If the variable is unset, Claude Code warns in `claude mcp list` and the server answers 401.

## Tools

The API-backed tools: contacts, segments, topics, templates, broadcasts, custom events, adding and removing suppressions, workflows and their executions, email metrics, inbound email, brand kits, account health and `email_check`. For agents it has only the read tools `list_agents` and `list_agent_approvals`.

It leaves out the AWS tools (`send_email`, `list_recent_sends`, `get_email_event_log`, `verify_domain_status`, `list_suppressions`, `get_setup_status`, `check_send_status`), which stay in `wraps-mcp`. It also has no `estimate_cost` (the public docs server at `https://wraps.dev/mcp` has it) and none of the agent approval and admin tools, so a held send is approved in the Wraps dashboard.

## Reads, writes and confirm

There is no write switch here: `WRAPS_WRITE_ENABLED` belongs to the local server. The key's scopes decide what a call may read or change, so give an agent that should only look a key with read scopes. A call the key's scopes or your plan do not allow comes back as a tool error. Destructive tools, for example `delete_contact` and `send_broadcast`, need `confirm: true`, and the tool refuses without it.

Setup for other clients, request details and rate limits are in the [hosted MCP docs](https://wraps.dev/docs/mcp-reference#hosted-mcp).

## Pairing with the skills

The `wraps` plugin in the same marketplace installs eight skills covering the SDKs, the CLI, the workflow DSL, and SES deliverability. The skills tell an agent how to build; this plugin lets it work with your Wraps account. They install separately.
