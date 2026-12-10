---
name: gauge-readout-moves
一句话: Two gauge-readout styles: needle-sweep-selftest (the needle whips through the full arc during an ignition self-test, then falls back to the true value) and tape-scroll-fixed-pointer (the pointer stays fixed while the tick tape scrolls past, with a sprint and a brake)
适用: A dashboard opening ritual / revealing performance metrics; A is the power-on feel of several dials, B is a single metric with a big jump
时长: A 140f (4.7s) / B 150f (5s)
能量: Medium-high (a mechanical-ritual type)
---

## Intent
Turn "reporting a number" into a physical action of an instrument: A is a car ignition self-test: three side-by-side dials in a card,
whose needles first whip "swoosh" through the full arc (270°) lighting the ticks they sweep over in turn, then spring back and settle at the true value;
the several dials are staggered into a wave, and on the same frame as settling the value under each dial pops out; the range lights up first and then the number is reported, giving the opening a sense of an oath.
B is the aircraft airspeed-tape grammar: a readout window + a pointer nailed to the center line of the frame, with a tick tape running the full height of the picture scrolling past behind the window as a whole. It first crawls up against the old limit, and after the upgrade it sprints
(peak ~100px/f), and at the end a spring brake swings back with overshoot: "the world moves, the pointer does not",
turning the size of the value into a visible displacement distance.

## Two-style selection
| Style | Method | Use |
|----|----|----|
| A needle-sweep-selftest | the face and the outer ring light up → the needle's outbound sweep takes 12f of ease-out whipping through the full arc (the ticks swept over light up in turn and fall back within 24f) → a spring return with ~8° of overshoot swings back and settles at the true value; the three dials are staggered by 4f; on the same frame as settling the value under each dial pops out with overshoot and the metric name fades in; after everything settles a self-check capsule "Running self-test… → Ready to render" | Dashboard opening / system-ready ritual |
| B tape-scroll-fixed-pointer | the full-height tick tape translates: a slow crawl against the old limit line → the limit line breaks → a wind-up pull-back of 5 → a 22f sprint (peak ~100px/f, vertical motion blur) → a spring brake with overshoot swings back and stops; the new-limit badge parks into the pointer; the readout in the window refreshes in sync | A single metric with a big jump (performance doubled / quota raised) |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| A whip amplitude | full range 270°, returning as soon as it reaches the top | Whipping only to the true value = no self-test ritual feel; the full arc then falling back is what makes "the range lights up first"; the ticks swept on the outbound pass (including the red zone) light up in turn |
| A overshoot | the fall-back has a ~8° swing-back (spring damping back-computed from the travel) | No overshoot reads as a digital watch; the overshoot is the mass of a mechanical needle |
| A stagger | 4f per dial (left → middle → right) | Whipping together reads as copy-paste; staggering makes a wave |
| B sprint speed | 5px per unit, peak ~100px/f (the big-jump segment) | Too slow reads as a constant-speed climb and "the world moves" fails; the longer the tape, the more vertical motion blur it needs |
| B brake | spring overshoot (overshoots then springs back to the stop position) | The swing-back of the original vocabulary is the source of the "clang", and stopping dead would be a waste |
| True stillness | after the stop, ≥30f fully locked (A's last dial settles ~66f, B locks constants for 110f) | Pointer types most abhor a drifting tail |

## Known pitfalls
- The demo was tuned on grayscale / placeholder material, so the parameters are a tuning starting point and not final for real use;
  the first real use must be re-verified with real material
- The sibling ring-close-overfill (ring-closing overfill) was only tweaked and re-viewed with no note, so ring-progress types
  still need redoing; do not rush to merge it in as a third style
- A's dial is a hand-drawn SVG (arc ticks + needle); in real use with a real dashboard, first look for an existing gauge component on the page to close up on,
  and only build one if there is none
- Sound: A's needle whip is a "swoosh" + a settle "tick" (one each for the staggered dials); B's sprint has
  a low-frequency rolling sound and the brake is a muffled "clang"

## Reference implementation
demos/data/gauge-readout-moves/
(NeedleSweepSelftest.tsx / TapeScrollFixedPointer.tsx)
