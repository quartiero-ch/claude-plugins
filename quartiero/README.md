# Quartiero for Claude

Quartiero puts touch screens into the stairwells of Swiss apartment buildings. The property manager uses them as a digital notice board: house rules, notices, the waste calendar. This plugin lets Claude do that work with you, from writing a notice to putting it on the right screens.

## What it does

- **write-notice**: writes a notice in every language your screens need, shows it on a real screen, checks that it fits and adds it to a playlist from the date you choose.
- **tidy-playlists**: shows what plays where and when, and switches off what is out of date after asking you.
- **fill-languages**: finds content with missing languages and adds them.
- **explain-offer**: explains the Quartiero offer, prices, delivery and legal texts.

## What it sends and where

The plugin contains no code. It connects Claude to one server, `https://mcp.quartiero.ch/mcp`, operated by Quartiero GmbH in Switzerland. You sign in with your Quartiero account (OAuth); Claude never sees your password. Through that server Claude reads and changes the content, media and playlists of the organisations your account belongs to, and nothing else. The server records which tool was called and by whom, like any change in the portal. Nothing is sent to third parties. Privacy policy: https://www.quartiero.ch/privacy

## Install

In Claude Code:

```
/plugin install quartiero --marketplace quartiero-ch/claude-plugins
```

In claude.ai, add it under Customize > Plugins once it is listed in the directory. On first use Claude asks you to sign in.

## Without the plugin: the plain connectors

The plugin adds skills on top of the connector. The same server also works on its own, without
the skills:

- **claude.ai and Claude Desktop** (then also on mobile): Customize > Connectors > Add custom connector, URL
  `https://mcp.quartiero.ch/mcp`, then Connect and sign in with your Quartiero account.
- **Claude Code:** `claude mcp add --transport http quartiero https://mcp.quartiero.ch/mcp`, then `/mcp` to
  sign in.
- **Other assistants** that support remote MCP servers with OAuth: the same URL.

Which organisations a connection reaches is set in the Quartiero portal under „KI-Verbindungen“ on
your profile page; with one property management where you are owner or administrator it is enabled at the
first call. There you can also disconnect it. Step by step: https://www.quartiero.ch/help/guides/ki-assistent-verbinden

**Without an account** the public connector `https://mcp-public.quartiero.ch/mcp` answers general
questions (prices, terms, a preview of a screen) with no sign-in: add it the same way and choose no
authentication. Guide: https://www.quartiero.ch/help/guides/ki-assistent-ohne-konto

## Requirements

A Quartiero account with the role owner or administrator in at least one property management.

## Support

https://www.quartiero.ch

## Licence

MIT, see [LICENSE](LICENSE).
