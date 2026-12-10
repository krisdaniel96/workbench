---
name: tension-camera-moves
一句话: Two emotional camera moves — bullet-time freeze orbit and pull-back isolation, where the camera "feels" on behalf of the viewer instead of "looking"
适用: The camera language for emotional beats (awe / closing); complementary to space-camera-moves' "showy big moves" — these two have small movements and heavy emotion
时长: A single style 5–6s (150–170f); ≤2 styles in the whole film (each ≤1 time)
能量: A high / B low close
---

## Intent
The three styles of space-camera-moves are highlight showmanship of "shooting the page as a 3D solid"; these two are the opposite —
the movement itself is restrained, and all the force is in the emotional semantics: A says "this moment is worth stopping time to look at"
(an element in motion is frozen and the camera circles to examine it); B says "in the end only this one thing remains"
(while pulling back the surroundings go out layer by layer, a lone point suspended to close the whole film). Each of the two styles takes one emotional slot,
and is the direct vocabulary at the storyboard stage for "what should the viewer feel in this segment".

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A bullet-time-freeze-orbit | A chart is frozen halfway through growing together with the sparks spraying off the bar tops (the sparks hang in mid-air, trails preserved), and the camera sweeps rotateY 52° around the panel in a real 3D scene and returns, then time resumes and the growth finishes | The crowning moment of core data / a chart; the "worth stopping the clock to look" slot |
| B pull-back-isolation | Pulling back from a glowing hero-card close-up, 8 sibling cards go out in a stagger by distance and the background sinks to black, leaving the lone card suspended at the center of the dark field | A closing wrap-up; the curtain call of "the whole film is for this one number" |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A dual clocks | The content animation takes `eff` (the integral of a speed ramp: 8f smooth brake → freeze 52f → 8f recovery), while the camera takes the real f | The lifeline: during the freeze the content must be visibly, completely still while the camera still moves — two clocks each minding their own; a hard stop and hard start has no bullet-time feel of speed change |
| A orbit | A perspective 1800 preserve-3d scene (panel / sparks with z depth / grid floor / a distant dot-matrix wall): rotateY 0→-52° (26f smooth) → a slow drift at the apex 12f → back to 0 (22f swift), with rotateX raised 6° and a push-in of 160px in sync | 50–55° is the lower limit of "going around to look from the side"; >70° and the panel turns into a paper sliver and gives itself away; without a depth reference (a single panel + a solid background) it cannot be read that the camera is the one orbiting |
| A frozen motion | The spark trail length and the counter's roll blur are all computed from the content clock's speed | During the freeze they keep their "in-motion" form — what is frozen is a moment, not a still life |
| B pull-back | scale 2.2→0.62 / 110f Easing.out(cubic), origin locked to the hero-card center, laid out with 2.2× CSS zoom and then scaled down | For the first 20f the hero card still fills the frame, opening on a close-up with no extra hold needed; text enlarged by transform in a close-up blurs (Q2) |
| B going out | Sibling cards sorted by hypot distance, one every 8f from frame 30, opacity→0 within 16f (EASE.out) + brightness→0.3 + defocus 5px + sinking 0.97; the background cross-sinks from a bright soft-light base into a hued deep field over 60–110f | Going out from near to far = "the world collapsing into darkness outward"; out-of-order extinguishing reads as a glitch |
| B glow | Two layers of cool-white box-shadow on the hero card fade in over 60–100f, with the lit top edge appearing in sync | The glow is the visual testimony of "only it remains" and works only in sync with the sinking to black |
| Close | After both styles finish moving, hold ≥30f (A leaves only a very slow breathing of light; B is truly still at 110–150f) | R1; B is the film's period, so give stillness 40f+ and a closing line can be added in screen space |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- A is, like speed-ramp-freeze/impact-feedback, time manipulation, so do not stack them in the same shot
  (the frame remaps fight each other); A's freeze is "stopping for you to look" + camera motion, while speed-ramp-freeze's
  freeze is "stopping to annotate" — choose by semantics and not by lookalike form
- Placing B at the end and following it with outro-group-photo-launch conflicts (one closes, one opens out), so choose one

## Reference implementation
demos/camera/tension-camera-moves/
(BulletTimeFreezeOrbit.tsx / PullBackIsolation.tsx)
