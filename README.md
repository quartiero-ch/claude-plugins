# Quartiero plugins for Claude

Two plugins for the screens of Quartiero GmbH in Swiss stairwells and shops:

- [`quartiero`](quartiero/) for property managers who run the screens of their buildings as a digital notice board.
- [`regiowerber`](regiowerber/) for advertisers who book local screens through the regiowerber marketplace.

Each plugin bundles the signed-in MCP server of its brand with skills for the typical jobs. Neither plugin contains code: no hooks, no scripts, no local servers.

## Install in Claude Code

```
/plugin install quartiero --marketplace quartiero-ch/claude-plugins
/plugin install regiowerber --marketplace quartiero-ch/claude-plugins
```

On first use Claude asks you to sign in with your Quartiero or regiowerber account (OAuth). The plugins see only the organisations your account belongs to.

## Connectors without the plugins

Each plugin's server works on its own as a connector, without the skills, in claude.ai, Claude Desktop, Claude Code and other assistants that support remote MCP servers:

| | Signed in (your account) | Public (no account, read only) |
|---|---|---|
| Quartiero | `https://mcp.quartiero.ch/mcp` | `https://mcp-public.quartiero.ch/mcp` |
| regiowerber | `https://mcp.regiowerber.ch/mcp` | `https://mcp-public.regiowerber.ch/mcp` |

How to add them is in each plugin's README and in the guides on www.quartiero.ch and www.regiowerber.ch.

## Licence

MIT, see [LICENSE](LICENSE).
