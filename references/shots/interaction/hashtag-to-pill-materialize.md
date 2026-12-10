---
name: hashtag-to-pill-materialize
一句话: Hashtag typing materialization — "#word" is typed at the center (a solid red cursor always on), a 1-frame hard cut turns it into a wide, large capsule label, after a hold it shrinks and moves left to land at the page's tag slot, then another 1-frame hard cut reveals the finished page; a rhythm skeleton of "two hard cuts and one slide"
适用: Demo segments for tag / category / keyword features (tagging in a notes app, topic aggregation); a three-part narrative of "input → becomes a UI entity → settles into the finished product"
时长: 120f (4s) — typing ~40f + hard-cut capsule hold ~18f + shrink-and-move ~14f + stillness after the hard-cut reveal ~1.2s (the original film 18–21.5s)
能量: Medium (crisp and clean, relying on hard cuts for punch and not on bouncing)
标签: typography
---

## Intent
The usual way to turn text into an entity is a gradient / morph / expansion, and a frame-level teardown of the original film proves Bear does the opposite:
**the materialization is a 1-frame hard cut** — one frame is still text + cursor and the next is the complete
capsule, with no expansion, no cross-fade, no rebound. The hard cut gives the certainty of "bam, it's done", and
any gradient softens the "entity" into an "effect". The skeleton of the whole segment is **two hard cuts sandwiching one
slide**: a hard-cut materialization → a smooth shrink-and-move settling → a hard-cut reveal of the finished page. The only continuous
motion (the shrink-and-move) is framed by two hard cuts, which is what makes it look both fast and steady. This rhythm skeleton is the lifeline:
change the nature of any one of the three moves (turn a hard cut into a gradient, turn the slide into a hard cut) and the whole card collapses.

## Motion core
- Typing segment: a geometric sans-serif (Futura temperament) types "#word" at the center, with a **solid red cursor
  always on and not blinking** (measured in the original film, do not add a blink); a human-hand rhythm of 4–6f per character with deterministic jitter
- **Materialization = a 1-frame hard cut**: the text + cursor layer disappears as a whole, and on the same frame an outline-free light-gray
  capsule + icon + word appears (same font size, same size in place, the # replaced by the icon); only a 3f 1.03→1 micro-settle is allowed
  to avoid stiffness
- The capsule holds ~0.6s → one bezier easeInOut shrink-and-move to the left (~0.55x,
  ~14f) landing at the page's tag slot, with position / scale on the same curve with the same start and end, and no segmenting midway
- After landing, **another 1-frame hard cut** reveals the finished page: the background / title / body / capsule colors all change on the same frame,
  followed by a true-stillness close
- Implementation points: the capsule is drawn at the large font size and scaled by a whole-element transform, and
  transformOrigin must be 0 0 with the translate first, otherwise the landing center drifts

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Typing rhythm | 4–6f per character (the original film ~6 characters per second), mulberry32 jitter | Even spacing reads as machine typing; the cursor must stay on (**measured in the original film**, no blinking) |
| Materialization | **1-frame hard cut** (frame-level measurement of the original film shows no transition) + a 3f 1.03→1 micro-settle | Adding a fade-in / expansion immediately degrades it to an ordinary morph; a micro-settle >4f reads as a bounce |
| Capsule geometry | 740×236@1920 (**measured in the original film** 493×157@720p ×1.5), no outline | The capsule must be "excessively wide and large" to feel like an entity; adding an outline reads as a button |
| hold | ~18f (0.6s, **measured in the original film**) | <12f and the viewer flies past before seeing what the capsule looks like |
| Shrink-and-move | ~0.55x (**measured in the original film** 273/493), 14f, bezier(0.5,0,0.25,1) | Scale and displacement must share one curve; tuning them separately reads as two animations |
| Reveal | landing +3f then a 1-frame hard cut of the whole page | If the reveal is made a transition, the second hard cut is gone and half the skeleton collapses |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- It collides in domain with typewriter-moves (typing presentation) and ui-to-brand-morph (gradient morph formation):
  this card's lifeline is **hard-cut materialization and not a gradient morph** — whenever you want to add a transition,
  go use those two cards instead of modifying this one
- An early version fabricated a "capsule flies in and slides into a note card below" segment, which was disproved by comparison with the original film and cut;
  do not revive the flight segment
- The default transformOrigin 50% 50% makes the scaling landing center drift by (1−s)×half-width,
  so you must use origin 0 0 + translate to the target center and then scale (see the comment inside the demo)
- Remaining gaps from the original film: a fallback Futura weight, and a ~10px-level deviation in the body spacing of the reveal frame;
  the rhythm and hard-cut timing are aligned frame by frame. The demo content has been swapped to video-shotcraft's world
  (the original film's "#music" + music note → "#shots" + a clapperboard icon, the finished page "My favorite shots"),
  with the hashtag the same length as the original word, so the capsule geometry is unchanged

## Reference implementation
demos/interaction/hashtag-to-pill-materialize/
(HashtagToPillMaterialize.tsx)
Source in the original film: bear-app.mp4 18–21.5s
