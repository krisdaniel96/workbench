---
name: assemble-then-type-flyin
一句话: On an empty dark grid, text-free component skeletons first fly in from all directions and snap together; then the text flies in letter by letter, rotating through 3D space, and lands in place — big titles first, then small annotations — and once everything has landed the page takes shape
适用: An opening where a page / poster "grows by itself"; capability showcases of layout products; a two-stage narrative from skeleton to finished draft
时长: About 5.6s (168f@30fps)
能量: Medium-high (a sparse skeleton segment and a dense text segment, with energy rising monotonically to the close)
---

## Intent
Split "page generation" into two semantically clear stages: first set up the skeleton (frames, cards, dividers,
color blocks, all text-free), then fill in the text. The text uses letter-by-letter 3D rotating landings because the skeleton segment
has only planar displacement — the two segments' motion dimensions must differ, otherwise the viewer cannot read "this is the second step".

## Motion core
- Once formed, the demo is a video-shotcraft dark-field launch page (the graphite look, with film gold accent2 as the only accent color; the nav bar is the Jingke mark +
  the video-shotcraft wordmark, and the big headline is the brand short phrase "Frame motion. / Craft the shot."),
  in native 1920×1080 coordinates; frame 1 of the opening already has 12-column layout guides, which fade after the skeleton is complete
- 10 skeleton pieces (nav bar, color-grading card + film-frame color block, the Jingke mark, three color-wheel rings, divider, CTA, secondary button, three metric blocks)
  fly in in turn at takeoff frames 6/10/15/19/23/27/31/35/39/44, each snapping into place with a 16f `EASE.overshoot`,
  with `from` displacement 120–420px + ±7° rotation (the rotation converging 4f later)
- During the skeleton's motion a directional motion blur by real speed (px/frame) is applied (`SpeedBlur` ×0.32, capped at 18px), and 0 when still
- 19 text blocks start in turn at start frames 58→114: the 112px serif headline first (58/66),
  then the nav, eyebrow, description line, button text (76–95), the metric numbers (96–102), and finally the mono small annotations everywhere (104–114)
- Letter-by-letter 3D: each character holds a deterministic seeded random
  `dx ±260px / dy ±200px / dz −200→−760 / rotateX ±170° / rotateY ±190° /
  rotateZ ±120°`, using `perspective(900px) translate3d + rotateX/Y/Z`,
  with each character landing in 16f `EASE.snappy`, depth-of-field blur by defocus distance in flight, and the transform set directly to `none` when `a>=1`
- In-block character spacing is adaptive: `step = clamp((128 − start − 16)/character count, 0.35, 1.6)` frames
  — guaranteeing that however long a block is it finishes landing before f128, with the tail leaving 40f of whole-page still breathing (a 1.5% very slow push-in)
- The "final draft" stroke after settling: the CTA is energized from an outline into a solid gold fill (118–132), the film frame is wiped
  by a gold vertical line from a log-gray plate into a warm-toned finished frame (124–146), and the three color-wheel control points are pushed in sync from the neutral position to a tinted position
- All randomness comes from `rand(i) = frac(sin(i*127.1 + 311.7) * 43758.5453)`,
  deterministic and seekable

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Skeleton timing | 10 pieces, takeoff frames 6→44 (intervals 4–5f) | The skeleton segment takes the first 30%; compressing it into 20f blurs it into the text segment |
| Skeleton fly-in | overshoot, 16f, displacement 120–420px + ±7° | The same technique as `scanline-assemble-flyin`, with the scan line removed and the order read from timing |
| Skeleton afterimage | directional motion blur, ×0.32 by speed, capped at 18px | Appears only in the fast segments; a constant blur reads as out of focus |
| Breakpoint between the two segments | skeleton complete (f50) → text starts (f58), leaving 8f, the guides fading out in the same period | Without this half beat the viewer cannot read "this is the second step" |
| Text start points | big headline 58/66, small annotations 104→114 | Big text landing first is a readability requirement: if small text lands first the viewer goes to read the small text |
| Per-character displacement | dx ±260 / dy ±200 / dz −200→−760 | dz is the main force of "coming from far away"; with only dx/dy it becomes a planar scatter-in |
| Per-character rotation | rotateX/Y/Z each ±120°–190° | Large angles give the "tumbling in flight" feel; ±30° looks like mere jitter |
| perspective | 900px (written inside each character's own transform) | 600px on 112px large text over-distorts; above 1400px the 3D feel basically disappears |
| Character spacing | clamp((128−start−16)/n, 0.35, 1.6) frames | The 1.6f cap is the lower-bound speed of "legible character by character" |
| Landing reset | a>=1 → transform:'none' | Without the reset 19 blocks' compositing layers remain, and a long film drops frames |

## Known pitfalls
- Character spans stay in the normal layout flow (`display:inline-block`) and the animation moves only the transform —
  do not use absolute positioning to place characters one by one, or changing the copy scrambles everything
- Space characters must be explicitly stuffed as a non-breaking space (the code uses `ch === ' ' ? ' ' : ch`),
  otherwise an empty inline-block span collapses to zero width and the word spacing disappears
- `start` is 19 hand-written values; when changing the copy (especially with large changes in character count), re-check
  whether the last block still finishes landing before f128; `step` only guarantees within a block and not between blocks
- The content is video-shotcraft's example launch page (title / metrics / color-wheel annotations), to be replaced with the project's own on landing;
  GOLD (graphite's accent2 `#e4c58a`) is the accent-color slot, and the CTA text color shifting from gold to dark as it energizes must be swapped together
- The difference from `scanline-assemble-flyin` is that there is **no scan line**: that card
  explains the order with the scan line, while this one explains the order with the two stages of "skeleton first, text after"; do not mix the two

## Reference implementation
demos/effects/assemble-then-type-flyin/
(AssembleThenTypeFlyin.tsx)
