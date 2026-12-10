---
name: spotlight-sweep-moves
一句话: Three dark-field spotlight-reveal styles — A wake-and-sleep sweep (lit where the light arrives, dark where it leaves), B edge-hugging glow pan (purple light hugging the UI edge and seeping in + a spotlight moving right at constant speed), C corner constant-speed reveal (a radial spotlight expanding from a corner at constant speed to light the whole screen); UI showcases where "light is the narrative" on a black field
适用: Introducing UI panels / feature areas one by one in a dark-toned brand film; opening on black and "lighting up" the interface; light transitions between segments
时长: A single style 3.5–4.5s; A/B can be chained into a tour segment
能量: Medium-low (restrained and mysterious, with the burst at the instant of "lighting up")
标签: ui-entrance、transition
---

## Intent
On a black field the viewer can see only what the light shows — the spotlight is lighting, camera movement and editing all at once:
where the light goes things make their entrance, and when the light leaves they take their bow. The three styles share the identity element of the "edge-hugging purple glow light line"
(the light line runs along the UI border / logo / top edge, and the glow must be bright and blurry, so that the light is
"stroking" the interface and not an outline animation). The lifeline is **constant speed**: the spotlight's movement / expansion
is strictly linear — easing gives the light "intent", and only constant speed reads as a searchlight's mechanical sweep
(the C-style precedent: linear but with the radius end value too large = saturating within the first 1/4, and the look is still not constant speed).

## Motion core
**A wake-and-sleep sweep** (glow-wake-sleep-panel): a radial reveal mask follows the light head moving from left
to right at constant speed, black outside its range; a purple light line hugging the top edge with three layers of glow (blur26 wide haze +
blur9 mid layer + a bright core + a pink offset layer) travels in sync with the sweep, tracing the logo with a boxShadow as it passes,
and lighting a vertical afterglow at the right edge; in the tail segment the light leaves and the panel sinks back into darkness — it wakes and it sleeps.
**B edge-hugging glow pan** (slide-spotlight-pan): the light line is anchored to the panel edge (first around
the upper-left corner's vertical edge, then after the corner running horizontally along the top edge), with purple glow bleeding into the inside of the UI's top (light seeping into the interface
from the edge); the spotlight head moves right at constant speed to reveal while the panel slides left at constant speed at the same time = a camera-pan-right feel.
**C corner constant-speed reveal** (corner-spotlight-reveal): the upper-left corner's radial spotlight radius
expands strictly linearly, lit where it reaches and sunk to black where it doesn't, finally fully lit (light as the transition).

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Spotlight movement / expansion | linear throughout, zero easing | **Constant speed is the lifeline** — zero easing throughout; adding an ease reads as the light having subjective intent |
| C radius end value | exactly covering the full screen at the film's end (1300@1080p/100f) | An end value too large = early saturation and fake constant speed: the brightness sampling must climb smoothly throughout (measured 8/46/101/…/238) |
| Edge-hugging light-line glow | 3–4 layers (blur26 + blur9 + bright core + pink offset) | Too few layers reads as a thin-line outline; the glow must be bright and blurry enough to be "light" |
| Light-line anchoring | strictly hugging the UI edge / top edge / logo | A light line drifting away from the edge = losing the "stroking the interface" semantics (the A-style rework precedent: the anchoring was lost and the purple light ran to the bottom edge) |
| Reveal mask | radial gradient with a hard but slightly soft edge (feather ~15%) | Too hard an edge looks like a circular mask; too soft and there is no boundary between "lit / not lit" |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with light-play-moves: that card is the gloss play on elements / text
  (sheen / glow breathing); this card's light is **camera movement and editing** (reveal / bow / transition),
  and the light decides what the viewer sees
- The three-style redo precedent: the spotlight sweep must be accompanied by the edge-hugging light line (v1 had only the reveal mask and was rejected with
  "revise and look again" — a bare spotlight has no identity, and the edge-hugging purple light is this technique's signature)
- The original film (clickup-30) has a brief rainbow chromatic dispersion at the light line's corner, which the demo did not do; in real use
  a 1–2f dispersion layer can be added on the corner frames for more texture

## Reference implementation
demos/effects/spotlight-sweep-moves/
(CornerSpotlightReveal.tsx / GlowWakeSleepPanel.tsx / SlideSpotlightPan.tsx)
Source in the original film: clickup-30.mp4
