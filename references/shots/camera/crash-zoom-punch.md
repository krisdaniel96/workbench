---
name: crash-zoom-punch
一句话: A crash zoom from the wide shot to a target close-up in one beat (6f), with the landing in one of two styles — overshoot rebound (elastic) or a crash stop with screen shake (weight)
适用: A "call-out" shot in a feature segment — one beat presses the viewer's gaze onto the target card / module; use the crash stop for emphasis level
时长: About 0.5s of action + holds before and after (action 6–11f, front hold ≥30f to establish the wide shot, back hold ≥45f to read the close-up)
能量: High (an instantaneous impact, not sustained high energy)
标签: effects
---

## Intent
A slow push-in (spotlight-hero-card) is "please look", while a crash zoom is "look at this!" — within one beat
it slams from the wide shot to the close-up, and the gaze has no choice. The landing texture comes in two kinds: a rebound is elastic
("look at this"), and a crash stop with shake is weight ("that's the one"); choose by emphasis level.

## Motion core
- zoom 6f ease-in sharp acceleration (e.g. 1→2.6), with cx/cy converging in sync by ease-in to the target center
- Rebound style: after the zoom overshoots, it retracts 3–6% over 5f (2.6→2.45)
- Crash-stop style: from the arrival frame the camera position shakes at high frequency + exponential decay (amp 14px, τ≈1.8f, settling dry in 6f),
  with no rebound
- Motion blur **covers only the crash-zoom segment** (the crash-stop shake segment keeps a crisp shake): the demo uses a self-written temporal sampling
  (shutter ≈200°, sub-frame layers stacked with equal weight at opacity 1/(i+1), the sub-frame count adapting to this frame's displacement,
  capped at 40), with the sampling set so that "echo spacing ≤ text height" (the round-A precedent); `<CameraMotionBlur>`
  also works, but its semi-transparent stacking makes the base color gray and yellowish on near-still frames. The page's small text in CrashZoomReal is only ~14px,
  so the echo spacing is pressed to ≤6px (up to 44 layers), and on high-speed frames each layer additionally gets a ≤4px micro-blur by spacing to smear the discrete echoes into a continuous trail
- 6–8f of preparatory pull-back ~3–4% before the crash zoom (back off first, then charge), and the wide-shot hold segment gets a very slow ~2–3% creep
- The staging of the rebound-style demo (CrashZoomReal): a browser window on a warm-black ember stage (tilted back 11°, orange backlight +
  floor reflection); before the crash zoom, four orange corner marks close in from 150px outward and lock onto the target card (calling it out in the wide shot first), and the crash zoom
  straightens the tilt on the same curve; the arrival frame gets a warm exposure flash (exponential decay ~8f), the surroundings darken by 86% + a rim light on the target card; after the rebound settles the camera smoothly
  shifts left 320px to move the card to the left side, a set of large readouts (a 232px number + description) lands in the right column, and the last frame is a complete poster
- The staging of the crash-stop demo (CrashImpactReal): a lime dark-field "tactical HUD" — the real page cropped into a front-facing monitor screen on a stage with a faint grid;
  a fluorescent viewfinder frame scans and jumps cell by cell in the wide shot (card1 → card5 → card4, each 8f snappy), and only after 28f of tightening and locking with a LOCK label lighting up does the crash zoom happen
  (0.76→2.35, sub-frame spacing ≤8px, capped at 36); the arrival frame is the "impact frame" — outside the card 1f fluorescent → 1f afterglow → near black (the only full-picture impact in the film),
  with two fluorescent shock-wave rings expanding from the card edge; the card does not float or glow (slammed solid). After the shake settles a scan line sweeps the card face once, and the HUD readouts in the left and right columns
  (TARGET / OWNER / STATE and a 250px monospaced "P0") land staggered, with a 126f tail segment holding 42f

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Crash zoom duration | 6f (4–8f) | >10f reads as an ordinary push-in and the impact disappears |
| Target zoom | 2.4–2.8 | The end composition is judged by the target card taking 60–75% of the frame |
| Rebound amplitude | 3–6% of the zoom | Too large reads as a spring toy |
| Shake envelope | 14px·e^(−t/1.8) | The amplitude must pass the visibility threshold (the perceptibility precedent); >20px reads as a glitch |

## Known pitfalls
- The end point must be a high-definition texture slot (card4-hires class) — after the crash zoom it stays in close-up on it throughout,
  and a low-resolution screenshot blurs the text (Q2); first process the end point with Q2's high-resolution rasterization technique
- Do not mix the two styles: a shake after a rebound reads as giving itself away; a film has ≤2 crash zooms (in the spirit of P4 technique dedupe)
- The parameters were promoted after tuning on placeholder material and are not final for real use; re-verify after the first real use

## Reference implementation
demos/camera/crash-zoom-punch/
(CrashImpactReal.tsx / CrashZoomReal.tsx)
