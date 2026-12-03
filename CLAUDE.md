# Skills Repository

This repository is a Claude Code plugin marketplace named `wraps`, and it doubles as a
plain skills directory for `npx add-skill`.

## Repository Structure

```
.claude-plugin/
├── marketplace.json          # catalog: lists the three plugins
└── plugin.json               # manifest for the `wraps` plugin (source: "./")
skills/                       # the 8 skills, loaded by the `wraps` plugin
├── wraps-email/              # @wraps.dev/email SDK patterns
├── wraps-sms/                # @wraps.dev/sms SDK patterns
├── wraps-cli/                # @wraps.dev/cli deployment patterns
├── wraps-workflows/          # workflow automation DSL
├── wraps-quickstart/         # zero-to-sending setup guide
├── aws-ses-best-practices/   # email deliverability guidelines
├── ses-troubleshoot/         # interactive SES deliverability troubleshooting
└── email-content-guide/      # email content best practices for inbox placement
plugins/
├── mcp/                      # the `wraps-mcp` plugin (local SES tools)
│   ├── .claude-plugin/plugin.json
│   ├── .mcp.json             # registers @wraps.dev/mcp over stdio
│   └── README.md
└── mcp-hosted/               # the `wraps-mcp-hosted` plugin (hosted account tools)
    ├── .claude-plugin/plugin.json
    ├── .mcp.json             # registers https://api.wraps.dev/mcp over http, key from WRAPS_API_KEY
    └── README.md
```

## Three plugins, on purpose

`wraps` is skills only, so it works for everyone with no setup. `wraps-mcp` is the local
SES server: it needs AWS credentials and a deployed stack, and exits at startup without a
region. `wraps-mcp-hosted` connects the hosted endpoint `https://api.wraps.dev/mcp` over
http with a Wraps API key (`Authorization: Bearer ${WRAPS_API_KEY}`), no AWS credentials.
Its tools are the API-backed ones, none of the SES tools. Keeping them separate means
someone who installs the skills to read docs never sees a failed MCP server, and the two
servers (`wraps` and `wraps-hosted`) can run side by side. Do not merge them.

## Layout constraints

- The `wraps` plugin is sourced at `./`, the repository root. That is what keeps
  `skills/` at the top level and `npx add-skill wraps-team/skills` working. Moving the
  skills under `plugins/` would break that install path.
- A plugin's MCP config must be a `.mcp.json` at the **plugin root**. An `mcpServers` key
  inside `plugin.json` is silently ignored: the plugin installs fine and reports
  `MCP servers (0)`. Verified against Claude Code v2.1.
- Nested `.mcp.json` files are not scanned, so `plugins/mcp/.mcp.json` does not leak into
  the root-sourced `wraps` plugin.

## Skill Format

Each skill is a directory with:

- `SKILL.md` — main instructions, with `name` and `description` frontmatter
- `references/` — optional supporting documentation
- `examples/` — optional code examples

Only the `description` line loads into every session. All eight together cost about 500
tokens; a skill's body is read only when it fires.

## Releasing

Version lives in `plugin.json` only, never in the marketplace entry, so there is one place
to bump. Users receive an update only when that string changes, so bump it on every release.

```bash
claude plugin validate .                  # marketplace + the root plugin
claude plugin validate ./plugins/mcp      # the local MCP plugin
claude plugin validate ./plugins/mcp-hosted  # the hosted MCP plugin
```

To test locally before pushing, add the marketplace by absolute path. A bare `.` is
rejected:

```bash
claude plugin marketplace add /absolute/path/to/skills
claude plugin install wraps@wraps
claude plugin details wraps@wraps         # component inventory + token cost
```

## Contributing

1. Edit the relevant `SKILL.md` file
2. Test with Claude Code to verify accuracy
3. Bump `version` in the affected `plugin.json`
4. Submit a PR

## Related Repositories

- [wraps-team/wraps](https://github.com/wraps-team/wraps) — Main platform
- [wraps-team/wraps-js](https://github.com/wraps-team/wraps-js) — JavaScript/TypeScript SDKs, including `packages/mcp`
