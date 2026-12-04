---
name: write-notice
description: Write a notice (Aushang) for the Quartiero stairwell screens and put it on the screens from a chosen date. Use when a property manager asks to write, post, announce or publish something for residents, such as a water shut-off, a staircase cleaning, a lift repair, a house meeting, house rules or a waste collection change.
---

# Write a notice for the stairwell screens

You work with the `quartiero` MCP server. Every call below is one of its tools.

## Steps

1. **Context.** Call `get_context`. Note `languages` (write all of them), `languagesInUse` (what the screens show today), the organisation and the `environment`. When `organisations` lists several, ask which one and pass its id as `organisationId` from then on.
2. **What and when.** Ask only what you cannot infer: what happens, which building or buildings, from when the notice should show and until when. A date alone is fine; the server reads it in Europe/Zurich.
3. **Template.** Call `list_templates` once. A text notice is the `document` template with `format` `markdown` unless the user wants an image or a PDF. Respect the limits it names.
4. **Write.** Call `create_content` with a short name (it becomes the tab label) and the text in **every** language of `languages`, in `textValues`. Say which languages you wrote.
5. **Preview.** Call `list_targets`, pick a placement of the affected building with `screenBound` true, and call `show_on_screen`. Then call `check_fit` with the same `placementId`. If it does not fit in a zone state, shorten the text (`edit_content_text` for a small change, `update_content` for more) and check again.
6. **Show it.** Call `list_playlists`, choose the info playlist that reaches the building (`playlist_reach` tells you where a playlist plays), and confirm the choice with the user. Then `add_playlist_entry` with `visibleFrom` and, if given, `visibleUntil`.
7. **Report.** Say where and from when it shows, and give `preview_link` for a look in the portal.

## Writing rules for screen text

- German is Swiss Standard German: no ß, write ss.
- Address residents formally (Sie), never du.
- Never write "wir" or "uns" for the property manager or for Quartiero; name the sender instead ("Die Verwaltung", or the company name from `get_context`).
- No em or en dashes. Use a comma, a colon or a new sentence.
- Short: a heading, the what, the when, what residents should do, who to contact. A screen is read in passing.
- Dates as 12.03.2026, times as 08.00 Uhr in German; use the usual form of each other language.
- Do not invent facts, phone numbers or names. Ask, or leave a clear placeholder and say so.

## Do not

- Do not add the notice to a playlist before the user confirmed which playlist.
- Do not switch a playlist on or off as a side effect.
