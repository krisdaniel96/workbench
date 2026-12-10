---
name: graze-face-tour
一句话: A steep-angle surface-hugging roaming close-up — the camera skims low over the UI surface (the sidebar tree / top bar / list as terrain), page text initially hovers above the interface with a same-shape soft shadow, and as the camera advances it accelerates and lands back onto the interface in sequence
适用: A tour of feature areas (flying over the UI as scenery); with a dark field + neon rim light for a product "inner world" segment; the interface content appears area by area
时长: A single segment of 4–5s; multiple segments can be relayed to extend it
能量: Medium-high (continuous camera advance + continuous element landings, high information density)
标签: ui-entrance
---

## Intent
Shoot the UI as terrain: a steep-angle close-up turns the sidebar tree, navigation and list rows into landforms passing by,
and a shallow depth of field reinforces the "hugging the surface". The scene's heart is **text landing in mid-air**: text / components do not fade in in place
but hover above the interface (raised on the 3D z axis), casting a same-shape soft shadow onto the interface while in the air,
and as the camera advances they accelerate and land in sequence, the shadow converging and vanishing with height — the viewer sees the interface
"completing itself" as the camera passes. The shadow is the perceptible lifeline: without a shadow, the hover reads as
an ordinary displacement entrance; with one, the spatial relationship is established instantly.

## Motion core
- Camera position: CSS perspective + rotateX/rotateY at a steep angle (the surface nearly skimmed sideways),
  advancing continuously along a path over the interface; shallow depth of field = blur growing stronger in the distance
- Hovering elements: initial hover height H≈120–180px (raised along the surface normal),
  easeFall accelerating fall + soft landing (no rebound on landing or a very slight one)
- Same-shape soft shadow: the element rendered in place as a blurred, darkened projection, with blur / offset / opacity all
  varying with the current hover height (high = a large, blurry, faint shadow; landed = the shadow coincides with the body and vanishes)
- Staggered landing: each element's landing moment is arranged along the camera's direction of travel (the first passed lands first),
  and the interface "completes itself in sequence" before the lens
- A long take can be split into relayed segments: between segments use a cross-fade of adjacent segments (precedent: non-overlapping opacity windows
  produce a black flash frame)

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Hover height | 120–180px | <80px and neither the shadow nor the displacement can be read; >250px and the landing slams too hard |
| Shadow parameters | blur/offset/opacity converge linearly with height | A shadow that is constant and does not vary with height = a sticker feel; the shadow must go to zero on landing |
| Landing stagger | arranged by camera travel direction normalized 0.2→0.85 | Landing on the same frame reads as a switch; random order reads as a bug; **stagger = offset start points but with the falls overlapping in parallel**, and serial waiting (one finishes before the next starts) was rejected |
| Fall curve | easeFall accelerating + soft landing | An ease-out fall reads as a balloon drifting down, and the sense of gravity comes from acceleration |
| Relay between segments | cross-fade of adjacent segments ≥8f | Opacity windows that do not overlap cause a black flash (the rework precedent: a pure black frame at f100) |
| Depth of field | blur growing stronger in the distance | All sharp reads as flat scrolling, and only a shallow depth of field gives the "hugging the surface" feel |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Do not let hovering elements be swallowed by the ambient darkening band: airborne elements
  need a follow light / brightening of ~1.3x, otherwise the hover state is imperceptible and as good as not done
- Division of labor with space-camera-moves/tension-camera-moves: those two cards are the camera
  language itself; this card = a combined signature of a surface-hugging camera position **+ element landing**, and if half is missing
  use a camera card instead
- **Landing-rhythm semantics precedent** (a counter-example pair with neon-frame-orbit-drop):
  this card's tour shot = staggered parallel; a whole-ensemble entrance shot must land all together on the same frame (that card's
  staggered version was rejected). Choosing the wrong grammar gets rejected on both sides
- The original film (clickup-30) is one continuous upward long take; the replica uses three relayed segments, with the segment
  switches hidden in cross-fades — in real use a true single long take has a much higher path-planning cost

## Reference implementation
demos/camera/graze-face-tour/
(GrazeFaceTour.tsx)
Source in the original film: clickup-30.mp4
