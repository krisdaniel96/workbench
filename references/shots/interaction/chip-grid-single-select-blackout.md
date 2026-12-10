---
name: chip-grid-single-select-blackout
一句话: Five option chips fade in one by one in a centered 3+2 layout; on the selection frame a gray press block is inserted for one frame, then within a few frames the fill turns ink black and the text turns white with a very light 1→1.04→1 rebound, while the other chips fade to 18% with positions locked; then the rest go to zero, the black chip moves up and narrows, and a settled price rises below
适用: Interaction demos of single-select / plan / tier selection; a "what happens after you pick it" causal shot; price / parameter settlement chains
时长: About 5.5s (165f@30fps)
能量: Medium-low (the only burst is that one gray-flash frame, everything else is closing in)
---

## Intent
One gray-flash frame + three inverted-black frames pull apart a real UI's `:active → :selected` two-level states
and act them out. What the viewer sees is "a finger pressing down" and then "the system confirming", and not a single gradient. The other
chips drop to 18% while **their positions never move**: once they rearrange, the viewer thinks the page refreshed,
and the "single select" semantics are lost.

## Motion core
- 5 chips in two centered rows of 3+2 (1080p native: height 96, corner radius 48, gap 22, 36px text, fixed widths 346/364/476/236/330),
  rising snappily at 3f intervals from 8f; the eyebrow + 84px question above arrive first
- The cursor moves from the lower right along a swift arc to the target chip over 26–54f (a causal preview) and presses at 56f
- **1-frame press gray flash**: only the single frame FS=56, an `rgba(120,128,146,.5)` overlay
- **Invert to black**: 57→62f linear (5 frames) drives the background white → ink black `#0b1020`, the outline, and the text ink → white, while the ✓ grows from 0 width
- **Press rebound**: `sc = 1 + sin(pr·π)*0.04`, with pr running 57→66f — the sine guarantees both ends return exactly to 1
- **Rest demoted**: 57→66f outQuad presses opacity to 18%, with `transform` constantly `none`
- Lead light: after the inversion to black, a very faint cobalt landing glow rings under the chip (given to the lead once only), and the shadow deepens and grows with the lift
- **Closing in**: from 101f (≈1.5s after selection) the rest go to zero over 9f; the black chip moves up over 18f smooth to y=330, scale→0.88,
  and horizontally back to the center line (the geometry computed from the fixed widths, not measured at runtime); the question moves up and fades out at the same time to make room
- Settlement: at 108f the original price $42.00 rises → at 118f a strike line crosses it out and it fades to gray → from 116f the current price $34.44 rises letter by letter (180px)
  → at 128f the cobalt "Save 18% · billed $413.28 yearly" pops out with overshoot; 134–165f hold

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Entrance | from 8f, interval 3f, each 16f snappy | The 5 chips are laid out within 1s, leaving time for the selection segment |
| Selection moment | FS = 56f (about 1/3 of the film) | The first part reads the question and the second part sees the result; earlier than 40f the viewer has not finished reading the options |
| Gray flash | 1 frame, rgba(120,128,146,.5) | **Just one frame**: give 2 or more and it reads as a hover highlight, not a press |
| Invert to black | 57→62f linear (5f) | Linear is deliberate: adding an ease gives the "turning black" a sense of process, too soft |
| Press rebound | 1 + sin(pr·π)·0.04, over 9f | 0.04 is very light; at 0.1 it becomes a bouncing button, stealing the scene |
| Rest demoted | down to 18%, position transform:none | **Position lock is the lifeline**: dropping to 18% while staying in place is what reads as "not selected" and not "vanished" |
| Closing-in moment | from 101f (≈1.5s after selection), 18f smooth in-out | 1.5s is the shortest dwell for the viewer to see the selected state clearly; shrink it to 0.5s and it is rushed |
| Move up and narrow | to y=330, scale→0.88, horizontally back to the center line | Without restoring the center line, after moving up it sits off to the left and reads as "dragged away"; shrinking past 0.85 drops the text below 32px |
| Settlement order | original price → strike-through → current price → savings capsule, 8–10f apart | Giving the old price first and then striking it out is what lets the viewer read the causality of "it got cheaper" |

## Known pitfalls
- The selected chip's move back to the center line is computed from the fixed chip widths (not measuring offsetWidth at runtime) — when changing the copy, change the width table in sync,
  otherwise the text overflows or after moving up it drifts off the center line
- The other chips' `transform` must be written explicitly as `'none'` and cannot rely on flex's automatic reflow, otherwise they slide sideways when the rest go to zero
- Placeholder content: 5 billing-cycle option names (Annual billing … Nonprofit rate) + the settlement "$42.00 → $34.44/mo, Save 18%",
  all to be replaced on landing; an overly long option name bursts the fixed width (the third, "Two-year commitment", is the long-name stress test)

## Reference implementation
demos/interaction/chip-grid-single-select-blackout/
(ChipGridSingleSelectBlackout.tsx)
