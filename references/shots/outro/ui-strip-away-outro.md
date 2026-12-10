---
name: ui-strip-away-outro
一句话: A subtractive ending — after clicking Publish the whole editor UI evaporates in staggered layers from the periphery to the center, leaving only that button on a black screen, sliding to the screen center and enlarging; the button then fades out and hands off to the wordmark, which finalizes
适用: An outro with "publish / done" semantics; a product ending that wants to say "after one click all the complexity disappears"
时长: ~4.8s (144f: cursor settles 34f → evaporation ~40f → button alone → wordmark takes over → wordmark hold ≥1s)
能量: Medium (quiet operation in the first part, continuous exit in the middle, no instantaneous impact)
---

## Intent
All endings in the library are "additive": outro-group-photo-launch has elements flying in for a group photo, and the logo
sting holds still and then adds an easter egg. This card is the only "subtractive" route — a click detonates the exit of the whole UI,
and the black screen keeps only the semantic focus (the button that was clicked), translating "publish = complexity reset to zero" into
a motion narrative. There are two lifelines: **the evaporation must have order** — one layer every 4f from the periphery to the center,
each layer carrying a directional displacement (each drifting out of frame its own way); out of order or all vanishing on the same frame reads as a power-cut glitch;
**the button is the sole survivor and must migrate** — during the evaporation it slides from the toolbar corner to the screen center and
enlarges 1.5×, with a white halo growing as the black screen deepens, completing the promotion from "UI control" to "ritual lead",
and finally fades out to hand the black screen over to the wordmark.

## Motion core
- 6 evaporating layers: sidebar → properties panel → canvas cards → toolbar ends → canvas base → toolbar middle,
  starting at +4f after the click, one layer every 4f; each layer STRIP_DUR 14f, Easing.in(quad)
  accelerating off, fade + directional displacement + a 0→7px evaporation blur (sidebar −140,0 / panel −90,20 /
  toolbar ends ∓80,−60 / canvas base 0,40 / toolbar middle 0,−50)
- The 4 cards inside the canvas are each staggered a further 3f, with displacement alternating left and right (±70px) — a large block
  vanishing as a whole reads as a layer being deleted, and only breaking apart and moving off is "evaporation"
- Background darkening: along with the canvas base layer's evaporation (from +20f over 20f) the gray ground → #111110
- Button: the click gives a spring(damping 12, stiffness 220) compression pulse; during the evaporation
  position / size interpolates sliding to the screen center (18f, inOut cubic), scale ×1.5, and the white halo
  30→70px grows as the black screen deepens; from +52f a 12f fade-out
- Wordmark takes over: at +62f spring(damping 14, stiffness 90) fade-in +
  86%→100% scaling, finalizing on the black screen
- The cursor fades out within 10f after the click — the lead has changed, and the cursor must exit

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Stagger between layers | 4f × 6 layers | All vanishing on the same frame reads as a power cut; >8f drags into a slow demolition and the ritual feel scatters |
| Single-layer duration | 14f, ease-in accelerating | An ease-out exit reads as "floating away" and not "evaporating"; >20f is sticky |
| Evaporation order | periphery → center, the layer holding the button last | Emptying the center first reads as a glitch; the button's layer leaving first collapses the whole card |
| Displacement amplitude | 50–140px, each direction toward off-screen | Pure fade without displacement reads as adjusting opacity; the same direction reads as a whole-screen pan |
| Button migration | 18f slide to screen center + scale ×1.5 + halo growth | Without migration it is a small corner button on a black screen, reading as an omission; the order of migrate-then-vanish must not be reversed |
| Wordmark takes over | enters ~10f after the button fades out, spring finalizes | Sharing the screen with the button steals the scene; a black empty window >20f feels like the film is over |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with outro-group-photo-launch: the family portrait is an "additive" peak final shot (a multi-feature
  product's full-cast curtain call), while this card is a "subtractive" ending (a single action's semantics, getting quieter as it goes) — choose one by
  product temperament, and do not use both endings in one film
- Every evaporating layer must be a **semantically complete UI block** (sidebar / panel / toolbar); cutting layers
  by pixel region reveals structurally unreasonable broken states when staggered
- The button's zIndex stays on top throughout its migration — any evaporating layer floating in front of the button gives itself away
- The trigger action must have "terminal" semantics (Publish / Ship / Done); triggering the whole-UI evaporation with Save or an ordinary
  confirm makes the semantics unequal to the spectacle
- In real use the button uses the brand highlight color (the original film is Framer blue), and the demo uses an accent indigo as a placeholder
  — the contrast of the button and halo on the black screen is the lead's halo, and a weak color fails the promotion

## Reference implementation
demos/outro/ui-strip-away-outro/
(UiStripAwayOutro.tsx)
Source in the original film: framer-ai 33–36.5s
