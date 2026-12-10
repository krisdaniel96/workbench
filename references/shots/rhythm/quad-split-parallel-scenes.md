---
name: quad-split-parallel-scenes
一句话: The picture hard-cuts into a 2×2 four-panel grid, the four quadrants run their own micro-scenes in parallel (typing, a fast push, word by word, an interaction chain), and the key beats are staggered by 3–6 frames to create an information barrage
适用: A rhythm-segment montage beat for "lots of features, all happening at once"; the density peak in the middle of a trailer
时长: 90f (3s@30fps: 0–62f parallel barrage + 28f final-state hold, with no transition throughout)
能量: High (four parallel lines + staggered-beat impacts, a standard BGM chorus slot)
---

## Intent
Replace sequential display with parallel density: four things happen before the viewer's eyes at once, the viewer has no time to read each in detail, but every 3–6 frames one quadrant "moves" — the scanning rhythm is firmly pinned down. This is a technique card: the content of every panel is replaceable, and the staggered-beat choreography is the recipe.

## Motion core
- Four independent quadrant scenes (the content is an example: four scenes happening at once while video-shotcraft produces a promo film): TL browser tabs pop in one after another with overshoot + the address bar types letter by letter + at 44f the page loads and the big headline slides in from below + a slow inQuad push 1→1.1 throughout; TR a terminal command types + two lines of output + at the moment the last line appears a whip fast push 1→1.85 (sin-envelope blur 5px, the old lines receding to 8%); BL three 132px big words drop and slam in one by one with overshoot; BR an approval card slides in → the cursor flies along a bezier to Approve and clicks → the button becomes Approved → a second flight to Publish and a click → a go-live notification pops up and counts
- **The staggered beats are the soul**: TL tabs 6/11/16/21, page 44; TR output 27/33, fast push 37; BL words 14/30/49; BR click 25, color change 27, click 52, notification 56 — any two adjacent heavy events are ≥3 frames apart, so something is always moving but never everything at once
- The blink periods of the two typing cursors are offset (16 frames vs 14 frames +5 phase) to avoid blinking together
- The four panels alternate in a lightness checkerboard (ember: cream #f7eee4 / warm black #160d09 / orange solid / latte #e9d7c4), with 8px warm-black gaps + 20px rounded-corner panels; text inside the panels is re-laid out for 1080p (secondary ≥32px, main word 132px)
- After 62f all four panels stop at the final state (Launch film. / promo.mp4 ready / Prompt. Render. Ship. / Live · 3,214 views), assembling into one complete poster that holds for 28f

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Stagger interval | adjacent heavy events 3–6 frames | <2 frames reads as the same beat (moving together = stiff); >8 frames and the density scatters and the barrage feel disappears |
| TL slow push | inQuad 1→1.1, origin 50% 90% | A slowly accelerating "background-noise motion" throughout so even a still panel is not still; too large a window hits the corner badge |
| TR fast push | 37–47f, scale 1.85 + blur peak 5px, old lines fading to 8% | This is the heaviest beat of the whole card, pressing on the BGM accent; the blur envelope must be sin (symmetric in and out) |
| Typing speed | TL 20 characters / 0–40f, TR 19 characters / 0–24f | Keep the character count similar when changing the copy, otherwise the stagger relationship between the typing rhythm and the other quadrants drifts |
| BR interaction chain | slide-in 4 → tour 14 → click 25 → color change 27 → second tour 38 → click 52 → notification 56 | Each link depends on the previous; changing any step shifts the later ones; the notification's overshoot pop is the accent at the end of the chain |
| Background colors | light / dark / accent / light checkerboard alternating | When changing the project theme color keep the lightness difference between adjacent panels ≥15%, otherwise the grid-line feel disappears |
| Close | final-state hold of 28f after 62f | After a parallel barrage a beat must be given so all four panels are read at once |

## Known pitfalls
- This is a technique card: the content of all four panels is replaceable as a whole (product screenshots / screen recordings / other motion cards), but **the staggered-beat table must be re-laid out** — the new content's keyframes inherit the original timetable, otherwise the four panels become four independent videos in a collage
- The ~2.1s barrage is the density ceiling; stretching it longer requires giving each quadrant a second round of events, otherwise the second half "has nothing moving"; the closing hold is counted separately
- Cursor blinking is computed from the frame number (periods 16f / 14f+5); after changing the timetable re-check the two cursors' phase offset
- Four panels typing / popping in at the same time is the most common degraded way to write it — a check: step through frame by frame, and no frame should have two quadrants with a "heavy event" at once

## Reference implementation
demos/rhythm/quad-split-parallel-scenes/
(QuadSplitParallelScenes.tsx)
