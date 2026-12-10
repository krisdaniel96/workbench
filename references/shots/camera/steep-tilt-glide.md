---
name: steep-tilt-glide
一句话: With a fixed camera, an upright page stands sideways in 60° strong perspective (near on the right, far on the left), and the page itself glides along its own 3D transverse direction past the lens (the object moves, the camera does not); the glide carries speed ghosting, text components hover and land, revealed from dark to bright
适用: A showy tour of a long page / multi-block UI (the content slides past a fixed camera position); a dark-field neon tone; a "side-sweep" camera position complementary to the surface-hugging camera card
时长: 4s (120f) single shot; the wider the page the longer it can be stretched
能量: Medium-high (perspective showmanship + continuous motion, but the rhythm is even)
标签: ui-entrance
---

## Intent
Stand the page up as a slanted wall: the camera is nailed in place, 60° strong perspective puts the right edge in your face and the left edge
vanishing at the vanishing point, and the page itself slides laterally along its own plane — the content passes by
like the cars of a train. The lifeline is **the object moves, the camera does not**: perspective / origin / rotY are constant throughout,
and the only quantity that moves is the page's local translateX — once the camera moves the semantics become camera showmanship,
while the scene here is "the page showing itself off". The angle converged over three rounds to exactly 60°
(-45° "not right" → -53° "a bit bigger" → -60° chosen).

## Motion core
- Camera constants: perspective 1100, origin 30% 58%, rotateY(-60°)+
  rotateZ(-2°), transformOrigin left top, with not one number changing throughout
- Page: an ultra-wide panel (6200×2400 @ content coordinates), sliding along the local X axis +60→-4100,
  bezier(0.3,0.12,0.72,0.9) — a soft start then near-constant speed, with the tail slope
  not going to zero (no settling to a dead stop)
- Speed ghosting: trailing layers = the local positions at past moments (three layers at f-1.6/-3.2/-4.8, weights decreasing) reprojected,
  with opacity ∝ glide speed (denser ghosts when fast)
- Hover and land: page elements FloatWrap hover 230–280px with a same-shape soft shadow, landing in a stagger as the
  glide progresses (the tour grammar)
- Brightening reveal: the starting panel is darkened to 0.7 and revealed to full brightness over ~1.4s; the left-edge extra gradient shadow withdraws with it

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Tilt angle | rotateY **-60°** (a value set precisely by the user) | -45° was rejected as "the angle is wrong", -53° as "a bit bigger"; beyond -70° the content cannot be read |
| Motion model | camera fully constant, the page moves itself | **The lifeline** — the camera-pan version was rejected: "the camera is fixed, the page itself moves toward the transverse direction of its 3D space" |
| Glide curve | a bezier whose tail slope does not go to zero | Stopping dead midway got caught (the v4 rework); fully linear lacks the breath at the start |
| Ghosting | opacity ∝ speed, three layers at f-1.6/-3.2/-4.8 | Constant ghosting reads as a double-image glitch |
| Page width | ≥3 screens of content | Too narrow and the glide is over in two seconds, unable to carry a shot |
| Hover and land | stagger (tour grammar) + shadow following height | See the three-card family graze-face-tour / orbit-drop for the semantic precedent |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Angle precedent: the perspective angle is this card's identity, and the suggested fine-tuning range in real use is 55–65°; going outside this
  range amounts to changing the technique
- Division of labor with graze-face-tour: that card has a moving camera (surface-hugging roaming) and a still page; this card
  has a still camera and a moving page. Choose one for the same segment
- An ultra-wide page is costly to hand-draw; in real use a real long screenshot can substitute (the glide logic is unchanged)

## Reference implementation
demos/camera/steep-tilt-glide/
(SteepTiltGlide.tsx)
Source in the original film: clickup-30.mp4
