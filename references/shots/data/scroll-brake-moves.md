---
name: scroll-brake-moves
一句话: Two long-scroll hard-brake styles: changelog-scroll-brake (the basic style: a high-speed long scroll with exponential deceleration, a precise stop, and the target lifts) and brake-reticle-lock (the combo style: a reticle bites in on the same frame as the hard brake)
适用: Changelog / release history / long-list segments: "we keep shipping, and today's entry is the biggest"; use B when the stop point needs a stronger sense of impact
时长: A 4–5s / B 5s
能量: High opening, medium finish (a speed-contrast type)
标签: rhythm
---

## Intent
The Linear changelog video grammar: a whole year of update logs sweeps past as a long scroll at high speed
(smeared into a color band), then decelerates exponentially and brakes hard to stop precisely on this release's entry, which lifts off the surface
and highlights while the rest darken. The density says "we keep shipping", and the hard stop says "today's is the biggest".
B is a combined variant: on the braking frame, four L-shaped corner brackets fly in from off-screen and bite **on the same frame**, locking
onto the stopped entry. The "clang" of the brake and the "click" of the bite resonate on the same frame (the combo's lifeline: the
bracket launch frame = the first stopped frame of the list, and if they are offset it degrades into two moves placed side by side).

## Two-style selection
| Style | Method | Use |
|----|----|----|
| A changelog-scroll-brake | translateY sweeps ~2400px (cubic-bezier(.45,0,.06,1): ~5f to reach full speed, then a long tail of exponential deceleration, 50f in total), with directional vertical blur driven by the frame-to-frame displacement difference (×0.32, capped at 30px, clearing automatically once stopped); the stopped row lifts with scale 1.03 + a shadow + a 2px accent-color outline, while the other rows fade to opacity 0.38 | The basic changelog segment style |
| B brake-reticle-lock | the scroll has three parts: sin-in acceleration → cubic-out hard deceleration overshooting by +30px → a settle-back; directional vertical blur = v×0.15 capped at 32px; the brackets fly in from ±620/±320 off-screen with Easing.back(2.4) and bite, the highlight completes within 6f, and the label pops out with back(2.6) | A highlight segment where the stop point needs a stronger sense of impact |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Deceleration curve | A fast start + a long-tail deceleration (bezier .45,0,.06,1); B adds an "overshoot 30px and settle back" | A constant-speed scroll reads as a ticker; B's overshoot settle-back is the source of the "clang" |
| Blur drive | frame-to-frame displacement difference `|p(f)-p(f-1)|` × a coefficient | Hand-placed blur keyframes can never match the speed; the difference method is frame-deterministic (the pattern is already distilled into assets/lib/helpers/motion.ts velocityAt) |
| Row-height rhythm | three tiers staggered: 72/94/116 | Rows of equal height sweeping past at high speed leave the color band with no rhythm |
| Stop position | the target row stops in the vertical center of the frame | An off-center stop reads as an accident |
| B resonance frame | the bracket mount launch frame = the first frame the list stops (strictly the same frame) | The combo's lifeline; off by more than 2f and it falls apart |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material, so the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with timeline-travel: this card brakes a vertical list to stop on "the latest",
  while that card travels a horizontal timeline to look at "history". When both are used in one film, stagger them and use each ≤1 time
- Do not use truly readable text in the entries during the high-speed section, since it smears into a color band anyway and gray placeholder blocks are enough;
  the stopped entry must have publication-grade real content (Q10)
- Fading the other rows to 0.38 after the stop is a composition move: do not fade them to 0 (the context disappears)
- Sound: a low-frequency riser builds up through the high-speed section and the hard brake gets an impact; on B's bite frame
  stack another "click" (the same frame as the impact but a different voice)

## Reference implementation
demos/data/scroll-brake-moves/
(BrakeReticleLock.tsx / ChangelogScrollBrake.tsx)
