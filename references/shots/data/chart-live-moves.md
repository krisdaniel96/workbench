---
name: chart-live-moves
一句话: Three living-chart styles: oscilloscope-stream (the curve is written live at its right end + a sudden spike), unit-dot-swarm-regroup (a dot swarm migrates in three acts and gathers into a number), axis-rescale-shock (a new value bursts out of the frame and forces the y axis to rescale)
适用: Data-storytelling segments; they tell "real-time", "every number is a person", and "growth does not fit" respectively
时长: 165–192f each (5.5–6.4s)
能量: Medium-high (the data is the plot)
---

## Intent
A chart is not an illustration but the plot. The shared precondition of the three styles (a measured precedent): **it must be in a real chart context**,
with real axis labels / real data / real copy, because gray placeholder bars cannot test the expressive power of data storytelling.
A oscilloscope-stream: the point where the curve is written is pinned at the right end and rises and falls, old data flows out to the left, and a sudden
spike happens midway (amplitude 2.2×, and the readout jumps big and changes to the accent color). "Real-time" is not said out loud, and there is also an event;
B dot-swarm regroup: 320 dots (each dot ≈ 40 renders) scatter → gather into three clusters (with the real labels Promo / Launch film /
Explainer floating) → line up into bars (real axis labels) → gather into a dot-matrix big number "12,847".
It is the same batch of dots, and the viewer can follow a single dot and watch it fall into line;
C axis-rescale-shock: the line climbs normally, a new value breaks through the chart ceiling gridline and bursts out 226px (a thick accent-color line
pierces into the title area and crashes into the top-right KPI number), pauses half a beat, and the y axis "whoosh"-rescales (old ticks fly out / new ticks slide in / the grid
densifies / the old line is flattened into a horizon), the new value drops back with a bounce and the true-value label pops. It acts out growth with "the axis cannot hold it".

## Three-style selection
| Style | Core action | Use |
|----|----------|------|
| A oscilloscope-stream | sampling window translating 8px/f + a Gaussian-pulse spike (with a precursor / aftershock) + a braking stop to true stillness + a slow push toward the spike after the stop | Monitoring / real-time products: a "living" system |
| B unit-dot-swarm-regroup | three-act spring staggered migration (stiffness 150, damping 13, stagger 8f), clusters packed tightly in a sunflower spiral, the final act spells the number in a dot matrix | User-count / composition stories: "every dot is a person" |
| C axis-rescale-shock | burst 226px above the ceiling (a gap in the gridline + debris) + a three-part rescale (ticks change / grid densifies / old line flattens) + a 10px shake | Growth-curve highlight: "off the charts" made literal |

## Parameter table
| Parameter | Typical value | Tuning feel |
|------|--------|----------|
| Real context | real title / real axis labels / real units / real readouts | **A precondition for entering the library**: the grayscale version of all three was cut, and after switching to real context all passed |
| Hero color | an accent color marks the event / hero (demo: A coral-red spike, B cobalt-blue Launch film cluster, C terracotta burst segment) | All gray cannot show "where the point is" |
| A flow speed | 8px/f | 5.5 is already perceptible and 8 is clearer; the waveform is a pure function, no randomness allowed |
| B dot count / dot size | 320 / 20px diameter (stretched into a capsule by speed during migration, capped at +20px) | Too few dots cannot spell the number, too small and individuals cannot be seen; over-stretching smears into one blob |
| C burst amplitude | 226px beyond the ceiling gridline | The 80px version is not "explosive" enough; piercing into the title area is what gives the sense of an incident |
| Finish | all three need ≥36f of true stillness | A drifting tail on a data chart reads as not finished playing |

## Known pitfalls
- The demo was tuned with illustrative render data for video-shotcraft (A deep-blue oscilloscope screen · render-farm fps, B porcelain-white infographic · render volume by film type,
  C sand-colored Swiss poster · monthly render volume), and the numbers are illustrative; the parameters are a tuning starting point and not final for real use, and the first real use must be re-verified with real material
- The readouts / ticks / labels of all three are sized for the finished film (≥32px, main readout 120–176px); the chart fills the frame rather than shrinking into a card
- The three styles are three independent techniques and not a package; when one film uses two or more, each is used ≤1 time and they are staggered across segments
- A's spike event and C's rescale can happen only once; repeating is cheap
- B's final number glyph must be computed by hand beforehand (the dot count must exactly use up the points of the glyph to look tidy; the reference implementation uses a single-line skeleton sampled by equal arc length with two rows along the normal, exactly 320 dots with no overlap)
- Division of labor with dataviz-landscape-open (an abstract data landscape opener): that is opening atmosphere,
  while these three styles are concrete data arguments inside a segment
- Sound: a warning tick for A's spike; a whoosh for each migration act in B; a riser for C bursting out of the frame
  and a "cascade" sound for the rescale

## Reference implementation
demos/data/chart-live-moves/
(AxisRescaleShockV2.tsx / OscilloscopeStreamV2.tsx / UnitDotSwarmRegroupV2.tsx)
