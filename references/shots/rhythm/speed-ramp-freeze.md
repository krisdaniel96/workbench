---
name: speed-ramp-freeze
一句话: A rhythm technique based on a nonlinear remap of the frame number — freeze annotation (flow → freeze with a circled mark → unfreeze)
适用: Within a card flow / long traverse, "stopping" one key point for people to look at; tutorial explanation, review contexts
时长: Freeze annotation 158f in total (≈5.3s, freeze segment 67f ≥45f)
能量: Medium-high (the speed contrast itself is an energy beat)
---

## Intent
A constant-speed flow reads as a PPT (R2), and a fast flow throughout leaves the viewer unable to grasp the key point (R3). Freeze annotation simply stops within
one move — a marker circles the key point, then it moves on. The technical root is a frame-number remap (the slope is the rate),
and the semantics are "stop the class and underline the key point".

## Motion core
- The source animation is constant speed, and the output frame is a nonlinear remap of the source frame (the slope is the rate): flow segment slope 1 (26px/source frame) →
  freeze segment slope 0 → unfreeze segment smootherstep; **blur is linked to the rate** — a directional blur is applied by the actual speed after the remap
  (Polish SpeedBlur, no filter mounted when |v|<8px/f), and the freeze segment is rendered bare; CameraMotionBlur's multi-sampling
  tints the page texture, so this card does not use it
- The freeze segment slope =0 (an instant switch with no ease-in — a freeze must be crisp); on the freeze frame itself give a "pause pressed"
  signal: a 3f shutter white flash, the four corners of a full-frame viewfinder popping in, and the timecode switching from running LIVE to PAUSED and stopping;
  an accent-color marker supershape ellipse circled in one stroke with a 10f outline (stroke-dashoffset, 1.08 turns, the end of the stroke not closed) around the target +
  an arrow shaft 6f + an arrowhead 3f making the point, feTurbulence (scale≈6) giving a hand-drawn jitter, then a line of 68px bold annotation +
  a hand-drawn underline + a signature; the unfreeze segment smootherstep (ease-in start) covers one card in 22f,
  with an average slope >1 to compensate the duration, the ink fading out over 8f, but leaving a comment pin on the target card's corner that leaves with the card
- The target card aligns at the screen center and is "picked up" (raised + enlarged 3–5% + a deeper shadow), while the other cards dim / desaturate;
  at a 600px card width the 2x card texture is downsampled, so any one stays sharp (the object being gazed at / circled must be sharp and centered)

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Freeze duration | ≥45f | Too short and the gaze does not hold (R3: better slow than fast) |
| Unfreeze compensation | smootherstep covers one card in 22f (average slope >1) | An unfreeze that is too slow drags the whole film; without compensation the time the freeze ate reads as dead air |
| Circling stroke | drawn in 10f + jitter scale 6 | Too slow looks like a loading animation; without jitter it looks like a mechanical annotation |
| Pause signal | 3f shutter white flash + viewfinder four corners + timecode PAUSED | Without a signal the viewer cannot tell a "freeze" from a "stutter" |

## Known pitfalls
- SFX pin frames follow the **output frame** and not the source frame (the picture's action happens on the output timeline);
  foley slot: the freeze gets a marker scribble sound (S4), which was not provided when this card was promoted and is to be added in real use
- A freeze annotation ≤2 times in a 30s film (the restraint principle)
- The parameters were promoted after tuning on placeholder material and are not final for real use; re-verify after the first real use

## Reference implementation
demos/rhythm/speed-ramp-freeze/
(FreezeAnnotateReal.tsx)
