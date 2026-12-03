# wraps-mcp

Claude Code plugin that connects [@wraps.dev/mcp](https://www.npmjs.com/package/@wraps.dev/mcp) to your session. This is the local SES plugin: the server runs on your machine over stdio and talks to your own AWS account, and your AWS credentials never leave it. For your Wraps account tools with no AWS credentials, see [`wraps-mcp-hosted`](../mcp-hosted), which connects `https://api.wraps.dev/mcp` with a Wraps API key.

## Install

```bash
/plugin marketplace add wraps-team/skills
/plugin install wraps-mcp@wraps
```

To use the hosted server instead of, or beside, this one: `/plugin install wraps-mcp-hosted@wraps`.

## Requirements

Install this after your stack is deployed, not before.

1. A deployed Wraps email stack (`wraps email deploy`). Without it, every tool except `estimate_cost` has nothing to read.
2. AWS credentials in your shell, the same profile the Wraps CLI uses.
3. A region. The plugin ships no `env` block on purpose, so the server inherits `AWS_REGION` or `AWS_PROFILE` from your shell. It exits at startup if neither supplies one. SES identities are per region, so a domain verified in a different region reads as "not found".

## Tools (local SES)

| Tool | Description | Write? |
|------|-------------|--------|
| `list_recent_sends` | List recent sends from your email history | No |
| `get_email_event_log` | Full delivery event log for a message: Send, Delivery, Bounce, Complaint, Open, Click | No |
| `verify_domain_status` | Verification and DKIM status of a sending domain | No |
| `list_suppressions` | Addresses on your SES suppression list, or check one address exactly | No |
| `estimate_cost` | Estimate monthly Wraps and AWS cost for a send volume. Needs no AWS credentials | No |
| `check_send_status` | Poll the outcome of a `pending_approval` send by `approvalId` (enforced mode only) | No |
| `send_email` | Send a transactional email via your SES account | Yes |

## Hosted account tools

Contacts, templates, broadcasts, segments, topics, workflows and the rest of the Wraps API tools are not in this plugin's default tool set. They come from the hosted server through [`wraps-mcp-hosted`](../mcp-hosted), with a Wraps API key and no AWS credentials. The local server also registers them when it finds a Wraps credential: `WRAPS_API_KEY` in your shell, or a `wraps auth login` session.

## Sending

`send_email` is off by default. To turn it on, set `WRAPS_WRITE_ENABLED=true` and `WRAPS_FROM_EMAIL` in your shell before starting Claude Code. `WRAPS_WRITE_ENABLED=true` also turns on the API write tools when the server registers them. Without it, every tool is read-only.

## Pairing with the skills

The `wraps` plugin in the same marketplace installs eight skills covering the SDKs, the CLI, the workflow DSL, and SES deliverability. The skills tell an agent how to build; this plugin lets it check what your account is actually doing. They are useful together and install separately.
