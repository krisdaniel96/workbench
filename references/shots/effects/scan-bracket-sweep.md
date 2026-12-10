---
name: scan-bracket-sweep
一句话: A document pops to the center, L-shaped viewfinder brackets drop onto its four corners, and a scan light band trailing a gradient wake sweeps back and forth across the document for 5 passes — the document is completely still throughout and only the light reads it
适用: A "being parsed / verified" process shot; a capability demo for document products; the middle of an upload → analysis chain
时长: About 5.0s (150f@30fps)
能量: Medium-low (mechanical and restrained, with the rhythm all in the breathing of the back-and-forth sweeps)
---

## Intent
Let the viewer see that "this thing is being read line by line by a machine". The viewfinder brackets first frame the target (announcing the object of inspection),
and the scan light band then sweeps back and forth through the whole piece (announcing the inspection process). The lifeline is that **the document itself is completely still**:
once the document moves too, the viewer cannot tell whether it is "being inspected" or "loading".

## Motion core
- The document `seg(0→0.11, outCubic)` pops from scale 0.86 to 1, with opacity running `dp*3`
  to full early, landing earlier than the scaling — "be there" first, then "be steady"
- The four 34px L-shaped corner brackets land in turn with an `i*0.022` stagger, each finishing in 0.055,
  closing in from the outer side along the diagonal with 8px of displacement (overshoot easing, about 8% light overshoot and then settling)
- The scan window `t 0.17→0.95` is cut strictly linear into 5 passes, within a pass `inOutSine`
  slow at both ends and fast in the middle, with 12% of a complete pause left at the end (`local=(raw-pi)/0.88`)
- The light band = a 1.2px indigo light core + a 10px symmetric soft glow + a wake; the wake is at most 82px long, `SCAN .2→0`
  multiply, with the length scaling with the scan speed (closing to 0 at the pause at the end of a pass, so reversing does not jump); the direction flips with `dir`:
  hanging above the band when going down and below it when going up, with the gradient reversing in sync
- Table rows the light core passes over are slightly lit (row base SCAN 9%, Gaussian falloff) — the light reads, the document does not move
- The whole light band is clipped inside an `overflow:hidden` layer with the same 10px corner radius as the document,
  fading in `0.16→0.20` and fading out `0.93→0.99`

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Document pop-in | scale 0.86→1, t 0→0.11 outCubic | A start value below 0.8 becomes "flying in from afar"; the pop-in must be small to look like a UI |
| Viewfinder brackets | arm length 34px, round-cap stroke 1.6px, outset −7px; stagger 0.022 / each 0.055 | Four corners appearing together reads as a static border; a 0.022 difference is enough to read "dropping in turn" |
| Scan passes | PASSES=5, window t 0.17→0.95 linear | 3 passes are not enough to read as "back and forth", and at 7 or more each pass is too fast within 5s |
| In-pass easing | inOutSine + a 12% pause at the end | The pause is the breathing slot of "this pass was seen clearly"; remove it and it becomes a constant-speed pendulum swing |
| Light band | 1.2px core + soft glow + ≤82px wake SCAN .2→0 (multiply) | A line too thick (>4px) reads as a mask edge and not light; a black-gray wake reads as dirt |
| Wake direction | going down top:−tail / going up top:0, with the gradient flipped too; tail following speed | Flipping only one → the wake runs in front of the motion, reading as "the light sucking back"; a fixed-length wake jumps wholesale to the other side on reversing |
| Clipping layer | the same 10px corner radius overflow:hidden as the document | Leaking outside the document is "scanning the picture" and not "scanning the document" |

## Known pitfalls
- The light band must be clipped inside the document's bbox with the same corner radius as the document — leaking even a bit loses the semantics of "scanning
  this document"
- The wake's `top` and the gradient direction are two independent places in the code, and when changing the scan direction both must change together;
  missing one gives the anti-physical look of "the wake in front"
- The bracket's 34px arm length and −7px outset are matched to a 300×178 document size; when swapping in a real screenshot
  recompute by the new size, since an arm length over 1/4 of the short side covers the content
- Two color variables: INK (brackets + body text) and SCAN (light core + soft glow + wake + row lighting), and reskinning changes only these two

## Reference implementation
demos/effects/scan-bracket-sweep/
(ScanBracketSweep.tsx)
