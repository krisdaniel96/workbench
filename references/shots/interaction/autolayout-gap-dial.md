---
name: autolayout-gap-dial
一句话: A spacing dial drives the layout — a row of link blocks with a selection outline + gap spacing annotations, the badge number ticking up cell by cell, the blocks pushed apart live by the parameter and then springing back into place; a visualization of "a parameter drives the layout"
适用: A "change one number and the interface follows" selling-point shot for design-tool / low-code products; the category language of "packaging with design-tool semantics"
时长: ~5s (150f: selection entrance + 10f wind-up retract + 34f loosening + 20f breath-held hold + spring rebound + settle hold)
能量: Medium (tool-rational type, the thrill is the locked synchronization of the number and the displacement)
---

## Intent
"The parameter changed, the UI changed" is the core promise of a design tool, but it is usually shot as a before-and-after comparison of "click the panel → cut to the
result", with the causality cut out. This card shoots the causality as a continuous shot: the gap badge
number ticks up cell by cell, the link blocks are pushed apart **on the same frame**, and the measurement line lengthens live — the number is the reins
and the layout is the horse. The selection outline + 8 handles + gap annotations are all the native language of design tools, and the viewer recognizes at a glance
"this is tweaking a parameter in a tool". The return trip deliberately uses an underdamped spring overshoot (tightening past
the start and then settling back), making "returning to place" an elastic ending. Division of labor with type-and-filter:
that card is the retrieval causality of "enter content → list converges", while this card is the parameter causality of "dial a value → geometry
rearranges".

## Motion core
- **One gap parameter governs everything**: block positions are recomputed from gap (the whole row stays centered), the measurement
  line width = gap, the badge is pinned to the gap center, and the top big readout and the dial ruler — all elements derive from the same value, and the locked synchronization
  is all of this card's persuasive power
- Parameter curve: first a wind-up retract 12→6 (10f swift, "pull back and then charge out"); the outbound trip 6→104 takes 34f swift
  (asymmetric in-out: a slightly fast start, a very soft landing); a breath-held hold of 20f; the return trip spring(damping 9, stiffness 80,
  mass 1.1) deliberately overshoots below the start and settles back (the overshoot segment ×0.45 compressed: 104→about 7 and back to 12, so gap is never negative)
- The readout is the lead: a top 196px light-weight tabular number + px unit + a 760px dial ruler (the ticks roll horizontally with gap through the center
  gold needle); while dialing the readout turns from white to measurement gold (with ~6f of afterglow) and fades back to white after release; the number steps by 2 on display,
  and the jump count gets a scale pulse 1+0.06·|sin| × a speed gate
- The nav blocks get a horizontal motion blur by their own speed (block speed = (i−2)·dgap/dt, the outer blocks having the longest trails), and 0 when still
- The selection outline springs in from 26px outside, the 8 handles pop in staggered by 1.2f, and the layer name shows the whole row's size live beside it;
  the gap annotation = dashed extension lines ×2 + a measurement line with end ticks + a following badge, rising in a stagger
- Demo art: a graphite dark field, with two color semantics of selection white + measurement gold (only the number being dialed has color in the picture);
  the camera does a very slow 2.5% push-in over the whole segment

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| gap amplitude | 12→104px (the original film 20→24, the demo enlarged by ruling) | The original film's amplitude was almost imperceptible to the eye — the perceptibility precedent: if it can't be seen, enlarge it into an extreme version; in real use at least 4–5× the travel |
| Wind-up | 12→6, 10f swift | Pull in first and then release to build force for the main action; a retract >30% reads as the number jittering |
| Outbound duration | 34f swift | Faster reads as a twitch; slower than 60f and the binding between the number's ticking and the displacement loosens |
| Breath-held hold | 20f | Lets the viewer read the "loosest" frame clearly; <12f and the peak cannot be read |
| Return spring | damping 9 → overshoot below the start and settle back (overshoot segment ×0.45, tightest about 7px) | The overshoot is the source of the "release and spring back" feel; damping ≥13 dropping straight is a pity |
| Number stepping | step 2 + jump-count scale pulse 0.06 × speed gate | Ticking by 1 is too fragmented and reads as a stopwatch; the step is the grain of a "dial click" |
| Motion blur | horizontal stdDeviation = min(9, |block speed|×0.5) | Appears only in the dialing segment; keeping it on throughout makes the block text unreadable |
| Annotation geometry | extension lines 58px, measurement line pinned at block bottom +74px, badge pinned to the gap center | Annotations must be recomputed live with gap — a lag anywhere gives itself away |
| Block width | unequal (252/206/278/268/220, height 120) | Equal widths read as a diagram; unequal widths look like a real nav |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The number and the displacement must share the same source and the same frame: the badge's displayed value and the block coordinates are both derived from the same gap, and animating them separately, even 1f apart, shatters the trust in "parameter-driven"
- The demo's top big readout + dial ruler share the layout's source and frame; in real use, if the picture already has a real tool panel (an inspector numeric field), delete the big readout and do not report the number twice
- Family extensions: gap is only one dimension, and radius/padding/rotation can swap in as the parameter with the same grammar — but dial only one parameter per shot; two or more read as random tweaking
- The selection outline + handles borrow "design-tool semantics" (the native language of figma/framer); use with caution in films for non-design-tool audiences, since if the selection frame is not understood only the blocks shifting remain
- Sound: each badge tick gets one very light tick (a dial click), and the rebound settling gets a pop; the tick density follows the stepping

## Reference implementation
demos/interaction/autolayout-gap-dial/
(AutolayoutGapDial.tsx)
Source in the original film: framer-ai 4.5–5.5s
