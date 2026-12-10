---
name: depth-layer-moves
一句话: Layered depth camera moves — a multi-layer parallax slider: a 3-layer speed gradient pans to create depth, and the lead floats up when the slider settles
适用: Segments where a flat screenshot needs "thickness": a horizontal tour of a card deck / list / whole page
时长: 4–5.5s sustained (demo 165f)
能量: Medium (a texture type)
---

## Intent
A whole-page pan is "looking at a page", while layered depth is "being inside the page's space". The parallax slider adds depth
to a pan (the Disney multiplane camera principle, the same texture as the Linear films).

## Motion core
- **Parallax slider (3 layers + a 0x text layer)**: the same drive displacement multiplied by per-layer coefficients — the far layer is the whole page (0.35x + enlarged a notch + blur 5px +
  desaturated 0.7 + a same-color atmospheric haze thick at the top and light at the bottom, receding into the environment), the middle layer is the real card deck (0.7x, the main reading layer, no blur, two layers of soft shadow falling on
  the "tabletop"), and the near layer is floating blocks (1.4x + blur 7px + a deep, distant drop shadow + a horizontal drag trail by speed, grazing past the lens). The demo (MultiplaneReal) uses
  sand warm beige: the near layer is 5 enlarged terracotta / ink label capsules (taken from the real labels on the cards), and a motionless title is pinned over the frame
  (0x: the video-shotcraft mark + wordmark eyebrow, "Your page, in depth." at 120px) — the text stays still and the world moves, so the parallax reads even better
- The slider has an end point: the total drive is back-computed from "card4 is exactly at screen center when the middle layer settles", with an asymmetric in-out (bezier 0.45,0,0.18,1) over 130f;
  after settling the lead floats up (elevation 6→26, 1.035x, ~8f later than the position converging) + a terracotta outline + an "In focus" corner badge, and the last frame is a poster;
  the near-layer capsules' world coordinates are laid out so that "only two are left pressed against the frame's lower edge at settling"
- Do not break up the real page layout: the whole page forms one layer as a unit, and independent elements are sliced into layers of their own — the relationship between layers is "depth of field" and not "the page torn apart"

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Parallax layer coefficients | 0.35 / 0.7 / 1.4 (+ a 0x text layer) | A gradient ≥2× between layers is needed to be discernible; layers ≤4 to avoid overload |
| Depth anchors | foreground / background blur + background desaturation + atmospheric haze | Without blur / saturation anchors it reads as "stickers flying around" |
| Slider end point | drive back-computed to center the lead | A constant-speed pan with no end point reads as a screensaver; after settling give the lead a floating-up beat |

## Known pitfalls
- The main reading layer must have a high-definition texture and no blur — the viewer is reading it
- A full-screen real-time `filter: blur()` changing every frame on a whole layer is expensive (measured at 3× or more difference in render time): hang the blur on small elements inside the layer, not on a layer container that fills the frame
- The combination of parallax with PageCam rot 3D (angled-shot parallax) is unverified; in real use render a still first to confirm
- The parameters were promoted after tuning on placeholder material and are not final for real use; re-verify after the first real use

## Reference implementation
demos/camera/depth-layer-moves/
(MultiplaneReal.tsx)
