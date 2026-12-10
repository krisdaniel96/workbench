---
name: beat-step-list-theme-cycle
一句话: A three-channel metronome — on a dark field an adjective list steps up one row per beat, a fixed capsule at the viewport center "catches" the next word and changes color, and the whole field's background changes on the same beat; the row, color and field channels are locked to the same beat
适用: "One product, many moods / themes" segments (a rapid-fire run of adjectives like modern/playful/expressive); the densest-rhythm segment of the whole film; music segments synced to the beat
时长: 30f lead-in + 18f per beat × number of beats + closing hold; 4 beats ≈4.7s (demo 140f)
能量: High (every 0.6s one beat with three channels jumping together — a density-type high energy)
标签: typography
---

## Intent
Changing a theme color once is a feature demo; changing it every 0.6 seconds, three times in a row, with "the selected row + capsule color
+ the whole field's background" all jumping on the same frame — that becomes a metronome. It uses the cheapest variable switch to make
the highest rhythm density of the whole film. There are two lifelines: first, **the three channels must be locked to the same beat**: if any
channel is half a beat slow, the "jump together" degrades into three animations each doing their own thing; second, **the line between jump and slide**
— the jump takes only the first 6f of the beat and the remaining 12f are fully still: the beat wants "jump" and not "slide", and
a list scrolling at constant speed is just a list.

## Motion core
- The capsule stays **fixed** on the viewport's center row and the list translateY steps once per beat — visually this
  reads as "the capsule jumps to the next row to catch the new word", while what actually moves is the world and not the capsule
- Beat length 18f (0.6s @30fps ≈ 100BPM), and the jump window is only the first 6f of the beat:
  `snap(t) = 1-(1-x)^3.2` (a steep ease-out), and the remaining frames are still
- The three channels are driven from one source: the same tInBeat feeds the list displacement, the capsule / background
  rgb per-channel cross-mix and the capsule squash — one clock, and no hanging separate curves
- The theme table swaps pairs beat by beat (demo "Make it modern → playful → expressive → BOLD → yours.":
  bone white / dark espresso → orange / dark plum → iris purple / dark indigo → mint / dark teal → sunflower yellow / dark navy), and the capsule color and
  background are a matched light-dark pair, not independent random colors; each theme also brings a font for the selected word (sans-serif / rounded /
  serif italic / all-caps Futura), changing on the same beat — the reskin reads as "many moods" and not just a color change
- Capsule = lens: outside the capsule is the uniform dim-white list, and inside the capsule is a cropped copy of the same list (dark text + theme font),
  and a word changes color and typeface only the moment it crosses the capsule edge; the capsule width = the measured text width of the selected word + padding, interpolated by the same tInBeat
- Capsule landing squash: vertical 1.14→0.96→1, horizontal inverse 0.97→1.01→1, completed over the first 6f of the beat; at the instant of catching,
  the capsule brightens + a same-color glow swells (an exponential ~3f recovery)
- Unselected words attenuate by row distance from the viewport center (adjacent rows 42% white, each farther row −15%, the font size shrinking slightly and the far rows blurred);
  the top and bottom background gradient feathers close the viewport — the feather color must stay synced with bgColor in real time, and a hard-coded color gives itself away at a field change
- Element-layer echo (optional): the corner theme counter 03/05 and the swatch row switch state on the same integer beat, with no whole-picture shock added
- A 30f still lead-in before the first beat — first let the viewer see "this is a list", then start hitting beats

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Beat length | 18f (BEAT_LEN; changing it changes the BPM to match the audio track) | <12f and the viewer has no time to read the word and only sees color flashes; >26f and the beat feel scatters into showing items one by one |
| Jump window | first 6f of the beat, ease-out exponent 3.2 | A window >10f or a gentle curve turns "jump" into "slide" and the metronome collapses into a scrolling list |
| Number of beats | 3–4 beats | At 5+ beats the viewer adapts to the rhythm and starts to drift; at 1–2 beats the "metronome" persona does not stand up |
| squash | vertical 1.14→0.96→1 / horizontal inverse 0.97→1.01→1 | Without it the capsule looks like a decal changing color; >1.2 and the bounce steals the color change's scene |
| Background span | adjacent theme backgrounds must have the same lightness and different hue (all dark) | A lightness jump (dark → light) reads as a screen flash and not a reskin |
| Lead-in / close | first 30f still; hold ≥30f after the last beat | Without the lead-in the first beat reads as a bug; cutting right at the last beat gives no confirmation of "stopping on the final color" |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- Division of labor with theme-switch-moves: that card is the ritual of a single reskin (a sweep / ripple, one change telling one story),
  while this card uses several consecutive reskins as a beat — use that card to tell the "dark-mode feature" story,
  and use this card to tell the "many moods / many themes in volume" story
- **Strongly sound-dependent**: the beats align to the drum hits (change BEAT_LEN to match the BPM), and in the silent version the three-channel
  jump reads as a glitching interface
- Word-list length ≥ number of beats + 2 — leave unselected words at the bottom of the list as padding, or stopping on
  the last row of the list on the final beat shows "nothing below"
- Do not use an "integer-beat decision to invert" for the selected state: within the 6f jump the new word turns black while still below the capsule, which gives itself away.
  The demo uses the capsule lens (a cropped copy) — the text color / font is decided by the geometric boundary, and the color still follows the fractional tInBeat
- The capsule width is hard-coded from the measured text width of the selected word (re-measure when changing font / size), otherwise the text touches the edge or the capsule is half empty
- Use a system stack for the theme fonts: Chrome does not recognize `ui-rounded`, so the rounded face goes through Arial Rounded MT Bold, and a missing font falls back to sans-serif

## Reference implementation
demos/rhythm/beat-step-list-theme-cycle/
(BeatStepListThemeCycle.tsx)
Source in the original film: bear-app 22.3–24.6s
