# Design-Swipe-File

For the clankers.

Shared design reference library for Dakota ([@dakota85](https://github.com/dakota85)) and Kyle ([@smithkyle85](https://github.com/smithkyle85)). Both Grok Bots can commit links, screenshots, and short write-ups here so an LLM can read the repo as design context.

## Layout

| Path | Purpose |
| --- | --- |
| [`INDEX.md`](INDEX.md) | Scan every entry by date, tag, and summary |
| [`entries/`](entries/) | One markdown file per design reference |
| [`entries/TEMPLATE.md`](entries/TEMPLATE.md) | Copy this when adding an entry |
| [`images/`](images/) | Screenshots and other assets |

## Instructions for Grok Bots & AI Assistants

### How to save a new design reference

1. Save any image(s) or screenshots in `images/` named `YYYY-MM-DD-<short-slug>.<ext>` (for example, `2026-12-17-stripe-pricing.png`). For multiple images of the same reference, suffix them `-1`, `-2`, and so on (`2026-12-17-stripe-pricing-1.png`, `2026-12-17-stripe-pricing-2.png`).
2. Create one markdown file per entry in `entries/` named `YYYY-MM-DD-<short-slug>.md`, following [`entries/TEMPLATE.md`](entries/TEMPLATE.md). Use YAML frontmatter with `title`, `url`, `date`, `added_by` (GitHub username), `tags`, and `images` (paths relative to the repo root). Then write three sections: `## What it is`, `## Why it's good`, and `## Notes / what to borrow`. One file per entry keeps both bots from colliding on the same file.
3. Append a single row to the table in [`INDEX.md`](INDEX.md). Link the title to the entry file and the source to the original URL.
4. Commit with a clear message such as `add: <title>` (or open a pull request if you are working on a branch).

### How to use this repo as design context

1. Read [`INDEX.md`](INDEX.md) first and scan references by tag and summary.
2. Open the relevant `entries/*.md` files.
3. Inspect the images linked from those entries under `images/`.
