---
name: segmented-thumb-hero
一句话: The segmented-control thumb's displacement as the lead close-up — an oversized capsule segmented control floats in on a spring, an outlined arrow cursor slides in from off-screen and presses, the white thumb slides to the other segment in 8f ease-out, and at the instant of arrival the new icon pops out on a spring while the old icon folds away
适用: An announcement shot for a "mode switch / either-or" feature (the demo's video-shotcraft Prompt→Film, Chat→Agent style); a close-up treatment where a single UI micro-interaction carries a whole shot
时长: ~3.5s (demo 110f: float-in 18f + cursor 24f + click + slide 8f + icon pop + hold)
能量: Medium (a micro-interaction close-up, refined and not blaring)
---

## Intent
When a product switches to a new mode, the usual shot replaces the entire interface. This card does the reverse: it enlarges the segmented
control to 1080px wide for a close-up, and **the thumb's 8-frame displacement is itself the narrative** —
"we went from A to B". There is no page context at all, and the control is the stage. The causal chain is complete:
the cursor slides in (someone has come) → press + ripple (a decision is made) → the thumb slides (the world responds)
→ the new icon pops (a new identity is established). None of the four beats can be missing: without the cursor the UI is moving by itself,
and without the icon pop the switch has no reward.

## Motion core
- The control close-up size 1080×220, floating in on a spring from 200px below
  (spring damping 14 / stiffness 120), with a big shadow shrinking as it settles (24→12px)
- The cursor is an oversized outlined arrow (130px, white fill with ink outline): 24f Easing.out(cubic)
  sliding from off-screen at the lower right onto the target segment; on press scale 1→0.86→1 (3f down, 4f back)
- **The thumb is strictly 8f** Easing.out(cubic) (demo 52→60f) — restoring the original film's feel;
  these 8f are the heartbeat of the whole shot, and every beat before and after serves it
- At the instant of arrival two actions start on the same frame: the new icon pops out with an overshooting spring(damping 10, stiffness 220);
  the old icon collapses over 6f Easing.in with its width going to zero in sync so the text reflows naturally
- Click ripple: a 3px accent-color thin ring spreading from the click point (the cursor tip) over 12f and fading out (Easing.out(quad))
  — the ripple confirms the "press" happened, and a click with no ripple reads as the cursor passing by

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Control size | 1080×220, thumb inset 16px | Shrunk to <600px wide it is no longer a close-up, and the thumb's displacement lacks weight |
| thumb duration | 8f Easing.out(cubic) | >14f reads as a slow-motion demo video; <5f reads as a teleport and the "slide" is gone |
| Cursor slide-in | 24f from off-screen, ease-out | Linear or <14f reads as the cursor being thrown in; the start point must be off-screen |
| Press | scale 0.86 + ripple 12f | Sliding the thumb with no press breaks the causal chain and reads as autoplay |
| Icon pop | spring damping 10/stiffness 220 | damping <8 bounces three times and steals the thumb's scene; if the old icon is not folded away the text squeezes out of the control |
| Closing hold | new state still ≥30f | Cutting away right after the switch means the "new mode" is not seen clearly |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with cursor-flyover: that card is a cursor clicking and pushing in within a complete page
  (with context), while this card shoots the control off the page as a background-free close-up — they can coexist in one film,
  but do not shoot both a page version and a close-up version of the same click
- Collapse the icon by zeroing the width and not by scale alone — scale alone leaves an empty space and the text does not reflow,
  producing a "ghost gap" in the control (in the demo width and scale are driven in sync)
- Use controls with 3+ segments with caution: a thumb sliding across several segments in 8f is too fast to read the stop,
  and stretching it breaks the feel — this card is smoothest on an "either-or"
- The ripple ring's zIndex must sit above the thumb with its center locked to the click point — if it follows the thumb
  it becomes the thumb's trail and the semantics go wrong
- Real-use material swap: just replace the segment labels / icons with real feature names, but "the new segment's icon has an expression"
  (the demo's smiling clapperboard) is half of the sense of reward, and a plain wireframe icon is much paler

## Reference implementation
demos/interaction/segmented-thumb-hero/
(SegmentedThumbHero.tsx)
Source in the original film: perplexity-promo 2.3–5s
