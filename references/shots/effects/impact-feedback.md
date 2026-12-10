---
name: impact-feedback
一句话: Two hit-feedback styles — hit-counter combo counting (hit-stop + damage numbers + combo count pop) and anime-impact anime strike frames (negative + speed lines + chromatic aberration)
适用: The "instant of the hit" when an element lands / collides — giving slams and crash stops a game-grade feel; choose the style by an intensity ladder
时长: n/a (an element-level technique, parasitic on the landing action; the frames each style occupies are in the parameter table)
能量: High (an instantaneous impact)
---

## Intent
An element slams into place with no moment of "it hit", and the landing reads as a PPT fly-in. Game juice
(Vlambeer's screenshake theory) and anime-direction impact frames give the same answer:
the few frames at the hit bite down on time, and only then does the impulse reach the viewer's hands. The two styles are one intensity ladder:
B uses a local hit-stop stacked with damage numbers and a combo count to cut a feature list into a string of combos,
with the strongest narrative feel; C is the heaviest punch — on the crash stop 3 frames flip to negative and blast speed lines, the highest
emphasis level and the most stylized.

## Two-style selection table
| Style | Method | Use |
|----|------|------|
| B hit-counter combo counting | Three cards slam in one after another, each hit = a 2f hit-stop + a damage number floating up + a ×N count pop escalating each time; the demo writes the "damage" as the production time video-shotcraft saves on each feature, which floats away and settles into the card footer | A rapid-fire run of feature points — "many features" told as a combo; a strongly gamified language |
| C anime-impact strike frames | On the crash-zoom's crash stop a 3f full-frame negative inversion + radial speed lines + red-cyan chromatic aberration, all withdrawn on the 4th frame | The punch of the film's only climax; capped at the emphasis level |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| B rhythm | Three cards 28f apart (animation time 30/58/86), slamming down with ease-in(quad) over the 10f before the hit; each hit freezes everything globally for 2f (the background's stripe scrolling freezes too) | Even spacing is what gives the "combo" beat feel |
| B damage numbers | Struck on the lower-middle of the card face, scale 1.45→1 + rising 150px out of the card edge, fading over 12f after 4f; font size escalating per hit 88/104/124px, yellow italic + a hard drop shadow | A fade >16f is sluggish and covers the next hit; starting the pop from above the card top collides with the corner counter |
| B counter | pulse peaks 1.3/1.45/1.6, rotate −2/−4/−6°, font size 140/166/196px, falling back with `exp(−t/2.4)`; three heat-bar cells lighting one by one | Escalating each time is the lifeline — three equal sizes cannot read "hitting harder and harder" |
| C crash-zoom crash stop | First a 6f preparatory pull-back to 0.985, then a crash-zoom 6f ease-in(cubic) pushing to 2.25x (card height 454×2.25≈95% of the frame height, so the outline is not cut in half by the frame), the card center converging to the middle of the picture; the flight frames use temporal-sampling motion blur + a sharp center copy | Crash-zoom parameters follow the crash-zoom-punch card |
| C impact frames | 3f from the crash stop: `invert(1) grayscale(1) contrast(1.45)` + 34 thick wedges + 22 fine needles of speed lines (a new form each frame, the inner ends eaten by a radial fade to leave a focal point) + red / cyan negative copies screen-blended with ±8px misregistration; all withdrawn on the 4th frame, and the page outside the card darkened for a beat | 3f is the sweet spot — from 4f the viewer starts to "see" the negative clearly and the magic gives itself away |
| C recovery shake | From the 4th frame a 6px exponential decay (τ≈2.2f), settling dry in ~12f | The amplitude must pass the visibility threshold (the perceptibility precedent) |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- B's hit-stop **must be global** — the background scrolling must freeze too, otherwise "time being
  bitten down" cannot be read and it looks like only that card dropped frames. Having the demo drive every layer with a unified remapped frame df is the lifeline;
  only effects that must happen during the freeze, such as the white flash, are driven by the real frame f
- Frame remapping shares a technical root with speed-ramp-freeze, so do not stack the two cards in the same shot —
  two remaps fight each other and the rhythm reads as a glitch
- C's negative frames are very scene-stealing in a paper-ink aesthetic film — limit to one climax, and they must land
  on the same frame as the impact sound effect (foley goes through sound-design); a silent negative frame reads as a broken flash
- B's gamified language is strong (damage numbers / combos are overt game memes), so use with caution when the product's tone
  is serious
- After B's multiple hit-stops the real frames exceed the animation time by the accumulated frozen frames, so when budgeting the shot
  convert by `real hit frame = animation hit frame + frozen frames so far` (demo HITS_REAL)

## Reference implementation
demos/effects/impact-feedback/
(AnimeImpact.tsx / HitCounter.tsx)
