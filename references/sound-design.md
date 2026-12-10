# sound-design: sound design

Sound is a timeline-level asset: manage the SFX frame-pin table centrally, and scene components do not embed audio.
New productions and sound replacements all search and download from **Freesound**; see [sfx-sourcing.md](sfx-sourcing.md) for the operations.
The repo no longer maintains a shared SFX library; the template's historical audio is used only for as-is preview and regression verification.

## 1. Method

1. In the storyboard stage note down the action, material, duration and timbre; pin SFX precisely only after the picture timeline is locked.
   For a beat-synced film where the user has already specified BGM, still analyze per [music-beat-sync.md](music-beat-sync.md) first and then storyboard.
2. Lay the BGM first to set the energy skeleton, then pin the actions unique to the picture. Strong drum hits already carry the beat, so do not add an impact on every beat.
3. Choose SFX by film type and real sound source: whoosh (camera moves), impact (landings), riser (build-up),
   sparkle (light effects), transition (transitions), and give recognizable actions real Foley as well.
4. Audition candidates in the context of the film. Download counts, ratings, descriptions and waveforms are screening evidence and must not be written up as "already listened to".
5. Download into the current project's `public/audio/sfx/`, keeping `audio-manifest.json` and
   `FREESOUND-CREDITS.md` alongside the files; Remotion reads only these fixed local files and does not go online to look for sound at render time.
6. The sound timetable is derived from `SHOTS` and reused by the workbench; after any timeline change recheck entry by entry, and accept it finally against the A items of
   [final-review.md](final-review.md).

## 2. BGM selection and mixing

The Freesound route handles SFX. For BGM, keep the music the user specified or the alternatives in `assets/audio/bgm/`,
with licensing in `assets/audio/ATTRIBUTION.md`; the SFX license must not be applied to music.

- The music energy should match the film's structure. For a product promo, first try an electronic bed with clear drum hits; the user's tone requirements take priority.
  Lay candidate tracks under the film and audition them, and avoid picking music that clashes with the product's temperament just because it is "upbeat / pleasant".
- Set the volume from measurement of the material. The template's 0.34 for BGM and 0.2–0.6 for SFX are only historical references;
  `volume` is a multiplicative coefficient, not a target loudness. After layering many tracks, check for clipping and whether voice / SFX are being masked.
- Use `interpolate` for fade-in / fade-out at the head and tail; when there is voiceover, duck the music during speech.
- The BGM `<Audio>` is controlled separately by the `bgm` inputProp (default true); a film with BGM delivers from the same
  timeline a with-BGM and a without-BGM (SFX kept) version. The cross-platform without-BGM render uses
  `--props=props-nobgm.json`, with the file content `{"bgm":false}`.

## 3. Timbre and sourcing

### 3.1 Build the search terms from the picture

The complete sourcing rules and the CLI are in [sfx-sourcing.md](sfx-sourcing.md). First state the sound source, texture,
attack length and tail, then search Freesound; do not use only broad words like `click` or `impact`.

| Picture | Example query | Screening focus |
|---|---|---|
| Card flying in / camera move | `short soft whoosh` | Position of the attack peak, no overly long tail |
| Paper card sliding in / page flip | `dry paper slide` / `single page turn` | Real paper sound, a single action |
| Switch / light tap | `mechanical switch click` | Short, physical texture, avoid beeps |
| Wordmark landing | `short cinematic impact` | A sense of weight, low frequencies that do not cover the BGM |
| Typing | `computer keyboard typing` | Rhythm density, segment length, noise floor |
| Assembly and afterglow | `cinematic riser` / `subtle shimmer` | Whether the build reaches the landing point, whether the tail is natural |

### 3.2 Check rapid-fire candidates for duplicates first

Two names or two Freesound IDs may correspond to the same sound. Use the manifest's SHA-256 to find identical files,
then audition to confirm the timbre difference; the same recording in different encodings may have different hashes. A renamed copy of the same sound must not
be treated as two samples to alternate. Do not download the whole library, only the candidates the current action needs.

### 3.3 Judge the timbre of UI actions one by one

What S1 bans is the game-like synthesized beep texture, not click actions. Real switch, shutter, glass and paper Foley can be used;
`confirmation tone`, `bleep` and `notification` are often synthetic feedback, and must not be selected just because the search terms
match. When the film deliberately expresses a "system notification" they can be used, with the narrative reason explained in the design record.

A recording description that clearly states the sound source and equipment is a useful clue; `made with my mouth` and `built-in mic`
may not suit a clean product film. A piece of equipment's name does not guarantee quality, so still judge by auditioning in the film.

## 4. Alignment techniques

### 4.1 Frame pinning, duration and volume

- Keep the central registry as `{ from, src, volume }[]`, extensible with `durationInFrames`;
  each entry annotates its action, and the render layer mounts with `<Sequence>`. The workbench derives its tracks from the same table.
- Go by the `analysis` of the downloaded file; the original file's duration / sample rate listed on the web page must not be taken as measurements of the preview file.
  `get` analyzes automatically; after processing or swapping a file run `analyze` again and update the manifest and hash.
- Set an explicit playback window for action sounds, especially keyboard, ambient and mechanical long samples >5s.
  Trim the Sequence to the action duration; lay the noise floor across its section; the natural reverb of an impact may run past the landing point, so avoid a hard cut.
- For quiet material with a peak below -12dB, first consider switching to a cleaner candidate, or pre-process it and re-analyze.
  A gain >1 can be used when necessary, but the preview and the render may behave differently, so guard against clipping with a measurement of the finished film.
- The tool gives a 10ms-window RMS energy peak, sample peak and overall RMS, **not LUFS or true peak**.
  Material with repeated hits or a crescendo needs a human to choose the semantic landing point, and the file's global maximum peak must not be mechanically taken as the landing point of every action.

### 4.2 Avoid a machine-gun feel in rapid-fire hits

Alternate two samples, step the volume down (for example 0.40→0.25), and let the spacing follow the animation's acceleration.
When they are too dense to hear one by one, merge them into a swoosh or fade them out, so that several long tails do not stack into noise.

### 4.3 riser→impact→sparkle: the shot-closing phrase

Start a riser at the assembly build-up, pin an impact at the hero's landing, and give the afterglow a sparkle. Determine the spacing between the
three from the shot's actual landing point, and choose three matching sound sources from Freesound; do not reuse the template's file names or absolute frame numbers.
Whether to use this phrase follows the storyboard, and the same sound is not forced onto every ending.

### 4.4 Rechecking after picture rework

When a shot's duration, order or action peak changes, recheck the corresponding sound window and all pin points after it;
adjusting only the picture without checking the sound causes misalignment. Sourcing can be done early, while exact frame pinning is done after the timeline is locked.

### 4.5 Pin frames relative to the shot start

Write `SHOTS.<shot>.from + offset`, and for beat-synced films write `beatF(n)`; a new project must not write bare absolute frame numbers.
When a shot's start changes the SFX follow automatically, but when an action inside the shot changes they still need rechecking.

### 4.6 Compensate two offsets for audio-video alignment (a hard rule)

The design intent is "the source peak lands on the target beat frame", and between the intent and the finished film there are two offsets, which
add up if neither is compensated. In this repo the worst hit was measured 0.27s late, clearly read as out of sync; in a beat-synced film
a 2–3 frame difference is enough to make the audience unable to hear that "this hit follows the drum", and a reasonable beat-locked
motion is read as pointless shake (the S5 precedent). The unified formula (computed in floating point, rounded in the last step):

```
Sequence.from = target peak frame − source peak lag in frames − output audio track offset in frames
```

**Offset 1: the final output audio track offset (measured per render pipeline).**
The whole audio track of a rendered film has a fixed lag relative to the video. The root cause is in the **output encoding / muxing
chain**, not in the behavior of `<Audio>` or `Sequence.from`: the AAC encoder has
encoder priming (warm-up samples padded at the head), with a typical value of 2048 samples at 48kHz
= 1.28f@30fps. In this repo's AiflPromo, the click lag was measured at 2032 samples and the
impact at 2066 samples (≈1.27–1.29f), matching the priming fingerprint; and the rendered output
(aifl-ref.mp4) has an audio-track edit list (elst media time=0) that does not declare trimming of this
head padding, so after decoding it shows up as a real offset. Remotion's official tracker has a related issue:
remotion-dev/remotion#7099.

- **Record it per pipeline, not per "film"**: the offset is determined by the four elements Remotion version + audio codec +
  sample rate + container, and the measured value is archived together with the four elements; if the four elements do not change it can be reused, and changing
  any of them requires re-measuring. The priming size varies by encoder (ffmpeg's built-in
  aac ≈1024, fdk-aac 2048, Apple ≈2112 samples), so no constant can be assumed in advance.
- In the promo-ink era **4f** was measured (≈133ms / 6400 samples), far beyond what
  priming can explain and with the root cause unverified; it is kept only as warning data that "an old constant cannot be carried across pipelines",
  and not as a mechanism statement.

Measurement method (done after rendering; measuring once is enough for the same pipeline):

```bash
ffmpeg -i out/promo.mp4 -vn -acodec pcm_s16le /tmp/render-audio.wav
```

Take the **original files** of 2–3 sharp SFX and compute a normalized cross-correlation against the rendered audio track (numpy
`np.correlate` is enough); the peak position minus the designed frame number is the offset. It counts as measured only when the residuals of several probes
agree; measuring a single point may run into the source's own peak lag.

**Offset 2: the source's own peak lag (measured per file).**
For many materials the energy peak is not at the head of the file (a crescendo attack, a leading breath), and aligning by the file head means
arriving late. Measured examples: brush-write 2f, paper-slide 10f, ink-char as deep as 24f.
Locate the peak position with the audio energy envelope, and record it together with max_volume when a new sound enters the library
(see 4.1; it is the same principle as music-beat-sync §4, "align material by its internal peak, not by the file head").

Render-layer implementation: the SFX table keeps the `{ from, src, volume }` schema of §4.1 unchanged,
and the split into the three terms happens in the expression that computes `from` (so the audit trail stays complete, and never hand-edit frame numbers one by one):

```tsx
// Measured on this pipeline: Remotion 4.x + AAC 48kHz mp4, 2026-08-23, click/impact dual-probe cross-correlation
const OUTPUT_AUDIO_OFFSET_F = 1.28;
const PEAK_F: Record<string, number> = { 'impact-deep-whoosh.mp3': 2 /* measured per file */ };
const sfxFrom = (targetPeakF: number, src: string) =>
  Math.max(0, Math.round(targetPeakF - (PEAK_F[src] ?? 0) - OUTPUT_AUDIO_OFFSET_F));
// In the table: { from: sfxFrom(SHOTS.outro.from + 35, 'impact-deep-whoosh.mp3'), src: …, volume: 0.55 }
```

Two boundary notes:
- **Do not add the offset to durationInFrames**: once the window moves forward as a whole, the start and end points
  both come back into place by ear; lengthening the window of a truncated-type sound effect (one that trims a long sample with an explicit durationInFrames)
  would play extra content that was meant to be cut off.
- The `Math.max(0, …)` guard means pin points within about the first 2f of the film cannot be fully compensated,
  so record the residual in the acceptance table; avoid designing a head accent in the first 2 frames.

The BGM side is the same but the bookkeeping is in a different place: the source music grid constant `SOURCE_BEAT0` stays at the analyzed
true value, and the output offset is set as a separate constant that takes part in the `beatT` conversion, see music-beat-sync
§5b. Both share the same cross-correlation measurement method.

Acceptance: re-render after compensation and rerun the cross-correlation on 2–3 probes; a residual ≤0.5f counts as passing.
