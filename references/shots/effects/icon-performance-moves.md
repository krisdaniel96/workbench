---
name: icon-performance-moves
一句话: Icon performance — attention-bounce, an attention-seeking bounce (the icon bounces in escalating succession + squashes on landing + the camera is drawn in)
适用: Half-screen-scale icon close-up segments; introducing a new feature
时长: 156f (5.2s)
能量: Building-up lead-in
标签: interaction
---

## Intent
The first batch in the library for the icon-animation category: the icon is a performer the camera shoots head-on, not a
micro-interaction in a UI corner. attention-bounce is macOS Dock vocabulary — the video-shotcraft
app icon in the Dock bounces in place 4 times, each higher than the last (0.35→1.2 times the icon height), squashing on each landing
(the last jump 1.2x wide, 0.8x tall) + a ripple splash, the neighbor icons gradually going out of focus, and at the highest bounce the camera nudges toward it
8% (drawn in), and after settling it pops open the "New in Shotcraft" feature panel — cutting "the user's attention" into the narrative.

## Method
| Style | Method | Use |
|----|------|------|
| A attention-bounce | Projectile bouncing (duration ∝ √height) escalating + airborne speed stretch + a 2f landing squash + a ripple splash, neighbors rack-focusing out of focus, the camera pushing in to scale 1.08 on the peak jump, and after settling a corner badge + the panel springing open | Introducing a new feature: "look at me" → the camera looks at it → it opens the panel |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Icon size | 360–400px tall (half-screen close-up; the demo icon is 360) | A performance by a small corner icon is unseen — the performer must take the center position |
| Escalating bounces | 4 jumps of 0.35→0.6→0.85→1.2 times the icon height, airtime 14/18/22/26f (∝ √height) | Equal-height consecutive jumps read as a loading indicator; escalating is "calling louder and louder"; a duration that does not vary with height reads as weightless |
| Landing squash | contact 2f, the squash amount escalating 0.1→0.2 (the last jump 1.2x wide, 0.8x tall), the last jump settling with a damped cosine | The absence of squash = no weight |
| Camera push-in | the last jump 72–90f smooth push of 8%; neighbors defocusing to 7px over 30–96f, desaturating 30% | The camera action acts out the viewer's "being drawn in" |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The same batch's bell-swing-alert (a bell swinging) was eliminated without comment — a hanging-point swinging icon
  performance is of doubtful compatibility, so for new icon performances prefer bounce / burst types
- The first version went out of frame (the last jump's apex pushed out), so work out the bounce height and the headroom above in pixels first
  (demo: ground 960, icon 360, last-jump apex 168px, about 119px after the 8% push-in)
- Sound: one "duk" on each landing with rising pitch, and one light "ding" when the panel pops out

## Reference implementation
demos/effects/icon-performance-moves/
(AttentionBounce.tsx)
