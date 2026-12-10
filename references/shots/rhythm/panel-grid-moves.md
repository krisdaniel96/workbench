---
name: panel-grid-moves
一句话: Panel rhythm — comic-panel-split: comic diagonal panels cut out three camera positions of the same subject, with three panels freezing in "clack-clack-clack" and the last panel's slanted edge swallowing the screen into a poster
适用: Treating the "panel" as a rhythm device: multiple camera positions of one subject freeze side by side and are cut out one by one on the beat; takes beat points
时长: 156f ≈5.2s (20f full-screen side shot + three-cut panel freeze + screen swallow + poster hold)
能量: Medium-high
标签: ui-entrance
---

## Intent
The difference from wall-reveal-moves is this card's positioning anchor: that one is "how the whole wall enters"
(a one-time reveal), while this one is "how panels act as a rhythm device" — the paneling happens on the beat, and a panel change is a drumbeat.
A is the combine: the picture is split open by three diagonal seams in "clack-clack-clack", the same product freezes in three camera positions simultaneously,
and after a beat the last panel's slanted edge sweeps across and swallows the full screen — the split-screen language of Scott Pilgrim.
It suits a single product from multiple angles (demo: a prime lens engraved with video-shotcraft, with the three panels' caption boxes numbered
"Shot 01 / 02 / 03", and after the screen swallow it lands as the "Craft the shot." poster).

## Style selection
| Style | Method | Use |
|----|------|------|
| A comic-panel-split | A full-screen 3/4 side shot for 20f → three 12° diagonal seams, one every 4f, cut out from top to bottom, and the matching panel hard-cut pops in (5f scale 1.07→1 + a white flash); the three panels = the same subject's full body / a detail close-up / a macro; the 29f freeze is kept alive by the subject's own motion; the last panel pulls back in reverse over 2f + a 14f sweep swallows the full screen into a poster | Several views of the same subject side by side; comic-feel segments |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A diagonal seam | SVG double line: ink edge + cream paper core (18px total width), 12° slant, each cut drawn from top to bottom in 3f | The diagonal seam's paper core is the comic-feel lifeline; a straight seam reads as a split-screen tool |
| A keep-alive | During the freeze the subject itself moves: the focus ring turns 26°, the aperture blades close, the full-body panel pushes very slowly | Three fully static panels read as a screenshot collage; "the lens is working" carries more content than a slow push |
| A caption box | Cream base + 4px ink outline + 7px hard drop shadow, stamped in at a −2° tilt with a pop, living inside the panel and being covered along with the panel | The comic language's second anchor; floating above the panel gives itself away |
| Close | After the last line of text finishes revealing, a ~50f poster hold (only a 1.5% very slow push left) | R1; the frame where the mask is removed aligns pixel for pixel with the swallow's final value to prevent a jump |

## Known pitfalls
- The demo was tuned on fictional content (a vector lens) — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The three panels must be **different camera positions of the same subject** — stuffing three panels with different content reads as a bento
  layout and not comic paneling, and the semantics fall apart
- Takes beat points, strongly sound-dependent: three "clacks", one per panel (sound-design §4.5); paneling that does not land on beats is just a layout animation
- Draw the subject as SVG vector (or use high-resolution material): the three panels' camera positions enlarge up to 2.45x,
  and a bitmap screenshot blurs when enlarged (Q2)
- Paneling segments in the same film ≤1 — the panel language is too recognizable, and two segments collide

## Reference implementation
demos/rhythm/panel-grid-moves/
(ComicPanelSplit.tsx)
