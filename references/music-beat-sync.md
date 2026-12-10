# music-beat-sync: BGM rhythm analysis and beat-sync methodology

For a film with a strong-rhythm BGM, **all transitions and key motion must land on the beat**. This document gives the complete reproducible flow from
"you have a piece of music" to "cut-point error in the finished film ≤3 frames". Measured: a
70s, 18-shot, 131.97 BPM promo with strong drum hits was made this way, and after rendering the back-test showed all cut-point
errors ≤2.2f (the perception threshold is about 3f).

## Contents

- When to enable
- Measuring the beat grid
- Drum-hit classification and energy structure
- Grid acceptance and artifacts
- Arranging the timeline in beat numbers
- Post-render back-test
- Tool notes

## 0. When to enable

In stage 0, first check whether the user has specified music.
- Already chosen → follow this document: analyze the rhythm first, then anchor every cut point / motion in the storyboard to beat numbers
- Not chosen → BGM selection is deferred to stage 6 (see pipeline.md), and the motion timeline is
  laid out by content rhythm, without forcing beat-locking

**Iron rule: music comes first.** Do not design the storyboard until the grid has passed acceptance; when durations do not fit, change
the timing parameters and do not cut or alter the user's copy. Record moments in floating-point seconds throughout the analysis, and **convert to frames only at the last step
into Remotion** (rounding early lets the error snowball through the pipeline).

## 1. Measuring the beat grid (do not trust the tempo scalar of beat_track)

Run a one-off script with `uv run --with librosa --with scipy --python 3.11`:

```python
import numpy as np, librosa

y, sr = librosa.load("bgm.mp3", sr=None, mono=True)
tempo, beats = librosa.beat.beat_track(y=y, sr=sr, tightness=400, units="time")

# The key step: fit an equally spaced grid to the beat sequence by least squares, to get the true BPM and phase.
# The tempo scalar returned by beat_track can be off by 2%+ (measured 129.2 vs the true 131.97),
# but the beat time sequence it outputs is itself good: fit the line t_i = t0 + i*T over the whole sequence:
i = np.arange(len(beats))
A = np.vstack([i, np.ones_like(i)]).T
(T, t0), *_ = np.linalg.lstsq(A, beats, rcond=None)
bpm = 60.0 / T
residual = beats - (t0 + i * T)
print(f"BPM={bpm:.2f}  t0={t0:.4f}s  T={T:.5f}s  residual ±{np.abs(residual).max()*1000:.0f}ms")
```

Acceptance criterion: a residual ≤ ±15ms (within half a frame) means the track has machine drums and the grid is trustworthy;
a large residual means there are tempo-change sections and a piecewise fit is needed.

**The half / double ambiguity must be checked**: beat detection often jumps between 2x / 0.5x (70 BPM reported as
140). The criterion is not how it sounds but the drum-hit data of the next section: under the correct grid the kicks should
mostly land on whole beats; if half of the kicks land on the beat and half on the half-beat, the grid is most likely twice too fast.
Score the three candidates 0.5x / 1x / 2x with the metrics of §3, and pick the one with the highest coverage.

**For complex tracks, separate the drum stem first**: arrangements with heavy vocals / bass bury the drum attacks,
and both beat_track and onset detection drift. The lightweight option is `librosa.effects.hpss` to take the percussive
component; the heavy option is Demucs to separate the whole drum track (see §6), and after that all drum-hit detection runs
on the drum stem, not on the full mix.

## 2. Drum-hit classification and energy structure (deciding what gets pinned to which beat)

### 2a. Three-class transient detection

Different drum parts drive different kinds of motion; measure each frequency band separately (on the drum stem or the hpss
percussive component):

| Class | Band | Motion it drives |
|------|------|-----------|
| kick | 40–160 Hz | Impact / slam / sudden shrink, the beat where the picture "gets hit" |
| snare | 150–500 Hz body + 1–3 kHz strike face (both must be present) | Replace / flash cut / composition switch, the beat of "changing to another thing" |
| hihat | 6–14 kHz | Micro-motion density: where hihats are dense, micro-motion can be dense; where sparse, it must be pulled back |

```python
from scipy.signal import butter, sosfilt
def band_env(y, sr, lo, hi):
    sos = butter(4, [lo, hi], btype="band", fs=sr, output="sos")
    env = librosa.onset.onset_strength(y=sosfilt(sos, y), sr=sr)
    return env, librosa.times_like(env, sr=sr)

kick_env, times = band_env(y, sr, 40, 160)
# List the env energy at each whole-beat position and sort to find the strongest hits:
for n in range(int((times[-1]-t0)/T)):
    t = t0 + n*T
    e = kick_env[np.argmin(np.abs(times - t))]
    # Record (beat number n, energy e) and take the top few as "big slam candidate beats"
```

Archive the hits as a list of `{t seconds, s strength, k class}` and pick from it by class when designing the storyboard.

**The hit table is a candidate pool, not a trigger.** Not every detected kick needs a picture impact —
in strong-drum tracks (tech-house types) there is a kick on almost every beat, and executing "get hit" on every beat
becomes "the camera shakes with the rhythm" (an actual user complaint, see aesthetic-rules R4).
The kick → impact mapping is used only to pick the strongest hits of §2b from the candidate pool (2–3 in the whole film);
all other kicks serve only as **timing** references for cut points and element-level motion, and do not drive picture amplitude.

### 2b. RMS energy curve and structure table

Pull the whole-track energy curve with `librosa.feature.rms`, and together with the drum-hit density cut out the section boundaries.
Two things go into the design spec:

- **Music structure table**: from which beat the energy is full, and at which beats the breakdown / silent sections are.
  The storyboard's energy curve should be laid out along it (placing the brand's breathing spot at the breakdown is a natural structure);
  high-energy shots can run several layers of motion in parallel, and low-energy sections collapse to 1–2 layers
- **Strongest-hit beat list**: the 2–3 biggest slams of the whole film (opening statement / climax / finish)
  must be pinned to these beats

**Pitfall (hit in practice)**: the biggest slam was pinned to b52.5 (between two beats) while the strongest
kick was on whole beat b52, and the post-render back-test showed a +5.75f deviation. The accents of strong-drum tracks almost always fall
on whole beats, and a half-beat pin must be supported by env data and cannot rest on how it sounds.

## 3. Grid acceptance and artifacts (accept first, storyboard after)

Take the candidate grids (including 0.5x / 1x / 2x) and align each to the nearest real drum transient, computing four metrics:

| Metric | Meaning | Threshold |
|------|------|------|
| match | Fraction of grid beats that hit a real transient | ≥98% |
| mean_abs_ms | Mean absolute alignment error | <10ms |
| drift | Slope of the linear regression of the residual over time (drift) | Cumulative over the whole track <5ms |
| First-beat validity | Whether grid beat 0 falls on a real musical attack | Required |

Pick the winning grid by score and write **all candidates and the reasons for the winner** into the analysis artifact for the record.
When unsure, synthesize a click track for each candidate grid and lay it over the original track to listen, but the final decision is by
metrics, not by ear.

The analysis artifacts are kept with the project (the audit chain of every cut point):

```text
analysis/
  beat_data.json    # bpm, t0, T, beats[], hits[{t,s,k}], rms[], sections[]
  grid_drift.json   # match / error / drift of each candidate grid and the reasons for the winner
  click_*.wav       # candidate click tracks (optional, for auditory review)
```

The moments in `beat_data.json` are always floating-point seconds and never pre-rounded; downstream depends only on the
field names `bpm / beats / hits / rms / sections`.

## 4. Write the timeline in beat numbers, not frame numbers

In the Remotion project, turn the grid into constants, and express every shot boundary / motion keyframe with `beatF()`:

```ts
export const FPS = 30;
export const SOURCE_BEAT0 = 0.2244;  // t0 of the source music analysis, seconds, matching beat_data.json
export const BEAT_INT = 0.45465;     // T, seconds
export const OUTPUT_AUDIO_OFFSET_SEC = 0; // fill in the measured value once the post-render back-test confirms an output audio offset (§5b)
export const beatT = (n: number) =>
  SOURCE_BEAT0 + OUTPUT_AUDIO_OFFSET_SEC + n * BEAT_INT;           // beat → seconds
export const beatF = (n: number) => Math.round(beatT(n) * FPS);    // beat → frames

export const SHOTS = {
  s0_open:  { from: 0,        to: beatF(8) },
  s1_slam:  { from: beatF(8), to: beatF(16) },
  // …every shot boundary is beatF(whole beat); motion inside a shot uses local beats:
};
export const localBeat = (shot: {from: number}, n: number) => beatF(n) - shot.from;
```

The benefit: when you change the track or the section, changing two constants re-lays the whole film; the SFX frame-pin table also uses `beatF(n)`,
sharing one source of truth with the picture, so they never drift apart. The source analysis value and the render offset are kept in separate books:
`SOURCE_BEAT0` is the audited true value and never changes, and the output offset goes only into `OUTPUT_AUDIO_OFFSET_SEC`.

**Anchor binding rules** (which use the grid and which use real transients):

- Dense regular cut points (one cut per beat / per two beats) → use `beatF(n)` of the winning grid
- Sparse accents, isolated freezes → **pin to the real transient**, not to a grid interpolation point (a tiny drift of the grid
  in sparse places is magnified by a single accent into a perceptible deviation)
- Ending freeze → the last real transient + RMS silence confirmation (to avoid pinning on the reverb tail)
- Video material / SFX align by **internal peak**, not by file head:
  `material start = target beat time − (peak time − trim offset)`; locate the peak with the audio energy
  envelope or FFmpeg frame difference

Design rules:
- Shot durations are in beats (4 / 8 beats per shot), and accelerating sections can use half-beat / quarter-beat steps
  (such as the converging approach of CUT_BEATS = [48, 49.5, 50.5, 51, 51.25])
- Step-type shots with one action per beat (list items one by one, mosaic cell by cell) map directly to beat numbers
- When the BGM drums are already dense, keep SFX restrained: pin only actions unique to the picture, give big slams to only 2–3 places,
  and leave the rest to the BGM's drums
- **Full-frame impacts have a hard cap** (any instantaneous impact that acts on the whole frame or the camera layer: whole-frame scale pumps,
  screen shake, flash frames, negative frames and so on): ≤3 in the whole film, one-to-one with the strongest-hit
  list of §2b, with adjacent ones ≥16 beats apart; beat-pump types hit consecutively at most 4 beats at a time
  and at most once in the whole film, followed by a full hold (the values marked on each card are the floor).
  The counting unit is **one use of a technique** (one application of one card = one slot); a card with
  several internal flash frames (rapid flashes / multi-cut chains) does not count each frame again, and its internal
  structure is governed by the card's own parameter table and count limits
- **Beat-locked motion by default lands on the hero element layer** (card / title / number); the whole frame and camera layer
  by default do not take part in per-beat motion; "one action per beat" means content stepping (list items one by one, mosaic
  cell by cell), not a picture amplitude pulse
- Structural motion (morph / camera move / pose) uses continuous frame functions; impact events (appear / replace /
  flash / sudden shrink) switch on and off at the chosen frame. Several layers of motion hitting on the same frame form an accent; to
  offset them, offset by only 1–2 frames and it must be a design intent, never an accident from rounding

## 5. Post-render back-test (closed loop, mandatory)

### 5a. Report the two kinds of error separately, not mixed together

- **Audio ground-truth error**: the distance between the designed cut-point seconds and the real transient seconds, which verifies
  the analysis pipeline; thresholds: mean <5ms, all within ±33ms, and 90% within ±15ms
- **Visual quantization error**: the rounding error introduced by converting seconds to the nearest renderable frame, which verifies
  whether the frame rate is sufficient; the error at the `beatF()` rounding step is exactly this, recorded anchor by anchor

The upper bound of nearest-frame rounding error is set by FPS: 30fps is ±16.7ms, 60fps is
±8.3ms, and 120fps is ±4.2ms. **A 30fps delivery must not claim <5ms visual precision**; when the quantization error report exceeds tolerance, raise the frame rate, and do not
change the audio analysis.

### 5b. Extract the audio track from the rendered film and back-test

```bash
ffmpeg -i out/promo.mp4 -vn -acodec pcm_s16le /tmp/render-audio.wav
```

Rerun the grid fit of step 1 on the rendered audio track (measure the BGM from the video, not from the source file,
so that audio encoding / alignment offset is verified at the same time), then compare one by one:
**the designed cut-point frame number vs the frame number of the nearest measured beat**, and output an error table.

| Verdict | Error |
|------|------|
| Pass | ≤3f (perception threshold) |
| Ideal | ≤1.5f |
| Must fix | Any cut point >3f |

Pin points that exceed the limit go back to step 4 to change the beat number or frame offset, then re-render and re-measure until the whole table passes.

**For a systematic same-direction offset, check the output audio track offset first, and do not hand-edit point by point.** If the error table shows a same-direction
equal offset (all cut points +N frames), the root cause is almost always the audio track offset of the render output chain
(AAC encoder priming and other encoding / muxing steps, typically ≈1.28f at 48kHz;
the mechanism and measurement method are in sound-design §4.6), not a wrong beat analysis. Diagnosis: take the
BGM source file and the rendered audio track and measure the offset with normalized cross-correlation. The fix: **set the output offset
as a separate constant and do not write it back into the source analysis value**. The t0 in `beat_data.json` is the true analysis value and audit baseline
of the source music, and mixing the render offset into it causes double compensation when the codec changes or the track is re-analyzed. Keep separate books in code:

```ts
export const SOURCE_BEAT0 = 0.2244;        // t0 of the source music analysis, matching beat_data.json, never mixed with the render offset
export const OUTPUT_AUDIO_OFFSET_SEC = 0.0427; // output audio track offset, measured per render pipeline (sound-design §4.6)
export const beatT = (n: number) => SOURCE_BEAT0 + OUTPUT_AUDIO_OFFSET_SEC + n * BEAT_INT;
```

All cut points of the film fall into place at once through `beatT`, so **do not hand-edit beat numbers anchor by anchor**; the SFX-side compensation
uses the same constant via sound-design §4.6. The harm of this kind of misalignment is more than "inaccurate":
an impact that is 2–3 frames off cannot be heard to follow the drum, and a reasonable beat-locked motion is read as pointless shake.

## 6. Tool notes

- librosa is not in the system python: `uv run --with librosa --with scipy --python 3.11 script.py`
- beat_track drifts on tracks with only vocals / complex arrangements: first separate the percussive component with `librosa.effects.hpss`
  and then measure; when still not clean, use Demucs to separate the drum track:
  `uvx --from demucs demucs --two-stems=drums -n htdemucs bgm.mp3 -o analysis/`,
  after which all of §1/§2 runs on `drums.wav`
- When the BPM cannot be pinned down (cross-validate with several methods): madmom's RNN+DBN and Essentia's
  RhythmExtractor2013 can serve as the second and third vote besides librosa; when the three do not agree,
  go back to §3 and vote by transient coverage, and do not guess
- Tempo-changing tracks (DJ transitions, accelerando): first confirm the tempo-change points with librosa's local tempogram
  (about a 5s window), then fit piecewise by energy section, with each section having its own t0 / T
