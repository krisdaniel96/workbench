# JianYing project export: finished film → editable JianYing draft

Export the Remotion timeline as a JianYing (CapCut China edition) project file, so the user can keep editing caption text / size / color in JianYing, change the speed of / reorder / color-grade each shot,
and adjust or replace SFX and BGM. The motion inside a shot (frame-by-frame procedural rendering) goes beyond JianYing's asset + keyframe model, so it can only be baked.

**When to trigger**: after the film is delivered in any mode, tell the user once, as item 3 of the three "delivery wrap-up" items, that the film can be exported as a JianYing project file
(edit captions, change speed and replace audio in JianYing).
Run the flow in this document when the user asks; when the user explicitly names "export a JianYing project", execute directly without confirming again.

**Platform prerequisites**: tested on Mac JianYing Pro 11.2 (`jianying-export/mac_draft.py`);
the Windows version is implemented along the supported upstream path but not verified on real hardware (`windows_draft.py`), so on first use
run the smoke test first (see §6). After JianYing opens a plaintext draft, it upgrades it to encrypted storage when saving, which is a **one-way conversion**.
To change anything, change the export script and reinstall (idempotent overwrite), and do not try to read back a draft that JianYing has modified.

## 1. Layering principle: what is editable and what is baked

| Layer | Form in JianYing | Editability |
|---|---|---|
| Motion inside a shot (camera moves / particles / 3D / per-element choreography) | Baked into the plate | Only whole-segment speed change / color grading |
| Shot boundaries | The plate is cut into segments by shot (different source_timerange of the same file) | Speed change / reorder / trim |
| Screen-space captions / narration | JianYing's native text track | Content / size / color fully open |
| SFX / BGM | JianYing audio tracks (with volume) | Fully open |
| Independent elements named by the user (logo / counters, etc.) | Optional: picture-in-picture layers | Position / size / opacity |

Brand motion moments (custom-choreographed text such as title placement and logo lockups) are baked by default: breaking them into
JianYing text would lose the tuned entrance animation, so break them apart only when the user explicitly asks for editability, and explain the cost.

## 2. Rendering the plate

Add a `plate` inputProp to the Remotion project and render one **caption-free, SFX-free, BGM-free** clean plate.
The caption components gate on `getInputProps()` (no need to pass a prop down layer by layer):

```tsx
// at the top of a caption component
import { getInputProps } from 'remotion';
const { plate } = getInputProps() as { plate?: boolean };
if (plate) return null;
```

```tsx
// gate all audio uniformly in Root
{bgm && !plate && <Audio src={staticFile('audio/bgm.mp3')} volume={0.72} />}
{!plate && SFX.map(...)}
```

```bash
npx remotion render src/index.ts <CompId> out/plate.mp4 \
  --props='{"bgm":false,"plate":true}'
```

After rendering, extract frames and compare them with the same frames of the original film (ffmpeg -ss): confirm the captions are stripped and everything else is visually identical frame by frame.

## 3. Extracting the timeline data

From the Remotion project's constant tables (SHOTS in `theme.ts` / CAPTIONS and the SFX table in Main.tsx),
extract three tables, and **recompute the beat grid exactly in Python**; do not copy the approximate frame numbers from comments:

```python
FPS = 30
BEAT0, BEAT_T = 0.0538, 0.47609        # exactly the same as theme.ts
def beatF(n): return round((BEAT0 + n * BEAT_T) * FPS)
def f2us(f): return round(f * 1_000_000 / FPS)   # frames → microseconds
```

- **Shot table** `(name, from frame, to frame)`: copy the SHOTS definitions (including the non-whole-beat
  boundaries pinned to real transients).
- **Caption table** `(Chinese, English, from frame, to frame)`: copy the arguments of each shot's caption component;
  **merge identical copy on adjacent shots into one segment** (the original film's continuation across shots).
- **SFX table** `(file, target beat, peak seconds, volume)`: copy Root's frame-pin table. JianYing plays by
  placement position, so **do not bring in the output audio track offset compensation of the Remotion side** (that compensates the encoding offset of
  Remotion's render output chain, see sound-design §4.6, and has nothing to do with JianYing playback):
  `start_f = beatF(beat) - round(peak_sec * FPS)`.
  Explicit truncation durations for long samples (for example an impact that keeps its reverb tail) are copied as they are.

**Iron rule for microsecond boundaries**: the Timeranges of adjacent segments must be "start and end each rounded first and then subtracted"
(`Timerange(f2us(f0), f2us(f1) - f2us(f0))`). Rounding the start and the duration separately produces
1µs gaps / overlaps, and pyJianYingDraft raises SegmentOverlap straight away.

## 4. Building the tracks (pyJianYingDraft 0.3.x)

Environment: `python3.11 -m venv .venv && pip install pyJianYingDraft`,
and ffmpeg is needed to extract the cover frame. The track-building skeleton (distilled from the accepted synapse-promo-v2 version):

```python
import pyJianYingDraft as draft

folder = draft.DraftFolder(STAGING)          # build into a staging directory first; installing into the library is a separate step
script = folder.create_draft(NAME, 1920, 1080, fps=FPS, allow_replace=True)
script.append_track(draft.TrackSpec(draft.TrackType.video, name="Plate"))
script.append_track(draft.TrackSpec(draft.TrackType.audio, name="BGM"))
script.append_track(draft.TrackSpec(draft.TrackType.text, name="CaptionEN"))
script.append_track(draft.TrackSpec(draft.TrackType.text, name="CaptionZH"))

# Cut the plate into segments: source=target over the same interval → each segment can be speed-changed / reordered separately in JianYing
plate = draft.VideoMaterial(PLATE)
for _name, f0, f1 in SHOTS:
    rng = draft.Timerange(f2us(f0), f2us(f1) - f2us(f0))
    script.add_segment(draft.VideoSegment(plate, rng, source_timerange=rng),
                       "Plate")

# SFX: Remotion mixes overlapping audio automatically, while same-track segments in JianYing cannot overlap → greedy lane assignment
sfx_segs = []
for file, beat, peak_sec, volume in SFX:
    mat = draft.AudioMaterial(os.path.join(SFX_DIR, file))
    start_f = max(0, beatF(beat) - round(peak_sec * FPS))
    dur_us = min(f2us(truncation_frames), mat.duration, f2us(TOTAL_F - start_f))
    sfx_segs.append((f2us(start_f), dur_us, mat, volume))
lanes, placed = [], []
for start, dur, mat, volume in sorted(sfx_segs):
    lane = next((i for i, end in enumerate(lanes) if end <= start), len(lanes))
    if lane == len(lanes): lanes.append(0)
    lanes[lane] = start + dur
    placed.append((lane, start, dur, mat, volume))
for i in range(len(lanes)):
    script.append_track(draft.TrackSpec(draft.TrackType.audio, name=f"SFX{i+1}"))
for lane, start, dur, mat, volume in placed:
    script.add_segment(draft.AudioSegment(mat, draft.Timerange(start, dur),
                                          volume=volume), f"SFX{lane+1}")

# One BGM segment (volume copied from Root)
bgm = draft.AudioMaterial(BGM)
script.add_segment(draft.AudioSegment(
    bgm, draft.Timerange(0, min(bgm.duration, f2us(TOTAL_F))), volume=0.72),
    "BGM")

# Split bilingual captions onto two tracks: one text segment can only have one font size, so large Chinese and small English must be separate
for zh, en, f0, f1 in CAPTIONS:
    rng = draft.Timerange(f2us(f0), f2us(f1) - f2us(f0))
    script.add_segment(draft.TextSegment(zh, rng, **ZH_STYLE), "CaptionZH")
    script.add_segment(draft.TextSegment(en, rng, **EN_STYLE), "CaptionEN")
script.save()
```

**Caption style conversion** (calibrated on Mac 11.2):

- The unit of JianYing `TextStyle(size=…)` is ≈ **a percentage of the canvas height**: size 15 renders
  ≈150px @1080p. CSS pixel font size ÷ 10.8 ≈ JianYing size (64px → 6.0).
- `ClipSettings(transform_y=t)` is normalized to half the height, `screen y = 540 × (1 − t)`:
  the bottom caption area is t ≈ −0.70 (y≈915) / −0.825 (y≈985).
- For a scrim background use `TextBackground(color="#FFFFFF", alpha=0.82, round_radius=0.35)`;
  colors are 0–1 float triples (#2C2C2C → (0.173,)*3).
- If no font is specified, JianYing's default is used; after export remind the user they can change the font and fine-tune in JianYing, since size /
  position are approximate values, and parameters are adjusted and reinstalled until they converge after user feedback.

## 5. Installing into the JianYing draft library

```python
import mac_draft                      # Mac; use windows_draft on Windows
info = mac_draft.macify(draft_dir, DRAFT_NAME)   # adapt the three Mac pitfalls + package media
bak = mac_draft.install(draft_dir, DRAFT_NAME, info)
```

The three Mac pitfalls (all handled in mac_draft.py; read its docstring before changing the module):
the entry file name is `draft_info.json`; `draft_materials (type 0)` in the meta must register
all media (otherwise a "media missing" prompt appears); the sandboxed app can only access `~/Movies`, so media must be packaged
into the draft's `Resources/` (otherwise "no access permission").

The Mac platform needs this machine's device fingerprint (device_id and so on), and the module automatically copies it from an old draft in the draft library that is still
plaintext. **A brand-new machine often has no plaintext old draft, in which case macify aborts with a clear error**
(whether a draft without the fingerprint can be loaded by JianYing has not been tested); following the error hint, pass `donor_draft`
or experimentally pass `allow_missing_fingerprint=True`, and feed the test result back into the module comments.

Windows: `windows_draft.install(draft_dir, DRAFT_NAME)`, with no registry step;
restart JianYing if the list does not refresh.

**Before installing, the user must fully quit JianYing** (Cmd+Q; an osascript quit is ignored by JianYing,
and do not force-kill it). The install script has built-in running-process detection. To uninstall: `mac_draft.uninstall(name)`.

## 6. Acceptance

1. Script self-check: read the installed `draft_info.json` and verify the track count / segment count / duration, and the media registration
   entry by entry with `os.path.exists`, with all paths inside the draft directory.
2. Three checks on the user's side: the whole film plays smoothly and the SFX land on the beat; double-click a caption to change its text / size / color;
   pick any plate segment and change its speed.
3. On a new machine / a new JianYing version, first run `jianying-export/smoke_test.py`
   (a minimal three-track draft injection) and confirm it opens with no "content corrupted" and no "media missing" before doing the real film.
4. On delivery, explain: after JianYing saves, the draft is encrypted (one-way); to change the caption scheme or shot splitting,
   go back to the export script, change the parameters and reinstall.
5. **Privacy**: the platform field of a Mac draft contains this machine's device identifiers (device_id /
   hard_disk_id / mac_address). A self-contained draft directory **must not be distributed directly to others**:
   deliver only the rendered film externally; if you really need to give someone an editable project, re-export it on their machine.
