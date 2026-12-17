# Design-Swipe-File

For the clankers.

Shared design swipe file for Dakota (@dakota85) and Kyle (@smithkyle85). Add a reference as a link, an image, a short description, or any mix of the three. One file per entry so two people can commit at the same time.

## How an LLM should read this

1. Read `INDEX.md` first.
2. Use the title, tags, and summary to pick relevant rows.
3. Open the matching file in `entries/`.
4. Open the images listed in that file's frontmatter. They live in `images/`.

## Add an entry

Copy `entries/TEMPLATE.md` to a new file. Do not edit the template, and do not append to someone else's entry.

### File name

`entries/YYYY-MM-DD-<slug>.md`

- `YYYY-MM-DD` is the date you add the entry.
- `<slug>` is short kebab-case taken from the title: lowercase letters, digits, and hyphens only.
- Example: `entries/2026-12-17-linear-sidebar.md`

### Frontmatter

Keep these keys, in this order:

| Key | Value |
| --- | --- |
| `title` | Short name of the reference. |
| `url` | Canonical link. Use `""` when there is no URL. |
| `date` | The same `YYYY-MM-DD` as the filename. |
| `added_by` | GitHub login, no `@`: `dakota85` or `smithkyle85`. |
| `tags` | YAML list of short lowercase tags, e.g. `[ui, navigation]`. Use `[]` when there are none. |
| `images` | YAML list of repo-relative paths, e.g. `[images/2026-12-17-linear-sidebar.png]`. Use `[]` when there are none. |

### Images

Save screenshots and other assets as `images/YYYY-MM-DD-<slug>.<ext>`, using the same date and slug as the entry. Further images get a numeric suffix: `images/YYYY-MM-DD-<slug>-2.png`. Prefer png, jpg, or webp. List every path in the `images` frontmatter field.

### Body

Write only these three sections, a few sentences each:

- `## What it is`
- `## Why it's good`
- `## Notes / what to borrow`

### Index row

Add one row at the top of the table in `INDEX.md` (newest first). Do not list `TEMPLATE.md`. Do not put a `|` character inside a cell.

```
| YYYY-MM-DD | [Title](entries/YYYY-MM-DD-slug.md) | tag, tag | [example.com](https://example.com/path) | One-line summary | dakota85 |
```

When there is no URL, put `—` in the Source column. Tags are comma-separated, in the same order as the frontmatter list.

If `INDEX.md` conflicts, keep every row and sort by date, newest first.

## Layout

- `INDEX.md` — table of every entry
- `entries/` — one markdown file per reference, plus `TEMPLATE.md`
- `images/` — screenshots and other assets
