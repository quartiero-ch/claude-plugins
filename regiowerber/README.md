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

## Requirements

A regiowerber account. Without an account, use the public connector `https://mcp-public.regiowerber.ch/mcp` for locations, prices and legal texts.

## Support

https://www.regiowerber.ch

## Licence

MIT, see [LICENSE](LICENSE).
