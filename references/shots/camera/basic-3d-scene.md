---
name: basic-3d-scene
一句话: An impress.js-style spatial presentation: cards are scattered through 3D space at different positions / rotations / scales, the camera takes the inverse of each step's pose and flies to align with them in turn, and the last step pulls out to an OVERVIEW
适用: Spatial storytelling for concepts / roadmaps / three-step methods; replaces flat slides with "a new spatial viewpoint at every step"
时长: About 7.5s (225f@30fps; four stops, three flights of 28/32/32f, each stop holding ≥30f)
能量: Medium (every transition has a spatial surprise, and the hold segments are quiet card reading)
---

## Intent
Turn "turning a page" into "traveling through a space of ideas": every card has not just a position but an attitude (at the second stop the world turns left 38°, at the third the whole frame lies on its side 90°), and when the camera aligns with it the viewer's world turns too — the spatial change itself becomes the ritual of "entering a new chapter".

## Motion core
- The core recipe in one line: **camera = stepTransform.inverse()**. Each stop writes only the card's own pose (x/y/z/rx/ry/rz/s), and the camera transform takes the inverse as `scale(1/s) rotateZ(-rz) rotateY(-ry) rotateX(-rx) translate3d(-x,-y,-z)`, in strictly reversed order
- The demo uses a graphite dark field (near-monochrome + champagne-gold accents) with video-shotcraft's three chapter cards Frame / Craft / Ship (the brand short phrase split into three chapters, with the mark + wordmark hung at the right of each card header): the cards are laid out at **native 1:1** 1240×700 (on alignment they are screen pixels, with no design-coordinate upscaling, so text is not blurred), with a 156px title + 44px description + a 560px light-weight chapter numeral cropped by the card edge
- The four stops' attitudes each have a dramatic point: STEP01 origin facing front → STEP02 (1690,−260,−650) + ry−38° → STEP03 (2590,830,−850) + rz90° (the frame lies on its side and the camera turns it upright) → OVERVIEW s=2.7 (the camera pulls out by 1/2.7), with the overview stop's position back-solved so that "the three cards land at upper right and the lower left is left for the end card"
- Chained flight interpolation: three flights at 36–64 / 96–128 / 158–190 (frames), an asymmetric in-out bezier(0.62,0,0.16,1); mid-flight between stops the camera additionally pulls out 30% (hop, sin envelope) so the viewer sees the other cards in the space; the flight segments use temporal-sampling motion blur (shutter 0.5f, sub-frames 1–8 adapting to the camera displacement)
- The hold segments are not dead: after landing the camera pushes in very slowly 1.5% (restored on the same curve at the next takeoff), the gold progress line at the card bottom fills the current segment; the title rises letter by letter from under a line 8f before landing, and each card is revealed only once
- Spatial references: 70 truly 3D floating dust motes hung in world coordinates (each with its own z), with all parallax coming from the camera; enter/exit focus gives `opacity 0.22–1 + blur 0–7px` by "stop distance" `d = |af − i|`, and in the overview segment everyone returns to 0.85
- The OVERVIEW end card hangs on the overview stop's pose (laid out enlarged 2.7×, and the camera looking back at 1/2.7 = screen 1:1): the eyebrow is the video-shotcraft mark + wordmark, "Craft the shot." rises word by word in 150px serif, and the tail holds with a 1.5% push

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Stop attitude | each stop has at least one new transform dimension | Only shifting x/y is a panning slideshow; an rz stop (frame rotation) is the memory point, used once per film |
| Flight duration | 28–32f | Segments with rotation should not be shorter than 28f; the viewer needs time to understand "the world is turning" |
| Hold duration | ≥30f | The card-reading slot; when a card has a lot of text prefer adding hold over shortening the flight |
| hop pull-out | 30% | 0 = sliding along the card face, no space visible; >50% and every segment looks like an overview |
| OVERVIEW scale | s=2.7 | The larger the value, the more "high-altitude" the overview; fix the overview poster composition first, then back-solve each stop's world coordinates |
| Focus falloff | opacity 0.22 floor + blur 7px peak | Do not let the floor go below 0.2 — defocused cards must stay "present", and pure black loses the sense of space |
| perspective | 2600px | About 3:1 against the max |z| (850); a deeper z requires increasing persp in sync to prevent distortion |

## Known pitfalls
- The rotation order of the inverse transform (Z→Y→X, reversing the forward X→Y→Z) must not be shuffled — a shuffle is invisible with a single-axis rotation, but multi-axis compound stops come out crooked
- The card pose is consumed in two places, the card's own transform and the camera formula; when adding a stop change only the POSES table and leave the two transform strings alone
- Text in the card at the rz90° stop lies down with it and becomes readable only after the camera turns it upright — this is by design (the "ah, I get it" moment of turning upright), but that stop's copy should be short
- When the end card hangs in the world, it is skewed during the last flight: fade it in late (after the flight is half done), and start the letter-by-letter reveal 6f before landing
- There is no return trip after the OVERVIEW, so use it as a segment close; to loop back to STEP01 add a fly-back segment at the end (the camera lerps back to POSES[0])

## Reference implementation
demos/camera/basic-3d-scene/
(Basic3DScene.tsx)
