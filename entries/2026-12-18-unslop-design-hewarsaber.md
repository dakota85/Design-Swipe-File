---
title: "How I unslop design (@hewarsaber)"
url: https://x.com/hewarsaber/status/2133864530132214094
date: 2026-12-18
added_by: smithkyle85
type: pattern
verdict: recommended
summary: "Hewar's checklist of AI 'slop' tells and seven review passes (cut text, one typeface, spacing scale, colour with meaning, one icon set, real data, purposeful motion) that agents can be held to through a DESIGN.md."
tags:
  - layout
  - typography
  - color
  - components
  - dashboard
images: []
---

## What it is

An X Article by Hewar (@hewarsaber), founder and creative director of the Konvert design studio, on how he cleans up screens that AI agents draft. He says he now launches tens of agents to draft variations of each screen and rarely opens Figma, and has learned what to remove, what to fix and how to avoid "AI slop" in the first place by writing the rules into his DESIGN.md.

Review notes: Read from the article text returned by X. The article embeds images and two of Hewar's earlier posts (the nested-corner radius formula and his icon pack picks); those posts and their images were read. Replies are mostly praise or pitching tools; one points to systomic, a design-system linter, which was not reviewed.

## Why it's good

It turns "looks AI-made" into a concrete checklist, and most of it suits dense, data-heavy apps: less text, fewer type sizes, strict spacing, colour only where it means something, one icon set, and designs tested with real, messy data rather than best-case numbers. It also says the lasting fix is to put these rules in a DESIGN.md so agents follow them from the start, not only in cleanup rounds.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| The slop list | Tells Hewar looks for first: eyebrow text, pulse icons, glowing text, section naming, section separators, mixing serif and sans serif, emojis, scroll reveal animations, Lucide icons everywhere, purple gradients | A quick audit list for any AI-drafted screen | |
| 1. Delete the text | First feedback round: shorten paragraphs and remove text blocks, eyebrow text, headings and supporting text that repeat what a chart already shows. Also stray symbols (an arrow typed instead of an icon, middle dots like "Brand name · 3h"). Name tokens by role ("button hover"), not poetically ("button quiet") | Tables and cards where the data speaks for itself | |
| 2. One typeface, fewer sizes | Dropped a serif, kept Inter, and cut to three sizes: 20px title, 16px headings and table text, 14px small text. Replaced a 32px h1 over a lone chat box with the regular heading. Hierarchy can come from a lighter colour, not only size and weight. Watch for a brand serif creeping into product screens | Dense product pages and tables | |
| 3. Spacing and alignment | AI picks values that are close enough (18px padding where the scale goes 16 to 20), which adds up to a cheap feel and breaks proximity grouping. Fix: a spacing scale, swapping any off-scale value, and grouping related things. Nested corners: outer radius = inner radius + padding ([formula post](https://x.com/hewarsaber/status/2011765818841850248)) | Forms, action-heavy screens, cards inside cards | |
| 4. Color has to mean something | Use accent colours sparingly, since an accent only stands out if it is rare; AI puts colour everywhere, usually purple. Give neutrals levels: step one down when something stands out too much, one up when contrast is too low | Guiding attention in dashboards | |
| 5. One icon set | Lucide is AI's default and signals an AI-made app; AI also mixes in custom-drawn icons. Hewar's picks, "The only icon packs you need" ([post](https://x.com/hewarsaber/status/2126968895353606221)): [Hugeicons](https://hugeicons.com), [Phosphor Icons](https://phosphoricons.com), [Tabler Icons](https://tabler.io/icons). Size icons to the text beside them, and make icons in small icon-only buttons big enough to hit | Consistent iconography | Hugeicons is free plus paid Pro; Tabler is MIT |
| 6. Real data, real logos | AI uses best-case data: smooth curves, neat numbers, perfect behaviour. Have agents read the code for backend limits, the database schema and so on | Designing tables and charts that survive long names, empty states and odd values | Never give an outside service real private data to "make it realistic" |
| 7. Motion where something changes | Ugly screens often have no subtle interactions or too many. AI screens are usually static and abrupt; treat motion as part of the design and try several versions | Small state-change feedback | |

## Notes / what to borrow

- Turn the slop list and the seven passes into rules in a DESIGN.md or design-review skill: banned elements, a type scale (for example 20/16/14), a spacing scale, nested-corner radii, accent-colour limits, neutral levels, and one named icon set.
- Make "delete the text" and "use real data" standard review passes for AI-built tables and dashboards.
- Related entries: [Agent skills for design review and critique](2026-12-17-agent-skills-design-review.md) (Impeccable's slop detector, Hallmark's anti-slop checks) and [Fonts for dense tables](2026-12-17-fonts-dense-tables.md).
- The article ends with a pitch for Hewar's studio (konverthq.com/booking); nothing there is needed for the advice.

Source: Hewar (@hewarsaber) on X, "How I unslop design": https://x.com/hewarsaber/status/2133864530132214094
