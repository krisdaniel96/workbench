---
name: ui-to-brand-morph
一句话: Two styles of UI becoming brand — icon-flip-bloom: the icon flips on its Y axis flat into a vertical line, then widens from the line into the brand mark (the amber bevel slashes in afterward) + the wordmark settles letter by letter; and input-morph-assemble: the input box contracts into the viewfinder's vertical stroke, and three primitives drop into their construction slots to assemble the full mark
适用: The last beat of a brand ending / before the outro; the visual argument that "the UI you use every day is this brand"
时长: A ~4.3s (130f) / B ~5.6s (168f)
能量: Medium-high (a closing finishing touch, one complete transformation telling the whole story)
---

## Intent
The brand-ending library already has two routes: brand-ink-open is an opening ink-drawn imprint,
and outro-group-photo-launch is elements gathering for a group photo (gathering but not transforming). This card adds a third:
**the product's UI elements transform themselves into the brand symbol** — style A is an icon turning over and becoming the logo
(a same-position entity swap), and style B is the input box that has appeared repeatedly through the film assembling into the
brand mark after the last send (multi-element placement and assembly). What the viewer sees is not "the logo appeared" but
"the thing we just used turns out to be it", and the causal chain itself is the brand argument.

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A icon-flip-bloom | The icon wobbles twice for anticipation → on the Y axis scaleX flattens into a vertical line (double-layer trailing ghost + blur) → at the thinnest point the entity swap happens, and the mark widens from the line with an overshoot spring, the amber bevel then slashes in along 45° → the mark shifts left to make room and the wordmark settles letter by letter | Single-icon products; where the icon and logo forms differ a lot and a "flip over and transform" magic feel is wanted |
| B input-morph-assemble | The cursor clicks send → the text flies away, the mark's ink spreads from the send key and floods the input box → the five quantities x/y/w/h/r contract by spring into the viewfinder's vertical stroke → the top bar / bottom bar / amber bevel drop from off-screen in staggered fashion into the dashed construction slots to assemble the mark → it makes room and the wordmark appears | Films where a rectangular UI such as an input box / card is the lead of the whole film; the logo can be broken down into a combination of geometric primitives |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A anticipation | 12–34f tilting -12°/+14°/-18°→0°, inOut(sin), transformOrigin pinned at the bottom 78%; the ground soft shadow shifts with the tilt and narrows at the flatten | An escalating amplitude reads as "winding up"; a single wobble does not read as an anticipation move |
| A flatten | 34–46f Easing.in(cubic), scaleX 1→0.04; two ghost layers opacity 0.22/0.14 + blur 6px lagging 0.12/0.24 | Accelerating in is the key to the "whip"; a constant-speed flip reads as a flipping card. 0.04 is the thinnest point, and the entity swap is done on this frame |
| A widen | from 46f a spring(damping 11, stiffness 130) drives the mark scaleX 0.04→1 (with overshoot); from 53f the bevel slashes in along 45° with a spring(damping 16, stiffness 170) (cutProgress 0→1) | The mark widening from a closed vertical line is what catches "flipped past the thinnest point"; scaling the whole mark directly breaks the causality. The bevel 7f later is the second beat; appearing at the same time as the viewfinder does not read as "carved" |
| A wordmark | the mark shifts left −471px at 64–82f to make room (wordmark start = mark+187, the whole group centered); letters staggered 2.6f, each 12f: scale 1.9→1 + blur 14→0 (snappy), origin pinned to the baseline; wordmark 112px brand font 700, +0.03em (mark height ≈ 2.1 times the font size) | Per the original film: each letter settles from large to small, blurred when large and sharp on landing (scale + blur linked, settling letter by letter) and not swept out sideways; a stagger <2.4f and each letter's "large to small" cannot be read |
| B send feedback | the cursor moves in over 20f and presses scale 0.84 + the button flashes white 6f; the text flies out to the upper right accelerating over 11f ease-in (+760,-420) + rotate -9° + a trailing ghost | The flight away must accelerate — a constant-speed flight reads as a pan and not "sent" |
| B color flood | 28–40f the mark's ink spreads from the send key position by a circular clip-path and floods the input box (a solid color throughout) | Filling with an opacity fade passes through a grayish semi-transparent state; the text must fly away before the color floods, otherwise dark text sits on the ink |
| B morph | from 30f spring(damping 15, stiffness 95), 1040×132 r34 → 89×330 right angle (the viewfinder's vertical stroke, the horizontal bar squeezed straight into a vertical bar), five quantities in sync, adding a ≤3px trailing ghost by spring speed; the input box's drop shadow retracts with the morph | The five quantities must be driven by one spring, and interpolating them separately falls apart midway |
| B three-piece drop | top bar / bottom bar / amber bevel staggered 14f at 58/72/86f, each dropping by spring(damping 13) from off-screen −760px into its slot; 10f before landing the slot first draws a dashed construction frame along its outline (expanded 10px), fading out 14f after settling; stretch by speed / squash on rebound (origin pinned to the bottom), with a drop shadow in the air and flat on settling | The stagger is the rhythm feel of the "assembly"; dropping together reads as rain; without slot foreshadowing the landing points read as random |
| B settle | from 108f the mark shifts left over 20f to make room and shrinks to 0.7 (leaving space for the 15-character wordmark), the construction grid exits, the 110px wordmark rises from the baseline letter by letter (1.5f stagger), the slogan word by word; from 124f the whole group pushes very slowly 2% | If the whole segment is still after settling it is a dead frame; a per-beat scale breath easily reads as jitter |

## Known pitfalls
- The demo's end logo is the video-shotcraft "Jingke" mark (A: soft-light bright field + amber bevel; B: Swiss-grid bright field + cobalt construction lines) —
  the parameters are a tuning starting point and not final for real use; the first real use must be re-verified with real material
- A's entity swap must happen on the thinnest frame with scaleX ≤0.05 — swapping earlier lets the viewer see a double image of two shapes, and the magic gives itself away
- A's wordmark has been changed to settle letter by letter with scale+blur, the stagger 2.2→2.6f; when changing to a longer wordmark, set the interval by watching at normal speed per the perceptibility precedent
- B breaks the mark into a vertical stroke (= the input box) + a top bar + a bottom bar + a bevel, four pieces — in real use swap in the primitive decomposition of your own logo, with 3–4 primitives best, since more read as particles and not assembly
- In B, antialiasing accumulates where same-color primitives overlap (the edge row of pixels is darker), producing a 1px step at the seam; once assembled (108f) swap the vertical stroke + top and bottom bars for a single viewfinder path of the same geometry
- Do not layer other animation midway through the morph: the morph itself is all the information
- Division of labor with outro-group-photo-launch: that one has the whole film's elements flying in to surround the wordmark for a group photo (gathering), while this card has UI elements turning themselves into the brand symbol (transforming); choose one for the ending of one film
- Sound: A's flatten gets one "whoosh" and the widened settle a "tap"; B's send gets one send sound, each piece landing a pop, and the wordmark segment is silent

## Reference implementation
demos/outro/ui-to-brand-morph/
(IconFlipBloomLogo.tsx / InputMorphsIntoLogo.tsx)
Source in the original film: A perplexity-promo 88–91.5s / B slack-promo 40–41s

Implementation status: both styles have a reference implementation and a Gallery motion sample.
