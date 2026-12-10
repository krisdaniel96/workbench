---
name: aurora-bloom-bg-flip
一句话: A soft-focus purple-orange blob rises from the bottom of a light gray ground, then the whole background darkens to near black in about 0.36s with the blob pressed into an afterglow; the copy blurs out and the next line blurs in in sync, with an empty gap between the lines and no cross-fade
适用: A narrative turning point ("for many years… → everything changed"); the beat where a brand film goes from lead-in to accent; a segment switch between light and dark palettes
时长: About 5.2s (156f@30fps)
能量: Low to high (the first 2/3 is brewing, and the instant of darkening is the film's accent)
---

## Intent
Use the background inversion as an exclamation mark: for the first 56% let the aurora slowly rise and the viewer adapt to the light ground,
then in under 0.4s press the whole picture to near black — this one move is more like
a "page turn" than any zoom / white flash. The copy's line change must land after the inversion with a gap in between, letting the viewer first catch the picture
change before reading the new line.

## Motion core
- Three `blur(60px)` blob layers rise from the bottom of the frame: the main purple `rgba(107,79,224,.85)`
  90%×85%, the orange core `rgba(217,122,74,.9)`, and a white feathering edge `rgba(255,255,255,.8)`
- Rising `seg(0.04→0.56, outCubic)`: `translateY 32%→−6%` + `scale 1→1.25`
- Inversion `flip = seg(0.57→0.64, inOutQuad)` (normalized 0.07 ≈ 0.36s):
  background `mix([236,236,236] → [10,10,18])`, blob opacity 1→0.4 pressed into an afterglow,
  and the white feathering layer withdrawn directly with `1−flip`
- The orange core independently drifts `translateX ±8%` (2.2 cycles over the whole film) slowly sideways, so that the blob has relative motion
  inside it and is not a block rising and falling as a whole
- Line A blurs and fades out word by word `blur 0→8px` (from t 0.40, stagger 0.04, each 0.10, inQuad);
  line B blurs in word by word with `outQuint` (from t 0.70, stagger 0.05, each 0.11), and within 0.09 after landing
  the DEEPP purple settles to white, finalizing at t≈0.90 and then still for ≈0.5s

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| blob blur / size | blur(60px), main layer 90%×85%, container inset −10% | A blur under 40px shows the circle, making it a "color ball" and not "light" |
| Rising | translateY 32%→−6% + scale 1→1.25, t 0.04→0.56 outCubic | Taking more than half the duration is deliberate: the longer the brewing, the more weight the inversion has |
| Inversion duration | t 0.57→0.64 inOutQuad ≈ 0.36s | **The lifeline**: stretched to 1s it is no longer an accent but a gradient transition |
| Background | #ececec → #0a0a12 (not pure black) | Pure black makes the afterglow blob's edges show color-banding steps |
| blob darkening | opacity 1→0.4, the white feathering layer going to zero in sync | Without darkening the blob the purple and orange overexpose and smear into one mass on the dark field |
| Orange-core drift | translateX ±8%, 2.2 cycles over the whole film | At an amplitude of 15% you can tell it is "a ball moving" |
| Line A blur-out | per-word stagger 0.04, each 0.10, inQuad, blur→8px | inQuad makes the disappearance accelerate, reading as "swallowed by light" |
| Line B blur-in | per-word stagger 0.05, each 0.11 outQuint + purple→white within 0.09 | The color settling a bit later than the entrance, turning white only at the instant of landing, is the signal of "finalized" |
| Gap between lines | A finishes t≈0.58 → B starts 0.70 (≈0.6s with no text) | A cross-fade smears the two lines together, and the gap reads as "turning the page" |

## Known pitfalls
- The white feathering layer (blobC) holds only on a light ground and must be withdrawn with `1−flip` at the inversion,
  otherwise a patch of gray haze is left on the dark field
- DEEPP/PURPLE are this effect's **own light colors** and not brand-color slots; to change to the project color
  the three blob layers + line B's text color must be changed together as a group, and changing only the text color disconnects it from the background
- The demo copy is video-shotcraft's narrative turn ("Promos took weeks" / "Meet video-shotcraft",
  with word counts and lengths close to the original film's "For many years" / "everything changed"), and the word-by-word
  stagger rhythm depends on word count and length, so when changing the lines re-tune the two intervals 0.04/0.06
- The background is written per frame in JS as `background` (a solid color from `mix()`), do not use a CSS transition,
  otherwise the color is indeterminate when seeking to an arbitrary frame

## Reference implementation
demos/effects/aurora-bloom-bg-flip/
(AuroraBloomBgFlip.tsx)
