---
name: light-play-moves
一句话: Two light-effect styles — spotlight-sweep (a spotlight sweeping across text) and sheen (a single-point sweep of light)
适用: Treating light as another kind of brushstroke (sweep / wipe): a dark-field title reveal (A), the crowning of a lead card (B)
时长: A 170f ~5.7s / B 150f ~5s
能量: A medium / B low
标签: typography
---

## Intent
"Light" in the library has so far been only the single point-shot technique of spotlight-hero-card; these two styles build light into a
system, two brushstrokes with two duties: A is the **sweep** — a title almost invisible in the dark field is swept lit by a swinging cone of
light, lit wherever the light goes, and its difference from spotlight-hero-card is that that one shoots a card and
this one sweeps text; B is the **wipe** — a 45° highlight band slowly sweeps once across a deep-ink lead card, clipped
by the rounded corners, a silent crowning.
All on a dark ground or a dark lead — **brightening is invisible on a white ground** (precedent), the foundation of this whole card.

## Two-style selection
| Style | Method | Use |
|----|------|------|
| A spotlight-sweep | Two layers of the same text: the dark version at 0.07 always present, the bright version with a radial mask following the light spot, a pendulum-style follow-spot swinging two and a half passes and damping to rest at dead center, then an iris opens to fully lit and freezes (demo title "Craft the shot.", closing on the video-shotcraft wordmark) | A dark-field big-title reveal opening |
| B sheen-sweep | A deep-ink card (demo: a titanium-black metal card etched with the video-shotcraft monochrome mark and wordmark) while turning toward the light source, a 115° highlight band sweeps once, clipped by overflow hidden rounded corners | A single crowning of the lead card during its still segment |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A contrast | dark version 0.07 vs fully lit 1.0; the demo is warm-white #f8efe2 serif text against a wine-black velvet curtain (#1a0a0d→#070203), the curtain itself lit only inside the light spot | The contrast is all of this style; a dark version >0.15 leaves no "lighting up" |
| A light spot | ellipse 360px (hard core + long soft edge), pendulum: x = 960+600·sin θ·env, θ starting from −π/2 (far left), period 50f, running 2.25 cycles to f121; y follows a concave-down arc (lowest at the center by 44px); env smooth-decays to 0 after the first swing, with x and the speed both zeroing at f121 (a pure sin would brake hard at the center where it is fastest); at turn-on 4–10f a tungsten-filament warm-up flicks twice | f121–141 the iris opens 360→1080px to fully lit (out-cubic), and the light cone linearly collapses into a soft top light (the spread / dissipation decoupling precedent) |
| B highlight band | width 2× the card width, 115° gradient: a wide soft light 0.14 + a narrow bright core 0.5 (warm white, screen), sweeping once over 58–90f swift; over the same segment the card rotateY 21°→14° (turning toward the light source = the physical motivation for the sweep); the brushed texture under the band and the bright-version copy of the etched text are revealed by the same mask | A 0.5 core is loud enough on titanium black without smearing; two-way clamp + conditional mounting guarantee it sweeps only once |
| Mask removal | The sweep (B) is conditionally mounted and unmounted once done; A's light cone collapses into a resident soft top light | Opacity-0 residual layers are still composited every frame — unmount unused light-effect layers directly |
| Close | A ~30f / B ~55f hold; the hold keeps only very slow motion (A floating dust and top-light breathing, B card rotateY turning another 1.5°) | Do not add handheld shake (Q3) |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- **Light effects total ≤2 in the whole film** — light cheapens fastest, and every card flashing once
  is a cheap template
- B passed as a high-standard retry: the old rejection (the 2026-07-13 precedent) was because the implementation at that time was not good-looking,
  not because the path was infeasible; the four constraints = single point + lead + rounded-corner clipping + sweeping only once, and violating any
  one returns to the rejection zone
- A dark ground is the foundation: both styles depend entirely on a dark ground / dark lead, and for a light effect on a white ground skip this card directly
- A and spotlight-hero-card are alternatives in one film, both being "spotlight" vocabulary

## Reference implementation
demos/effects/light-play-moves/
(SheenSweepRetry.tsx / SpotlightSweepReveal.tsx)
