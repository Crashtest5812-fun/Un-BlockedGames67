---
name: new-link-game
description: Add an externally hosted game URL to the site's game catalog. Use when the user says “new link game” or asks to add a game by URL.
---

# Add an externally hosted game

When invoked, add one externally hosted game to the `const games` array in `index.html`. Collect the game URL, display name, and image URL in separate turns; never ask for more than one missing value at a time.

## Collect details

Ask only for details the user has not already provided, in this order:

1. Ask for the game URL. Require a complete `https://` or `http://` address.
2. After receiving it, ask for the display name.
3. After receiving the name, ask for the image URL. Require a complete `https://` or `http://` address.

Wait for each answer before asking the next question. Do not guess missing values or ask for category/art colors.

## Add and validate

1. Check the `const games` array for an existing entry with the same URL or name. If it already exists, tell the user rather than adding a duplicate.
2. Add exactly one catalog object, following nearby entries:
   - `name`: the user's display name
   - `category`: the best-fitting existing category: `Sports`, `Racing`, `Arcade`, `Puzzle`, `Casual`, `Horror`, or `Other`
   - `href`: the supplied game URL
   - `image`: the supplied image URL
   - `emoji`: `null`
   - `artStart` and `artEnd`: suitable colors consistent with nearby entries
3. Preserve unrelated edits and the existing catalog order. Do not download or modify the linked game or image.
4. Run `python scripts/validate_catalog.py` and fix any validation errors caused by the new entry.
5. Report the game name and URL added. Add only one game per invocation.
