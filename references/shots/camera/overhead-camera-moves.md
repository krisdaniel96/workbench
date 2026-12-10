---
name: overhead-camera-moves
一句话: Two overhead-shot reveals — tilt-reveal (a tilt up that rights the page into a reveal) and overhead-tabletop-drop (a tabletop card array slides across, then plunges in)
适用: Openings / transitions that tell the story through the "pitch angle": use A for a single-page establishing shot, and B to pick one from a multi-page survey and plunge in
时长: A 120f (4s) / B 140f (4.7s)
能量: A medium / B medium-high
标签: opening、transition
---

## Intent
The library has had no overhead viewpoint — crane-rise is a "translate + scale" rise (the pitch angle
unchanged), and space-camera's style C drone-dive is a dive-and-landing in one take; these two styles let
**the pitch angle itself tell the story**: A is a reveal — the whole page lies flat with rotateX, and at the open only a glowing perspective sliver of the far upper edge
is visible (like the first light on a skyline), the camera "lifts its head" back to level, and the content
floods into view row by row, like lifting the cover off drawings on a table; B is a choice — three page cards lie flat as a tabletop card array, and the camera, shooting from overhead, slides across horizontally past each in turn
(Wes Anderson tabletop), then at the target page dives down and plunges in, righting itself into a full screen,
"survey the lot, and pick this one". Selection: use A for a single-page opening, and B for a multi-page transition / opening.

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A tilt-reveal | The whole page lies flat face-up on a hinge at its bottom edge with rotateX 86°, and rights itself over 40f (overshooting −2.2° and then softly returning), with angle / scale / hinge position / perspective / eye height sharing one progress | Opening establishing shot; a single subject |
| B overhead-tabletop-drop | The card array lies flat at rotateX 62°, the pan segment moves only translateX sliding past, and in the drop segment angle / scale / displacement run on three channels together to plunge in and land | Choosing one after a multi-page survey; usable for both transitions and openings |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A pitch angle | rotateX 86° (f0–20 a very slow creep to 83°) → −2.2° (f60, speed reaching zero) → 0° (f70), main segment EASE.swift asymmetric in-out, overshoot return smooth, transformOrigin 50% 100% (bottom-edge hinge) | The first version's −55° was too weak: f0 still showed half a page and had no "sliver" suspense (a render precedent); an eye point below the page plane shows the back (the text in the sliver upside down, a render precedent) — the eye point must be above the page; using out-cubic on each segment causes a speed jump at the seams |
| A linkage | perspective 700→1500, eye y from 300px above the hinge → the picture center; scale 2.5→0.84 (leaving margins at settling so the stage is visible), hinge y 600→935; the background light pool and floating dust parallax in reverse, shifting down 150px | If perspective is not linked the initial pitch angle cannot show "just a strip"; a background without parallax reads as the page rotating and not the camera lifting its head |
| A close | The camera settles at f70; at 38–82 the area-chart polyline is drawn, with the end-point light dot lighting at 80f; 70–120 a very slow push-in 1→1.018 | Overshoot amplitude ≤3°, and larger reads as a spring and not a camera; 69f of pure stillness is too long (a >1s dead frame), so the hold segment needs a very slow push-in |
| B pan segment | 0–50f changes only translateX +760→−360 (smooth), angle unchanged; 50–58 a pause of 8f to select (the target draft lifts 16px off the table, its overhead light turns on, and the other two lights dim to 35%) | Moving the angle in the pan segment = blurring the two segments' duties (precedent: pan surveys, drop commits); without the selecting beat the plunge reads as random |
| B drop segment | 58–86f three channels run together: rotateX 62→−1.6→0.5→0 (an asymmetric curve with a zero-speed start + a smooth return overshoot), scale 1→2.04→2.0 (with a ~5% preparatory recoil at the start), translateX −360→0 | The three channels must run together; sequencing them reads as two actions; jumping off with out-cubic straight after the pan stops is a speed jump |
| B card array | Cards 996×560 (exact 16:9), with the landing scale 2.0 exactly filling the screen head-on; transform order translateX→rotateX→scale | With the wrong order the pan brings out an arc trajectory |
| B floor | A deep graphite tabletop + hairline grid + one overhead-light pool / volumetric beam per draft + printed labels under the drafts (01 SHOTS…) | Without a floor reference the sliding segment cannot read "the camera is moving"; the contrast of white drafts on a dark table is the layering |
| B close | The camera lands at f94; at 98–118 a gold lens block inside the page slides into the storyboard's empty slot (one overshoot); 94–140 a very slow push-in 1→1.012 | Fully still for 47f after landing is a bit dead; give the page a small action to close |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- At large-angle perspective the cards must have backfaceVisibility hidden + a translateZ(4px)
  fallback, otherwise individual frames show the back / depth glitches
- A and crane-rise-reveal are alternatives in one film — both are opening reveals, and two "reveal openings"
  amount to no reveal
- B's pan-segment angle lock is the lifeline (the two-segment separation-of-duties precedent): surveying is surveying and plunging is
  plunging, and mixing the movements leaves the viewer not knowing what the camera wants
- Both styles are "big camera moves" and are mutually exclusive in one segment with space-camera/crane-rise;
  a segment can have only one camera operator

## Reference implementation
demos/camera/overhead-camera-moves/
(OverheadTabletopDrop.tsx / TiltReveal.tsx)
