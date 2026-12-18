---
title: "Agent skills and tools for building UI"
url: https://github.com/ibelick/ui-skills
date: 2026-12-17
added_by: smithkyle85
type: skill
verdict: reference
summary: "ui-skills (DESIGN.md library), Google Stitch skills and open-design, with what to borrow and privacy caveats."
tags:
  - agent-skill
  - components
  - dashboard
images: []
---

## What it is

Three agent skills and tools for building UI, collected for dense, data-heavy web apps.

## Why it's good

Borrow the DESIGN.md files and the design-brief and state patterns; read the caveats before installing or connecting anything.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [ibelick/ui-skills](https://github.com/ibelick/ui-skills) | Registry site (ui-skills.com) and a library of DESIGN.md files | Its ant-design.md and atlassian.md fit dense consoles: for example a sticky header and first column, and neutral text on a tinted notice | `npx ui-skills` and its remote MCP server reach the network |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | Skills for Google's Stitch design tool | The DESIGN.md format only | Needs a Google API key. Uploads HTML and screenshots to Stitch: never use it on screens with private data |
| [nexu-io/open-design](https://github.com/nexu-io/open-design) | Open-source "Claude Design" alternative | How it lays out a design brief and a review, and its failed, slow and empty states (for example a "taking longer" note after 15 seconds) | An app to run, not a skill. Read it rather than install it |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
