# Spacelift Devin Plugins

A [Devin plugin](https://docs.devin.ai/cli/extensibility/plugins/overview) repository for working with [Spacelift](https://spacelift.io) and the infrastructure it manages (OpenTofu / Terraform / Terragrunt / Pulumi).

## Installing

Install the repository's meta-plugin to install every required plugin in this collection:

```bash
devin plugins install banyanai/spacelift-devin-plugins
```

To install only the Spacelift plugin, reference its subdirectory:

```bash
devin plugins install banyanai/spacelift-devin-plugins#plugins/spacelift
```

The plugin declares the hosted Spacelift MCP server for the `lotus` account at `https://lotus.app.spacelift.io/mcp`. Devin uses browser-based OAuth for that server; each user signs in with their own Spacelift account because the server declaration sets `tokenScope` to `user`.

Spacelift does not yet include Devin's OAuth callback host in its built-in client list. Before connecting, a Spacelift account admin must open **Organization settings → OAuth redirect allowlist** in Spacelift and add `api.devin.ai`. Devin's callback URL is `https://api.devin.ai/mcp/oauth/callback`. Once the host is allowlisted, Spacelift's dynamic client registration handles the OAuth client; no pre-registered client ID or secret is needed.

## Plugins

| Plugin | Description |
|---|---|
| [`spacelift`](./plugins/spacelift) | Procedural guide and references for the hosted Spacelift MCP server: manage stacks, runs, policies, spaces, integrations, and the lifecycle of cloud resources through Intent. |

## Repository layout

```text
.
├── .devin-plugin/
│   └── plugin.json              # Root meta-plugin; requires plugins/spacelift
├── plugins/
│   └── spacelift/
│       ├── .devin-plugin/
│       │   └── plugin.json      # Native Devin plugin manifest
│       ├── .mcp.json            # Hosted Spacelift MCP server declaration
│       └── skills/
│           ├── spacelift/
│           └── spacelift-policy-writer/
├── LICENSE
└── README.md
```

The repository also retains the original Claude Code plugin manifests for compatibility, but `.devin-plugin/plugin.json` is the authoritative Devin manifest where both exist.

## Contributing

To add a new plugin:

1. Create a directory under `plugins/<name>/` with `.devin-plugin/plugin.json`.
2. Add skills under `plugins/<name>/skills/<skill-name>/SKILL.md` and any optional rules, hooks, or MCP declarations using the [Devin plugin format](https://docs.devin.ai/cli/extensibility/plugins/overview).
3. Add the plugin to the root meta-plugin's `requiredPlugins` or `optionalPlugins` list.

## License

[MIT](./LICENSE)
