---
name: logo-shrink-wordmark-lockup
一句话: A big neon notched ring quickly contracts into a small solid white O at the center, and at the overshoot brake it swaps to the video-shotcraft mark; the icon shifts left to make room, the wordmark letters slide in one by one to complete the lockup, and an accent-color tagline closes
适用: Brand finishing at the film's end: contracting from full-screen graphic energy into the standard "icon + wordmark + tagline" lockup
时长: About 4.4s (132f@30fps; contraction 0.1–1.2s · make room 1.5–2.1s · letters 2–2.7s · tagline 3.2–3.7s)
能量: Medium (the contraction segment has impact, and the whole is a steady settling rhythm)
---

## Intent
The "stamp" action of the ending: the full-screen neon big ring collapses with its energy into a small icon, heals its notch and turns pure white (from performance state to standard state), and then settles into place step by step per the brand lockup spec — the icon makes room, the wordmark enters, the tagline seals the end. What the viewer sees is the brand "standing still" out of the motion.

## Motion core
- The main contraction curve: scale 5.4→1 (t=0.02–0.28, inOutCubic), with a `sin(π)*0.06` overshoot brake overlaid at t=0.26–0.37 — at the instant of arrival it swells 6% and settles back, an "emergency stop with inertia"
- The notch healing and color change run on the same track as the contraction (t=0.10–0.28): the neon glow layer fades out, the stroke switches halfway from #dfe9ff to #fff, and the solid white O fades in — the three layers cross over during the shrink, so on landing it is already a clean white mark
- At t=0.24–0.32 the white O cross-swaps to the video-shotcraft "Jingke" mark (reversed-white version, on the same beat as the brake and the shock wave; by the time of the swap it has shrunk to its final size); the ring rotates on the inner layer, while the outer layer holding the mark only scales and does not rotate — the bevel angle never changes
- At t=0.34–0.47 the icon as a whole shifts left to make room (inOutCubic, −90.5px = half the whole lockup's width minus half an icon), clearing the right of the center axis for the wordmark
- The wordmark `video-shotcraft` (15 characters, 22px / 700, all lowercase) slides in with a `0.46 + i*(0.24/15)` stagger: opacity 0→1 + translateX 8px→0, each over 0.10 with outCubic
- The tagline is the brand short phrase `FRAME MOTION. CRAFT THE SHOT.` (accent color `ACCENT`, 12.5px wide letter-spacing) fading in as a whole line at t=0.72–0.84, not letter by letter — one level lower in hierarchy than the wordmark

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Contraction amplitude | scale 5.4→1 | The starting multiple decides "how full to how small"; <3 lacks impact, >7 and the initial state blurs out of frame |
| Brake overshoot | +6%, sin envelope 0.26–0.37 | Cutting it reads as a hard freeze; >10% turns jelly |
| Healing window | 0.10–0.28 (in sync with the contraction) | The healing must complete before landing — still changing color after landing reads as "not ready" |
| Left shift to make room | −90.5px (derived from `WORD_W`/`GAP`/`ICON`), 0.34–0.47 | It joins almost seamlessly with the first letter's entry (0.46); a gap gives a "dead wait" feel |
| Letter stagger | `(0.7-0.46)/n` (15 characters = 0.016 per character), each 0.10 long | A 5-letter short word can be relaxed to 0.035 per character; with many letters back-compute the interval by `(0.7-0.46)/n` so all start running before 0.7 |
| Tagline entry | 0.72–0.84 fades in as a whole line | Deliberately not letter by letter: the tagline is a footnote and not the lead; swap the `ACCENT` constant for the project color |

## Known pitfalls
- `WORDMARK` = `BRAND.name`, tagline = `PITCH.en.motto`; when changing the brand word, the letter stagger rhythm depends on the character count (already back-computed automatically), and when the tagline's character count changes adjust the letter-spacing in sync, otherwise the wide-tracked layout overflows or is too sparse
- The icon is a two-layer "performance state → standard state" structure: an SVG double-arc notched ring (glow / color) heals into a white O, which at the brake is cross-swapped again for the video-shotcraft mark (clean state, no glow added); when swapping in another logo, likewise do not let the logo rotate with the ring
- The left-shift amount is coupled to the wordmark width: `WORD_W` is the measured width of the wordmark row (re-measure when changing font / size), and `SHIFT` and the letter row's left edge `ROW_LEFT` are both derived from it so the lockup as a whole is centered in the frame
- There is no loop-back design after the close, so use it as the last shot of the outro; when a loop is needed, add a 1s still frame after t=1

## Reference implementation
demos/outro/logo-shrink-wordmark-lockup/
(LogoShrinkWordmarkLockup.tsx)
