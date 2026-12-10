---
name: trailer-grammar-moves
一句话: Trailer grammar, style one — trailer-bumper, a front-loaded speed-cut hook: three shots at 9f each in a speed cut + a beat of black-screen silence, then the opening title
适用: The opening hook (cold open) of a trailer: cram in the three most eye-catching shots before the main feature, then a beat of silence before the formal opening
时长: A ~4.7s (140f)
能量: A high
标签: opening、transition
---

## Intent
The library's rhythm cards each cover one stretch: beat-cut covers cut-point layout and rhythm-interrupt covers interruption.
This card covers the **structural moments of a trailer** — not how some
shot moves, but how the joints of the whole film connect: A is the opening hook — before the main feature, cram 0.9 seconds with
the three most eye-catching shots in a speed cut + a beat of black-screen silence and then the opening, the "preview" in a trailer.

## Style selection
| Style | Method | Use |
|----|------|------|
| A trailer-bumper | Three shots each of equal length 9f hard-cut (0/9/18), with a scale 1→1.04 micro-push inside each shot to keep it alive; 27–33f pure-black silence, and from 33f the title fades in over 16f + a 44px out-cubic slight rise (the demo title is the video-shotcraft wordmark + the brand tagline) | The hook before the main feature's opening; cold open |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A speed cut | Three shots of equal length 9f, zero transition; shot 3 focuses on the center column's Top pages card enlarged 2.2x as an in-your-face close-up (CSS zoom, text not blurred) | The beat feel comes from equal length; the three shots' compositions must be clearly different |
| A micro-push | Inside each shot scale 1→1.04 linear | Three still frames in a row read as a slideshow — the lifeline |
| A black screen | 27–33f pure black #000 empty div, 6f | Putting anything in the black screen ruins the "beat of silence" |
| Close | A stays still 77f (≥40f) | After the letter-spacing finishes tightening (63f) the whole frame freezes, true stillness |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- A's black screen must be pure black with nothing in it (the same family as the drop-blackout precedent) — the black screen is a breath,
  not another text card
- A's triple cut has a tick on every cut and the black screen is fully muted (sound-design §4.5)

## Reference implementation
demos/rhythm/trailer-grammar-moves/
(TrailerBumper.tsx)
