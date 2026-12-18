---
title: "Finance-specific UI patterns and styles"
url: https://github.com/rgourley/financial-ui-suite
date: 2026-12-17
added_by: smithkyle85
type: skill
verdict: recommended
summary: "financial-ui-patterns and financial-ui-styles: a checklist for screens of figures (tabular digits, decimals, gain/loss colours, staleness)."
tags:
  - dashboard
  - data-table
  - agent-skill
images: []
---

## What it is

Rules and styles for finance screens from Rob Gourley's financial-ui-suite repo.

Review notes from the original list: The styles skill's own SKILL.md (names taken from the README) and the patterns skill's empty, error and loading references were not read.

## Why it's good

financial-ui-patterns is a useful checklist for any screen of figures.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [financial-ui-patterns](https://github.com/rgourley/financial-ui-suite) | One person's (Rob Gourley) rules for finance screens, MIT: tabular digits, decimals by asset and price size, named gain and loss colours, never colour alone, tick flash, five staleness states, time zones always named, when to virtualize a table | A checklist for any screen of figures. A common gap it exposes: no shared price formatter, so each screen rounds a price its own way. Its ladder of decimals by price size is a starting point. Tick flash and second-by-second staleness matter only if prices are streamed | Small repo (9 stars). Its check script is a local text search, no network. It says percents take 2 decimals; set your own house rule |
| financial-ui-styles (same repo) | 14 looks named after products (Pro Terminal, Crypto Exchange, Editorial Financial, Research Terminal and others) | A place to look when choosing a font or a theme | |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
