---
name: check-location
description: Look up one regiowerber advertising screen by the short code shown in its top right corner and explain what it costs and where it stands. Use when someone gives a code like K7M-2QX, asks about a screen they saw, or wants to know whether a location is worth booking.
---

# Check a location by its short code

You work with the `regiowerber` MCP server.

## Steps

1. Call `location_profile` with the short code exactly as the user gives it; case, spaces and hyphens do not matter. Pass `language` for the user's language.
2. Present: address, kind of location, description, photos if any, the day price (`dayRappen` in Rappen, so divide by 100 for CHF), the video surcharge, and whether the screen has a presence sensor. Without one, booked days are still played and billed, but reach stays 0.
3. Put the price in context with `ad_prices` (the range of day prices on the marketplace).
4. For screens nearby, call `ad_locations` with the town or postal code as `place`.
5. Offer the next step: a cost estimate or a draft campaign with the `plan-campaign` skill, or an ad with `design-ad`.

## Rules

- An unknown code: say so and ask the user to check the code on the screen. Do not guess a similar one.
- Quote prices as given; do not compute discounts.
- No em or en dashes.
