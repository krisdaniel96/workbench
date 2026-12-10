---
name: brand-frame-snap
一句话: The brand-color frame grammar — a thick solid-color frame grows ahead of the content to wrap the full screen, and the screen-recording window drops into the frame; on a mode switch the whole frame hard-flips color on the same frame + the in-window layout swaps on the same frame, one borderColor doing three jobs: chapter navigation / state hint / brand exposure
适用: The whole-film packaging layer of a dual-mode / dual-chapter product film (blue = mode A, green = mode B color coding); branded wrapping of real screen-recording footage
时长: A single color flip ~4.7s (140f); the frame itself can reside throughout the film
能量: Medium (high at the instant of the flip, a quiet packaging layer the rest of the time)
标签: transition
---

## Intent
Real screen recordings laid full-screen have no brand presence, and a logo watermark is cheap. This card "mounts" the recording
with a thick brand-color frame: the frame **appears before the content** (set the frame first and then put the
picture in, a ritual feel), and afterward the frame color becomes the film's semantic coding — in the demo cobalt blue = Design and
vermilion = Dev Mode (the original film is blue / green; the key is hue opposition + a lightness difference). On a chapter switch the whole frame hard-flips color within one frame with no gradient, and a color hard cut is the visual equivalent
of a "gear shift" sound effect; the in-window layout goes A→B on the same frame, and the corner badge and logo change text in sync — three simultaneous
resonances on the same frame to slam down the "mode switch". Division of labor with theme-switch-moves: that card changes the skin color of the UI body itself
(with a sweeping boundary), while this card changes the "frame" packaging layer (same frame, no boundary),
and the semantics are a mode / chapter switch and not a theme switch.

## Motion core
- The frame uses 4 solid color bands (not the border property), thickness 0→60px growing snappily over 19f
  (a visible frame by the 2nd frame); the opening has a 22px corner radius (corners filled with color blocks), and the bands carry a thin glaze
  bright on top and dark at the bottom; the color flip = changing the background on the same frame, frame-deterministic
- The product window (1560×864, native-pixel layout) spring(damping 15, stiffness 115)
  drops into the frame from 660px below + a forward tilt 18°→0 + scale 0.88→1 (from frame 10, mid-way through the frame's growth),
  with a vertical motion blur by speed while falling, and the shadow tightening with height 70→22
- Motivation: the cursor slides along an arc over 56–80f to the title bar's Design | Dev toggle, pressing at 80 and releasing at 84 = the color-flip frame
- The color-flip frame does four things on the same frame: the frame changes color + the in-window layout hard-cuts A→B (right-column light inspector → dark
  CSS panel, left-column layers → tokens, blue selection box → orange annotations) + the frame-band corner badge changes text
  (DESIGN→DEV MODE, with the video-shotcraft wordmark resident at the upper right and a monochrome white-version mark on the bands) + the toggle state
- At the instant of the color flip a 3-frame radial white flash is overlaid (stepped decay from 0.6, brightest on the frame bands) + a damped frame-thickness
  bounce (exp(-0.24t)·cos(0.95t)·12px) + a ~1% content hitch, giving the "gear shift" a sense of impact;
  aftershock: annotation lines drawn 3f apart in a stagger, value capsules popping out with overshoot

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Frame thickness | 60px (1080p), corner badge 30px bold all caps | Too thin reads as an outline and the corner badge cannot fit a readable size; >64px starts eating the content area |
| Frame growth | 19f snappy, 10f ahead of the window | The frame must stand first — content arriving first and the frame wrapping it later reads as a remedy |
| Window landing | spring(damping 15, stiffness 115), y 660→0 + rotateX 18°→0 + scale 0.88→1 | Landing "inside the frame" is the semantic key, and the landing point must be fully inside the bands |
| Color-flip moment | demo 84f (the cursor's release frame); pause a beat (≥30f after the window settles) before flipping | Flipping before it has settled means the viewer has not yet established the coding "blue = the current mode" |
| White-flash pulse | 3f, stepped 0.6→0.2, radial (brightest at the frame bands) | Helps the eye register "this frame changed"; >4f reads as background strobing and steals the color flip's scene |
| Thickness bounce | exp-decaying cos, initial amplitude 12px | A pure hard cut is a bit dry; the bounce is the mechanical feedback of "the gear clicking in" |

## Known pitfalls
- The demo was tuned with a hand-built design-tool window (the frame-band corner badge is the video-shotcraft mark + wordmark, and the canvas is a video-shotcraft promo card) — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The color flip must be truly on the same frame: if the frame, the in-window layout and the corner-badge text are offset even 2f, the "gear shift" scatters into three small animations
- The color coding must be kept across the whole film: green main UI elements must not appear in a blue-frame segment, and once the coding is diluted the color flip is just a color change
- The frame is a packaging layer and not the lead: ≤2 color flips in the whole film, and more reads as a neon sign (the P4 restraint principle)
- The two modes' brand colors need enough contrast (demo cobalt #2F55FF / vermilion #FF5B1F, hue opposition + a lightness difference); a flip between adjacent colors of the same lightness is as good as no flip
- Keep the in-window UI a neutral ink color, with the accent color following only the mode (the blue segment's selected state is blue, the orange segment's annotations are orange), otherwise the coding is diluted by the UI's own colors
- Sound: the color-flip frame is pinned with one crisp mechanical click / gear-shift sound, the white flash on the same frame as the sound; the frame-growth segment can be silent

## Reference implementation
demos/effects/brand-frame-snap/
(BrandFrameSnap.tsx)
Source in the original film: figma-devmode 0:28–0:32 + 0:43–0:47
