---
name: timeline-travel
一句话: Timeline travel: the camera accelerates along a horizontal tick axis past version ticks, a card pops up and pauses briefly at each tick, and it brakes hard and pushes in at the last tick
适用: Changelog / milestone / history segments (another way to shoot "we keep shipping"); division of labor with scroll-brake-moves: that card is a vertical list hard brake, this card is a horizontal time journey
时长: 4–5s
能量: Medium-high (an accelerate-then-brake rhythm shot)
标签: camera
---

## Intent
Shoot the product's version history as a journey along a timeline (the precedent of the Kingdom opening titles):
the camera makes a three-speed horizontal move of slow start → sprint → hard brake, with the v1.0/v2.0/v3.0 ticks sweeping past in turn,
and as it passes each tick the matching card springs up from the tick line. History flashes by outside the window,
and the camera stops hard on "today" and pushes in. The speed itself says "developing fast", and the hard stop says "now is what matters most".

## Action phases
| Phase | Frame range (reference) | Content |
|------|------|------|
| 1 Rest | f0–12 | An empty axis + the first tick held in place |
| 2 Accelerating pass | ~f12–100 | World-layer translateX with piecewise easing: slow start → sprint → hard brake over the last 12% |
| 3 Card pop | during the pass | The card starts popping 6f before the camera sweeps the tick (spring damping ~11, clear overshoot), standing up with scaleY from its bottom edge as the axis |
| 4 Hard stop and push-in | 10f from the stop frame | scale 1→1.28 pushes in on the last tick (out cubic), followed by ≥30f of stillness |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Speed curve | input breakpoints [0,0.15,0.88,1] → output [0,0.055,0.9,1] | If the middle is not fast enough there is no "journey feel"; constant speed all the way is a cheap slide deck |
| Pop timing | the card starts popping 6f before the camera reaches the tick, looked up backwards from camXAt | Popping only on arrival means the viewer has already missed it; too early reads as a preview |
| Tick density | 3–5 major ticks + a few minor tick dots | The minor tick dots are the reference for the sense of speed, and without them you cannot feel the speed |
| Hard-stop push-in | 1→1.28 / 10f | A hard stop without a push-in is just "stopped", and the push-in is "arrived" |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material, so the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- When the middle sprint is so fast the cards smear, a CameraMotionBlur can be layered (wrapping only the fast segment, the round #8 precedent)
- Budget the stillness after the stop up front: the demo's first version had only 25f of stillness and fell short, and it only worked after moving the stop frame earlier;
  when laying out the timeline, first reserve ≥30f for the last segment and then work back through the travel distance
- Each popped card is an information slot: in real use put a real version-highlight screenshot / one line, and
  make sure the pass speed lets at least the last two be read (same origin as Q6)
- Sound: a light tick for each pop and an impact for the hard stop (same origin as S2)

## Reference implementation
demos/data/timeline-travel/
(TimelineTravel.tsx)
