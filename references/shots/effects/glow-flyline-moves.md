---
name: glow-flyline-moves
一句话: Three dark-field styles of light orbs and flylines — glow-orb-ambient (an orb noise-floor bed), flyline-arc (a flyline connection), and orb-flyline-relay (a same-frame resonance combo)
适用: The atmosphere and data narrative of the film's only dark-field segment: use A to lay the noise floor, B to tell data flow direction, and C when the background needs to answer the foreground; a Linear-website flavor
时长: A 170f (~5.7s) / B 140f (~4.7s) / C 165f (5.5s)
能量: A low (noise-floor level) / B medium / C medium-high
标签: data
---

## Intent
This is the first card in the library that lives entirely in the **dark field**. The "brightening is invisible on a white ground" precedent read in reverse is:
to play with light, go to the dark field first. A is the breathing of space — three large orbs drift organically on a dark base, swimming from behind
a central frosted-glass card, their colors tinting the card face through the glass, with the card edge glowing as the nearest orb approaches,
so the background is no longer dead; B is the verb of data — a glowing arc "shoots" from card A to card B,
a bright dot head leading with a fading light tail, the landing point's outline pulsing alight, and the metric association having a direction for the first time; C is the weld of A+B — on the flyline's landing frame the neighboring orb
brightens a beat on the same frame, so the atmosphere layer and the event layer **resonate on the same frame**, answering each other and not each performing alone (the combo's lifeline: take the resonance frame apart
and it degrades into two cards placed side by side).

## Three-style selection
| Style | Method | Use |
|----|------|------|
| A glow-orb-ambient | Three 760–1200px multi-stop radial-gradient orbs (screen blended, no real-time blur), with dual-sine drift; a central 1100×600 frosted-glass card (backdrop blur + saturation boost) letting the orbs tint through; card-edge glow driven by the max of orb distance [240,760]px→[1,0] weights + a directional rim light toward the dominant orb | Bedding a dark-field segment; card breathing feel |
| B flyline-arc | The dark dashboard darkened as the base, a hand-written bezier from card center to card center sampled in 100 segments, growing over 22f out-cubic; a light head + comet tail conditionally mounted to lead, with segment opacity fading by distance from the head and smoothing over 10f on arrival; the start anchor lights up and the landing node stays; the landing card's outline pulses + a shock ring, and can be relayed | Data flow direction / metric association; dashboard narrative |
| C orb-flyline-relay | The A+B weld: three glass nodes each paired with an orb behind, with the orb surge and the node lighting sharing the landing-frame constant, brightening 1+1.6×surge and enlarging 12%, rising over 5f and dissipating over 15f; after the flyline arrives it dissipates into a thin dotted line | A dark-field highlight segment; a three-stop relay close |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A orbs | tidal cyan / deep-sea blue / coral, peaks 0.55/0.5/0.42; drift amplitude 280–300px, periods 96–150f crossing and unequal | Same-period drift reads as the whole thing swaying and not "organic" |
| A glass card | backdrop blur 44px + saturate 1.5; no ancestor may carry filter / opacity<1 | When an ancestor becomes a backdrop root the orbs cannot be seen in the glass (put the entrance fade on the glass layer itself) |
| A card-edge glow | box-shadow 0→90px in the dominant orb's color 0.32 + a 1.5px directional gradient rim light | Without the glow the orbs and the card do not know each other |
| A convergence | 115–145f out-sine converging to a freeze (amplitude 60/π, start slope = 1 for velocity continuity), with the last 25f truly still | A hard stop on one frame reads as a lockup; only a gentle convergence gives true stillness |
| B line body | dark-field version (demo): white core 3.5px butt segments + two layers of indigo glow at 7px/18px; light-ground version: white line 4.5px + a 9px dark underlay | On a light ground a white line without an underlay disappears outright (precedent); round caps on the segments stack into a string of beads on the fading tail |
| B light head | a white dot r7 + r40 halo + a 9-dot comet tail, conditionally mounted only during growth | Opacity at 0 does not count as removal and it never truly stills |
| B pulse | outline spreading out-cubic 6f / dissipating 12f to a residual 0.25; the dark-field version brightens (accent outline + outer glow + a very faint card-face brightening) + a 14f shock ring; fully still after f86 | Brightening is forbidden on a white ground — the light-ground version uses a darkening veil of 0.16 instead |
| C resonance | The surge starts on the same landing frame (the same constants LIT_B / LIT_C); the node brightens to 1 in 8f + an outline-pulse residual 0.35 + a 20f shock ring | Off by more than 2f and the resonance cannot be read as "answering" |
| C timeline | The action ends before f98, the orbs converge and freeze over 110–140f, and the last 25f are truly still | The atmosphere layer freezes last, with the event layer closing first |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The switching cost between a dark-field segment and a paper-ink light-ground main visual is high — ≤1 dark-field segment per film, and the entry and exit
  should use shot-transitions' hidden-cut family as a cushion, never a raw cut between light and dark
- The end of the orb drift **must** converge by easing to stillness before freezing — a constant-speed drift clamped directly
  is a visible emergency brake (the A style's out-sine convergence precedent)
- Real-use brand-color version: the orbs use a brand color pair (e.g. blue-purple), and the grayscale parameters only guarantee the lightness relationships,
  so the hue contrast must be re-tuned
- When B's relay has ≥3 lines switch to C — pure flyline chains read as a big-screen template, while the resonance gives it an authored feel
- Sound: B/C get one light tick at each landing, A is silent (sound-design §4.5)

## Reference implementation
demos/effects/glow-flyline-moves/
(FlylineArc.tsx / GlowOrbAmbient.tsx / OrbFlylineRelay.tsx)
