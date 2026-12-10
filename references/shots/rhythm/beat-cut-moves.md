---
name: beat-cut-moves
一句话: Hard cuts as a beat instrument — flash-freeze burst: three white flashes each hard-cut to a different crop of the same picture (wide → card → close-up); the shutter afterglow settles and it lands on the close-up
适用: Highlight segments where the "cut" itself is played as a drumbeat; the ritual feel of an awards-style burst, a crowning for key information
时长: 140f in total ≈4.7s (30f live material + three flashes + 70f hold)
能量: High
标签: transition
---

## Intent
The library's rhythm vocabulary has so far only covered the speed "within a single move" (speed-ramp-freeze freezes and unfreezes within one take) and
"how long to stay after settling" (the R-series breathing precedents); no card covers **how to lay out the cut points between shots**. This card fills that gap: hard cuts use no transition at all, and the intervals between cut points are themselves the score —
three white flashes with intervals tightening (22f→18f), reading as a camera burst (A). It does not conflict with the R series: R governs the stay after settling, this card governs cut-point layout, and the end of a cut chain must be followed by a sufficient hold to give the breathing back. Note this is a deliberate exception: the rhythm-preference precedent is one-directional "slow down", and the harder a hard-cut chain cuts, the longer the hold after it must be than usual.

## Style selection
| Style | Method | Use |
|----|------|------|
| A paparazzi-flash burst freeze | Three white flashes each hard-cut to a different crop of the same material (wide → card close-up → "Take 1" close-up); before each flash a focus frame locks onto the next crop, the shutter afterglow settles, and the third flash lands on the close-up (demo: the "Shot of the Year" medal card of video-shotcraft, with the video-shotcraft logo / wordmark tiled as the backdrop) | Ritual feel for highlight moments: an awards burst, the crowning of a key number / key sentence |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Three flash cut points | 30/52/70 (intervals tightening 22f→18f); the 30f before the first flash is a slow push on "live material" (small flashes from other cameras on the backdrop) to set off the freeze after the flash | Before the flash it must be alive; three flashes over entirely dead material do not read as a "freeze" |
| White flash layer | each flash opacity 0.95→0 with a 4f ease-out decay; on the flash frame a ±2px seed-hashed full-screen jitter | Starting at 0.95 gives the flashbulb its pop; a decay >6f becomes a soft-light transition and loses the shutter feel |
| Shutter afterglow | the cut-in view settles with scale 1.03→1 over 6f ease-out + a −16px sink back to zero | The afterglow is "the shot wobbled when it was taken"; without it the three flashes read as slideshow page turns |
| Three crops | the same picture with a changing CSS zoom focus: 1.0 wide / 1.6 card / 2.8 close-up ("Take 1") | Closing in layer by layer has a narrative direction; an out-of-order sequence (close-up → wide → close-up) reads as a cutting mistake; do not cut a crop edge through half a line of text |
| Focus prep | 8f before the next flash the focus frame contracts from 1.3× to the next crop's range (screen-coordinate projection), and 3f before the flash it turns champagne and locks | This is the "ready to shoot" beat: the viewer knows ahead where the next shot lands, so the flash feels like a pressed shutter |
| Final-segment close | after the third flash the close-up holds 70f, with only a very slow 1→1.015 push + the HUD "SAVED" fading in | The three flashes are heavy hits, so the hold must be given at least twice the usual; a freeze is a photograph, so add no in-picture motion |

## Known pitfalls
- **The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material**
- **Strongly sound-dependent** technique: the cut points must be pinned to beats on the audio track, with a shutter click on each flash;
  the silent version is just the picture jumping around; pin frames relative to the shot start per sound-design.md §4.5, not to absolute frames
- The three crops must be "layer-by-layer closing in on the same picture" and not three unrelated pictures — the viewer must always recognize
  who this is throughout the burst; do not use material across products / across scenes with this style
- A cut chain ≤1 time per film (the P4 restraint principle): this is the loudest hit of the whole film, and a second appearance
  wastes the first
- The rhythm-preference precedent is one-directional "slow down" and this card is a deliberate exception — the hold after the cuts (70f)
  is a floor and not a suggestion; better more than less
- A true hard cut = the frame falls in an interval that renders the corresponding view, with no transition frames at all; if you slip in a 2f cross-fade
  it is no longer a hard cut and the beat feel blurs at once

## Reference implementation
demos/rhythm/beat-cut-moves/
(PaparazziFlash.tsx)
