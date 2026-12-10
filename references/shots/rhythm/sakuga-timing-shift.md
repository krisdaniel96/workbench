---
name: sakuga-timing-shift
一句话: On threes to on ones — an element first moves in flip-book halts, one step every 3 frames, then at the climax cuts to a silky frame-by-frame sprint; the frame-rate-quantized sudden change is itself the highlight
适用: An emphatic move of a single element (a card entering, a metric crossing the line); segments that need a "handmade feel → climax burst" contrast
时长: 150f (5s)
能量: Medium-high
标签: ui-entrance
---

## Intent
For time-axis manipulation the library already has speed-ramp-freeze's freeze and unfreeze and hit-counter's local frame hold.
This card is a different kind — **what it changes is not the speed but the frame rate itself**:
in the halting segment the driving frame is q=floor(f/3)*3, so the element moves one step only every 3 frames (a 10fps flip book),
and from the switch frame on it is driven by the raw f frame by frame, a silky sprint. The dullness of on-threes and the smoothness of on-ones
cut against each other on the same screen, the shooting-on-3s / on-1s timing performance of Japanese animation. The halting segment
is not a cheap feel but a handmade feel, and the switch point is the climax marker.

## Motion core
- Halting segment: q = Math.floor(f/3)*3 as the driving frame, position X linear 140→1180,
  16 key drawings, ≈69px per step; the pose freezes with q: sin(q) rotate ±5° + alternating squash/stretch
  (0.97/1.035) + a high-low small hop (−18/−2px), a different look every step
- Switch at f48: two "impact frames" (the picture inverted to an ink background + concentration lines focused on the card) act as the climax marker,
  after which it is driven continuously by the raw f, an Easing.out(poly(4)) high-initial-speed sprint returning to the center + a 40px overshoot
  + a 6f rebound, with a scaleX 0.92 / scaleY 1.07 squash on landing
- The sprint segment's motion stretch is driven by the position-difference speed (scaleX peak ≈1.3 / scaleY 0.9),
  with 9 horizontal tapered ink speed lines behind it, length ∝ speed, **conditionally mounted** — removed when the speed is low
- The timing annotation syncs in three places: the corner badge "ON 3s / 3コマ打ち"→"ON 1s / 1コマ打ち" (pop 1.25×,
  the hand-drawn underline redrawn every 4 frames to boil, frozen after f=108); the bottom "exposure sheet" writes a key-drawing number only every 3 cells on threes,
  and draws a vertical line in the middle cells (= reuse the previous drawing), while on ones every cell has a number — the viewer sees directly how many drawings per second
- Picture: a paper-look animation paper (registration holes, light-blue pencil safe frame / crosshair), the subject a 5px ink-line + hard-edged
  cel-shadow video-shotcraft product card (30fps · every frame, crafted); after f74 the hold segment has a 2% very slow push

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Beat count | halting segment floor(f/3) (on threes) | /2 is not halting enough, /4 or more reads as the player freezing |
| Displacement per step | ≈69px (back-computed from a total travel of 1040 ÷ 15 steps) | <30px reads as stutter / dropped frames and not a halt — the lifeline |
| Pose between steps | sin(q) rotate ±5° + alternating squash/stretch + a high-low small hop | A pure-displacement halt with no pose change looks like a bug, not a flip book |
| Switch frame | f48 (halt : sprint ≈ 3:2) | The switch must complete in one frame, and any tween ruins the "change of timing" feel |
| Sprint easing | Easing.out(poly(4)) + 40px overshoot + 6f rebound | The initial speed must be fierce, maximizing the contrast with the halting segment |
| Close | hold 70f after landing (only a 2% very slow push left), the corner badge's boil frozen at f108 | Residual boiling ruins true stillness (the same family as the feTurbulence mask-removal precedent) |

## Known pitfalls
- The demo was tuned with a hand-built animation paper + cel card — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The impact frame is a full-picture-level shock (counted as R4); one shot gives it to the switch point only this once, and only for 2f
- The single-time-manipulator precedent for one shot: mutually exclusive with speed-ramp-freeze / hit-counter frame holds,
  and in one shot only one thing can move the time axis
- Each step of the halting segment must displace ≥30px for the "halt" to read — micro-step halting reads as render
  dropped frames, which is this card's lifeline; if the stride is not enough, shorten the total duration to buy a larger stride
- The switch point must be annotated (the corner badge "ON 3s"→"ON 1s", the exposure-sheet cells, or a tick sound,
  sound-design §4.5) — without annotation the viewer only feels "it got faster" and cannot read the "change of timing"

## Reference implementation
demos/rhythm/sakuga-timing-shift/
(SakugaTimingShift.tsx)
