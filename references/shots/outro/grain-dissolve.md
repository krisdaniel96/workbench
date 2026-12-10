---
name: grain-dissolve
一句话: A whole line of text bursts into boiling grain noise and a hatched selection frame surfaces, then the noise cloud rapidly condenses into a larger glowing short wordmark, the displacement decays to zero and it freezes
适用: An outro "XX. Now Live"-style launch announcement; an energy-gathering beat that compresses a long sentence into a short brand mark
时长: About 2.0s (60f@30fps; graining 0.26–0.56s · condensing 1.2–1.42s · solidify and settle to close)
能量: Medium-high (a short, one-shot energy pulse, a natural outro beat point)
---

## Intent
Shoot "a sentence condensed into one word" as a physical event: the sentence first destabilizes and boils into grain (the information disintegrates), a selection frame hints "being selected and extracted", and then all the grains' energy collapses toward the center into a larger, brighter short wordmark — what the viewer reads is "all of this boils down to it".

## Motion core
- The filter chain is the only engine: `feTurbulence` (fractalNoise, baseFrequency 0.9→1.3) + `feDisplacementMap` (scale 0→52) + `feGaussianBlur` (0→1.1px), all three driven by the same `burst` curve (t=0.13–0.28, outCubic)
- The noise "boils" through `seed = floor(t*46)` changing the seed every frame — a fresh noise map each frame, so the grain is never still
- Cross-fade at t=0.60–0.71: the whole line of text (26px) fades out and the short wordmark (44px bold) fades in, both sharing the same filter — the switch happens at peak boil, so the viewer never sees the text swap
- At t=0.68–0.90 the `lock` curve pulls the displacement scale and blur back to 0, and the grain "solidifies" into crisp letterforms
- A three-stage white glow: weak 0.3 during graining → a condensing surge to 0.7 → settling back to 0.45 after t=0.88, with a two-layer cool-white bloom of "tight glow + wide glow" inside the filter chain (feGaussianBlur → feColorMatrix → feMerge, radius about 4–33px) breathing in sync; the SVG is rasterized at the native 1920×1080 so the grain stays fine
- A hatched selection frame (a 45° line array + four-corner pixel-checkerboard handles) surfaces with the burst and is removed at t=0.55–0.64 — it exits before the condensing and does not steal from the subject

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| displacement scale | peak 52 | <30 is only "slightly frayed edges"; >80 and the grain scatters until the outline is unrecognizable; "faintly legible" is the floor of the grain texture |
| baseFrequency | 0.9 → +0.4 | The higher, the finer the grain; below 0.5 it becomes large-chunk distortion and not "grain" |
| seed change rate | floor(t*46), 46 times in 2s | Lowering it lets the noise map's repetition show; keep a map-change rate ≥20 per second |
| Graining window | 0.13–0.28 (outCubic) | The clean text staying for the first 0.13 is the "normal state before destabilizing", and cutting it leaves no contrast |
| Condensing cross-fade | 0.60–0.71 (inOutCubic) | The text swap must complete inside the peak-boil stretch; earlier and you see a double image of two lines of text |
| Glow envelope | burst·0.3 + cond·0.7 − settle·0.45 | The condensing surge is the beat point, pressing on the BGM accent; do not let the settle drop to 0, leave a soft-light "afterwarmth" |

## Known pitfalls
- The demo copy is `{ video-shotcraft. Now Live }` → it condenses into the `video-shotcraft` wordmark (all lowercase); when changing to a project's short mark, both `<text>` lines must change: the whole-line pattern `{ XX. Now Live }` and the short mark XX must refer to the same object, otherwise the narrative breaks
- A longer short mark (>6 characters) requires scaling the font size down or widening the selection frame bw in sync, otherwise after condensing it overflows the frame and the visual center of gravity shifts — the demo's 15-character brand name shrinks the whole line from 33px to 26px and the short mark from 54px to 44px, and the landing range of the stray grains is widened in sync to the wordmark's glyph area
- `feDisplacementMap` performs poorly on Safari; this card is a 2s short beat and acceptable, but a longer duration needs a measured frame rate
- The selection frame's exit (0.55–0.64) must come before the condensing completes (0.71) — leaving the frame until after the solidify reads as "not finished selecting", the semantics reversed

## Reference implementation
demos/outro/grain-dissolve/
(GrainDissolve.tsx)
