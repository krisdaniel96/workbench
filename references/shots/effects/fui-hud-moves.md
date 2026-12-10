---
name: fui-hud-moves
一句话: FUI/HUD reticle snap — reticle-lock-on: a viewfinder made of four L-shaped corner marks flies in from off-screen, overshoots and rebounds, then snaps shut to lock onto the target
适用: Any "look here" target call-out (replacing an arrow or a red circle, without freezing the picture)
时长: 2–3s (demo 90f)
能量: Medium-high (the snap frame is the hit point)
标签: ui-entrance
---

## Intent
A motif from fictional sci-fi interfaces (Jarvis/Territory) that can be neutralized: capture in motion.
Four L-shaped corner marks rush in from off-screen, overshoot and rebound, and "click" shut onto the four corners of the target element + pop a label
— division of labor with freeze-annotate: that card freezes the picture to annotate, while this card calls out in the flow.

## Style
| Style | Method | Use |
|----|------|------|
| A reticle-lock-on | The four L corners = four mirrored copies of the same pair of rectangles, with the fly-in (10f out cubic) and the contraction (2.2×→0.94×→1 overshoot rebound) decoupled; on the snap frame the target brightens slightly + the label pops out with back easing | Target call-out; lands on a heavy beat of the sound effect |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Fly-in travel | rushing in from ≥1000px off-screen | A short travel reads as "corner marks appearing" and not "pouncing over" |
| Overshoot | the contraction goes past to 0.94× and rebounds to 1 | Without overshoot there is no "click" of the snap |
| Snap frame | a quick white overlay flash on the target 0.55→settling at 0.28 + the label popping on the same frame | If the brightening and the label are on different frames it falls apart |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- ≤2 uses per film: repeated use reads as a military template; the two locked targets must be different
- Sound: one "click" on the snap frame (a mechanical click and not a game-UI sound, within the S1 boundary)

## Reference implementation
demos/effects/fui-hud-moves/
(ReticleLockOn.tsx)
