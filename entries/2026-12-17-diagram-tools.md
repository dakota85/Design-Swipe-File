---
title: "Diagram tools and styles"
url: https://github.com/cathrynlavery/diagram-design
date: 2026-12-17
added_by: smithkyle85
type: skill
verdict: reference
summary: "diagram-design (editorial org charts and trees), archify (flow diagrams for guides) and dimensional-drawing (Apple-style spec sheets of UI components)."
tags:
  - layout
  - charts
images: []
---

## What it is

Three diagram and drawing skills.

## Why it's good

diagram-design gives rules for org charts and trees; archify is for flow diagrams in a user guide, not screens.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | Editorial diagram styles (org charts, trees) | Rules for an org chart or tree: orthogonal lines, one accent, dashed for not-yet-live, a legend strip | |
| [tt-a1i/archify](https://github.com/tt-a1i/archify) | Ideas into diagrams | Flow diagrams for a user guide. Not for screens | |
| [enesozturk/dimensional-drawing](https://github.com/enesozturk/dimensional-drawing) | Skill that turns a UI component (from a source file, Storybook story, URL or screenshot) into a one-page monochrome spec sheet in the style of Apple's dimensional drawings: plan view, exploded layers, detail views, and tables of paddings, gaps, radii and heights written as variables. A second skill animates the sheet. MIT | Documenting a component's spacing and structure for handoff or review, with unknown values left as [TBD] rather than invented | Markdown skill plus HTML examples; the motion skill's headless renderer installs Playwright and ffmpeg (`npm install`). Don't point it at a URL or screenshot with private data. Added from [@BenjaminUIX's list](https://x.com/benjaminuix/status/2133982976350494766) |

## Notes / what to borrow

See the "Useful for" and "Watch out for" columns above. The "Watch out for" caveats are part of the review: check them before installing, connecting or copying anything.
