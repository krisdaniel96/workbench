---
name: glass-pill-dictation-typing
一句话: A fixed-width glass capsule pops in about 1.25× slightly oversized and then eases into place, with a layer of accent-color warm light spread inside from faint on the left to dense on the right; the cursor leads, then a dictated sentence is typed at constant speed, and the light (along with the ambient light behind the capsule) gradually fades as the typing progresses, ending as a neutral frosted-glass strip
适用: The entrance of a voice / AI input box; an interaction-hint shot of "talk to it"; a quiet transition beat between high-energy segments
时长: About 3.3s (100f@30fps)
能量: Low (the quietest beat of the whole film, only the light is receding)
---

## Intent
Use "the light going out as input comes in" to tell a very small thing: on standby it glows (waiting for you to speak), and the moment you speak
it yields the light to the text. In 3.3s it does only three things — pop out, type, the light recedes. Any extra action
(bouncing, color change, icon animation) stops this beat from being a rest.

## Motion core
- The capsule 1240×132, corner radius 66, `padding: 0 20px 0 58px`, **fixed width** (not stretching with typing);
  dictation text 56px, with a 92px round sound-wave button at the right end
- Entrance `scale 1.25→1`, snappy (strong ease-out) 20f; opacity is full within the first 2f — "be there" first, then settle into place;
  the 14f before settling carries a 6px→0 depth-of-field blur (the enlarged segment reads as "closer to the lens")
- Material: `backdrop-filter: blur(26px) saturate(1.3)` a true frosted glass (the warm light spots behind it are diffused by it),
  a white volume gradient bright on top and dark at the bottom + a 1.5px white outline + fading highlight lines at both ends of the top edge + an inner dark edge at the bottom rim + two layers of warm landing shadow
- Inset accent-color light: `linear-gradient(90deg, α0 → α.18 @38% → α.62 @78% → apricot α.95 @100%)`, faint on the left and dense on the right,
  plus a screen-blended highlight at the lower right — the light is **inside** the capsule
- Typing: the cursor leads at f2, characters from f8 at a constant 2f per character, finishing 28 characters; the cursor is withdrawn at f66–74
- Light fading `g = 1 − smooth(f10→f72)`, in the same window as the typing; `g` drives four places at once: the capsule's inner gradient, the warm "sun" behind the capsule,
  the floor reflection under the capsule, and the sound-wave button (solid warm → outlined neutral), with an outer bloom `60g px`
- The sound wave's 5 vertical bars at baseline heights `[30,16,24,13,20]` (high on the left, low on the right), overlaid with a very light `±2.4·sin(f·0.5 + i·1.7)` breathing

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Capsule fixed width | 1240px (≈1.8× the width of the whole sentence) | **Fixed width is the key**: stretching with the text reads as a chip and not an input bar |
| Entrance scale | scale 1.25→1, snappy 20f | 1.25× is the amount of "settling back from in front of the viewer"; 1.5× becomes a pop popup |
| opacity timing | jumps to full within the first 2f (earlier than the scale settling) | A synchronized fade-in makes it look like "gradually appearing" and loses that slight tangibility |
| Inset light | 90deg, 0 → .18@38% → .62@78% → .95@100% | The light must be inside the capsule; changing it to an outer glow makes it "awaiting a notification" and not "awaiting input" |
| Typing | 28 characters, from f8 at a constant 2f per character | Adding an ease reads as "someone hesitating"; dictation is constant speed |
| Light fading | 1 → 0, f10→f72 smooth | Being in the same window as the typing is the film's only causality: the light yields to the text |
| Ambient light following | backdrop warm light 0.15+0.6g, floor reflection 0.22g | Dimming only the capsule with the environment unchanged leaves the "light receding" unreadable on a bright field |
| Sound-wave bars | 5 bars, ±2.4px | An amplitude of 6px becomes the active state of "recording", contradicting "on standby" |
| Cursor | leads at f2, withdrawn at f66–74 | The cursor appearing before the text is the signal that "the input box is ready" |

## Known pitfalls
- backdrop-filter blurs only the layers **behind** it: the warm light spots must sit under the capsule (drawn first in the same stacking context),
  and when the spots are too far from the capsule the frosting looks like a flat white board
- The light-dark contrast on a bright field is much smaller than on a dark field: the inset light must reach apricot .95 saturation and the backdrop ambient light must recede together,
  otherwise "the light receding" does not hold; for a dark-field version, switch the stage back to near-black and desaturate the light color, leaving the curves untouched
- The sound-wave bars breathe continuously (not controlled by g), so the first and last frames differ in height — when used as loop material set the frequency to an integer multiple of 2π/duration
- Typing progress `floor(p·len + 1e-6)`: that epsilon prevents the last character from not appearing at an integer point due to floating-point error, so do not delete it
- The WARM / APRICOT variables are the brand colors shared by the inset light, outer bloom, ambient light and button; change only these two when switching projects
- When the sentence length changes, adjust the capsule's fixed width (keep ≈ 1.8–2× the sentence width) and the typing window in sync

## Reference implementation
demos/interaction/glass-pill-dictation-typing/
(GlassPillDictationTyping.tsx)
