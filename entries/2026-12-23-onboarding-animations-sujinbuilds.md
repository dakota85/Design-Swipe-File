---
title: "Three shader onboarding animations (@SujinBuilds)"
url: https://x.com/SujinBuilds/status/2135653506761814233
date: 2026-12-23
added_by: smithkyle85
type: pattern
verdict: reference
summary: "Three mobile onboarding animations (misty moon, glowing screen edge, dot sphere) built with JS and shaders; the screen-edge glow works best because it shows the app's actual feature."
tags:
  - mobile
  - motion
  - gradients
  - interaction
images:
  - images/2026-12-23-onboarding-animations-01-sleep-moon.jpg
  - images/2026-12-23-onboarding-animations-02-focus-edge-glow.jpg
  - images/2026-12-23-onboarding-animations-03-notes-dot-sphere.jpg
---

## What it is

A 20-second video by Sujin K ([@SujinBuilds](https://x.com/SujinBuilds)), posted December 23, 2026, showing three onboarding screens side by side in black iPhone mockups on a true black background: "Opus 5.6 is crazy good at onboarding animation. Which one would you pick: 1, 2 or 3?" Each screen has a centred white sans-serif heading, smaller grey subcopy and a white pill button. The clip replays one phone's animation at a time, left to right, while the other two hold their finished state. The full 20-second video is on the X post; the contact strips below capture six frames from each phone.

Review notes: Read from frames of the video. In replies the author says the animations are "JS and shaders" ([reply](https://x.com/SujinBuilds/status/2135715911369916640), [reply](https://x.com/SujinBuilds/status/2135671721944629556)), made with "a few custom skills with Claude code" ([reply](https://x.com/SujinBuilds/status/2135746732667613335)). No code or skill files were shared.

## Why it's good

All three share one calm layout and type style, and each uses a single glowing, soft-edged shader motif in its own colour (purple, amber, teal) to set the mood before the copy appears. The comparison makes a useful point: motion that shows what the app does reads better than a mood image that could belong to any app. Replies mostly picked option 2, because its glowing screen edge previews the focus feature itself, while the moon and the dot sphere are generic.

## Resources

| Resource | What it is | Useful for | Watch out for |
| --- | --- | --- | --- |
| 1. Sleep moon (left) | A small dark sphere with a purple rim glow on the left grows into a lit purple crescent, then turns and settles into a wide, misty purple crescent lying across the upper part of the screen above the text. Heading "Sleep starts before bed", subcopy "Eight quiet minutes, and your phone goes dark with you.", button "Get started". The text sharpens from a blur and the button fades in | Calm, atmospheric intro for wellness or sleep apps | A mood image, not tied to a specific feature; a reply notes the big moon motif already appears in other Opus 5.6 demos |
| 2. Focus edge glow (middle) | A glowing orange dot traces a circle, the circle grows into a rounded-rectangle outline, then expands outward until it becomes a glowing amber border hugging the inside edge of the screen, with a smoky orange haze. Heading "One thing at a time", subcopy "The edge of your screen stays lit while you focus.", button "Set it up". The heading sharpens from a blur and the button fades in | Showing a product feature during onboarding; the community favourite | The subcopy explains what the animation already shows |
| 3. Notes dot sphere (right) | A faint, evenly spaced grid of dim dots across the screen gathers into a glowing sphere of white dots, with one lime-green dot, over a soft teal nebula glow. Heading "Everything you know, together", subcopy "Notes, links and voice memos, connected for you.", button "Get started". The text sharpens from a blur and the button fades in | "Everything connected" or knowledge-base intros | Also a generic motif; scattered dots can look like noise before they gather |

## Notes / what to borrow

- Prefer motion tied to the feature, like the screen-edge glow in option 2, over decorative motifs. Let the animation show the idea so the subcopy doesn't have to explain it.
- Timing: one reply measured about 3.4 s (option 1), 3.6 s (option 2) and 3.9 s (option 3) from the black screen until the button starts to appear, and suggested bringing the button in with the headline instead of after it. Keep the call to action reachable quickly, and let a tap skip the intro.
- Stack: plain JS and shaders, made with a few custom Claude Code skills, per the author. Treat generated output as a starting point and art-direct it; a reply warns against taking the model's default motifs (such as the big moon) as-is.
- Copy: a reply said the Opus 5.6 copy often reads as AI-generated, and the author agreed and said they are still working on it. Rewrite headlines and subcopy by hand.
- Keep the shared layout: black background, one glow colour per screen, centred heading, quiet grey subcopy and a single white pill button.
- Honour reduced-motion settings with a static end frame, and make sure the text stays legible over the glow.
- Related entries: [Eleven button hover animations (@koppkev)](2026-12-20-button-animations-koppkev.md), [Motion and micro-interactions](2026-12-17-motion-micro-interactions.md) and [How I unslop design (@hewarsaber)](2026-12-18-unslop-design-hewarsaber.md).

Source: Sujin K (@SujinBuilds) on X, three onboarding animations: https://x.com/SujinBuilds/status/2135653506761814233
