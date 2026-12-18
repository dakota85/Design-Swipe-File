---
title: "Agent skills for design review and critique"
url: https://github.com/pbakaus/impeccable
date: 2026-12-17
added_by: smithkyle85
type: skill
verdict: recommended
summary: "Seven design-review skills (Impeccable, Emil Kowalski, ui-ux-pro-max, Hallmark, interface-design, frontend-design, taste-skill), with what each is useful for and install caveats."
tags:
  - agent-skill
  - dashboard
  - data-table
images: []
---

## What it is

Seven agent skills for reviewing and critiquing UI, collected for dense, data-heavy web apps.

## Why it's good

Each row keeps the original review notes. Impeccable is called out as the best source here for a review method, and taste-skill 2.6 as a good start for chart rules.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | Design skill with critique (Nielsen heuristics scored 0 to 4, findings ranked P0 to P3), audit, harden, polish, distill and document passes, plus a slop detector | The best source here for a review method: separate passes and findings ranked by severity | Runs a downloaded binary on first use. Optional post-edit hook. Reports can be saved to an Impeccable account. It flags Inter as overused, which you may ignore for dense tables |
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | Emil Kowalski's skills: break-ui, fix-layout-shift, review-animations, remove-animations | Testing with worst-case data (break-ui), stopping layout shift (for example shimmer lines while loading), and motion rules | fix-layout-shift installs playwright-core and ffmpeg |
| [nextlevelbuilder/ui-ux-pro-max-skill](https://github.com/nextlevelbuilder/ui-ux-pro-max-skill) | UX guideline data (CSV) plus product style profiles | A checklist for forms, focus, errors and tables, such as keyboard access on clickable rows and a styled selected row | Its "Financial Dashboard" and "Fintech/Crypto" profiles (dark mode, glass, animated numbers) may not suit a dense, flat data app |
| [Nutlope/hallmark](https://github.com/Nutlope/hallmark) | "Pages that don't look AI-made" | Its anti-slop checks, used beside Impeccable's | Read it rather than install it |
| [Dammyjay93/interface-design](https://github.com/Dammyjay93/interface-design) | Dashboard and app interface skill: review lenses, de-slop passes, a system.md template | Its "Precision & Density" example (for example one summary line in place of a row of tiles) and the idea of a design-system file | Markdown only |
| [anthropics/skills: frontend-design](https://github.com/anthropics/skills/tree/main/skills/frontend-design) | Anthropic's frontend design skill | Copy rules (buttons named with a verb, plain error messages) and a list of tells that a design was generated | Markdown only. Skip its landing-page advice |
| [Leonxlnx/taste-skill](https://github.com/Leonxlnx/taste-skill) (version 2.6) | Design skill for marketing sites that now also covers working dashboards. Its `dashboard` kind: start inside the task, pair an answer with its evidence, keep label, value and unit together, totals must still add up after a filter, controls stay quiet. A "data picture" sub-skill with chart rules, a plain-language writing guide, and local scripts that open a page at several widths, including 320px with larger browser fonts. MIT | Its chart rules, as a start for a chart section: say what the reader should see in one second; one figure alone is text and exact lookup is a table; name each line at its end with its value, no legend; one line emphasised and the rest thin grey; bars from zero on one scale; grid quieter than the data; tabular digits; a complete still chart first, and any hover detail also on focus and click. Two checks worth adding to a review: totals after a filter, and 320px with larger browser fonts. Also: lint copy for stock phrases | The full kit registers a Stop hook that runs after every turn (the compact ZIP has none). Needs Node 22+ and Chrome. Its scripts say they send nothing, but the page checker writes screenshots and page text to `.taste-skill/`, so never point it at a screen with private data. Its layouts, fonts and effects are for marketing sites. Only SKILL.md, the data-picture sub-skill, the writing and interactions guides, SECURITY.md and the 2.6 changelog were read; not its other guides, its 20 dashboard directions or its scripts' code |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.

Also noted in the original list:

Also linked from Emil Kowalski's skills, not reviewed here: https://aiforui.dev/skills/emil-design-eng, https://aiforui.dev/skills/ask-emil, https://aiforui.dev/skills/learn-taste, https://sonner.emilkowal.ski. Seen beside taste-skill, not reviewed: https://github.com/Leonxlnx/unlazy, https://github.com/Leonxlnx/imagegen-skills.
