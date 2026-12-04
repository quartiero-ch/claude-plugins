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

## Without an account

To read prices, locations and legal texts without an account, add the public connector of the brand instead: `https://mcp-public.quartiero.ch/mcp` or `https://mcp-public.regiowerber.ch/mcp`.

## Licence

MIT, see [LICENSE](LICENSE).
