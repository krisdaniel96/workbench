---
name: slam-entrance-moves
一句话: Three high-energy slam-in styles — kanada-perspective-snap (a Kanada perspective emergency stop), score-slam (a scoreboard slam-down), and impact-burst-kit (a landing impact kit that ripples to neighboring cards)
适用: A heavy-punch entrance for a lead card / KPI card; impact-feedback covers the feedback after landing, while this card makes the entrance itself the impact
能量: High
时长: A single style's action segment 6–22f + impact aftershock ~16f + hold ≥45f (demo: A 120f / B 135f / C 140f)
标签: ui-entrance
---

## Intent
The strength ceiling of the library's entrance vocabulary has always been deck-deal-flyin's "dealing" — fast but not heavy.
This card fills the "slam" tier, in three flavors: A is a sense of direction — the card is flung in hugging the lens with fisheye-grade exaggerated perspective,
and flattens with a "pop", the suave style of anime's Kanada school; B is a sense of weight — a KPI card slams down from
in front of the lens at 2.6× size, with a ring + dust motes + screen shake kit detonating on the same frame, the
gravity of a sports scoreboard popup; C is a sense of conduction — on top of B's kit, when the shock-wave front sweeps the left and right neighbor cards it
visibly pushes them apart and they spring back, "this blow shook the neighbors", one thing that makes the force clear.
Choose by narrative need: use A to tell the viewer "it's coming", B for "it's heavy",
and C for "it shook the whole field".

## Three-style selection
| Style | Method | Use |
|----|------|------|
| A kanada-perspective-snap | perspective 260→1800px + rotate3d 62°→0 + scale 1.8→1 flung in over 18f (the attitude settles later than the displacement), the last 5f overshooting +6° and springing flat + speed lines, the long slanted shadow righting itself | A single card's suave debut; an anime / light-hearted tone |
| B score-slam | The card slams down from in front of the lens at scale 2.6/rotate 5° over six frames of ease-in(quad), with an impact ring + fragment sparks + screen shake + a white flash on the landing frame, and the score digits landing a second time 3/6f later | The entrance of KPI / scoreboard-type heavy numbers |
| C impact-burst-kit | The lead card slams from in front of the lens into an empty slot on the page + B's kit + the shock-wave front computed precisely by radius-distance to sweep the neighbor cards' frames, the neighbors pushed outward 34px + rotate ±3.5° with a damped spring-back | A "whole-field shake" when the page already has neighbors |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A fling-in | 18f: translateX −1350→0 on EASE.snappy (emergency stop), with the perspective / twist / scale on a late-settling curve bezier(.62,0,.3,1) 16f — the card rushes into place "twisted" and flattens only in the last few frames; a horizontal SpeedBlur by x speed (0.2×speed, ≤26px) + 7 speed lines behind | Faster than 12f and the fisheye distortion cannot be read, slower than 24f and it loses punch; with the attitude and displacement settling on the same curve at the same time, it is already flat several frames before arrival and the fisheye feel is left with only the first frame |
| A settling | rotateY overshoots to +6° over 15–20f, from 20f a spring(damping 16) back to 0 + an 8px screen shake for 2f + 48 speed lines retreating outward over 9f + the slanted long shadow righting itself; the text inside the card settles 3f later (the title's −10° skew righting) | The "pop" is in the overshoot rebound and not at the end of the displacement; speed lines over 10f read as an effects sticker |
| B slam-down | 0–9f hovering in front of the lens (2.75→2.6, blurred 10px, semi-transparent so the background shows) → 9–15f ease-in(quad) slamming to 0.965 → spring(damping 14) back to 1 | An ease-out landing is "setting down", only ease-in is "slamming" |
| B kit | An impact ring diameter 120→1500px/16f (white core 9→1.5px + gold soft glow) + 14 polygon glass / gold-foil fragments flying 280–580px (+16 sparks) + screen shake 18px exponential decay over 5f (biased vertical) + a 2f white flash | The original proposal (720px/10px dust/8px shake) was imperceptible at every level, so the real render has been ×1.5–2; a solid black thick ring / black-square dust reads as a "sticker" |
| B decoupling lifeline | The ring / dust "spread" uses out-cubic and the "dissipation" uses linear frame time | Using out-cubic for both runs the front too fast and it fades just after spreading |
| C ripple frame | The front is back-solved from the neighbor card's center distance (ring radius 100→1100/16f, a 514px distance ≈ 3f after the landing point); envelope cos(t/2)·e^(−t/8), hard-clamped to 0 at 40f; at the instant of pushing apart a horizontal motion trail by speed | A neighbor card moving on the same frame as the lead card reads as the whole page shaking, and 3f later is "being rippled" |
| C hover wind-up | 0–16f the lead card hovers above the empty slot: lifted 20px, scale 1.55→1.6 (smooth), the in-slot contact shadow solidifying with height, then 16–22f ease-in(cubic) slamming into the slot | A dead stop in the hover segment reads as "stuck"; a wind-up amplitude over 30px becomes a different action |
| Depth of field | When B/C are near the lens (large scale) a blur by height (B ≤10px, C ≤7px), sharp on landing | A sharp element near the lens instead cannot read "slammed down from in front of the lens" |
| Close | True stillness ≥45f after all aftershocks return to zero | Give a heavy punch's hold at twice the usual (same as the beat-cut A precedent) |

## Known pitfalls
- The demo was tuned with video-shotcraft promotional content (A a launch-film premiere card / B a "Shotcraft vs Keyframes" final scoreboard / C a finished-film spec page Launch film card) — the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- On a bright field (C) the impact ring needs a white pressure disc as an underlay and the ring itself in a saturated accent color, while on a dark field (A/B) use a white core + color glow;
  a white ring on a bright ground / a black ring on a dark ground are both almost invisible
- All three styles carry screen shake, and in the shake family (impact-feedback) one shot
  can have only one source of shake; among the three styles in one shot only one may be chosen
- Strongly sound-dependent: A's "pop" and B/C's sonic boom must be pinned to the same frame (sound-design §4.5),
  and in a silent version B/C's kit reads as "the card convulsing"
- C's neighbor cards must first be resident and stable for ≥15f before being rippled — a neighbor pushed apart while still entering itself
  cannot read the causal chain
- ≤2 slam-ins in the whole film; with three or more, if every one is loud it is as if none are (P4)

## Reference implementation
demos/effects/slam-entrance-moves/
(ImpactBurstKit.tsx / KanadaPerspectiveSnap.tsx / ScoreSlam.tsx)
