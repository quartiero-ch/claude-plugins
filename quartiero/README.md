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

## Requirements

A Quartiero account with access to at least one organisation. Without an account, use the public connector `https://mcp-public.quartiero.ch/mcp` for prices and legal texts.

## Support

https://www.quartiero.ch

## Licence

MIT, see [LICENSE](LICENSE).
