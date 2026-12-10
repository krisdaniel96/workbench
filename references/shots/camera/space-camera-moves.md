---
name: space-camera-moves
一句话: Two styles of 3D-spatialized camera moves — exploded-view (components blast apart along Z and then reassemble) and drone-dive-landing (a drone dive and landing)
适用: Highlight segments that shoot a flat page as a 3D solid; both styles are "big moves", so ≤2 in total per film
时长: A 170f (5.7s, the whole blast – hover – reassemble – closing title run); C 105f (3.5s, dive 69f + settle hold 36f) a one-way dive
能量: High
---

## Intent
The depth-layer card adds depth to a pan — the layers move but the page is still a page. These two styles go a step further:
the whole page is treated as a 3D solid, and the camera (or the world) performs live-action-grade maneuvers around it. The two styles' narrative
semantics each take one slot: A says "look at what it's made of" (a teardown display, the language of Apple launch films);
C says "from the global overview, slam into the lead" (a god's-eye view diving straight into the hero close-up, wide → focus).

## Two-style selection

| Style | Method | Use segment |
|----|------|----------|
| A exploded-view | The whole page lies flat in a 3/4 isometric view, components blast apart in a stagger along the page normal and hover (with numbered callouts), and after a beat they reassemble in reverse order and close with a hammer-drop | Architecture / composition display: "what's in this product"; module overview segments |
| C drone-dive-landing | Hovering at a near-vertical top-down angle → a hard plunge dive → air-cushion deceleration stopping on a hero-card close-up | Opening establishing → the topic; a chapter start slamming a global map into a single point |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A spatial base | perspective 2400 + `translate·scale·rotateX(54°)·rotateZ(−34°)` isometric + preserve-3d; on the blast the camera pulls out 0.56→0.47 and shifts down to leave room for the layer stack; during the hover an orbiting rotateZ +10° and the pitch closing 4° | A slight frontal tilt (18°/−12°) reads only as "floating up", and only a flat-lying isometric looks like an exploded view; the hover orbit lets the parallax between layers read the depth |
| A blast | 5 layers translateZ 150/270/400/520/640, spring (damping 15, stiffness 120) staggered 5f | Layers farther up the page (the top) must be higher, otherwise lower layers rise and block the upper ones; identical depths read as the whole page floating up |
| A reassembly | Callouts withdraw first (ease-in 8f), layers ease-in in reverse order over 14f, staggered 3f; on the seating frame the whole group sinks 8px with a damped rebound + the tabletop contact shadow tightens, followed by a sweep of light across the whole page | The hammer-drop must be there — without it the reassembly reads as a limp fade-in; but don't use screen shake (Q3), as a sink-rebound + a tightening shadow have the same "click" |
| A depth anchors | Each layer's shadow cast onto the base plate shifts down, blurs and fades with height + a thickness edge behind each layer + the base plate showing dashed slots for the components | Missing any of the three cues blurs the relationships between layers |
| A callouts | The anchor = the 3D projection of the midpoint of the layer's outer edge (hand-computed with the same matrix as the CSS), two columns left and right, with horizontal leader lines bending once before the column; title 44px + description 30px, line draw 8f + rise 12f, staggered 6f | A leader pulled from the middle of a layer passes through other layers; callout text <32px cannot be read clearly |
| C travel | One p drives rotateX 72°→0 + scale 0.42→1.35 + the translate closing in; origin pinned to the hero card center (e.g. 518,335); the page is laid out at the end-point magnification 1.35 + rasterized with CSS zoom and scaled back, so the close-up text is not blurred | One p = one camera, one maneuver; driving them separately reads as three animations fighting |
| C speed curve | 0–24f god's-eye establishing + a lift-up preparation (travel backing off 2.5%) → main dive 25f Easing.in(cubic) eating 82% of the travel → air cushion 20f Easing.out(poly(5)) covering 18% → settle hold 36f | The sudden speed drop at the switch frame = the feel of the air cushion holding it; the 82/18 ratio matters more than the frame counts |
| C atmosphere | The scene wrapped in CameraMotionBlur (shutterAngle 220, samples 12), with background and particles outside the blur; the page hovers above a dot-matrix ground in the same 3D world (start lift 150), and the dot matrix rushes toward the lens during the dive; a same-shape ground contact shadow tightens and solidifies as it descends and fades to 0 before touchdown; after settling a ring around the hero is lightly darkened to focus | The soft shadow sells the "hover height"; blur sells the speed, and missing either dimension makes it fake; large gradients put into multi-sampling quantize into color rings, so keep the background outside the blur |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Both styles need real layered screenshots / high-definition textures: A needs the page screenshotted in component blocks (header / sidebar /
  cards each as a separate image — a single whole-page image cannot be blasted apart); C's end point is a close-up, so first process the material with
  the high-resolution rasterization technique of aesthetic rule Q2
- C is error-prone: Remotion has no Easing.quint, so write Easing.poly(5) (a pitfall hit in this batch's real render)
- A's component layout must replicate the original page grid with absolute positioning (in the demo 5 layers: sidebar / chart / assistant / metrics / command bar),
  and a flow layout cannot do per-component translateZ

## Reference implementation
demos/camera/space-camera-moves/
(DroneDiveLanding.tsx / ExplodedView.tsx)
