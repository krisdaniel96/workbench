---
name: radial-ripple-phone-chips
一句话: On a warm sand ground four concentric circles breathe out of phase like water ripples, the feed on the central phone mockup's screen auto-scrolls slowly, and white chips on both sides pop in with springs one after the other and then float
适用: A mobile product's "this is it" freeze-frame shot; an intro segment with feature points listed on both sides; a product panorama for the film's opening / ending
时长: About 5.6s (168f@30fps)
能量: Low (quiet and breathing, held up by the concentric circles' continuous rise and fall so it never goes cold)
---

## Intent
Place the phone at the dead center of the picture with the fewest moves and make it "alive": the concentric circles handle the atmosphere's breathing,
the auto-scrolling on the screen proves "content is running inside", and the chips on both sides call out the feature names.
Each of the three layers of motion is extremely slow, and only stacked together do they avoid looking still — the standard recipe for a product freeze-frame shot.

## Motion core
- The demo picture (look = sand, the phone showing a video-shotcraft shot-library feed): 1080p native-size layout (not scaled up via DesignStage),
  the phone 430×900 taking 83% of the frame height, the lower-left Jingke mark + video-shotcraft wordmark rising after the two chips settle, and the close a product poster
- 4 concentric circle layers (2240/1760/1280/840px, #dccbb4→#f2eadf from dark to light, the outer two going out of frame to fill it) each
  `scale 1 ± 0.06`, running 1.5 sine cycles over the whole film, with a 1.7 rad phase difference between adjacent layers
  — the phase offset is the key to "water ripples" and not "whole-thing scaling"; each layer carries a lit top edge + a white hairline outer rim, and a warm-white soft light at the center holds up the phone
- The phone: a warm titanium metal bezel 12px + a black edge 9px, 70px corner radius, a Dynamic Island / side keys / a slanted glass reflection, and two layers of landing shadow;
  0–26f rising snappily from 90px below, with the shadow tightening as it settles
- The on-screen feed is designed for the shot: a big title + a featured large card + 8 episode cards (geometric illustration cover / title / duration · show / listening progress),
  with a mini player bar resident at the bottom (progress advancing at constant speed, the waveform jumping lightly and deterministically), and a screen-background-color fade under each of the status bar and the player bar
- Feed `translateY 0→−560px`, window `t 0.08→0.98`, **constant speed with no easing**
- Chip pop: `springAt(t0, damping 13, stiffness 190)` drives scale 0.8→1 (one visible overshoot),
  while moving out 28px snappily from the phone's side, with opacity jumping to full in 5f; the left chip starts at 37f and the right chip at 67f
- After the pop comes a `sin` float of ±8px (2 cycles over the whole film), phased in by a smooth 24f starting 18f after the pop
  — it does not start drifting the moment it lands

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Concentric layer count / size | 4 layers 2240/1760/1280/840px (1080p) | 3 layers cannot fill the picture; the outermost must go out of frame, otherwise it reads as a circular color swatch |
| Breathing amplitude | scale 1±0.06, 1.5 cycles over the whole film | 0.06 is already the ceiling; at 0.1 it reads as a "pulse animation" and not water ripples |
| Phase difference | 1.7 rad between adjacent layers | All in phase = the whole thing zooming in and out; a 1.7 difference gives the illusion of a wave spreading from the center |
| Phone shadow | a close real shadow 0 4px 10px + a far shadow 0 40px 80px -20px + an ambient shadow 0 90px 140px -40px (sand.shadow carries a hue) | The shadow is the only basis for the phone "floating on the waves", and without it it flattens out |
| Auto-scroll | translateY 0→−560px, t 0.08→0.98 constant speed | Adding an ease immediately reads as "someone swiping"; constant speed is what reads as autoplay |
| chip pop | spring damping 13 / stiffness 190, scale 0.8→1, moving out 28px | The overshoot amount is the whole texture of "popping out", and damping >20 flattens it |
| chip timing | left 37f / right 67f (a 1s difference) | Appearing together reads as two labels; staggering gives the rhythm of "saying them one by one" |
| chip float | ±8px, 2 cycles, phased in over 24f from 18f after the pop | An amplitude over ~12px competes with the concentric circles' breathing |
| chip font size | 36px / weight 600 + a 60px accent-color icon circle | At 1080p the chip is text to be read, so do not return to a 12–20px sticker size |

## Known pitfalls
- The chips are positioned against the phone's outer edge with `right: 1920 − PX + CHIP_GAP` / `left: PX + PW + CHIP_GAP`;
  after changing the phone width PW the chips on both sides follow automatically, but confirm that the outer edge of a long-copy chip is still within the 96px safe margin
- The on-screen feed is placeholder content of fake entries; when swapping in real screenshots on landing the total height must
  exceed "560px + screen height", otherwise scrolling to the bottom shows white
- The phone screen is only ~390px wide: keep episode-card titles to ~18 characters and the meta info `nowrap + ellipsis`, otherwise wrapping makes the card taller
- The concentric circles are solid colors stacked (not outlined rings), and the layer order must be appended from large to small,
  since reversing it leaves only the largest layer visible
- ACCENT (the default sand's terracotta #c4552d) acts on the on-screen covers / progress bar / play key and the chip icons,
  and changing the project brand color needs only this one variable to reskin

## Reference implementation
demos/effects/radial-ripple-phone-chips/
(RadialRipplePhoneChips.tsx)
