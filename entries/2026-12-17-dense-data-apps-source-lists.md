---
title: "Design resources for dense data apps: source lists and how they were reviewed"
url: https://x.com/blurrhaus/status/2133632281952805050
date: 2026-12-17
added_by: smithkyle85
type: pattern
verdict: reference
summary: "The 11 X posts Kyle's dense-data-apps resource list was compiled from, plus how the list was reviewed."
tags:
  - dashboard
  - data-table
  - components
images: []
---

## What it is

The X posts that Kyle's reviewed list of design resources for dense data apps was compiled from. A reviewed list of external design resources: agent skills on GitHub, component libraries, articles, X posts and tools. It is for people who build dense, data-heavy internal web apps with AI coding agents: tables of figures, dashboards, an AI assistant panel and a phone layout. Compiled December 2026. The notes are one team's opinions, written from the point of view of a dense finance tool. They come from reading each repo's main files or each site's home page; pricing and licence pages were mostly not read. Check before relying on them. Where a group was read less fully, it says so.

## Source lists

- @benjaminuix on X: https://x.com/benjaminuix/status/2128866421946060836
- @achxvi on X: https://x.com/achxvi/status/2129274613687320960
- @AinreekAI on X: https://x.com/ainreekai/status/2130336341057733072
- @stopslopai on X (images only, gradient palettes): https://x.com/stopslopai/status/2130785323428860253
- @RealMarvelX on X, seven React component libraries: https://x.com/realmarvelx/status/2130515741115904056
- @uiNerd (Alex Tatu) on X, "8 free fonts": https://x.com/uinerd/status/2130587115679531376
- @Ethanm876 on X, "Top 10 Claude design skills, ranked by GitHub stars": https://x.com/Ethanm876/status/2131391595119628476
- @marcelkargul on X, a four-colour palette: https://x.com/marcelkargul/status/2131418243294232655
- @RealMarvelX on X, "8 websites": https://x.com/realmarvelx/status/2132421228430245901
- @koppkev on X, ten navigation ideas: https://x.com/koppkev/status/2132780215038571005
- @blurrhaus on X, nine sites to give an AI as references: https://x.com/blurrhaus/status/2133632281952805050

## Why it's good

Keeps the attribution for every list the resources came from, so the other entries added from this review can be traced back to their source posts.

## How the resources were reviewed safely

- Read a skill's files (SKILL.md, references, data) before installing it. You can often take what you need without
  installing anything.
- Check for hooks added to your agent's settings, binaries downloaded and run on first use, and network calls (remote
  MCP servers, `npx` commands that fetch code, uploads to an outside service).
- A component library that installs by `npx shadcn add <url>` copies remote code into your repo. Read every file first.
- Never send a screen, screenshot or page source with private data to a resource's website, MCP server or account.
  Never point a site cloner or a "capture this site" tool at your own app.
- Prefer a development copy of your app when trying ideas out.

## Notes / what to borrow

The resources from these lists are split into the other entries added on 2026-12-17 by smithkyle85. Every table row, "Useful for" note and "Watch out for" caveat from the original list is kept in those entries.
