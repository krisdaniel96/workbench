---
name: neon-triple-marquee
一句话: A three-row counter-moving neon marquee recap — the triple word as hollow neon-tube giant letters fills top, middle and bottom of a diagonally shot brick wall, odd and even rows scroll endlessly at constant speed in opposite directions, the three rows light up in turn at 1/3 phase offsets, and at the end they cut power row by row
适用: The outro's theme-word repeater segment; the "afterglow" treatment of a triple-word slogan; narration-free layouts in a music segment
时长: 4–5s (demo 150f: 18f row-by-row ignition power-up + loop body + 18f row-by-row power-down + 8f lights-out hold)
能量: Medium-high (continuous flow + row-by-row pulses, no instantaneous impact)
标签: typography
---

## Intent
A single-row marquee is just web decoration; stack three rows, run odd and even rows in opposite directions, then let the brightness
walk across them by phase, and it becomes "the theme words parading in formation before the viewer". The lifeline is the **light-and-dark round**: at any moment
only one row is the neon lead and the rest are dimmed into thin-outline backgrounds — all three rows lit is a signboard accident,
lighting in turn is a recap. The counter-scroll creates a "surrounded" feel: the top and bottom rows go right and the middle row goes left,
the eye is sandwiched in between, and the words flow past endlessly from both sides, reading as "these three words are not enough to say".

## Motion core
- Seamless wrap-around: copies are absolutely positioned at a fixed unitW spacing, translated by `(frame*speed) % unitW`
  modulo — constant-speed linear (marquee-type is the library's linear exemption)
- The hollow tube letters in three layers: `-webkit-text-stroke`, color transparent — the dark-state glass tube (same color at 0.3 opacity, always on, so the three-row structure is always present)
  → the energized colored tube body (stroke 6→10px + three-layer drop-shadow glow 9/36/90px) → a near-white hot core (2→3.8px); the brightness also drives
  a same-color light spill on the brick wall behind (screen blend, so the mortar lines are lit up) — adjusting only opacity and not the glow does not read as "neon energized"
- The round: period 42f, one 14f slot per row, slot length 16f (overlapping the next row by 2f for the handoff, so no all-dark empty beat appears); within the slot the first 2 frames are a strike flicker
  (0.6 → 0.25 → full), 3f to full, a plateau, and the last 5f an ease-in extinguish — guaranteeing "one lit, two dark" always holds
- Camera: the whole wall sits in a 3D plane with perspective 1700 shot at an angle, rotateY −17°→−9° with a very slow smooth pan-in throughout + scale 1→1.05;
  a wet floor at the foot of the wall, the flipped reflection of the bottom row (3px blur + a fade mask) and each row's own floor color-light pool breathe with the brightness
- The three rows' colors ice cyan / magenta / sodium-lamp amber (#38d9ff/#ff3d9a/#ffae34), on a blue-black brick wall #0a0b14; the middle row runs in reverse and slightly faster (9/11/9 px/f)
- Power-up / power-down: the opening runs a deterministic ignition-flicker sequence on the three rows at 0/5/10f; from 124f, from top to bottom each row staggered 6f flashes twice and goes out,
  landing on a lights-out poster with only the dark-state glass tubes left (not fading to dead black)
- Font Avenir Next Condensed Heavy 286px (fallback DIN Condensed / Impact), word spacing laid out by canvas-measured width, with a hollow diamond ◇ as the separator (border the same color and weight as the tube on the same layer)

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Font size / line spacing | 286px condensed, line spacing 290px filling the wall | Gaps between rows >80px read as three banner ads and not a wall of words |
| Scroll speed | 9/11/9 px/f, middle row reversed | Condensed type is denser, a notch slower than wide type; >20 and the words cannot be read, only light bands; three rows at the same speed and direction read as a whole-page pan |
| Pulse period | 42f, each row a 14f slot + 2f handoff overlap | A period <30f makes the three rows fight to flash and read as a glitch; >70f and the round feel breaks; with no overlap an all-dark empty beat appears every 14f |
| Brightness range | dark-state glass 0.3 + energized stroke 6→10px + three-layer glow | Dark state <0.2 and the dim rows vanish, losing the "three rows" structure |
| Glow | three-layer drop-shadow, lit state 9/36/90px + wall spill 0.55 | A single layer or <20px reads as ordinary outlined text and not neon; without wall spill it reads as "text on a screen" and not "a light on a wall" |
| Angled shot | rotateY −17°→−9°, perspective 1700 | >25° and the far-end words crowd into a clump that cannot be read; 0° returns to flat and loses depth |
| Power-up / power-down | in: row by row staggered 5f ignition; out: from 124f row by row staggered 6f power-down | A hard cut in or out reads as material not filling the frame; fading the whole group out together has no "lights off" ritual feel |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with page-waterfall-wall: that card is a vertical waterfall of page screenshots for a "content volume feel",
  while this card is text rows counter-scrolling horizontally for the "afterglow of the theme words" — the material is words and not pages, and the position is at the film's end and not mid-film
- Division of labor with outro-group-photo-launch: the group photo is the peak final shot (element group photo + a launch-event close),
  while this card is a recap lead-up before the final shot or a low-cost alternative final shot; the two can be chained (this card → fade out → group photo) but not stacked
- The number of copies leaves redundancy at `ceil(1920/unitW)+3` — with short words (≤4 characters) unitW is small, and
  too few copies expose a gap on the right at the wrap-around instant
- Real-use brand-color version: the three rows can share one brand color and be told apart by light and dark, but the glow contrast must be ≥ the demo's
  dark state 0.3 → energized full brightness + three-layer glow amplitude, otherwise the round cannot be read
- The drop-shadow glow in a 3D angled plane is not cheap (the demo takes about 7s to render 150f at 1080p); the reflection layer draws only the tube body and not the glow (cheap)

## Reference implementation
demos/outro/neon-triple-marquee/
(NeonTripleMarquee.tsx)
Source in the original film: clickup-30 61–64.5s
