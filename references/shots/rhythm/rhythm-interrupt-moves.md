---
name: rhythm-interrupt-moves
一句话: Rhythm interruption — jump-cut-punch-in, a three-level jump-cut push-in: the same composition hard-jumps in scale three times with no tween, closing in on the target step by step
适用: Using "interrupting continuity" itself as the rhythm device: a halting push-in (A); complementary to beat-cut-moves (cut-point layout)
时长: A 135f ≈4.5s
能量: A medium
---

## Intent
The library's rhythm cards all cover "how to cut and how densely"; this card covers **how to break** — the viewer expects
continuity, you interrupt it instead, and the way of interrupting is the expression: A is a spatial break — the same composition jumps up in scale three times with no tween
(1x→1.6x→2.6x), the halt of a Godard jump cut, with more of an instruction feel of "look here, closer, that's it" than a continuous push-in.
It suits forcing focus on a metric.

## Style selection
| Style | Method | Use |
|----|------|------|
| A jump-cut-punch-in | transform-origin pinned to the target center, three scale steps jumping with zero tween, and every jump adds a 2f deepening pulse as a tick | Closing in on the core metric step by step; documentary-style staring |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A jump steps | 1.0→1.6→2.6, each hold ≥35f | A step difference <1.5× reads as the picture shaking once |
| A tick | from the jump frame a 2f brightness 0.92 full-picture pulse | A jump cut without a tick reads as a dropped frame |
| Close | the last step ≥45f of true stillness | For interruption-type cards the hold afterward is re-given heavier |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Like speed-ramp-freeze it manipulates the "time axis", and one shot can have only one time
  manipulator
- The three steps' compositions must share the same origin (pin the target center) — recomposing at every step makes
  three shots, not a jump cut
- Strongly sound-dependent: one tick per jump (sound-design §4.5)

## Reference implementation
demos/rhythm/rhythm-interrupt-moves/
(JumpCutPunchIn.tsx)
