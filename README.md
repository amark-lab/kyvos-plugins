# Kyvos Plugins - Marketplace

Official marketplace for Kyvos-enhanced plugins.

## What's Included

This marketplace contains the **kyvos** - a data analysis plugin customized for Kyvos analytics platforms with:

- SQL query generation from natural language
- Semantic model integration
- Business intelligence workflows
- Statistical analysis capabilities


## One plugin, three hosts

The skills, commands, and Kyvos MCP connection live once, under `plugins/kyvos/`. Each host only needs its own manifest. There is no separate Cursor plugin and no separate xAI plugin.

| Host | How it loads this repo |
| --- | --- |
| Claude Cowork / Claude Code | `.claude-plugin/marketplace.json` |
| xAI Grok | `.grok-plugin/marketplace.json` and `plugins/kyvos/.grok-plugin/plugin.json`. Grok also accepts the `.claude-plugin/` copies. |
| Cursor | `.cursor-plugin/marketplace.json`, plus `plugins/kyvos/.cursor-plugin/plugin.json` and `plugins/kyvos/mcp.json` |

Skills call the connected Kyvos MCP tools by name: `kyvos_get_aispace`, `kyvos_get_semantic_model`, and `kyvos_execute_query`. Those names are the same on every host. The server is `https://mcp.kyvos.cloud/sse`. Each account completes its own Kyvos sign-in; the plugin does not embed a user, folder, or token.

## Install on another account

1. Copy `kyvos-plugin-1.1.0.zip` and unzip it.
2. In Cursor, Claude, or Grok, add this folder as a local plugin marketplace. Cursor reads `.cursor-plugin/marketplace.json`. Claude reads `.claude-plugin/marketplace.json`. Grok reads `.grok-plugin/marketplace.json`.
3. Enable the **kyvos** plugin.
4. When the Kyvos connection asks to sign in, use the other account. Approve the prompt. That account then sees its own AI Spaces.
5. Smoke test with: "Which semantic models are in this AI Space?" The agent should call `kyvos_get_aispace` and list that account's models.

## Structure

```
kyvos-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Claude catalog (Grok reads this too)
├── .grok-plugin/
│   └── marketplace.json          # Grok catalog, same plugin
├── .cursor-plugin/
│   └── marketplace.json          # Cursor catalog
├── plugins/
│   └── kyvos/
│       ├── .claude-plugin/
│       │   └── plugin.json
│       ├── .grok-plugin/
│       │   └── plugin.json
│       ├── .cursor-plugin/
│       │   └── plugin.json
│       ├── skills/
│       ├── commands/
│       ├── .mcp.json             # Claude / Grok MCP connection
│       └── mcp.json              # Cursor MCP connection
└── README.md
```



## Support

For issues or questions, please contact support@kyvos.io
