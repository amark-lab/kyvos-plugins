# Kyvos Plugins - Marketplace

Official marketplace for Kyvos-enhanced plugins.

## What's Included

This marketplace (`kyvos-marketplace`) contains **kyvos-analytics**, a data analysis plugin customized for Kyvos analytics platforms with:

- SQL query generation from natural language
- Semantic model integration
- Business intelligence workflows
- Statistical analysis capabilities


## One plugin, three hosts

The skills and Kyvos MCP connection live once, under `plugins/kyvos-analytics/`. Cursor and Grok Build desktop share `.cursor-plugin/`. Claude uses `.claude-plugin/`.

| Host | How it loads this repo |
| --- | --- |
| Cursor | `.cursor-plugin/marketplace.json`, plus `plugins/kyvos-analytics/.cursor-plugin/plugin.json` and `plugins/kyvos-analytics/mcp.json` |
| Claude Cowork / Claude Code | `.claude-plugin/marketplace.json` and `plugins/kyvos-analytics/.mcp.json` |
| Grok Build desktop | The Cursor files: `.cursor-plugin/marketplace.json`, `plugins/kyvos-analytics/.cursor-plugin/plugin.json` and `plugins/kyvos-analytics/mcp.json`. The manifest's `"mcpServers": "./mcp.json"` is required: without it Grok picks `.mcp.json` first, whose `${user_config.*}` placeholders it cannot fill. |

Skills call the connected Kyvos MCP tools by name: `kyvos_get_aispace`, `kyvos_get_semantic_model`, and `kyvos_execute_query`. Those names are the same on every host. On import, the host asks for the Kyvos MCP server URL, folder name, and AI Space name, and sends the last two as the `Kyvos-Folder-Name` and `Kyvos-Entity-Name` headers. Each account completes its own Kyvos sign-in; the plugin does not embed a user, folder, or token.

## Install on another account

1. Use this marketplace folder.
2. In Cursor, Claude, or Grok, add this folder as a local plugin marketplace. Cursor reads `.cursor-plugin/marketplace.json`. Claude and Grok read `.claude-plugin/marketplace.json`.
3. Enable the **kyvos-analytics** plugin.
4. When the Kyvos connection asks to sign in, use the other account. Approve the prompt. That account then sees its own AI Spaces.
5. Smoke test with: "Which semantic models are in this AI Space?" The agent should call `kyvos_get_aispace` and list that account's models.

## Structure

```
kyvos-plugins/
├── .claude-plugin/
│   └── marketplace.json          # Claude and Grok catalog
├── .cursor-plugin/
│   └── marketplace.json          # Cursor catalog
├── plugins/
│   └── kyvos-analytics/
│       ├── .claude-plugin/
│       │   └── plugin.json       # Claude manifest; Grok falls back to this
│       ├── .cursor-plugin/
│       │   └── plugin.json
│       ├── skills/
│       ├── .mcp.json             # Claude / Grok MCP connection
│       └── mcp.json              # Cursor MCP connection
└── README.md
```



## Support

For issues or questions, please contact support@kyvos.io
