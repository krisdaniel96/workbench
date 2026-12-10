---
name: scanline-annotate-focus
一句话: A scan line sweeps at constant speed from top to bottom across an already existing page, and whichever block it passes the lower edge of is closed in on by four-corner viewfinder brackets springing in from outside (one overshoot) and aligned to it, then a machine label typed out letter by letter is attached, with the top status row counting in sync 00/06→06/06
适用: An analysis shot of "AI is reading your page / brand"; a teardown introduction of a design system / brand guidelines; a product-capability self-explanation segment
时长: About 5s (150f@30fps)
能量: Medium (mechanically calm, with the rhythm pushed by the constant-speed scan line and the annotations as the beat points)
---

## Intent
Make the abstract matter of "analysis" a visible causal chain: wherever the scan line goes, that block is framed and
named. What the viewer reads is "the machine's gaze", so the scan line must be constant speed and the annotations must strictly lag
the scan line's passage — **scan first, then spring the frame**; once the order is scrambled it becomes a pre-choreographed animation.

## Motion core
- Two colors with a strict division of labor: the **brand color** (demo terracotta `#C4552D`) lives only in the page content, and the **machine color** (cobalt `#2B4FD8`)
  goes only to the scan line / corner brackets / labels / status row — the viewer tells "the page itself" from "the machine's gaze" at a glance
- The page (demo is the video-shotcraft website: the Jingke mark + wordmark, H1, sample-film covers, CTA, color palette) sits in a 1560×840 browser window (two layers of soft shadow), with the status row above the window; a very slow camera push of 1.000→1.035 throughout
- The scan line over 6→80f travels **strictly at constant speed** across the window's y −20→860: a 3px light core + a 140px fading pale-blue wash behind it and an 18px dot-matrix afterglow;
  on each side of the window frame a triangular marker slides with the line, with the left reading out the current `Y 0412`
- The trigger frame is back-computed from the bbox: `ft = frameAtY(y + h)` (the frame when the scan line crosses the bbox **lower edge**), sorted by lower edge and then clamped
  to a minimum interval of 4f; measured in the demo: LOGO 19f · NAV 23f · H1 48f · CTA 68f · HERO 72f · PALETTE 77f
- Viewfinder: four L corners (3.5px round caps) close in to the bbox from a 76px outset with `spring(damping 15, stiffness 210)`
  (one visible overshoot, slightly inside the bbox and then back); the arm length steps from 40→26px 3f later (following); `ft+3→+6` a cobalt focus flash inside the frame
  (fill 0.075 + a 2px inner stroke) `+6→+18` settling
- The label appears at `ft+5`: a design-tool-style cobalt-fill white-text small tag (height 50, 32px monospaced, category 750 bright / detail 500 · 78% white),
  with text typed letter by letter at ~2.2 characters per frame, the tag width growing with the text length (the right edge slightly leading) + a white block cursor, floating up 8px→0
- The status row counts the number already triggered live `SIGNALS 0n / 06` + a scan progress bar; 8f after the last block triggers it switches to `BRAND READ` (turning machine color),
  and the ~60f hold after that is a complete poster

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Scan line | 74f constant speed, in-window y −20→860 | **Zero easing**: adding an ease reads as "someone dragging a progress bar"; under 60f the labels cannot finish typing and bunch up |
| Trigger conversion | ft = SCAN0 + (y+h−Y0)/(Y1−Y0)·(SCAN1−SCAN0) | To change the scan window, change only the four constants SCAN0/SCAN1/Y0/Y1, and the triggers follow automatically |
| Minimum interval | prev + 4f | The LOGO / NAV on the same row would pop on the same frame; only after clamping can they be read one by one |
| Viewfinder closing | outset 76px → 0, spring damping 15 | Outset by pixels and not scaled by ratio: large and small targets get the same closing amount; an outset <40px cannot show the "aligning" action |
| Corner brackets | arm length 40→26px, stroke 3.5px | An arm length over 1/3 of the target's short side becomes a full border and loses the "viewfinder" semantics |
| Focus flash | fill peak 0.075 | Over 0.12 on a bright ground it becomes a gray box, reading as "selection highlight" and not focus confirmation |
| Label | starts at ft+5, ~2.2 characters per frame, 32px monospaced | The 5f lag is the causality of "name it once the frame is steady"; drawing the tag to full width at once and then typing exposes an empty blue bar |
| Count row | counted live by fired, 30px monospaced | A count hard-wired to the timeline stops matching once any bbox changes; it must be counted live |

## Known pitfalls
- **The scan line's trigger moments are strongly bound to the target bboxes**: after changing the page content the targets' `x/y/w/h` must be re-measured,
  since the bboxes are measured by hand (not auto-measured from elements), with a margin of about 12–16px
- Label placement is a choice of four (`right / above / below / belowRight`), with the width estimated by monospaced character count `CHAR_W = 0.6em`;
  when a word gets longer first check whether it will press on an adjacent module or be pushed out of the window — a wide target like the H1 gets its label above, and the label of an upper-right target is right-aligned below
- On a bright-field page the scan line and corner brackets need a deep, saturated machine color; a light glow line is almost invisible on a bright ground
- Division of labor with `scanline-assemble-flyin`: that card is "scan and it assembles" (the page going from empty to full),
  and this card is "scan and it annotates" (the page already exists and only analysis is done)

## Reference implementation
demos/effects/scanline-annotate-focus/
(ScanlineAnnotateFocus.tsx)
