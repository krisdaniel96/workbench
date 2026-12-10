---
name: picker-carousel-feature-cycle
一句话: A mobile-style vertical picker — the focus pill stays still while the content passes through it, each item decelerating with a pronounced outQuint to snap and then going completely still, with opacity / font size / grayscale layered by distance from the center, and the pill doing a very light scaleY breath on settling
适用: A list shot that reads out feature names / scenario names one by one; an interaction demo of "pick one"; showcasing picker-type controls in mobile products
时长: About 3.6s (108f@30fps)
能量: Medium (each snap is a beat point, advancing at constant pace over 5 beats)
---

## Intent
Make the physicality of "selection" tangible: the focus frame is fixed, and it is the content that scrolls and gets caught.
After each item stops it must **truly be still for a few frames** — continuous scrolling reads as a loading animation, and the pause is what reads as
"this item was selected". Distance attenuation (opacity + font size + grayscale attenuating on three channels at once) is the only means of keeping
the viewer's gaze always locked on the middle row.

## Motion core
- Viewport 300×170px (5 rows × rowH 34), with the focus pill fixed at the 3rd row position
  (`top: rowH*2`), white fill + 1px `#E3E3E6` outline + `0 2px 8px rgba(0,0,0,.06)`
- Throughout, `t 0.05→0.95` is divided at constant speed into STEPS=5 steps; the in-step displacement is
  `outQuint(min(1, local/(1−HOLD)))`, with the HOLD=5/14 tail fully still
  (each step ≈0.65s = movement ≈0.42s + stillness ≈0.23s)
- The list as a whole `translateY(rowH*2 − pos*rowH)` — what moves is the content, and the pill has zero displacement
- Distance attenuation (`d = |i − pos|`) in three bands: opacity 1→0.55 for `d≤1`,
  0.55→0.18 for `1<d≤2`; fontSize 17→14px (by `d/2`);
  color INK for `d<0.5`, MID for `d<1.5`, and `#B9B9BE` farther out
- In-row icon opacity `max(0, 1 − d*1.6)` — only the focus row's icon is visible
- After settling the pill breathes once with `scaleY 1 + sin(min(1, land/0.6)·π)*0.06`
  (`land` is >0 only within the HOLD segment, i.e. it breathes only once the snap is complete)
- The viewport's top and bottom 26% each get an alpha fade mask (`mask-image` transparent → opaque), letting the entering and exiting items vanish naturally

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Row height / visible rows | rowH 34px × 5 rows, focus on the 3rd row | The visible row count must be odd, otherwise the focus row is not at the visual center |
| Steps | STEPS=5, window t 0.05→0.95 at constant speed | 5 beats is the comfortable ceiling for 3.6s; with 7 beats each beat is squeezed to 0.46s and unreadable |
| HOLD | 5/14 ≈ 0.357 (each step's tail stillness ≈0.23s) | **The lifeline**: zeroing HOLD turns it into constant-speed scrolling and completely loses the "snap" semantics |
| Snap easing | outQuint (applied to local/(1−HOLD)) | outQuint's sharp deceleration is the feel of "caught by a magnet"; outCubic is too soft |
| opacity attenuation | 1 → 0.55 (d≤1) → 0.18 (d≤2) | Keeping 0.55 on adjacent rows lets the viewer sense "there is more above and below"; dropping to 0.3 isolates the row |
| fontSize attenuation | 17→14px, by min(1, d/2) | The font-size difference is a second layer of depth of field; opacity alone looks flat |
| Icon visibility | max(0, 1 − d·1.6) | Only the focus row carries an icon, an extra marker for the "current item" |
| Pill breath | scaleY 1→1.06→1, completed within 0.6·HOLD after settling | 0.06 is already the ceiling; larger reads as the pill itself moving, stealing the content's scene |

## Known pitfalls
- The pill must be a **fixed layer with zero `translateY` displacement**, and the `scaleY` breath must not carry
  displacement either, otherwise the focus frame drifts and the "content passes through the focus" semantics fail at once
- Writing the distance attenuation on `fontSize` triggers per-frame reflow (the row height is fixed so the layout does not jump),
  and if the row height is changed to auto it jitters; rowH must be hard-coded
- Do the fade with an alpha mask via `mask-image` and do not stack paper-colored blocks: once the background is a gradient / has light spots, a color-block mask exposes a rectangular edge band
- The 24×24 square app icon outside the left (a dark base + the reversed-white video-shotcraft mark) is positioned relative to the picture center with
  `margin:-12px 0 0 -186px`; changing the viewport width requires changing 186px accordingly
- ITEMS is video-shotcraft's 7 feature names ("Shot recipe cards" etc.); when swapping in other feature names
  the change in text length affects the centered look — a single line over 300px needs a smaller font and not a line wrap

## Reference implementation
demos/interaction/picker-carousel-feature-cycle/
(PickerCarouselFeatureCycle.tsx)
