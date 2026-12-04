---
name: explain-offer
description: Explain what Quartiero offers property managers, with current screen prices, delivery and the legal texts, and show how a notice looks on a screen. Use when someone asks what Quartiero is, what the screens cost, whether they can be delivered, what the AGB or the data processing agreement say, or wants to see an example.
---

# Explain the Quartiero offer

You work with the `quartiero` MCP server. The tools here are read-only.

## Steps

1. Call `about` first. It is the site's own description with links; base the explanation on it, not on general knowledge.
2. For prices call `screen_prices`. Amounts are whole CHF as the answer states in `amountsIn`; quote them as given and say whether they are one-off or per month. Do not compute discounts or totals the answer does not give.
3. For delivery call `availability` with the size and the number of screens. No means the date is confirmed with the order, not that ordering is impossible. Do not guess stock.
4. For legal questions call `legal_text` (`AGB_OWNER` for the terms, `AVV` for data processing). Quote the relevant passage and give `pageUrl`. Do not give legal advice beyond what the text says.
5. To show what a notice looks like, call `show_example` with a short sample text in the user's language.
6. End with the next step: the website from `about`, or ordering in the portal.

## Rules

- When these tools are not available (an account without a brand, or no sign-in), say so and point to the public connector `https://mcp-public.quartiero.ch/mcp` or to https://www.quartiero.ch.
- Write about Quartiero in the third person ("Quartiero liefert"), never "wir".
- No em or en dashes.
