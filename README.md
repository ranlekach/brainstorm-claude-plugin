# Brainstorm Context Map for Claude

Turn ideas, notes, and conversations into interactive **context maps** right inside Claude.
Pan and zoom the map, select a topic to ask Claude about it, challenge it, or find
sources, and explicitly expand topics with new branches. When you want more, open
the same map in [Brainstorm](https://brainstorm-map.com/) to navigate branches, connect
ideas, edit, save, and share.

## What's included

| Component | What it does |
| --- | --- |
| Brainstorm connector (`.mcp.json`) | Remote MCP server at `https://api.brainstorm-map.com/functions/v1/mcp` with an interactive map UI. No sign-in needed. |
| `context-map` skill | Teaches Claude when to use each tool, how to build a clear outline, and the privacy rules for mapping a chat. |
| `map-this` skill | One-step "map this conversation" (`/brainstorm-context-map:map-this [topic]` in Claude Code and Cowork). |

### Connector tools

| Tool | Behavior |
| --- | --- |
| `create_context_map_from_outline` | Stores a new anonymous map from a topic outline. |
| `create_context_map_from_text` | Structures notes you supply into a new map. |
| `render_context_map` | Shows a map as an interactive widget (read-only). |
| `expand_node` | Adds child topics to an existing map when you explicitly ask. |

## Install

**Claude (web, desktop) and Cowork:** Customize → Plugins, then find *Brainstorm Context Map*.

**Claude Code:**

```bash
claude plugin marketplace add ranlekach/brainstorm-claude-plugin
claude plugin install brainstorm-context-map@brainstorm
```

## Try it

- "Brainstorm map this conversation."
- "Create a context map for launching a neighborhood repair cafe: goals, volunteers, tools, venue, safety, and launch plan."
- "Make a context map from these notes: …"
- "Expand the Safety topic with equipment checks and volunteer briefing."

## Privacy

Mapping a chat sends only a concise outline of topics and notes, never your
conversation messages. The connector does not read your other chats, memory, or
your Brainstorm account library. Previewing a map needs no account; saving requires
a Brainstorm account. See the [privacy policy](https://brainstorm-map.com/plugin/privacy)
and [terms](https://brainstorm-map.com/plugin/terms).

## Support

- Docs and help: https://app.brainstorm-map.com/support
- Email: support@brainstorm-map.com

## License

MIT. See [LICENSE](LICENSE).

The Brainstorm name, logo, and icon are trademarks of BrainStorm Technologies LTD and are not licensed under MIT. The license covers only the files in this repository, not the Brainstorm service it connects to.
