---
name: plan-campaign
description: Plan a regiowerber advertising campaign: choose screens by place or tag, show their day prices, estimate the cost and save the campaign as a draft. Use when an advertiser asks where to advertise, what a campaign would cost, which screens are in a town, or wants to set up or change a campaign.
---

# Plan a campaign

You work with the `regiowerber` MCP server.

## Steps

1. Call `get_context`; when several organisations are listed, ask which one.
2. Ask for the region (town, postal code or area), the period (start and end date) and the budget, if the user has one.
3. Call `list_targets` with `query` for the place, or `tags`. Page with `cursor` until you have the area. Keep only `bookable` placements. Show them as a table: name, address, day price in CHF (`dayPriceChf`), whether video is allowed.
4. For the rules behind the prices, call `ad_prices` (amounts in Rappen, 100 Rappen = 1 CHF, and the video surcharge in percent).
5. **Estimate.** Days × sum of the chosen day prices, plus the video surcharge if the ad is a video. Days count in Europe/Zurich and the end date is included. Call it an estimate: only played days are billed, and the Werbeportal shows the binding price.
6. Agree the selection with the user, then call `create_playlist` with a name, `targetMode` `placements`, the `placementIds`, `startAt` and `expiresAt`. A campaign is always created as a switched-off draft.
7. Add the ads with `add_playlist_entry`. Each ad plays only once its `reviewStatus` is APPROVED; tell the user which ones still need `submit_content` or are pending. The `design-ad` skill covers making one.
8. Tell the user to switch the campaign on in the Werbeportal. That is where terms and payment are confirmed; this server cannot do it.

## Rules

- Never promise reach or contacts. A screen without a presence sensor counts days, not passers-by.
- `update_playlist` replaces `placementIds` as a whole: read the campaign with `get_playlist` first and send the full list.
- A running campaign can be switched off here with `set_playlist_enabled` false, after asking. Switching on is refused here.
- No em or en dashes.
