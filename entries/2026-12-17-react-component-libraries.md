---
title: "React component libraries and design systems"
url: https://ui.shadcn.com
date: 2026-12-17
added_by: smithkyle85
type: library
verdict: reference
summary: "shadcn/ui, BoardUI and Liquid Glass UI as pattern references for tables, toolbars and floating glass surfaces."
tags:
  - components
  - dashboard
  - data-table
images: []
---

## What it is

Three React component libraries and design systems, reviewed as pattern references for dense data apps.

## Why it's good

Take the patterns rather than installing blindly; anything added with `npx shadcn add` copies remote code into the repo.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [shadcn/ui](https://ui.shadcn.com) | Open-source React components copied into a project as files (Radix and Tailwind underneath): data table, combobox, command menu, sheet, date picker and more | Patterns to redraw in your own components: a "Columns" menu on a wide table's toolbar to show or hide columns, and a searchable pick-list in place of long plain dropdowns | `npx shadcn add` copies remote code into the repo. If you don't use Tailwind, take the pattern, not the files |
| [BoardUI](https://www.boardui.com) | React design system for dashboards: 105 components and 16 charts, built on Tailwind, React Aria and TanStack Table. Paid Pro templates and Figma files | A reference for data tables: one toolbar, Normal and Compact density, arrow keys with a bulk-action bar, skeleton rows. Its chart styles were not reviewed | Pro is paid. You can keep your own components and take the ideas |
| [Liquid Glass UI](https://liquidglass.onemorethink.dev) | Free, open-source React components (buttons, tabs, switch, select, dialog, toast and more) drawn as refracting glass in WebGL2, installed by copying files in with the shadcn CLI | A restrained glass on floating surfaces only (top bar, dialogs, menus, search results), never on tables. Two ideas worth keeping: every component falls back to plain CSS without WebGL2 or with reduced motion (never a blank box), and one renderer that stops when nothing moves | `npx shadcn add <its URL>` copies remote code into the repo. It offers an llms.txt and a skill for AI agents. Read every file before adding any |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
