---
title: "Agent skills and tools for building UI"
url: https://github.com/ibelick/ui-skills
date: 2026-12-17
added_by: smithkyle85
type: skill
verdict: reference
summary: "ui-skills and VoltAgent awesome-design-md (DESIGN.md libraries), Google Stitch skills and open-design, with what to borrow and privacy caveats."
tags:
  - agent-skill
  - components
  - dashboard
images: []
---

## What it is

Four agent skills and tools for building UI, collected for dense, data-heavy web apps.

## Why it's good

Borrow the DESIGN.md files and the design-brief and state patterns; read the caveats before installing or connecting anything.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | Registry site (ui-skills.com) and a library of DESIGN.md files | Its ant-design.md and atlassian.md fit dense consoles: for example a sticky header and first column, and neutral text on a tinted notice | `npx ui-skills` and its remote MCP server reach the network |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Skills for Google's Stitch design tool | The DESIGN.md format only | Needs a Google API key. Uploads HTML and screenshots to Stitch: never use it on screens with private data |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | Open-source "Claude Design" alternative | How it lays out a design brief and a review, and its failed, slow and empty states (for example a "taking longer" note after 15 seconds) | An app to run, not a skill. Read it rather than install it |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | A collection of about 134 DESIGN.md files, each a third-party analysis of a brand's design language (Stripe, Mercury, Ramp, Coinbase, Linear, Airtable, Retool, IBM and others): colours, type hierarchy, spacing, components, with tokens. MIT | Borrow structure and details for a DESIGN.md: for example Stripe's tabular figures (`tnum`) for any cell with money or numbers, its hairline table borders and muted table labels, or Mercury's data-table cell style | Markdown only, nothing to install. Mostly marketing-site looks, and copying a brand's look wholesale isn't the goal for a data app. Added from [@BenjaminUIX's list](https://x.com/benjaminuix/status/2133982976350494766) |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
