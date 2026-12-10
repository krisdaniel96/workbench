---
name: scanline-assemble-flyin
一句话: The page opens as a blueprint board with only a grid and dashed slots, and a bright scan line sweeps from top to bottom; as it reaches each slot, that spot's component flies in from off-screen, overshoots and snaps into place with directional afterimage blur and landing-snap corner marks — by the time the whole page is scanned, assembly has just finished
适用: An opening where "the page generates itself"; the core demo of AI site-building / auto-layout products; a capability narrative from blank to finished
时长: About 5.2s (156f@30fps)
能量: Medium-high (the scan line is steady, but every component fly-in is a burst point, with escalating density)
---

## Intent
Give "the page being generated" a believable construction order: the scan line is the construction progress bar,
and components flying in from off-screen to snap into place are the construction actions. The key is **the last block just finishing assembly the moment the scan ends**
— if the scan line wraps up early or a component drags behind, the causal relationship of "scan drives assembly" scatters.

## Motion core
- Frame 1 is already a complete "construction drawing": a full-screen blueprint grid (24px fine lines α.045 + 120px main lines α.085), a 1640×860 board dashed outer frame
  with width annotations, and a dashed slot for each component (carrying small tags like `H1 820×250`) — the viewer first sees "what is to be installed and where"
- The scan line over 8→92f travels **strictly at constant speed** across the board's y −20→880: a white core + three layers of electric-blue glow, each end going 60px beyond the board and fading;
  the 180px of grid behind the line is lit, and the **page background color is "brushed" in** (the board surface mask follows the scan line downward)
- The landing frame is back-computed from the slot's lower edge: `land = frameAtY(y + h)`, sorted by lower edge and clamped to a minimum interval of 4f; the flight of 14f **takes off early**,
  so the component and the scan line arrive together. Measured in the demo: NAV 19f · BADGE 29f · H1 55f · BODY 66f · MEDIA 75f · CTA 79f · STATS 88f
- The 7 components each have an off-screen start: the nav from above (0,−260), the badge / H1 / body from the left (−620…−980), the media card from the right (+900,+80, 6°),
  and the CTA / stats row from below (+420…+460); `EASE.overshoot` overshoots ~8% to snap into place, with the ±2–7° rotation zeroing in sync
- During motion the speed is differenced from the pose center, and `SpeedBlur` drags an afterimage along the flight direction (0.32×speed, ≤18px), cleared 4f after landing
- Landing: the slot's dashed line vanishes within 4f; four electric-blue L corners (arm length 22px) bite in from a 20px outset to 10px, lighting up `land+1→+4` and settling `+5→+14`;
  the full-width nav does not get one
- The status row `BLOCKS 0n / 07` + a stopwatch running live; after the last block lands it switches to `✓ BUILT` with the stopwatch frozen, the blueprint grid receding to 30%,
  and the media card (a galaxy sample-film shot) lighting up a notch, followed by a ~50f hold

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Scan line | 84f constant speed, board y −20→880 | The wrap-up moment should be slightly later than the last block's landing to read as "assembled the moment the scan ends" |
| Trigger conversion | land = SCAN0 + (y+h−Y0)/(Y1−Y0)·(SCAN1−SCAN0) | To change the scan window change only the four constants; the flight duration FLIGHT is the early-takeoff amount, and removing it becomes "moving only after the scan has passed" |
| Minimum interval | prev + 4f | MEDIA / CTA with nearby lower edges would land together; only after clamping is there the density of "one block at a time" |
| Fly-in displacement | 260–980px off-screen, set by the component's position | A displacement under 200px reads as "a shake into place" and not coming from off-screen |
| Fly-in rotation | ±2–7° | Over 12° it reads as "tumbling" and does not fit snugly |
| Fly-in easing | EASE.overshoot, 14f | The overshoot is the feel of "snapping into place"; plain ease-out becomes a slide-in |
| Afterimage blur | directional SpeedBlur 0.32×speed, ≤18px, cleared on settling | An isotropic blur reads as out of focus and not speed; without clearing a permanent blur layer remains |
| Landing corner marks | outset 20→10px, arm length 22px, 3f lighting / 9f settling | The corner marks are the audio substitute for the "snap"; a full-ring outline flash reads as a debug box, and 7 of them in a burst violates Q4 |

## Known pitfalls
- **The trigger moments are bound to the slot boxes in PLAN**: after changing the page template each component's box must be re-measured, otherwise the component flies in before the scan line arrives
- Components are absolutely positioned inside `Fly` with the slot as the origin; the corner-mark layer is an SVG inside the component (overflow:visible),
  and a component with `overflow:hidden` of its own would clip the outset corner marks — put the media card's clipping on an inner layer
- The page background "brushed in" uses a linear-gradient mask on the board surface (following the scan line y), and the blueprint grid is another layer;
  both layers follow the scan line, so do not mask the grid too, or below the scan line it becomes dead black
- It shares the "scan line is causality" logic with `scanline-annotate-focus`; the two cards can be chained (assemble first, analyze after),
  but the scan line must change direction or leave a gap, otherwise it reads as a repeat
- The page content is video-shotcraft's landing page (a Jingke-mark + wordmark nav, a "Shoot the / launch film." H1, a sample-film shot card), with the accent color (electric blue / cyan) taken from LOOKS.midnight, and reskinning means changing L

## Reference implementation
demos/effects/scanline-assemble-flyin/
(ScanlineAssembleFlyin.tsx)
