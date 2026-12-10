---
name: type-and-filter
一句话: Typing a search on a real UI, the grid converging by itself into a single card, and a click penetrating into the detail page
适用: The "operation narrative" segment of a feature demo; any interaction chain of search / filter / entering a detail
时长: About 2.5s (118–190f)
能量: Medium (an unhurried beat after the high-energy dealing segment)
---

## Intent
Let the viewer "follow along once": see clearly what was typed, how the page responded, and where the click landed. This is the only shot in the film simulating a real person's operation, so the rhythm must be like a human hand and not like a script.

## Motion core
- The camera sticks close to the search box (zoom 2.0, effective text height of the typed characters ≈30px) typing character by character, the cursor always on → blinking; at the breathing beat after typing it pulls out to a full-frame wide shot (zoom 1.0) to watch the grid converge
- After typing a breath is left, then the non-target cards fade out and sink in a stagger in reading order, and the grid converges
- The target card slides to the first-row slot, lifting + widening its shadow along the way
- The pointer slides to the target card in the wide shot (screen size constant), a double-ring accent-color (amber in the template film) ripple confirms the click, and the camera pushes in to penetrate into the detail page and hand off the transition

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Typing speed | 3f per character (TYPE_START=128, "nano-lab" 8 characters ≈149 to finish) | The settled value after the first version was reworked for being too fast ("unhurried"); interaction demos run at a real person's operating speed (R3) |
| Breathing beat | After typing until the filter FILTER_START=160, leaving ~11f (0.37s) | Filtering right after typing reads as automatic machine action, and the viewer cannot follow the causality |
| Cursor | Always on while typing, then blinking at an 8f period; click at 176f, cursor disappears at 185f | Blinking while typing reads as stutter; the switch from always-on to blinking is itself the signal of "done typing" |
| Filter exit | 25 non-target cards staggered at 0.4f intervals in reading order, each fading out + sinking 8px over 5f | Vanishing all at once reads as the page crashing; even a 0.4f stagger is enough |
| Target card slide | 10f sliding to the first-row slot, bezier(0.35,0,0.2,1), with a sin lift on the way z 18px, scale +0.02, the shadow widening with the lift | The end point must be a real layout slot (Q9); sliding to the middle of the screen and hovering is fake |
| Click confirmation | Two concentric accent-color ripples (start offset 3f, each 10f, radius 14→54/78) + a 3px outline + a 40px glow, then the camera pushes in over 16f to zoom 2.2 | A single-ring ripple is too light to see; the push-in hands off to a flash-cut covering the page-change hard cut (component see assets/lib/FlashCut.tsx, usage: from = cut point − 5, straddling the hard cut with 5f on each side) |
| Search box | A page-background-color patch covers the placeholder in the texture (keeping the magnifier icon), with the text layered on top and typed | Layering text directly on the screenshot texture double-images with the baked-in placeholder |

## Sound
The typing segment is pinned to keyboard.mp3, cut by Sequence to 24f strictly equal in length to the action (S4); the click is pinned to click-camera (the loudest of the whole film at vol 0.6, S2 loudness layering); the grid flying away is pinned to whoosh-fast.

## Known pitfalls
- The first version's typing + filtering was reworked for being "too fast" (R3) — the first version of an interaction shot is almost always too fast, so start the draft at 3f per character
- If after the filter the target card does not return to a real slot and hovers above the grid, it reads as fake (Q9; this once caused a near-complete file rewrite)

## Reference implementation
demos/interaction/type-and-filter/TypeAndFilter.tsx (originally template/src/aifl/live/SceneFlyIn.tsx lines 118–190)
