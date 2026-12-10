---
name: theme-switch-moves
一句话: Two theme-switch styles — theme-sweep, a diagonal sweep across the field (skin changes in place wherever the boundary passes), and palette-ripple, a combo style (a ⌘K panel contracts to a dot and a ripple spreads from the dot to reskin)
适用: Narrative segments for dark-mode / theme features; the same UI "changing color before your eyes" rather than cutting to a new scene
时长: A 140f (4.7s) / B 156f (5.2s)
能量: A medium / B medium-high (the combo style has a complete causal chain)
---

## Intent
Two ways to shoot a light / dark mode switch. A (the habit of Notion/Figma/Linear): a 15° diagonal
boundary band with a bright line sweeps across the whole picture (the demo sweeps from the right side where the toggle sits toward the left); where the boundary passes, light turns dark **in place**, and the same layout
with two themes coexists for an instant — the viewer sees "the same UI changing skin", not a transition.
B (a combo variation): enter "dark" in the ⌘K panel and press Enter, the panel contracts into a bright dot,
and a dark ripple spreads **from that dot** across the whole UI — the causal chain of "a command triggers the reskin" is complete and legible.
The combo's lifeline: the ripple center must be the panel's contraction point, and the start frame must be the frame when the contraction completes.

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A theme-sweep-toggle | A close-up of the top bar's day/night toggle (zoom 2.0): the pointer presses, the knob springs to the moon (the sun retracts its rays and a crescent grows) → the dark world's clip-path polygon 15° slanted edge sweeps across from the toggle's side (64f, bezier(.3,0,.35,1)), while the camera pulls out to the wide shot over 30f; the boundary = the terminator: a white-hot core line + a sunset-orange twilight band on the bright side widening with speed + a cold-blue glow on the night side; after the sweep "the lights come on" (a today capsule / now line / window rim light light up in turn) to confirm it | A direct display of the theme feature |
| B palette-theme-ripple | The panel drops in on a spring → typed letter by letter at a human-hand rhythm → on Enter the panel contracts CRT-power-off style (first squeezed vertically into a bright line, then horizontally into a bright dot) + the bright dot and the horizontal afterglow pinned for 5f → a circular clip radius 6→1260px spreads with a strong ease-out, a 3px white-hot ring + coral outer glow / white inner glow + an echo ring 4f later, the dark version 1.035→1 confirms it, and the camera exhales and retreats along with it | A highlight segment linking a command palette with the theme |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Making the dark version | Map the palette by hand key by key (bg/card/border each with their own dark values) | A dark version produced by a filter inversion is wrong (images / avatars all inverted) |
| A diagonal overscan | The slanted line is expanded 400px outside the world coordinates to compute the polygon, with the end point passing the lower-left corner | Without overscan a light triangle remains in the corner |
| A causality | The sweep starts right at the toggle, and ~6f after the press the boundary has swept past the toggle; the camera pulls out from the toggle close-up | If the boundary appears from far away or more than 10f late, it cannot be read that "this toggle caused it" |
| A poster frame | The camera reaches the wide shot (40f) earlier than the terminator crosses the midline (~44–50f) | Pulling out too late → day and night never share the screen in the wide shot, leaving only the close-up of the technique |
| A confirmation | After the sweep, lights that exist only at night come on in turn (today capsule / now line / window rim light) | More semantic than scale 0.99; do not stack a full-screen white flash on top |
| B causal pinning | The bright dot hangs at the contraction point for 5f (+ horizontal afterglow), the ripple center = that point's coordinates, the start frame = the bright dot's end frame | A misaligned center / frame breaks the "command → reskin" causality (the combo's lifeline) |
| B ripple radius | End value ≈ the distance from the center to the farthest corner × 1.1 (demo 1260px) | An end value too large (e.g. 2000+) makes the front of the curve flash by and the circle cannot be read |
| B light layer | Conditionally unmounted after the sweep completes | A precondition for true stillness |

## Known pitfalls
- The demo was tuned on the video-shotcraft UI designed for the shot (A a release-week production schedule / B a sample-film gallery) — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The two versions' layouts must match pixel for pixel — any layout difference reads as "switching to another page"
  and the technique fails
- In real use with a real page: take real screenshots of the light and dark versions separately (Q1) and do not fake a dark mode with a filter
- A film has ≤1 theme switch: it is a feature narrative and not a transition, and repeated switching reads as a demo accident
- Sound: A's sweep gets one long whoosh; B's Enter gets one confirmation + the ripple spreading followed by a whoosh
  (S4 foley first)

## Reference implementation
demos/interaction/theme-switch-moves/
(PaletteThemeRipple.tsx / ThemeSweepToggle.tsx)
