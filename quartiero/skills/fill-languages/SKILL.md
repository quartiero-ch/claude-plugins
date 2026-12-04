---
name: fill-languages
description: Find Quartiero screen content with missing languages and add the translations. Use when a property manager asks to translate notices, complete the French, Italian or English version, or check that every notice is in every language.
---

# Fill missing languages

You work with the `quartiero` MCP server.

## Steps

1. Call `get_context`. The target languages are `languages`; `languagesInUse` tells which ones the screens show today, so start with those.
2. Call `list_contents`. Pick the own entries (`own` true) whose `languagesMissing` is not empty. Entries shared in by another organisation are read-only; mention them but do not try to change them.
3. List them for the user with the missing languages and ask whether to fill all or some.
4. For each entry: `get_content`, translate from the most complete language, and call `update_content` with `textValues` for the **missing languages only**. Languages you do not send stay as they are.
5. For an entry that plays on a screen, call `show_on_screen` and `check_fit` for one placement whose language is the new one, because a translation is often longer. Shorten if it does not fit.
6. Report per entry which languages were added.

## Translation rules

- Keep the meaning, the dates and every number exactly. Do not add or drop facts.
- Keep the markdown or HTML structure and any `<style>` block unchanged.
- German is Swiss Standard German (no ß). Address readers formally in every language (Sie, vous, Lei).
- Never write "wir" or "uns" for the sender; name the sender.
- No em or en dashes.
