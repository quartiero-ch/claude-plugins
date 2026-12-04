# regiowerber for Claude

regiowerber is the marketplace for advertising on local screens in Swiss stairwells and shops, run by Quartiero GmbH. This plugin lets Claude design your ad, check how it looks on the real screens, submit it for approval and plan where and when it runs.

## What it does

- **design-ad**: writes an ad in the languages of the screens, shows it on a real screen, checks that it fits in every layout and submits it for approval.
- **plan-campaign**: picks screens by place and tag, shows day prices, estimates the cost and saves the campaign as a draft. You switch it on yourself in the Werbeportal.
- **check-location**: looks up a screen by the short code shown in its top right corner, with its profile and day price.

## What it sends and where

The plugin contains no code. It connects Claude to one server, `https://mcp.regiowerber.ch/mcp`, operated by Quartiero GmbH in Switzerland. You sign in with your regiowerber account (OAuth); Claude never sees your password. Through that server Claude reads and changes the ads, media and campaigns of the organisations your account belongs to, and nothing else. If you ask for a logo from your website, the server fetches that one file from the address you give. It never starts or pays for a campaign; that stays in the Werbeportal. Nothing is sent to third parties. Privacy policy: https://www.regiowerber.ch/privacy

## Install

In Claude Code:

```
/plugin install regiowerber --marketplace quartiero-ch/claude-plugins
```

In claude.ai, add it under Customize > Plugins once it is listed in the directory. On first use Claude asks you to sign in.

## Without the plugin: the plain connectors

The plugin adds skills on top of the connector. The same server also works on its own, without
the skills:

- **claude.ai and Claude Desktop** (then also on mobile): Customize > Connectors > Add custom connector, URL
  `https://mcp.regiowerber.ch/mcp`, then Connect and sign in with your regiowerber account.
- **Claude Code:** `claude mcp add --transport http regiowerber https://mcp.regiowerber.ch/mcp`, then `/mcp` to
  sign in.
- **Other assistants** that support remote MCP servers with OAuth: the same URL.

Which organisations a connection reaches is set in the regiowerber portal under „KI-Verbindungen“ on
your profile page; with one advertiser organisation where you are owner or administrator it is enabled at the
first call. There you can also disconnect it. Step by step: https://www.regiowerber.ch/help/guides/ki-assistent-verbinden

**Without an account** the public connector `https://mcp-public.regiowerber.ch/mcp` answers general
questions (prices, terms, a preview of a screen) with no sign-in: add it the same way and choose no
authentication. Guide: https://www.regiowerber.ch/help/guides/ki-assistent-ohne-konto

## Requirements

A regiowerber account with the role owner or administrator in an advertiser organisation; registering is free.

## Support

https://www.regiowerber.ch

## Licence

MIT, see [LICENSE](LICENSE).
