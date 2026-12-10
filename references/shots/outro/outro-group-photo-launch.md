---
name: outro-group-photo-launch
一句话: Elements from the whole film fly in from all sides to surround the wordmark for a group photo, with a crane drop to camera position + stage light + gold dust making a launch-event close
适用: Outro / brand finish; a "family portrait" final shot for a multi-feature product
时长: About 4.8s (145f)
能量: Peak (the highest point of the whole film)
---

## Intent
Pick one representative element from each feature seen and call them back for a group photo, with the wordmark making its grand entrance last — what the viewer remembers last before leaving is "these things belong to the same product". The spec must be launch-event grade: the energy pushed to the highest of the whole film.

## Motion core
- 9 page elements (nav / cards / content strips / search box / stat bar / doc header) fly in from four sides with rotation; the flight segment gets directional motion blur by speed, and they land pressed down (contact shadow tightens + a 1.5% light press, no per-element glow, Q4)
- The wordmark (demo: the video-shotcraft mark + wordmark, with the brand short phrase as the eyebrow) enters in letterpress letter by letter, everyone else "steps back to the back row" to make way for the lead; a rule grows and extension lines shoot out
- Crane camera move: the group-photo layer as a whole rotateX 4°→0 + a scale drop, followed by a slow push
- A launch-event atmosphere trio: a light band sweeps across at the open, stage light behind the wordmark, gold dust floating up
- The background pages blur into depth of field

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Element fly-in | 9 elements cued from 4 at one every 3f, each flying 12f; start offsets ±360–500px; render order = cue order, later arrivals stacked on top | Every feature already shown needs a representative element (the Q8 self-check item), and the viewer notices whoever is missing |
| Fly-in easing | bezier(0.34,1.4,0.44,1) | A lesson named in the code comments: the old bezier(0.25,0.9,0.3,1) "never crossed 1" and had no real overshoot — for the landing to bounce y1 must be >1 |
| Flight attitude | during flight rot×2→settled rot (within ±5°), scale ×1.12→1; directional motion blur by on-screen speed (0.3×px/frame, capped at 22); on landing cue+9→16f the contact shadow tightens + a 1.5% light press | Pull the settled angle in to within ±5° — the group photo should be tidy but not stiff |
| Step back | when the wordmark enters, at 42–50f everyone gets opacity −12%, saturate −8% | When the lead enters the supporting cast must give way; without that the wordmark cannot hold down 9 elements |
| Crane move | `perspective(1400px) rotateX(4°→0) scale(1.06→1)` dropping over the first 40f, then a slow push +0.035 (from 36f an in-out zero-speed start, joining the crane without a jump) | The crane amplitude is just this small (4°) and already reads enough as "dropping to camera position"; bigger makes you dizzy (speculation) |
| Atmosphere trio | light band 2–14f (600px wide overlay, peak opacity 0.12); stage light 42→50→58f 0→0.5→0.25; gold dust 20 particles of 2.4–4.2px with a warm halo, opacity 0.35–0.7 slightly twinkling + 6 out-of-focus foreground bokeh spots, all parameters deterministically derived from the index | Particle / light-effect parameters must be deterministically derived (a hard rule: renders must be reproducible); above 30 gold-dust particles it starts to look like snow (speculation) |
| Wordmark | the demo uses the video-shotcraft mark + an all-lowercase wordmark (brand font 118px): the mark presses first at 38f, letters delay=42+i·1.8, 8f, the same letterpress; the rule grows over 58→70f, the 190px extension lines at both ends shoot out in 8f and fade in 6f; letter-spacing breathes 62–66f; the background page blurs 0→14 within 24f; after settling a sign-off hold of 30f | The wordmark's settled hold is a full 1 second (the R1 ruling); the outro adds no narration caption to stay clean (the C1 exception) |

## Sound
A fixed three-beat phrase: riser-cine laid into the assembly (the template film pins it at f945) → impact-deep-whoosh pinning the wordmark stamp (f980, vol 0.55, the film's peak) → sparkle touching the rule (f1005). This is the only segment phrase that has never changed since the template film was finalized (S2; see sound-design 4.3 for details).

## Known pitfalls
- The first draft of an ending is almost always too conservative (Q8: a quiet signature style → group photo → launch event, a three-level escalation) — from the first draft give the crane / stage light / particles at the spec of "like a product launch"
- Structure before effects: first have the "fly in from four sides for a group photo" structure and then escalate the atmosphere; piling on effects directly leaves no skeleton
- The outro tagline is checked for duplicates against the copy under the wordmark (the P4 dedupe precedent), and the same sentence appears only once in the whole film

## Reference implementation
demos/outro/outro-group-photo-launch/OutroGroupPhotoLaunch.tsx (originally template/src/aifl/live/SceneOutroLive.tsx; for the 30f sign-off hold duration see the timeline in template/src/aifl/Main.tsx)
