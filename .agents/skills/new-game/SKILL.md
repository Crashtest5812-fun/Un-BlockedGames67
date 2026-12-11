---
name: new-game
description: Find newly added game files in Assets/Games and add one to the site catalog. Use when the user says “new game”, asks to add a game, or wants to register a game file.
---

# Add a new game

When invoked, register one new game file in the site's catalog. Ask for the display name and image URL in separate turns; never ask for both in the same question.

## Find the game file

1. Work from the repository root.
2. Inspect `Assets/Games/` and the `const games` array in `index.html`. Compare file paths to catalog `href` values after URL-decoding local paths.
3. Use Git's changed/untracked file list to identify newly added game files. Treat only files inside `Assets/Games/` that are not already in the catalog as candidates. Do not treat old, tracked, unlisted files as new without confirming with the user.
4. If there are multiple candidates, show their filenames and ask which one to add. Process only one game at a time. If no candidate exists, tell the user to add the game file to `Assets/Games/` first.
5. Confirm the selected file exists and is not already cataloged before asking for metadata.

## Ask for metadata

Ask only for information that the user has not already provided:

1. Ask for the game's display name. Wait for the answer before asking anything else.
2. Then ask for the image address (a full `https://` or `http://` URL). Wait for the answer before editing files.

Do not combine these questions, guess either answer, or ask for category/art colors. Infer the best category from the game and use suitable card art colors, following nearby catalog entries. Use `Other` only if no category fits.

## Update and validate

Add exactly one object for the selected file to the `const games` array in `index.html`, matching the existing object style and fields:

- `name`: the user's display name
- `category`: one of `Sports`, `Racing`, `Arcade`, `Puzzle`, `Casual`, `Horror`, or `Other`
- `href`: repository-relative path to the selected file, URL-encoding spaces and other characters as needed
- `image`: the image URL supplied by the user
- `emoji`: `null`
- `artStart` and `artEnd`: suitable colors consistent with nearby entries

Preserve unrelated edits and the existing catalog order. Do not modify the game file itself or add any assets unless the user asks.

Run `python scripts/validate_catalog.py`. Fix any validation errors caused by this catalog entry, then report the game name and file added. Do not start another candidate until this one is complete.