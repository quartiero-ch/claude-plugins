---
name: design-ad
description: Design an ad (Sujet) for regiowerber screens, check how it looks and fits on a real screen, and submit it for approval. Use when an advertiser asks to create, design, change or submit an ad, a creative or a Werbesujet for local screens.
---

# Design an ad

You work with the `regiowerber` MCP server. Every call below is one of its tools.

## Steps

1. **Context.** Call `get_context`. Note `languages`, `needsApproval` (true for advertisers) and the organisation. When `organisations` lists several, ask which one and pass its id as `organisationId`.
2. **Brief.** Ask only what you cannot infer: what is advertised, the offer, the call to action, contact or web address, the languages of the region, and whether a logo or picture should appear.
3. **Formats.** Call `list_screen_formats`. Your ad plays in the ad zone; size it for **every** zone state listed, not for the whole screen. Note `videoAllowed` and `maxDisplaySeconds`. Call `list_templates` for the fields and limits.
4. **Media.** For a logo or picture on the advertiser's website, use `upload_media_from_url` with the address of the file itself. With a shell, use `request_upload` and `finish_upload` for a local file. Use only the returned `/cdn/assets/...` address. Check `list_media` before uploading something twice.
5. **Write.** Call `create_content` with a clear name and the text in every language the campaign needs (usually all of `languages`); say which ones you wrote.
6. **Check.** Call `list_targets`, pick a bookable placement with a screen, call `show_on_screen`, then `check_fit` with the same `placementId`. Fix overflow with `edit_content_text` (small change) or `update_content`, and check again.
7. **Submit.** Show the user the result and ask before you call `submit_content`. After it, `reviewStatus` is PENDING until the operators of the booked screens decide. Give `preview_link`.

## Rules

- Any change to the content after submitting sets it back to draft. Submit it again and tell the user.
- German is Swiss Standard German (no ß). Address readers formally (Sie).
- No em or en dashes.
- Write only claims the advertiser gave you. No invented prices, discounts or testimonials.
- Reference only own media. Foreign image addresses are refused.
