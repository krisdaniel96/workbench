---
name: before-after-slider-scrub
一句话: Before/after slider: the "before" and "after" versions are stacked, the divider whips out fast then sweeps slowly, and the new version is "developed" into view as the bar passes
适用: The result-comparison segment for AI enhancement / optimization / refactoring features ("with vs without" explained in one shot)
时长: 4–5s
能量: Medium (the fast whip is the hit, the slow sweep is the reading period)
标签: interaction
---

## Intent
The standard comparison grammar of AI image product launch films: the same picture "before" processing (low-contrast, grayish)
and "after" (the sharp version) are stacked, and a vertical divider with a round handle first whips from the left end to 70%
(overshoot and settle back), pauses a beat, and then sweeps back at about 1/5 of that speed so the viewer can see the
difference clearly. **The speed contrast of fast whip and slow sweep is the rhythm**: the fast whip announces "it changed",
and the slow sweep proves "where it changed".

## Action phases
| Phase | Frame range (reference) | Content |
|------|------|------|
| 1 Rest | f0–14 | The bar rests at 8%, the picture is almost all "before"; f10–14 first pulls back left to 6.5% as a wind-up |
| 2 Fast whip | 12f | 8%→76% (out cubic) with overshoot |
| 3 Settle back | 12f | 76%→70% |
| 4 Pause | ~18f | Let the viewer see the after clearly |
| 5 Slow sweep | ~48f | 70%→40%, showing the difference a second time |
| 6 Freeze | last ≥40f | True stillness |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Speed ratio | fast whip 12f vs slow sweep 48f, about 5:1 | A ratio <3:1 makes the rhythm contrast imperceptible |
| Reveal | the right edge of the after layer's clip-path inset follows the bar x | A mismatch between the bar and the reveal edge is a glitch |
| Handle | round handle + a slight scaleX stretch driven by the speed difference (peak 1.18), returning to 1 automatically at rest | The stretch gives the handle the weight of being "whipped" |
| Before treatment | low-contrast grayish veil | A before that is too ugly is self-sabotage; the "bad" must be believable (a real old version / unoptimized state) |
| Corner labels | put the BEFORE/AFTER corner labels in the content area | Demo precedent: the first version covered the sidebar / avatar and was a glitch |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material, so the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The two versions must have the same layout and the same camera position: a different layout reads as two pages and the comparison fails
  (the same constraint as theme-switch-moves)
- In real use, both before and after use real screenshots (Q1): the before is a real state with old data injected / the feature turned off,
  and a fake "deliberately ugly" before is not hand-built
- The slow sweep ends at 40% rather than 0%, leaving a stretch of the after frozen on screen (the conclusion is visible)
- Sound: one whoosh for the fast whip + a light tick for the settle-back, and the slow sweep is silent or a very light friction sound (S4)

## Reference implementation
demos/data/before-after-slider-scrub/
(BeforeAfterSliderScrub.tsx)
