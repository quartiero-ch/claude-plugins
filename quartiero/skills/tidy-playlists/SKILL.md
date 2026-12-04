---
name: tidy-playlists
description: Show what plays on the Quartiero screens, where and until when, and clean up outdated notices. Use when a property manager asks what is on the screens, what shows in a building, which notices are old, or wants to pause, reorder or retire notices or playlists.
---

# Plan and tidy the playlists

You work with the `quartiero` MCP server.

## Steps

1. Call `get_context`; when several organisations are listed, ask which one.
2. Call `list_playlists`. For each info playlist that matters, call `get_playlist` for its entries (order, `visibleFrom`, `visibleUntil`, enabled) and `playlist_reach` for the placements it reaches.
3. Present it as a short overview per playlist: where it plays, what plays in which order, what is already over (`visibleUntil` in the past), what has not started yet, and what is switched off. Times are in Europe/Zurich.
4. Propose changes as a list and wait for a yes before you change anything:
   - an outdated entry: pause it with `update_playlist_entry` and `enabled` false, or remove it with `remove_playlist_entry` (the content stays in the library);
   - an entry without end: set `visibleUntil`;
   - order: `update_playlist_entry` with `position`;
   - a playlist nobody needs: `set_playlist_enabled` false. There is no delete; switching off is how a playlist is retired.
5. After the changes, show the new state of the playlists you touched.

## Rules

- `set_playlist_enabled`, `update_playlist`, `update_playlist_entry` and `remove_playlist_entry` change what residents see. Name the playlist and the effect, and ask first, every time.
- `update_playlist` replaces `placementIds` and `tags` as a whole. Read the playlist first and send the full list.
- Do not touch advertising (werbe) playlists; they are not the property manager's.
