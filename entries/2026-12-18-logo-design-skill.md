---
title: "Logo design skill (kaankiziltug/logo-design-skill)"
url: https://github.com/kaankiziltug/logo-design-skill
date: 2026-12-18
added_by: smithkyle85
type: skill
verdict: reference
summary: "Agent skill for designing logos and brand marks, from brief to SVG files and brand guidelines, with a library of 1,400+ reference logos; little direct use for data-app screens."
tags:
  - agent-skill
  - components
images: []
---

## What it is

An agent skill for logo and brand-mark design, by Kaan Kızıltuğ, MIT licensed. It takes an agent from the discovery brief through concepts, geometric SVG construction, testing and a client presentation, and ends with favicon, app-icon and web-manifest exports plus brand guidelines.

Review notes: Read the README, SKILL.md, the plugin manifest and the scripts. Listed as "Logos" in [@BenjaminUIX's list of Claude skills for designers](https://x.com/benjaminuix/status/2133982976350494766). Website: [designway.md/logo](https://designway.md/logo).

## Why it's good

It follows a real identity-design process and stops at a checkpoint to show three concepts with a recommendation before building the full kit. Its references cover mark types, optical corrections, colour, typography and lockups, and it ships a library of 1,400+ real SVG logos classified by type, technique, geometry and industry, for studying construction and avoiding look-alikes.

## Notes / what to borrow

- Useful if a product needs a logo, favicon or app icon set: `export_variants.py` makes black, white, square, favicon and app-icon versions, and `svg_audit.py` checks an SVG for live text, rasters, too many colours and tiny details.
- The checkpoint pattern (show options and a recommendation, wait for a pick before doing the big build) is a good habit for any design task.
- Little direct use for dense data-app screens; it is about brand marks, not UI layout.
- Safety: the skill's scripts are dependency-free Python and make no network calls; `render_png.py` calls local renderers (rsvg-convert, Inkscape, Chrome). No hooks in the plugin manifest. The repo's `tools/traffic/` scripts only archive the repo's own GitHub traffic for its maintainer.

Source list: @BenjaminUIX on X, "Claude skills every designer should install": https://x.com/benjaminuix/status/2133982976350494766
